# Directory as IUnknown: COM in the File System

MOOM is our name for COM applied to MOOLLM, and MOOLE for OLE applied to MOOLLM.

This document describes how MOOLLM uses the IUnknown interface from Microsoft's COM and OLE as a
pattern for organizing files.

---

## The idea

In traditional object-oriented programming, objects contain data and methods.
In COM and OLE, objects expose interfaces that callers ask for at runtime, through IUnknown.

In MOOLLM, directories are objects and files are interfaces. The equivalent of
QueryInterface is checking whether a directory contains ROOM.yml, CHARACTER.yml, SKILL.md and so
on.

---

## COM/OLE Background

Microsoft's Component Object Model (COM) was built on one basic interface:

```cpp
interface IUnknown {
    HRESULT QueryInterface(REFIID riid, void **ppvObject);
    ULONG AddRef();
    ULONG Release();
}
```

Every COM object implements IUnknown. To ask an object whether it can do X, you call
QueryInterface with the ID of interface X. The object either returns a pointer to that
interface, or E_NOINTERFACE.

What we take from COM:
1. Objects can have multiple interfaces: the same object, seen through different views.
2. Runtime polymorphism: capabilities are discovered at runtime.
3. Interface inheritance, but not implementation inheritance.
4. Aggregation as well as inheritance. Composition is used alongside three kinds of
   inheritance rather than replacing any of them:
   - Interface inheritance: every interface still inherits IUnknown, which is what lets you call
     QueryInterface on anything.
   - Multiple inheritance: the ordered `parents:` list. It comes from Densmore and Rosenthal's
     PATH-based scheme (described below) and from the named parent slots of Self, a
     prototype-based language (also described below). A directory has several parents, not one
     chain.
   - [Latent-space inheritance](object-system/LATENT-SPACE-INHERITANCE.md): inheriting from
     named concepts the model learned in training, with the LLM interpreting what the name
     means. Name `IUnknown` as a parent and the model applies COM's whole contract without it
     being written down.

   Aggregation covers reuse of implementation, which none of the three supplies: an object holds
   inner objects and forwards calls to them.
5. Tear-off interfaces: an interface created on demand, with its own state.
6. Delegation through the controlling unknown: QueryInterface can pass the request to inner
   objects.
7. Reference counting: memory management without garbage collection.

Also an influence: the object system patented by Owen Densmore and David S. H. Rosenthal at Sun
Microsystems, which implemented multiple inheritance in the file system itself, using the shell
PATH to find methods. It resembled the object systems of Smalltalk, NeWS (Sun's PostScript-based
window system) and Self.

The seven points above condense Don's own synopsis of COM, written on Hacker News in November
2016 and archived verbatim at
[`object-system/sources/2016-com-synopsis.md`](object-system/sources/2016-com-synopsis.md). Two of
its arguments are lost in the condensed list, so the next two sections give them in full.

---

## Dual interfaces: a fast path and a slow path from one declaration

MIDL, Microsoft's interface definition language compiler, let one component publish two
interfaces to the same functionality:

> both an OLE IDispatch interfaces taking variant type parameters, and also more efficient lower
> level COM interface taking primitive types. Runtimes like Visual Basic knew how to integrate dual
> interfaces and could bind to the more efficient underlying COM interfaces, instead of going through
> the slower generic dynamic IDispatch interfaces.

MOOLLM's adventure compiler uses the same strategy, which Microsoft shipped commercially in 1993.

| | OLE | MOOLLM |
|---|---|---|
| Slow, general path | `IDispatch`: names passed as strings, bound late, arguments as variants | the LLM reads the YAML and works out what it means |
| Fast, specific path | vtable call with primitive types | compiled JSON tree, traversed deterministically |
| Who chooses | the runtime, at bind time | the reader: a person clicking, or a model |
| Guarantee | both paths reach the same behaviour | both paths reach the same behaviour |

What matters is that the fast path is derived from the same declaration as the slow path, so
nothing has to be written twice and the two can't drift apart. A dual interface comes from one
MIDL declaration, and the adventure compiler starts from one YAML tree. Compiling that tree
produces a browsable artifact that needs no model at runtime. The
[tagsonomy compiler](webtop/hyperties/LINK-RESOLUTION.md#the-build-step-is-the-whole-trick)
design does the same for links and categories: a model proposes titles, tags and categories at
build time, and the build turns them into a static artifact that can be navigated without a
model. MIDL did the equivalent for interfaces about thirty years earlier.

Visual Basic used the fast path whenever it could and fell back to dynamic dispatch only when it
had to. That is the right default: use the slow, interpreted path only when it's needed. In these
terms, a body of documents that can only be navigated with an LLM has published only its
`IDispatch`.

## How COM grew too complex, and the limit that sets for MOOLLM

1. VBX succeeded too well. VBX controls were the add-on components for Visual Basic. They "were
   extremely popular and became a victim of their own success, after a whole industry grew up
   around them, and people started using them for all kinds of things they weren't intended for."
   Microsoft had to act to "mitigate the success disaster of VBX," so it invented COM. A success
   disaster is a case of Alan Kay's observation that things which only partly work tend to stay
   in use: VBX stayed in use long enough that Microsoft had to design a replacement.
2. COM itself was good: "A very simple and ingenious idea that elegantly solved some real world
   problems."
3. Then it kept growing: "It eventually evolved into something extremely complex that attempted
   to solve many other unrelated problems, and which required a massive amount of tooling, and
   that depended on Microsoft's Visual Studio and Win32 environment." And on DCOM, the networked
   version: "DCOM is where COM went off the deep end."

The lesson we draw is that component systems fail through their tooling dependencies. COM's
simple core needed MIDL, type-library compilers, wizards and a particular IDE, so it couldn't
outlast that IDE, and systems modeled on COM had the same problem. MOA (Macromedia Open
Architecture) needed Director, Macromedia's authoring tool. XPCOM, Mozilla's cross-platform COM,
needed XPIDL, and Mozilla spent years removing XPCOM from its code, calling the work
*deCOMtamination*.

That sets the limit that the
[What We Skip](../kernel/DIRECTORY-AS-OBJECT.md#what-we-skip) section of DIRECTORY-AS-OBJECT.md
follows: the interface language is YAML, the type library is `CARD.yml`, the registry is the
filesystem, and the compiler is a Python script plus a model. Anyone with `ls` has the tooling.
The test to keep applying is whether a reader who doesn't have our tools can still use the
objects. COM met its other goals but failed that test.

---

## The class.ps precedent: a structured object system on a general mechanism

The usual objection to general-purpose multiple inheritance used in everyday code is correct:
used that way, it causes errors that are hard to find. The usual remedy is to keep the mechanism
and build more structured conventions on top of it. PostScript is the standard example.

PostScript's dictionary stack is raw dynamic scope: `begin` and `end` push and pop dictionaries
at any time, changing how names are looked up for all the code that runs afterward. Doing that
casually is a bad idea, because code in one place changes the meaning of names in code far away,
which is the main reason people distrust dynamic scope. Yet Owen Densmore's class.ps (Object
Oriented Programming in NeWS) used exactly those low-level `begin` and `end` primitives to
implement a structured object system: first single inheritance like Smalltalk, later multiple
inheritance like Self. The lookup rules (what gets pushed, in what order, and when) were kept
inside the class system, so ordinary code never touched the dictionary stack directly.

The same thing has happened repeatedly since. C++ vtables are tables of function pointers that
can be corrupted by hand; COM's QueryInterface put them behind a negotiated way of discovering
capabilities; Java and C# interfaces made that a language feature. Each time there is a fully
general, error-prone mechanism at the bottom and a structured protocol on top. Everyday work goes
through the protocol, and the raw layer stays available for building the next protocol.

MOOLLM is layered the same way. The bottom layer is fully general: `prototype:` can point at
anything, and YAML inheritance chains can be combined freely. The structure comes from file
conventions: put an `INTERFACE.yml` (or `ROOM.yml`, `CHARACTER.yml`, `GAME.yml`) into a
directory and the object gains another interface that can be queried, one file at a time,
without changing what was already there. Chris Trottier, a lead designer of The Sims, called this
way of building *design by accretion*. The structure is in the conventions and the query
protocol, not in restrictions on the bottom layer.

---

## Directory as Object

In MOOLLM, a directory is an object:

```
skills/adventure/
├── CARD.yml          # ICard interface
├── SKILL.md          # ISkill interface  
├── ROOM.yml          # IRoom interface (it's a room!)
├── CHARACTER.yml     # ICharacter interface (it's also a character!)
├── examples/         # Examples extension point
└── plugins/          # Plugin extension point
```

QueryInterface for MOOLLM:

```python
def query_interface(directory, interface_name):
    """Check if directory implements an interface."""
    patterns = {
        'room': ['ROOM.yml', 'ROOM.yaml'],
        'character': ['CHARACTER.yml', 'CHARACTER.yaml'],
        'skill': ['SKILL.md', 'CARD.yml'],
        'simulation': ['SIMULATION.yml'],
        'object': ['OBJECT.yml'],
    }
    
    for pattern in patterns.get(interface_name, []):
        if (directory / pattern).exists():
            return directory / pattern
    
    return None  # E_NOINTERFACE
```

---

## Multiple Interfaces, Shared State

A COM object can implement many interfaces that share internal state.
A MOOLLM directory can implement many interfaces that share files:

```
pub/bar/
├── ROOM.yml          # It's a room (location)
├── BUSINESS.yml      # It's a business (economy)
├── inventory.yml     # Shared state: what's in stock
├── ledger.yml        # Shared state: tabs and transactions
└── staff/            # Sub-objects (bartender, etc.)
    └── bartender/
        ├── CHARACTER.yml
        └── schedule.yml
```

The bar is a room and also a business. Both interfaces read `inventory.yml`.
This is like COM aggregation.

---

## Inside-Out COM

In traditional COM, IUnknown is the root of an implementation class, and the class hides its
data behind interface methods.

In MOOLLM, the directory is the data, and interfaces are views into it. The directory structure
itself takes the place of the implementation class.

We call this inside-out COM, because what COM hides, MOOLLM exposes:
- COM: interface → hidden implementation → shared state
- MOOLLM: visible state → multiple interface files → shared directory

The filesystem provides:
- Persistence (files are durable)
- Versioning (git tracks changes)
- Inspection (you can `ls` and `cat` everything)
- Extension (add files to extend interfaces)

---

## The Self Language Parallel

David Ungar and Randall Smith's language Self introduced prototype-based object-oriented
programming, where objects are made by copying other objects instead of from classes:

| Traditional OOP | Self | MOOLLM |
|-----------------|------|--------|
| Classes | Prototypes | Template directories |
| Instances | Clones | Copied directories |
| Methods | Slots | YAML properties + skills |
| Inheritance | Delegation | `inherits:` in YAML |
| Mixins | Traits | Skill composition |

Self worked like RISC microcode for object-oriented programming: a small set of mechanisms that
could efficiently simulate class-based, prototype-based, trait-based and other models.

MOOLLM follows the same approach:
- Few primitives: directories, files, YAML, inheritance
- Structure can change while the system runs

---

## Self's ideas applied to MOOLLM

### 1. Prototypes, Not Classes

Self: clone objects instead of instantiating classes.
MOOLLM: copy directories instead of instantiating schemas.

```bash
# "Cloning" a prototype
cp -r skills/character-template characters/new-character
```

### 2. Slots as Unified Concept

Self: everything is a slot (data, methods, parents).
MOOLLM: everything is a file or YAML property.

```yaml
# CHARACTER.yml
character:
  name: Marieke
  location: pub/bar/       # Data slot
  skills: [budtender]      # Method slots
  inherits: [skills/npc]   # Parent slot
```

### 3. Dynamic Inheritance

Self: parent slots can change at runtime.
MOOLLM: the `inherits:` list can change, and themes can swap prototypes.

```yaml
# During "space cantina" theme
inherits:
  - skills/space-bartender  # Different parent!
  - personas/z-4rt         # Different persona!
```

### 4. Traits as Composable Packets

Self: traits are packets of behavior that can be combined.
MOOLLM: skills are packets of capability that can be combined.

```yaml
skills:
  - skills/bartender      # Pour drinks
  - skills/therapist      # Listen to problems
  - skills/bouncer        # Maintain order
```

---

## Meta-Object Protocol

CLOS (the Common Lisp Object System) has a meta-object protocol, which lets you change how
objects themselves work.

MOOLLM has an implicit one:
- Finding interfaces: file patterns in directories
- Resolving inheritance: `inherits:` in YAML
- Dispatching: skill loading and composition
- Extending: dropping files into extension directories

The meta-objects are:
- The kernel's file-loading rules
- The skill resolution algorithm  
- The inheritance merger
- The extension point protocol

---

## Extension Points as Interface Contracts

COM has interface definitions (IDL files) specifying which methods exist.
MOOLLM has extension points specifying which files can be added:

```yaml
# In valentine-flux.yml
extension_points:
  keepers:
    directory: keepers/
    schema: keeper.yml
    description: "Add new Keeper cards"
    
  rules:
    directory: rules/
    schema: rule.yml
    description: "Add new Rule cards"
    
  cosmic_dealers:
    directory: cosmic-dealers/
    schema: cosmic-dealer.yml
    description: "Add cosmic dealer interventions"
```

Anyone can extend the game by putting files in the right place, following the right schema.
This gives the extensibility of COM without the registry, vtables or DLLs.

---

## Rumsfeld's Known Unknowns (and IUnknown)

Donald Rumsfeld said in 2002:

> "There are known knowns; there are things we know we know.
> We also know there are known unknowns; that is to say we know
> there are some things we do not know. But there are also
> unknown unknowns—the ones we don't know we don't know."

The three categories correspond to these parts of MOOLLM. Doctor NO and Doctor KNOW are two
characters from the [no-ai-bias](../skills/no-ai-bias/SKILL.md) skill: Doctor NO stands for the
limits of knowledge, and Doctor KNOW for curiosity.

| Rumsfeld | MOOLLM | Doctor NO/KNOW |
|----------|--------|----------------|
| Known knowns | Files we've read | What Doctor KNOW knows |
| Known unknowns | Files we know exist but haven't read | Questions Doctor NO asks |
| Unknown unknowns | Extensions not yet written | The humility of Doctor NO |

IUnknown is the interface you query when you don't know what interfaces an object supports. In
COM, the unknown unknown is not knowing what to ask for.

The no-ai-* skills try to turn unknown unknowns into known unknowns.

---

## Practical Implications

### For Skill Authors

1. Put capabilities in separate files; each file is an interface.
2. Use `inherits:` to delegate to parent prototypes.
3. Create extension points so others can add capabilities.
4. Check for files, not types: `if exists(ROOM.yml)`, not `isinstance(Room)`.

### For Character Authors

1. The directory is the character; don't separate a schema from an instance.
2. Compose skills, mixing capabilities the way Self combines traits.
3. Allow runtime changes; themes can swap prototypes.

### For Orchestrator Authors

1. Implement QueryInterface by globbing: find which interfaces a directory supports.
2. Load lazily: don't read everything, ask for what you need.
3. Respect extension points: look for files users have added.

---

## Summary

MOOLLM's filesystem object model is:
- Inside-out COM: data visible, interfaces as file patterns
- Self-style prototypes: clone directories instead of instantiating classes
- A small set of primitives, like Self
- Inspectable: `ls` and `cat` show everything, without a debugger
- Versionable: git tracks the files
- Extensible: add files at extension points

The directory plays the role of IUnknown, and QueryInterface is a check for a file. The unknown
unknowns are the files nobody has written yet.
