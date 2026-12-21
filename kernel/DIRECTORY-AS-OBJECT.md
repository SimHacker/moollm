# Selfish COM: Directory-as-Object

Selfish COM is MOOLLM's object model. It combines interfaces from Microsoft's COM with
prototypes from the Self language, using the file system: directories are objects, files are
interfaces, and the directory tree is the graph of objects.

Beyond that, every directory, every file and every YAML section can act as an agent. See the
section "The Universal Foundation: Agents All The Way Down" in `ARCHITECTURE.md`.

## Why use it

- Readable by people: YAML files, not binary blobs
- Readable by models: an LLM can read and write your "code"
- Works with git: merge conflicts are in readable text
- Reloads while running: edit files and see the changes
- No setup: adding an interface needs no build step

## The Pattern

Real example: [don-hopkins/](../examples/adventure-4/characters/real-people/don-hopkins/)

```
don-hopkins/              ← Object (identity = path)
├── CHARACTER.yml         ← queryInterface('character')
├── ROOM.yml              ← queryInterface('room')
├── portrait.png          ← resource
└── memories/             ← child object
```

The directory is the object, and each `.yml` file is an interface.

At larger scale: [96 ROOM.yml files](../examples/adventure-4/) across nested directories, all
following this pattern.

The COM equivalents:
- `pUnk->QueryInterface(IID_IRoom, &pRoom)`: check whether `ROOM.yml` exists
- `IUnknown`: the directory path itself
- `E_NOINTERFACE`: file not found

The Self equivalents:
- No classes, only objects (directories)
- Prototype inheritance through `parents:` lists in YAML
- Slots are file contents

## Two Object Forms

Directory objects can have multiple interfaces:
```
pub/
├── ROOM.yml        ← room interface
├── MENU.yml        ← menu interface  
└── bar/            ← child object
```

File objects have a single interface:
```
characters/
├── bob.yml         ← one object, one interface
└── alice.yml       ← one object, one interface
```

## QueryInterface

```javascript
queryInterface('don-hopkins/', 'room')      // → don-hopkins/ROOM.yml
queryInterface('don-hopkins/', 'character') // → don-hopkins/CHARACTER.yml
queryInterface('don-hopkins/', null)        // → don-hopkins/ (identity)
queryInterface('bob.yml', 'character')      // → bob.yml (file IS interface)
```

There is no pointer adjustment and there are no vtables; a query is a file lookup.

## Inheritance (Self-Style)

```yaml
# don-hopkins/CHARACTER.yml
parents:
  - characters/abstract/notorious-hacker
  - characters/abstract/pie-menu-freak
name: Don Hopkins
tags: [hacker, artist]
```

The compiler flattens this at build time, so the runtime only does simple property lookup.

## Compiled Closures

Natural language is compiled to JavaScript:

```yaml
# BEFORE (human writes)
unlock_condition: Player has the red key and hasn't triggered the alarm.

# AFTER (LLM compiles, both visible)
unlock_condition: Player has the red key and hasn't triggered the alarm.
unlock_condition_js: return subject?.hasItem('red-key') && !world.flags.alarm_triggered
```

The compiled code is only a function body. The engine wraps it in
`(world, subject, verb, object) => { ... }`.

Implementation: [`compileJs()` at engine.js:181](../skills/adventure/engine.js#L181), [`resolveText()` at engine.js:3083](../skills/adventure/engine.js#L3083)

## Skills are directory objects too

Skills are a special case of the directory-as-object pattern. A directory is a skill if either
test passes:

- `queryInterface(dir, 'skill')` returns a `SKILL.md` (the interface it exports), or
- `dir` is inside a parent directory named `skills/` (the containing directory declares the type)

This is duck typing: a directory is treated as a skill if it has what a skill has, with no
registration, registry or manifest.

So skills can live anywhere: `moollm/skills/`, `central/skills/`, `<some-customer-repo>/skills/`,
`<project>/skills/`, `<adventure>/skills/`. The resolver searches outward from the location that
refers to the skill, then checks every mounted workspace root; the first match wins. See
[`kernel/constitution-core.md` § 14](constitution-core.md#14-skills-are-anywhere--duck-typing-universal)
for the rule, and [`skills/file-system-object/SKILL.md`](../skills/file-system-object/SKILL.md)
for the full resolver algorithm.

## What We Skip

We leave out the complexity of COM in C++:
- No pointer adjustment or thunks
- No reference counting (the filesystem handles lifetime)
- No GUIDs (interface names are readable)
- No registry (the filesystem is the registry)
- No binary formats (YAML text files)

The reason comes from
[Don's 2016 COM synopsis](../designs/object-system/sources/2016-com-synopsis.md), not from a
dislike of C++. COM's core was "simple and ingenious," and what ended it was that it "required a
massive amount of tooling, and depended on Microsoft's Visual Studio and Win32 environment."
Every item above is a tooling dependency, so dropping them is the purpose of the design, not a
convenience. [How COM grew too complex](../designs/DIRECTORY-AS-IUNKNOWN.md#how-com-grew-too-complex-and-the-limit-that-sets-for-moollm)
describes what happens when such dependencies accumulate. GUIDs are the clearest case: they are
unreadable, unsearchable names that need a registry to resolve. That is the same problem
[HUMANSPLAINING.md](../designs/object-system/HUMANSPLAINING.md) describes for opaque identifiers
in general, here built into a vendor's platform.

## The Stack

```
YAML source files  →  Python compiler + LLM  →  JSON trees  →  JS runtime
   (human edits)        (flattens, compiles)    (fast load)    (executes)
```

The directory tree is the source of truth. The JSON is a compiled artifact.

Live code:
- Source: [adventure-4/](../examples/adventure-4/), with 96 rooms and 50+ characters
- Compiler: [compile.py](../skills/adventure/compile.py)
- Runtime: [engine.js](../skills/adventure/engine.js) (4200 lines)

## Prior Art: The Densmore-Rosenthal Patent

The idea isn't new. Owen Densmore and David Rosenthal showed it works in 1991.

[US Patent 5187786A](https://patents.google.com/patent/US5187786A/en), *"Method and apparatus for implementing a class hierarchy of objects in a hierarchical file system"* (Sun Microsystems, filed 1991-04-05)

The patent describes the same architecture:
- Directories represent classes and instances
- Files within directories contain methods (shell scripts)
- PATH files encode inheritance chains
- Messages are sent through the shell: `SEND aF001 methodA args`

Owen Densmore also wrote `object.ps` for NeWS, Sun's PostScript-based window system: object-oriented
programming in PostScript, using dictionaries as objects. The pattern is the same: the data
structures are the objects, and the interpreter is the runtime.

Tom Stambaugh, on the C2 Wiki, on where the idea started:
> "Owen and I discussed his 'crazy' idea at a poolside table at the now-demolished Hyatt Palo Alto, on El Camino. I told him that it made sense to me, we scribbled furiously on napkins..."

John Warnock, co-founder of Adobe, as recalled by Densmore:
> "PostScript is a linguistic 'mother board', which has 'slots' for several 'cards'. The first card we built was a graphics card. We're considering other cards."

Warnock's slots for cards correspond to our interface files.

### The Lineage

| Year | Innovation | Contribution |
|------|------------|--------------|
| 1986 | [Self](https://selflanguage.org/) (Ungar & Smith) | Eliminated classes; only objects |
| 1986 | NeWS object.ps (Densmore) | Object-oriented programming in PostScript dictionaries |
| 1991 | [Densmore-Rosenthal Patent](https://patents.google.com/patent/US5187786A/en) | Object-oriented programming in the Unix filesystem, shown to work |
| 1993 | [COM](https://learn.microsoft.com/en-us/windows/win32/com/component-object-model--com--portal) (Microsoft) | Interface-based design |
| 1993 | OLE / IDispatch (Microsoft) | Late binding, automation |
| 2014 | [SqueakJS](https://freudenbergs.de/vanessa/publications/Freudenberg-2014-SqueakJS.pdf) (Freudenberg et al.) | Smalltalk in the browser, targeting JavaScript rather than WebAssembly |
| 2026 | Selfish COM | All of the above, with YAML that people and LLMs can read |

### Vanessa Freudenberg's SqueakJS: targeting JavaScript

[SqueakJS: A Modern and Practical Smalltalk That Runs in Any Browser](https://freudenbergs.de/vanessa/publications/Freudenberg-2014-SqueakJS.pdf) (DLS 2014), by Vanessa Freudenberg, Dan Ingalls, Tim Felgentreff, Tobias Pape and Robert Hirschfeld.

The part of this work that matters for us is the choice to compile to JavaScript, not
WebAssembly.

SqueakJS runs a complete Smalltalk system in plain JavaScript: not through emscripten and not
through WebAssembly, but by generating JavaScript directly. The reasons:

- JavaScript runs everywhere.
- WebAssembly adds a layer without adding value for most applications.
- JavaScript engines are heavily optimized.
- Debugging JavaScript is easier than debugging WebAssembly.
- JavaScript works directly with the DOM.

Selfish COM uses the same compilation target: we generate JavaScript closures, not WebAssembly
modules. The LLM writes JavaScript and the runtime executes it, with no intermediate
representation.

See also: [SqueakJS live demo](https://squeak.js.org/), [GitHub](https://github.com/codefrau/SqueakJS), [ACM DL](https://dl.acm.org/doi/10.1145/2775052.2661100)

We are combining existing ideas rather than inventing new ones. The patent showed that the
filesystem approach works, and SqueakJS showed that JavaScript is a good target. We add YAML
(readable by people and LLMs), Self-style prototype inheritance, and closures compiled by an
LLM.

---

COM contributed interfaces, Self removed classes, and Densmore used the filesystem as
the object graph. Selfish COM combines the three in a form that lives in the filesystem, can be
read by people, and works well with LLMs.

---

Details: [SELFISH-COM-IMPLEMENTATION.md](./SELFISH-COM-IMPLEMENTATION.md) has full examples, code
patterns and transformation specs.
