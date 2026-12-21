# Selfish COM: Implementation Guide

Read [DIRECTORY-AS-OBJECT.md](./DIRECTORY-AS-OBJECT.md) first for the core concept.

Selfish COM is MOOLLM's object model: a directory is an object, as in Microsoft's Component Object Model (COM), whose interfaces are files in it, and objects inherit from prototypes as in the Self language. This document gives detailed examples, code patterns and transformation specifications for implementing it. It is for:
- developers building on this architecture
- LLM compilers generating code from YAML
- anyone who needs the complete design

---

## QueryInterface Protocol

### API Signature

```javascript
/**
 * @param {string} pointer - Repo-relative path (file or directory)
 * @param {string|null} iid - Interface ID: 'room', 'character', etc.
 *                            null or 'unknown' → return identity
 * @returns {string|null} - Path to interface file, or null
 */
function queryInterface(pointer, iid = null)
```

### Resolution Table

| Pointer | IID | Result |
|---------|-----|--------|
| `don-hopkins/` | `null` | `don-hopkins/` |
| `don-hopkins/` | `'room'` | `don-hopkins/ROOM.yml` |
| `don-hopkins/` | `'character'` | `don-hopkins/CHARACTER.yml` |
| `don-hopkins/` | `'slideshow'` | `null` (not found) |
| `don-hopkins/ROOM.yml` | `null` | `don-hopkins/` (walk up) |
| `don-hopkins/ROOM.yml` | `'character'` | `don-hopkins/CHARACTER.yml` |
| `bob.yml` | `null` | `bob.yml` (file identity) |
| `bob.yml` | `'character'` | `bob.yml` (if type matches) |
| `bob.yml` | `'room'` | `null` (wrong type) |

### Implementation

```javascript
function queryInterface(pointer, iid = null) {
    const objectPath = toObjectPath(pointer);
    if (!exists(objectPath)) return null;
    
    if (iid === null || iid.toLowerCase() === 'unknown') {
        return objectPath;
    }
    
    if (isFile(objectPath)) {
        const data = loadYaml(objectPath);
        const fileType = data.type || inferType(objectPath);
        return (iid.toLowerCase() === fileType.toLowerCase()) 
            ? objectPath : null;
    }
    
    if (isDirectory(objectPath)) {
        const interfaceFile = `${objectPath}/${iid.toUpperCase()}.yml`;
        return exists(interfaceFile) ? interfaceFile : null;
    }
    
    return null;
}

function toObjectPath(pointer) {
    if (isDirectory(pointer)) return pointer;
    const filename = basename(pointer);
    // UPPERCASE.yml = interface file, walk up to directory
    if (filename === filename.toUpperCase() && filename.endsWith('.yml')) {
        return dirname(pointer);
    }
    return pointer;  // File object, return as-is
}
```

---

## Object Forms

### Directory Object (Multiple Interfaces)

```
don-hopkins/
├── CHARACTER.yml     # queryInterface('character')
├── ROOM.yml          # queryInterface('room')
├── SLIDESHOW.yml     # queryInterface('slideshow')
├── portrait.png      # resource (shared by all interfaces)
├── bio.md            # resource
└── memories/         # child object
    └── ROOM.yml
```

Interfaces can reference shared resources:
```yaml
# CHARACTER.yml
avatar: ./portrait.png

# ROOM.yml
owner_portrait: ./portrait.png   # Same resource, different purpose
```

### File Object (Single Interface)

```yaml
# characters/bob.yml
type: character       # Explicit type declaration
name: Bob the Guard
tags: [guard, hostile]
```

File objects cannot contain children. They implement exactly one interface.

### Type Declaration

| Object Form | How Type is Determined |
|-------------|------------------------|
| `ROOM.yml` in directory | Filename = type |
| `COLLIDER-body.yml` | Must have `type: collider` inside |
| `bob.yml` standalone | Must have `type: character` inside |

---

## Inheritance (Self-Style)

Real example: [don-hopkins/CHARACTER.yml](../examples/adventure-4/characters/real-people/don-hopkins/CHARACTER.yml), which uses `inherits:` for its prototype chain.

### Source YAML

```yaml
# characters/abstract/notorious-hacker.yml
type: character
abstract: true
tags: [hacker, notorious]
reputation: mythical
greeting: "Greetings, fellow traveler."

# characters/abstract/pie-menu-freak.yml
type: character
abstract: true
tags: [pie-menus, ui-innovator]
favorite_shape: circular

# don-hopkins/CHARACTER.yml
parents:
  - characters/abstract/notorious-hacker
  - characters/abstract/pie-menu-freak
name: Don Hopkins
tags: [hacker, artist]      # Override
home: ./ROOM.yml
```

### Compiled Output (Flattened)

```json
{
  "don-hopkins": {
    "reputation": "mythical",
    "greeting": "Greetings, fellow traveler.",
    "favorite_shape": "circular",
    "name": "Don Hopkins",
    "tags": ["hacker", "artist"],
    "home": "./ROOM.yml",
    "_parents": ["characters/abstract/notorious-hacker", "characters/abstract/pie-menu-freak"],
    "_path": "don-hopkins/"
  }
}
```

The compiler flattens inheritance, so the runtime only does simple property lookup.

---

## Closure Compilation

Code: [engine.js:181](../skills/adventure/engine.js#L181)

### Why JavaScript (Not WASM)

This section carries out a conclusion Don reached in 2016, at the end of the COM synopsis from which
the rest of this document takes its vocabulary:

> At this point in history, I think it's best to skip the "component technology" middleman and
> integrate extensions directly into the JavaScript engine itself.

Source: [HN 12975257](https://news.ycombinator.com/item?id=12975257), archived at
[`designs/object-system/sources/2016-com-synopsis.md`](../designs/object-system/sources/2016-com-synopsis.md).
Ten years later, the kernel works that way: there is no component ABI, no IDL (interface definition language) and no plugin loader.
A skill is a directory, and the compiled result is a closure the host's JavaScript engine can run directly. From COM we kept the
[dual-interface design](../designs/DIRECTORY-AS-IUNKNOWN.md#dual-interfaces-a-fast-path-and-a-slow-path-from-one-declaration)
(a fast path and a slow path from one declaration), and dropped the component layer, as the quoted sentence says.

Following [Vanessa Freudenberg's SqueakJS work](https://freudenbergs.de/vanessa/publications/Freudenberg-2014-SqueakJS.pdf), we compile to JavaScript, not WebAssembly. JavaScript engines are highly optimized, JavaScript runs everywhere, and debugging JavaScript is much easier than debugging WASM. SqueakJS showed this by running a complete Smalltalk system in plain JavaScript, without Emscripten or WASM.

Our LLM compiler emits JavaScript closures directly, and the runtime runs them with `eval()`. There is no intermediate representation, no bytecode and no WASM compilation step.

### Closure Signature

All `_js` fields compile to bodies wrapped with:
```javascript
(world, subject, verb, object) => { /* body here */ }
```

| Parameter | What | Nullable |
|-----------|------|----------|
| `world` | Shared game state | Never null |
| `subject` | Who is acting | May be null |
| `verb` | The action | May be null |
| `object` | Target of action | May be null |

### Transformation Example

Input (YAML):
```yaml
unlock_condition: |
  Player has the red admin card AND has not triggered the alarm.
```

Output (YAML with compiled `_js`):
```yaml
unlock_condition: |
  Player has the red admin card AND has not triggered the alarm.
unlock_condition_js: |
  return subject?.hasItem('red-admin-card') && !world.flags.alarm_triggered
```

Runtime wrapping:
```javascript
const fn = eval(`(world, subject, verb, object) => {
  return subject?.hasItem('red-admin-card') && !world.flags.alarm_triggered
}`);
```

### Common Compilable Fields

| NL Field | Compiled Field | Returns |
|----------|----------------|---------|
| `unlock_condition` | `unlock_condition_js` | boolean |
| `visible_when` | `visible_when_js` | boolean |
| `guard` | `guard_js` | boolean |
| `on_enter` | `on_enter_js` | void |
| `description` | `description_js` | string |
| `pass_message` | `pass_message_js` | string |

---

## Runtime Resolution

Code: [engine.js:3083](../skills/adventure/engine.js#L3083)

```javascript
resolveText(obj, key, subject, verb, object) {
    // 1. Cached closure (hot path)
    const jsFn = obj[key + '_js_fn'];
    if (jsFn) return jsFn(this, subject, verb, object);
     
    // 2. Compile and cache
    const jsSrc = obj[key + '_js'];
    if (jsSrc) {
        obj[key + '_js_fn'] = this.compileJs(jsSrc);
        return obj[key + '_js_fn'](this, subject, verb, object);
    }
    
    // 3. Static value (or random from array)
    const value = obj[key];
    if (Array.isArray(value)) {
        return value[Math.floor(Math.random() * value.length)];
    }
    return value || null;
}
```

---

## Compilation Pipeline

```
┌─────────────────────────────────────────────────────────────────┐
│  SOURCE: Directory Tree + YAML                                  │
│  adventure-4/                                                   │
│  ├── pub/ROOM.yml                                               │
│  ├── characters/don-hopkins/CHARACTER.yml                       │
│  └── ...                                                        │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  COMPILER: Python walker + LLM                                  │
│  - os.walk() emits events (found_room, found_condition, ...)    │
│  - LLM reads handler instructions                               │
│  - LLM generates _js from NL                                    │
│  - Writes enriched YAML back                                    │
│  - Exports flattened JSON                                       │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  OUTPUT: JSON Trees                                             │
│  {                                                              │
│    "room": { "pub": {...}, "pub/bar": {...} },                  │
│    "character": { "don-hopkins": {...} }                        │
│  }                                                              │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  RUNTIME: JavaScript Engine                                     │
│  - Loads JSON into registry                                     │
│  - Compiles _js to closures on first use                        │
│  - Caches for JIT optimization                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Tree-Shaking

The compiler omits fields not used by the target runtime:

Source (verbose):
```yaml
object: red-key
author_notes: "Design rationale..."      # Editor only
design_iteration: 3                      # Metadata
unity_prefab: "prefabs/key.prefab"       # Different VM
description: "A small red key"           # ✓ Used
weight: 0.1                              # ✓ Used
```

Compiled (tree-shaken):
```json
{
  "id": "red-key",
  "description": "A small red key",
  "weight": 0.1
}
```

---

## Multiple Same-Type Interfaces

For multiple colliders, physics shapes, etc.:

```
player/
├── COLLIDER.yml           # Canonical (auto-recognized)
├── COLLIDER-body.yml      # Suffixed (needs type: collider)
├── COLLIDER-sword.yml     # Suffixed (needs type: collider)
```

```yaml
# COLLIDER-body.yml
type: collider             # Required for suffixed files
shape: capsule
height: 1.8

# COLLIDER-sword.yml
type: collider
shape: box
trigger: true
```

Query patterns:
```javascript
queryInterface('player/', 'collider')     // → COLLIDER.yml (canonical)
listInterfaces('player/', 'collider')     // → [COLLIDER.yml, COLLIDER-body.yml, ...]
```

---

## Registry Compilation

```python
def compile_world(root: Path) -> dict[str, dict]:
    tables = {iface: {} for iface in INTERFACES}
    
    for path in root.rglob('*'):
        if path.is_file() and path.suffix in ['.yml', '.yaml']:
            if path.name.upper() not in INTERFACE_FILES:
                # Standalone file object
                data = load_yaml(path)
                interface = data.get('type') or infer_type(path)
                tables[interface][str(path.relative_to(root))] = data
        
        elif path.is_dir():
            # Directory object - check for interface files
            for interface in INTERFACES:
                interface_file = path / f"{interface.upper()}.yml"
                if interface_file.exists():
                    data = load_yaml(interface_file)
                    tables[interface][str(path.relative_to(root))] = data
    
    return tables

INTERFACES = ['room', 'character', 'object', 'slideshow', 'service']
INTERFACE_FILES = {f'{i.upper()}.YML' for i in INTERFACES}
```

---

## COM Mapping Reference

| COM Concept | Selfish COM |
|-------------|-------------|
| `IUnknown` | Directory path |
| `QueryInterface` | File existence check |
| vtable pointer | YAML file contents |
| GUID/IID | Filename (ROOM, CHARACTER) |
| `E_NOINTERFACE` | File not found |
| `AddRef`/`Release` | Filesystem handles lifetime |
| Type library | `_js` compiled closures |
| `IDispatch` | Runtime YAML field lookup |

---

## Example: Full Object Lifecycle

Real file: [pub/ROOM.yml](../examples/adventure-4/pub/ROOM.yml), 930 lines, with multiple interfaces and nested rooms.

### 1. Author writes YAML

```yaml
# pub/ROOM.yml
name: The Cozy Pub
description: A warm tavern with crackling fire.

exits:
  north:
    to: garden/
    unlock_condition: The door is unlocked after 6pm.
  down:
    to: basement/
    guard: Player has a lantern or other light source.

on_enter: The bartender looks up and nods.
```

### 2. Compiler processes

Events emitted:
```
found_room      id=pub/
found_exit      from=pub/ to=garden/ dir=north
found_condition id=pub/ROOM.yml field=exits.north.unlock_condition
found_exit      from=pub/ to=basement/ dir=down  
found_condition id=pub/ROOM.yml field=exits.down.guard
```

### 3. LLM compiles conditions

```yaml
# pub/ROOM.yml (enriched)
name: The Cozy Pub
description: A warm tavern with crackling fire.

exits:
  north:
    to: garden/
    unlock_condition: The door is unlocked after 6pm.
    unlock_condition_js: return world.time.hour >= 18
  down:
    to: basement/
    guard: Player has a lantern or other light source.
    guard_js: return subject?.hasInventoryTag('lighting')

on_enter: The bartender looks up and nods.
```

### 4. Export to JSON

```json
{
  "room": {
    "pub/": {
      "name": "The Cozy Pub",
      "description": "A warm tavern with crackling fire.",
      "exits": {
        "north": {
          "to": "garden/",
          "unlock_condition_js": "return world.time.hour >= 18"
        },
        "down": {
          "to": "basement/",
          "guard_js": "return subject?.hasInventoryTag('lighting')"
        }
      },
      "on_enter": "The bartender looks up and nods."
    }
  }
}
```

### 5. Runtime executes

```javascript
// Player tries to go down
const exit = room.exits.down;
const canPass = world.resolveCondition(exit, 'guard', player, 'go', 'down');
// Evaluates: player.hasInventoryTag('lighting')
```

---

## Prior art: the Densmore-Rosenthal patent (1991)

This architecture has been built before: Sun Microsystems implemented the same pattern 35 years ago.

### [US Patent 5187786A](https://patents.google.com/patent/US5187786A/en)

Title: *Method and apparatus for implementing a class hierarchy of objects in a hierarchical file system*

Inventors: Owen M. Densmore, David S. H. Rosenthal (Sun Microsystems)

Filed: April 5, 1991

### What the Patent Describes

From the patent abstract:

> "A method and apparatus for implementing object-oriented programming in a hierarchical file system... directories represent classes and class instances, files contain methods..."

Key mechanisms from the patent:

```
# Directory = Object
aF001/                    # Instance of class "a"
├── PATH                  # Inheritance chain: "a/class a/super"
├── methodA               # Shell script implementing method
├── methodB               # Another method
└── instanceVar           # Instance variable (file contents)

# Message Sending
SEND aF001 methodA arg1 arg2
# → Executes aF001/methodA with arguments
```

### Direct Parallels

| Densmore-Rosenthal (1991) | Selfish COM (2026) |
|---------------------------|-------------------|
| Directory = object | Directory = object |
| Files = methods (shell scripts) | Files = interfaces (YAML) |
| PATH file = inheritance | `parents:` array = inheritance |
| `SEND obj method` | `queryInterface(path, iid)` |
| Shell interpreter | LLM + JS runtime |

### What this shows

1. Proof of concept: Sun shipped this, and it worked.
2. Not novel: we are combining ideas that have already worked, not inventing new ones.
3. The file system is viable as an object store: the performance concerns can be solved.
4. Prior art: the core pattern is in the public domain (the patent has expired).

### Owen Densmore's Other Work

Densmore also wrote `object.ps` for NeWS (the Network extensible Window System, Sun's PostScript-based window system):
- OOP implemented in PostScript
- Dictionaries as objects/classes
- Dictionary stack for dynamic scoping
- All NeWS UI toolkits built on this

It follows the same idea: the data structure is the object, and the interpreter is the runtime.

---

## See Also

Documentation:
- [DIRECTORY-AS-OBJECT.md](./DIRECTORY-AS-OBJECT.md): core concept overview

Implementation:
- [engine.js](../skills/adventure/engine.js): runtime (4200 lines)
  - [`compileJs()` L181](../skills/adventure/engine.js#L181): closure compilation
  - [`resolveText()` L3083](../skills/adventure/engine.js#L3083): dynamic field resolution
  - [`go()` L3154](../skills/adventure/engine.js#L3154): exit guards
- [compile.py](../skills/adventure/compile.py): compiler (1150 lines)

Examples:
- [pub/ROOM.yml](../examples/adventure-4/pub/ROOM.yml): directory with multiple interfaces (room and menu)
- [don-hopkins/CHARACTER.yml](../examples/adventure-4/characters/real-people/don-hopkins/CHARACTER.yml): inheritance example
- [adventure-4/](../examples/adventure-4/): full adventure (96 rooms, 50+ characters)

Prior art:
- [Densmore-Rosenthal Patent US5187786A](https://patents.google.com/patent/US5187786A/en): the 1991 implementation of this pattern
- [Self Language](https://selflanguage.org/): prototypes without classes
- [COM Documentation](https://learn.microsoft.com/en-us/windows/win32/com/component-object-model--com--portal): interface-based design
- [SqueakJS Paper (PDF)](https://freudenbergs.de/vanessa/publications/Freudenberg-2014-SqueakJS.pdf): target JavaScript, not WASM
- [SqueakJS Live Demo](https://squeak.js.org/): Smalltalk running in the browser
