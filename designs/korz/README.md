# Korz

Korz is David Ungar's successor to [Self](../object-system/SELF-AND-MOOLLM.md). In Self, and
in MOOLLM's reading of a repo, a directory is an object, a file is a slot, and a lookup starts
at one object and falls through its parents. Korz drops the assumption that every slot belongs
to one object. A slot can depend on several things at once (which object, which world, which
user, which device, whether checking is on), and a lookup matches against all of them.

For someone who organizes work as folders, the useful part is that a path already states those
things. A file at `skills/design-sense/lenses/fitts.md` says, without anyone writing it down:

```yaml
{kind: skill, skill: design-sense, class: lens, id: fitts}
```

Each directory level is a coordinate on one dimension. `ls` lists files along the dimension the
tree was cut on; `find` and `rg` search along the others. A directory tree picks one way of
cutting as the main one, and Korz's argument is that no single cut should be the main one. So
the practical advice from this directory is to keep directories flat by type (a `lenses/`
directory of lenses, not `lenses/perception/visual/fitts.md`) and let paths, name prefixes and
file contents carry the other dimensions ([dry-piles.md](dry-piles.md),
[korz-prime/addressing.md](korz-prime/addressing.md)).

This directory holds an explanation of Korz, Don Hopkins's notes and questions for David Ungar,
case studies, and Korz′ (Korz-Prime), a design for Korz with a language model as one of its
interpreters.

## What Korz is

Korz was designed by David Ungar, Harold Ossher and Doug Kimelman at IBM Research
(*Korz: Simple, Symmetric, Subjective, Context-Oriented Programming*, Onward! 2014). It
continues a sequence of removals:

1. **Smalltalk**: everything is an object, and objects get their behavior from classes.
2. **Self** (Ungar and Randall Smith, 1987) removed classes. Objects inherit directly from other
   objects, their prototypes. The compiler techniques developed to make Self fast later went into
   Java's HotSpot and JavaScript's V8.
3. **Korz** removes the rule that each piece of behavior is owned by one object and that a
   message goes to one receiver.

What's left:

- **Slots, not owned by any object.** A program is a flat collection of slots, data and methods.
- **Dimensions and coordinates.** Named axes of variation, such as `rcvr` (the receiver),
  `assertions`, `device` or `user`. Their values are coordinates, and a slot can apply to any
  combination of them.
- **Context.** A message send happens in a context: a set of `dimension: coordinate` bindings.
  A few are explicit; most are passed down the call chain implicitly, the way `this` is passed
  in an object-oriented language, but for as many dimensions as you need.
- **Guards.** For each dimension a slot either doesn't care, requires that the dimension be bound
  (and gets its value), or requires it to be bound to something at least as specific as a given
  coordinate.
- **Symmetric dispatch.** A send matches the whole context against every slot's guards, with no
  argument treated as the receiver. The most specific matching slot runs. A tie is an error.

The paper's example: define `pop()` once, guarded `{rcvr ≤ stack}`. To add assertion checking,
define a second `pop()` guarded `{rcvr ≤ stack, assertions ≤ true}`. It's more specific, so it
runs whenever the context has `assertions: true`. `main()` turns assertions on, and none of the
code in between mentions them, because the binding is passed down implicitly. A new dimension
was added without editing anything between the top of the program and the bottom.

Objects are still there, but as one view among several. Group the slots by `rcvr` and you see
ordinary objects; group them by `assertions` and you see the checking code; group them by `user`
and you see one person's view of the system. This is where "subjective" in the title comes from.
Korz draws on subject-oriented programming (Ossher's work at IBM, which divides a program by who
is looking at it) and context-oriented programming (ContextL, which divides it by what is
happening). The FOOL 2014 position paper argues both are special cases of Korz: a subject is a
coordinate, a layer is a guard, and their composition rules become dispatch specificity.

The first implementation, an interpreter, debugger and partial IDE, was written in Self and runs
on the Self VM.

### The name

The Onward! 2014 paper says, in its Appendix A: "The name 'Korz' comes from Korzybski, whose
*Science and Sanity* (Korzybski 1933) explained how much one's perspective influences one's
perceptions and thinking." [Alfred Korzybski](https://en.wikipedia.org/wiki/Alfred_Korzybski),
the founder of general semantics, is best known for the line "A map is not the territory it
represents, but, if correct, it has a similar structure to the territory, which accounts for its
usefulness."

The fit is that a Korz slot has no value on its own, only a value at some coordinates in some
context, the way Korzybski objected to saying a rose *is* red as if the redness were in the rose
and not partly in the person looking. His student D. David Bourland built
[E-Prime](https://en.wikipedia.org/wiki/E-Prime), English without the verb "to be", on the same
idea ([korz-notes.md](korz-notes.md)).

### The papers

| Paper | Venue | Copy |
|---|---|---|
| *Korz: Simple, Symmetric, Subjective, Context-Oriented Programming* | Onward! 2014 | [ACM](https://dl.acm.org/doi/10.1145/2661136.2661147), [PDF](https://worrydream.com/refs/Ungar_2014_-_Korz_Simple,_Symmetric,_Subjective,_Context-Oriented_Programming.pdf) |
| *A Simple, Symmetric, Subjective Foundation for Object-, Aspect- and Context-Oriented Programming* | FOOL 2014 | position paper; read with the [deep-dive notes](sources/korz-paper-deep-dive-moollm-mapping.md) |
| *Subjective, Multidimensional Modularity with Korz* | MODULARITY '15 | [ACM](https://dl.acm.org/doi/10.1145/2735386.2735923) |
| *Dancing with Symmetry* (talk) | Lang.NEXT 2014 | [notes](sources/2014-lang-next-korz-dancing-with-symmetry.md) |

## Korz for emulators, with a JIT

Don Hopkins has applied Korz to instruction set emulation. In the
[WillWrightShowForFood machine room](https://github.com/SimHacker/WillWrightShowForFood/tree/main/packages/cabinet),
a TypeScript emulator kit, every opcode handler, memory mapping, device, trap, breakpoint and
watch is a guarded slot, on dimensions such as address, kind of access (read, write or fetch),
opcode bits and device code. Because every coordinate is a small integer, ambiguity is caught
when slots are installed, the slots resolve into lookup tables, and the tables compile into
JavaScript, which V8 then compiles to machine code. Each level is tested against the one below
it.

What runs on it:

- **PDP-7 UNIX v0.** The interpreter, the table resolver and the compiler are checked against a
  switch-statement port of SIMH. The compiled version boots at 189 million instructions a
  second, against 92 million for the switch version
  ([live](https://hyperties.org/machine/systems/pdp-7-unix/)).
- **The Type 340 display**, with its own instruction set as slots, and **Mitch Bradley's PDP-7
  Forth**, run by a Forth device on the same image.
- **An Apple ][+** on a 6502, running Little Computer People
  ([live](https://hyperties.org/machine/machines/apple-ii/)). On a tight loop, a DOS boot and
  Applesoft it runs 15 to 52 times as fast as microM8's WebAssembly build, mostly because of how
  microM8 is built rather than because of WebAssembly.

The case study for this direction is
[case-instrumentation.md](case-instrumentation.md): debuggers, profilers, tracers and JIT tiers
each keep their own tables keyed by address and mode, and on a Korz emulator each becomes a slot
on the same set of slots, so they can coexist and what they record can be fed back as more
specific slots. The machine room's own write-up, with results and open questions for the people
whose work it builds on, is
[KORZ-MACHINES.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-MACHINES.md).
The design is
[KORZ-DISPATCH.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-DISPATCH.md),
the path from Self to V8 is
[SEA-OF-SLOTS.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/SEA-OF-SLOTS.md),
and [source-tour.md](source-tour.md) lists the source files to read first.

## Korz′: Korz with a language model

MOOLLM reads a git repository as a Self-style object system: directories are prototypes, YAML
files are slots, `inherits:` lists are delegation, and the reader is a language model. That
adds two things a deterministic VM can't do: a parent can be a name with no file behind it,
which the model fills in from what it knows, and lookups can use judgment.

[Korz′](korz-prime/README.md) does the same with Korz:

| | The language (Ungar) | With a language model (Hopkins) |
|---|---|---|
| One dimension, the receiver | Self | MOOLLM |
| Many dimensions, the whole context | Korz | Korz′ |

MOOLLM is Korz with one dimension: every slot is guarded only on its directory path. Adding
guards on more dimensions gives Korz′, still in the same repo.

Korz′ has two dispatchers over one set of rules. The strict one is deterministic: exact
matches, decidable guards, ambiguity is an error. In Korz′ it is called Korz. The other is the
language model: guards can be written in prose, ambiguity is resolved by judgment, and a lookup
that finds nothing gets an improvised answer. It is called Zork (KORZ and ZORK are anagrams).
The two relate the way a JIT compiler relates to an interpreter. An answer the model gives the
same way repeatedly can be written down as a deterministic slot; a context the deterministic
slots don't cover falls back to the model
([korz-prime/deoptimize-to-the-llm.md](korz-prime/deoptimize-to-the-llm.md)).

## Documents in this directory

Korz itself is described at this level; the Korz′ design and its examples are in
[`korz-prime/`](korz-prime/).

| Doc | What it is |
|---|---|
| [promethean-fire-and-lightning.md](promethean-fire-and-lightning.md) | A thank-you letter to David Ungar and colleagues, comparing Self's influence to steam power and Korz's to electric motors, which paid off only when factories were redesigned around them; the machine room is its example |
| [korz-desktop.md](korz-desktop.md) | What a user interface toolkit and desktop built around context dispatch could look like |
| [source-tour.md](source-tour.md) | The machine room's Korz source files to read first: the slot store, the CPU kit, the PDP-7, 6502 and Type 340, devices, the compiler, the tests |
| [machine-room-sparcstation.md](machine-room-sparcstation.md) | The machine room's emulated SPARCstation and NeWS workstation, and where it connects to Korz, Self and HyperLook |
| [how-korz-reached-me.md](how-korz-reached-me.md) | Don Hopkins's account: David Ungar's 2006 Self demo at Laszlo Systems, what JavaScript took from Self and what it left out, and the path from Forth to Korz |
| [deconstruct-oriented-programming.md](deconstruct-oriented-programming.md) | Chip Morningstar's satirical recipe ["How to Deconstruct Almost Anything"](http://www.fudco.com/chip/deconstr.html) applied to classes and objects: Self removes the class, Korz removes the object |
| [case-zork.md](case-zork.md) | Zork and Adventure dispatch each command on five fixed things (verb, direct object, indirect object, character, location); a plan to rebuild them as Korz slots |
| [case-life-sims.md](case-life-sims.md) | The Sims and other life sims: plug-in objects that advertise what they offer, written in plain language and compiled to Korz slots |
| [case-cellular-automata.md](case-cellular-automata.md) | Cellular automata as fully deterministic Korz: a cell's neighbors are dimensions and the rule is a lookup table, which can run on a GPU |
| [case-instrumentation.md](case-instrumentation.md) | Breakpoints, watches, counters and JIT tiers on an emulator as slots on one set of slots, with what they record analyzed by scripts and by a model |
| [case-mystery-and-art/](case-mystery-and-art/) | Detective-story genres read as which question (who, how, why) the story leaves open, extended to painting and melodrama |
| [repo-as-everything.md](repo-as-everything.md) | The file system as the place all objects live: Stephen Kell's critique of the idea, the Densmore–Rosenthal patent that put a class system in plain directories, and why git helps |
| [dry-piles.md](dry-piles.md) | How to lay out a repo for this: flat directories of one type, the path as the guard, one canonical file per fact, and every copy declared and regenerable |
| [korz-notes.md](korz-notes.md) | Don Hopkins's question-and-answer notes on the papers (nulls, JIT, Linda, layers, mirrors, Emacs buffer-local variables) |
| [ask-david.md](ask-david.md) | The open questions for David Ungar, collected |
| [trajectory.md](trajectory.md) | Session log of how these documents were written |

In [`korz-prime/`](korz-prime/):

| Doc | What it is |
|---|---|
| [korz-prime/README.md](korz-prime/README.md) | The Korz′ design: one set of rules, a deterministic and a model dispatcher, how answers move between them, slots as YAML |
| [korz-prime/deoptimize-to-the-llm.md](korz-prime/deoptimize-to-the-llm.md) | The model as the bottom tier of a tiered JIT, following Self's deoptimization |
| [korz-prime/addressing.md](korz-prime/addressing.md) | Directories, file name prefixes and suffixes, URL fragments, archives, CSV and tensors, each read as coordinates |
| [korz-prime/epistemics.md](korz-prime/epistemics.md) | Alternatives to null: names as inheritance, pointers into what the model knows, `isKnown` as a number, reviewed lookups |
| [korz-prime/sparse-shadow-trees.md](korz-prime/sparse-shadow-trees.md) | One full tree with sparse override trees per dimension, from ScriptX clocks to ethics scopes |
| [korz-prime/hosting-moollm.md](korz-prime/hosting-moollm.md) | Running Korz′ on MOOLLM's file system reading: interfaces, cards, no IDE required |
| [korz-prime/cauldron.md](korz-prime/cauldron.md) | Plan for a first runnable version |
| [korz-prime/llm-evals.md](korz-prime/llm-evals.md) | Tests of whether a model can act as a dispatcher or only improvise |
| [korz-prime/examples/](korz-prime/examples/) | Sketches: layered rules, Fluxx and Nomic, Magic: The Gathering layers, Sims advertisements, Margolus blocks, mood and purpose as dimensions, a grid as rooms, a city that routes itself, procedural magic |
| [korz-prime/experiments/](korz-prime/experiments/) | [korz-eval](korz-prime/experiments/korz-eval/EXPERIMENT.md), a four-phase test battery with controls, and a rule compiler that emits Margolus kernels |

Sources are in [`sources/`](sources/): the
[paper deep-dive and MOOLLM mapping](sources/korz-paper-deep-dive-moollm-mapping.md),
the [October 2025 email that started this work](sources/2025-10-26-korz-email-hn-rollup.md),
and the Lang.NEXT material. The cellular-automata case study relies on
[`designs/cellular-automata/`](../cellular-automata/), which holds the CAM6 and turn-table
designs.

For models reading this directory: read this page, then
[korz-prime/README.md](korz-prime/README.md), then whatever the task needs. YAML comments in
these files are meant to be read as content.
