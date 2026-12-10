# Promethean: Self stole fire, Korz stole lightning

*For David Ungar, Randall Smith, Harold Ossher, Doug Kimelman and Sam Adams, and for Craig
Chambers, Urs Hölzle, Lars Bak and everyone else who carried Self's fire out of the lab. From Don
Hopkins, December 2026. Part of the [Korz cauldron](README.md). Corrections welcome, at any level.*

This is a thank-you, and I've tried to make it out of facts rather than praise. The history
already makes the case; my part is the metaphor and my own experience of it. Here is the
metaphor: Self stole fire, and the industry built steam engines with it. Korz stole lightning,
and the industry hasn't yet noticed it can rewire the factory. Korz-Prime is the step after
that, into electronics: the same current carrying signals between deterministic machines and
the inference engines that language models opened up.

## Fire: Self

Prometheus carried fire down from Olympus hidden in a fennel stalk, and fire went on to power
every engine people later built.

You and Randall designed Self at Xerox PARC in 1986 by removing Smalltalk's classes
(*[Self: The Power of Simplicity](https://bibliography.selflanguage.org/self-power.html)*, OOPSLA
1987). Making a language that simple run fast produced the techniques:

- **Maps,** hidden layout descriptions shared by objects cloned from the same prototype
  (Chambers, Ungar and Lee, 1989).
- **Polymorphic inline caches,** where each call site remembers the few maps it has seen
  ([Hölzle, Chambers and Ungar, ECOOP 1991](https://bibliography.selflanguage.org/pics.html)).
- **Dynamic deoptimization,** which optimizes on assumptions and backs out safely when one
  breaks ([PLDI 1992](https://bibliography.selflanguage.org/dynamic-deoptimization.html)). I've
  always called it pessimization, and I've told you so.

The fire left the lab in a fennel stalk. Some of the Self people started Animorphic Systems and
built Strongtalk. Sun bought Animorphic in 1997, and the Strongtalk VM became the basis of
Java's HotSpot. The name is apt: it finds the hot spots in a program and stokes them. Lars Bak
went from Self and Strongtalk to leading HotSpot, then to Google, where his team in Aarhus built
V8 for Chrome in 2008. V8's hidden classes are Self's maps, and inside V8 they are still called
maps. JavaScriptCore calls them Structures and SpiderMonkey calls them Shapes. PyPy, Ruby's
shapes, CPython's inline caches, LuaJIT, Truffle and Cog all carry some of the same fire. The
whole chain, with sources, is in *A sea of slots*:
[from Self to V8](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/SEA-OF-SLOTS.md#from-self-to-v8)
and [everywhere else](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/SEA-OF-SLOTS.md#everywhere-else).

Prometheus was punished, and so in a quieter way was Self: the language itself never became
popular. Self doesn't run on everybody's phone. But the engine in everybody's phone burns Self's
fire every time it runs a web page.

### What fire did, and what it didn't

Fire made the same program run faster. HotSpot ran existing Java unchanged, and V8 ran existing
JavaScript unchanged. That's why the fire spread so far without anyone needing to know where it
came from: you could drop it into any furnace.

Fire gave industry the steam engine, and steam gave the factory its shape. A steam-era factory
had one big engine and a line shaft running the length of the building. Belts came down from the
shaft to each machine, so every machine had to sit somewhere along the shaft.

That layout is single dispatch. All behavior hangs off one axis, the receiver, and the program is
arranged around it: classes, or in Self's case prototypes, with every method owned by exactly one
object. Self made the shaft spin much faster. It didn't change where the shaft ran.

## Lightning: Korz

Benjamin Franklin's kite showed that lightning was the same thing as the electricity people made
in jars, and his practical result was the lightning rod. Electricity then took a century of
Faradays and Edisons before it ran factories.

Korz (Ungar, Ossher and Kimelman,
*[Korz: Simple, Symmetric, Subjective, Context-Oriented Programming](https://dl.acm.org/doi/10.1145/2661136.2661147)*,
Onward! 2014) removes the shaft. The [cauldron README](README.md#what-korz-is) explains it at
more length, and the [paper deep dive](sources/korz-paper-deep-dive-moollm-mapping.md) and the
[Lang.NEXT 2014 talk notes](sources/2014-lang-next-korz-dancing-with-symmetry.md) go section by
section. In short:

- A program is a sea of slots that no object owns.
- Each slot is guarded on named dimensions, and the receiver is only one of them, next to
  `assertions`, `device`, `user`, or whatever the program needs.
- Context is implicit. Bindings flow down the call chain without being passed, the way `this`
  does in an object-oriented language, but in as many dimensions as you want.
- Dispatch is symmetric. A send matches the whole context, and the most specific slot wins.
- Objects become subjective. Gather the slots along `rcvr` and you see familiar objects; gather
  them along `user` and you see one person's view of the system.

The paper's `pop()` example shows the change in one move. A second `pop()` guarded on
`assertions ≤ true` adds checking to a running design, and `main()` turns it on. No code in
between mentions assertions. Behavior arrives wherever the context reaches, the way current
arrives at any outlet.

That's the electric factory: unit drive, a motor in each machine, with machines placed by the
work they do instead of by their distance from the shaft. What happens to "class" and "object"
once the shaft is gone is in
[deconstruct-oriented-programming.md](deconstruct-oriented-programming.md).

### Why the lightning hasn't run the factories yet

The economist Paul David told this story in *The Dynamo and the Computer* (1990). Electric
motors were in American factories by about 1900, but the productivity gains didn't show up until
the 1920s. At first, owners replaced the steam engine with one big electric motor that turned
the same line shaft. The gains came only when factories were rebuilt around electricity, laid
out by workflow instead of by shaft
([productivity paradox](https://en.wikipedia.org/wiki/Productivity_paradox)).

Korz is at the line-shaft stage. If you bolt it onto a program designed around one receiver, you
get a slower object system. Its payoff comes from designing around context from the start. Fire
went into any existing furnace, but electricity needs the building rewired, and that difference
explains why Self's fire spread quietly into everything while Korz still sits in a 2014 paper
and a prototype.

One more historical fact fits. The first dynamos were turned by steam engines, and much of the
world's electricity still comes from boiling water. The Korz prototype was built in Self, on the
Self VM. The Korz I built, described below, compiles to JavaScript that V8 compiles again. The
lightning is generated by the fire. How the generated code is written so V8's maps and inline
caches can do their work is in
[what Self and V8 already do for us](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-DISPATCH.md#what-self-and-v8-already-do-for-us)
and [Vanessa's bet](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/SEA-OF-SLOTS.md#vanessas-bet),
after Vanessa Freudenberg's SqueakJS, which generates JavaScript for the host JIT the same way.

## How the lightning rod reached me

I've followed your work since the self-interest mailing list, which I was on from the early
days. At Kaleida, the ScriptX object-system team met the Self team as the "Conscientious
Objectors" to trade prototype ideas. In August 2006 I ran into you at Laszlo Systems, where you
showed me a Self demo: factorial running, then a live edit to multiplication, multiplying by
1,000,000, and the system recompiled what depended on it. I argued that JavaScript had taken Self's prototypes and missed its
compilability. You said it could be compiled efficiently if you were "really devious enough".
V8 shipped two years later
([the letter](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/david-ungar/sources/2006-08-21-don-to-tom-lord-ungar-at-laszlo.md)).
Since then most of what I've shipped for the web has run on V8 or its cousins: Micropolis in the
browser, the Unity and JavaScript bridge, and now the machine room. I've built a working life on
what Self lit.

In October 2025 I sent you a rollup of a Hacker News thread about Self and JavaScript. You
answered it point by point, and near the end, almost in passing, you wrote: "BTW, if you like my
kind of PL design, suggest you look at Korz … The natural extension of Self to multidimensional
(context | subjectivity)"
([digest](sources/2025-10-26-korz-email-hn-rollup.md)). That "BTW" was a lightning rod handed
over casually.

I took the time to absorb it: the Onward! paper, the FOOL position paper, the MODULARITY '15
paper, and the Lang.NEXT talk *Dancing with Symmetry*. The notes and questions are in
[korz-notes.md](korz-notes.md) and [ask-david.md](ask-david.md). Once it sank in, I kept finding
Korz already at work, hardwired, in programs I knew:

- **Adventure games.** Zork's parser dispatches every turn on five dimensions bound implicitly:
  the verb, the direct object, the indirect object, the character acting, and the room, with a
  fixed most-specific-first order. That's symmetric context dispatch, frozen into the Z-machine
  in 1979 ([case-zork.md](case-zork.md)). KORZ is an anagram of ZORK.
- **Life sims.** The Sims froze two dimensions in 2000, `me` and the stack object, and every
  later feature had to be threaded through by hand. Its advertisements are guarded slots in all
  but name ([case-life-sims.md](case-life-sims.md),
  [Sims advertisements as Korz](korz-prime/examples/sims-advertisements.md)).
- **Cellular automata.** A CA rule is a table of slots guarded on the neighborhood, total and
  unambiguous: Korz with every dimension frozen, fully crystallized into a lookup table
  ([case-cellular-automata.md](case-cellular-automata.md),
  [Margolus rules](korz-prime/examples/margolus-rules.md),
  and a [rule compiler](korz-prime/experiments/rule-compiler/compile.py) that emits the kernels).
  In the machine room, Conway's Life is
  [three slots](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/korz/ca.ts#L16-L46):
  "otherwise dead", "S23: a live cell with two or three neighbors stays", and "B3: a dead cell
  with three neighbors is born".
- **Emulators.** An emulator is a dispatcher on small, finite, fully known coordinates: address,
  read or write or fetch, opcode bits, device code, memory configuration. Every emulator encodes
  that dispatch by hand in switch statements and page tables
  ([things that were Korz all along](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/SEA-OF-SLOTS.md#things-that-were-korz-all-along)).

## The proof of concept: the machine room

Emulators were the case I could test, so I built one. Starting on 13 November 2026, the
[machine room](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/don-hopkins/machine-room.md)
put every handler, mapping, opcode, device gate, trap, watch and accelerator into one Korz sea,
in TypeScript, running in Node and in the browser. The design is
[KORZ-DISPATCH.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-DISPATCH.md), and the note asking for your feedback is
[KORZ-MACHINES.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-MACHINES.md), which ends with
[the questions we'd like your judgment on](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-MACHINES.md#what-we-would-like-your-judgment-on).

### What runs, live

Every one of these runs in a browser tab, with no install:

- [PDP-7 UNIX v0](https://hyperties.org/machine/unix/), at four levels kept in lockstep: a
  switch-statement port of SIMH as the reference, the Korz interpreter, a resolver that turns the
  sea into tables, and a compiler that composes slot templates into JavaScript basic blocks.
- [Mitch Bradley's PDP-7 Forth](https://hyperties.org/machine/forth/), with the Type 340
  display's own instruction set as slots, and
  [the Ultimate Machine and a DataHand](https://hyperties.org/machine/ultimate-hand/) on the same
  image.
- [PIXIE](https://hyperties.org/machine/symelec/), Heinz Lemke's 1969 graph editor with one of
  the earliest radial menus, restored from a 1972 listing, on the Type 340 with a light pen.
- [A Turing machine](https://hyperties.org/machine/turing/) whose rule table is a sea.
- [An Apple \]\[+](https://hyperties.org/machine/machines/apple-ii/) on a 6502 sea, running
  [Little Computer People](https://hyperties.org/machine/games/little-computer-people/).

The PDP-7 and Apple pages have a KORZ browser that shows every sea, selector, slot, generated
dispatcher and compiled block as one tree ([KORZ-INSPECT.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-INSPECT.md)), and a Dump button that
downloads all of it, generated JavaScript included, as a zip ([KORZ-DUMP.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-DUMP.md)).

### Where to look in the source

The source is short, and most of it reads as data. These are the places I'd open first:

- **The sea.** [`korz.ts`](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/korz/korz.ts#L1-L16) opens with the whole model in sixteen lines
  of comment. A [dimension](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/korz/korz.ts#L27-L34) is a name and a width. A
  [slot](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/korz/korz.ts#L48-L63) is a selector, a guard, a layer, a `run`, and `by`, who
  installed it. [`install`](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/korz/korz.ts#L159-L184) is a transaction: all the slots, or none
  and an `AmbiguityError` naming the conflict. [`chain`](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/korz/korz.ts#L386-L412) finds the
  most specific slot layer by layer, and [`why`](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/korz/korz.ts#L414-L432) says, for every slot
  of a selector, whether it ran, lost, or didn't match and on which dimension.
  [`view`](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/korz/korz.ts#L434-L438) is the subjective cut: "everything that touches page 07",
  "everything the 340 installed". [`bind`](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/korz/korz.ts#L346-L372) points each selector at a
  generated, table-driven function with no check per call, so V8 sees one call target.
- **The CPU kit.** [`CpuHost`](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/korz/cpu.ts#L1-L51), the whole of it in fifty lines: one sea,
  the rung, one reused context per nesting. The sea knows no instruction set
  ([KORZ-CPU.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-CPU.md)).
- **An instruction set as slots.** The PDP-7's [dimensions](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/korz/pdp7.ts#L29-L48) are
  fields of the instruction word, and its [context](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/korz/pdp7.ts#L50-L60) has one shape so V8
  keeps one hidden class. Then [the instruction set itself](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/korz/pdp7.ts#L257-L402):
  effective address as a base case that indirect, auto-indexing and CAL override, one slot per
  opcode, and the operate group's skip, clear-and-complement and rotate fields as
  [three selectors decoded at once](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/korz/pdp7.ts#L404-L418), "as the microcoded bits are".
- **The 6502, by the datasheet's own fields.** The [dimensions](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/korz/m6502.ts#L57-L63) are
  `cc`, `aaa` and `bbb`. "LDA" is [one slot](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/korz/m6502.ts#L102-L118), a column covering every
  addressing mode. One "branch" slot covers all eight branches and one "flags" slot covers CLC
  through SED, and TYA and CLV are [exact cells](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/korz/m6502.ts#L174-L190) that win because
  they're more specific than their row, with no ordering. The test runs all 256 opcodes in three
  6502 variants against the switch and compares every bus cycle
  ([KORZ-INSPECT.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-INSPECT.md#built)).
- **A display processor as slots.** The Type 340's [modes](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/korz/type340.ts#L25-L56) are a
  dimension, and `why` tells you which slot decoded a display word and why the others didn't.
- **Devices and the backplane.** The [device kit](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/korz/device.ts#L1-L73) turns any device into
  slots, and a powered-off device is a patch-layer slot that answers in its place, so the power
  switch is just a layer. The [backplane as slots](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/korz/pdp7.ts#L421-L462): an unclaimed IOT
  does nothing, CAF clears every flag, and each device installs its own. The PDP-7's
  [pulse gates](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/korz/iop.ts#L39-L53) are one-line slot builders. The backplane's clock is
  [`cabinet.ts`](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/cabinet.ts#L21-L44), event-driven, with the every-cycle version kept as its
  oracle ([the voyage's port 3](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/SEA-OF-SLOTS-VOYAGE.md#port-3-the-backplane-and-time)).
- **The JIT.** Each slot carries a code template, and the compiler
  ([KORZ-COMPILER.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-COMPILER.md)) asks the sea for the chains once per instruction
  word and composes their templates into a basic block. The PDP-7's
  [templates](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/korz/compile7.ts#L108-L231) sit beside the slots they compile;
  [`compile`](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/korz/compile7.ts#L556-L660) builds a block, and
  [`touch`](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/korz/compile7.ts#L390-L405) forgets the blocks compiled from a word when a store
  lands on it, so self-modifying code stays correct
  ([invalidation, per word](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-COMPILER.md#invalidation-per-word)). The 6502 has its own
  [compiler](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/korz/compile65.ts#L258-L287).
- **Small seas.** [Life](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/korz/ca.ts#L16-L46) and a [Turing machine](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/korz/tm.ts#L43-L78)
  on the same CPU kit.
- **The tests.** [`korz.test.ts`](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/korz/korz.test.ts) for the sea,
  [`pdp7.test.ts`](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/korz/pdp7.test.ts) for the four levels in lockstep, and
  [`m6502.test.ts`](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/korz/m6502.test.ts) for every opcode against the switch.

For a guided tour, [*A voyage through the sea of slots*](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/SEA-OF-SLOTS-VOYAGE.md) goes port by
port through the source and ends with [workshop exercises](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/SEA-OF-SLOTS-VOYAGE.md#the-workshop)
such as "a breakpoint is a patch slot".

### The numbers

From [BENCHMARKS.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/BENCHMARKS.md#pdp-7), with
[how each number got there](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/BENCHMARKS.md#how-it-got-there):

- On the UNIX boot, the compiler runs 189 million instructions a second, against 92 million for
  the switch statement and 1.3 million for the plain interpreter. That's about 600 times a real
  PDP-7.
- On a Turing engine that needs attention every three cycles, the compiler only ties the switch.
- The Apple runs 15 to 52 times as fast as microM8's WebAssembly build, mostly because of how
  microM8 is built rather than because of WebAssembly ([APPLE2.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/APPLE2.md)).

All four levels end every workload in the same state, so each number is for the same
computation.

### What it showed

- **Finite coordinates make Korz compilable.** Because the machines' coordinates are small
  integers, ambiguity can be decided when a slot is installed, and the sea can be resolved ahead
  of time into the same tables a hand-written emulator uses, then compiled
  ([the same move as CAM-6's rule tables](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-DISPATCH.md#the-same-move-as-cam-6s-rule-tables)).
- **Extending, instrumenting and optimizing become the same operation: install a slot.** A
  watch on one 15-bit address turns `read` from a 1-entry table into a 32,768-entry one, and
  removing the watch turns it back.
- **`why` names the slots that answered any access and who installed them.** The subjective cuts
  are real: everything on device 05, everything one person installed, everything DEC didn't
  build ([asking why](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/SEA-OF-SLOTS.md#asking-why)).
- **Self's fire and Korz's lightning cooperate.** The generated code runs fast because V8, a
  descendant of Self, compiles it. Sharing one set of slot functions across machines mattered:
  per-machine closures made a second machine 25% slower, because V8's call sites saw a second
  target ([two machines, one process](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/SEA-OF-SLOTS.md#two-machines-one-process)).

What it doesn't show: the paper's coordinates are elements of any partial order, objects and
people as easily as bits, and dispatch searches. This stack numbers every coordinate. A
dimension whose order is objects or floats would stay a search beside these tables
([objects, floats, and other orders](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-DISPATCH.md#objects-floats-and-other-orders)).
Machines are the easy case for Korz, which is why they make a good first proof.

## After electricity, electronics: Korz-Prime

Electronics didn't replace electricity. A vacuum tube runs on the same current as a motor; what
changed is that the current began to carry signals and make decisions. Every electronic device
still plugs into the grid.

Language models opened a world where a program can be dispatched on meaning as well as on
coordinates. [Korz-Prime](korz-prime/README.md) is my design for that world, and it keeps one
foot on the grid. It isn't a pure LLM language. It's a language for bridging deterministic
machines and inference engines under one semantics, with two dispatchers:

- **The strict tier** is Korz as you designed it: exact matches, decidable guards, ambiguity is
  an error. The machine room is this tier, already running.
- **The soft tier** is a language model: semantic matches, guards written in prose, ambiguity
  settled by sampling or blending, and misses improvised instead of failing.

The two tiers relate the way Self's optimizing compiler relates to its interpreter. When the
model's improvisations prove stable, they **crystallize** down into decidable slots. When a
context arrives that the compiled guards never anticipated, it **deoptimizes** back up to the
model ([deoptimize-to-the-llm.md](korz-prime/deoptimize-to-the-llm.md)). Self's JIT watched types
recur; this one watches meanings recur. Korz compiles, and Zork improvises.

The bridge between the two worlds is a file in git. In the machine room's version of the design
([KORZ-PRIME.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-PRIME.md#two-systems-and-a-file-between-them)), the deterministic
system is the emulator: a machine, a program, and a session of inputs stamped with machine cycles,
which gives the same run at any speed and on any level. It runs, and it records what happened. The
inference system runs afterwards, offline, never on the hot path. It reads the record and writes
overlay files: slots, accelerators and traces. An overlay is source, so it gets diffed, reviewed,
merged, reverted and blamed like any other change, and the deterministic checks run on it before
it is trusted. A machine loads its overlays before its first instruction, and `why` names each
slot an overlay installed. Neither side has to pretend to be the other.

Korz-Prime is a design, and I want to be plain about its status. The deterministic tier runs,
with replayable sessions and the four levels checked against each other. The profile file, the
overlay format and the loader are not built. The first evaluation battery, which asks whether a
model can be a dispatcher or only an improviser, is written and ready but hasn't been run
([korz-eval](korz-prime/experiments/korz-eval/EXPERIMENT.md)).

The rest of the design is in [`korz-prime/`](korz-prime/README.md):
[addressing](korz-prime/addressing.md) (every address as a guard vector: paths, URLs, archives,
tensors), [epistemics](korz-prime/epistemics.md) (what replaces null when a lookup can be
answered from a model), [sparse shadow trees](korz-prime/sparse-shadow-trees.md),
[hosting on MOOLLM](korz-prime/hosting-moollm.md), and the
[worked examples](korz-prime/examples/README.md), from Magic: The Gathering's layers to a city
that routes itself.

## Thank you

Fire, then lightning, then the signal. You and your colleagues did the first two, and the first
has been running the industry for more than twenty-five years without most of the industry knowing whose
fire it is. The second is waiting for people to rewire their factories. I'd like to help, and I'd
like you to tell me where I've got it wrong.

— Don

## More

For reading on your own time. The cabinet's documents are in
[`packages/cabinet/`](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet), and this directory is the
[Korz cauldron](README.md).

**Korz itself**

- The papers: [Onward! 2014](https://dl.acm.org/doi/10.1145/2661136.2661147),
  [MODULARITY '15](https://dl.acm.org/doi/10.1145/2735386.2735923), and the FOOL 2014 position
  paper, read alongside the [deep dive](sources/korz-paper-deep-dive-moollm-mapping.md).
- [Dancing with Symmetry](sources/2014-lang-next-korz-dancing-with-symmetry.md), Lang.NEXT 2014.
- [korz-notes.md](korz-notes.md), my working notes on the papers, and
  [ask-david.md](ask-david.md), the open questions.
- Case studies: [Zork](case-zork.md), [life sims](case-life-sims.md),
  [cellular automata](case-cellular-automata.md), and
  [genres as dispatch configurations](case-mystery-and-art/).
- [repo-as-everything.md](repo-as-everything.md) and [dry-piles.md](dry-piles.md): the
  filesystem read as a guard lattice.

**The machine room, in prose**

- [A sea of slots](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/SEA-OF-SLOTS.md): the article. Self to V8, then Korz, then the PDP-7 as a
  sea, the four levels, and the numbers.
- [KORZ-MACHINES.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-MACHINES.md): the feedback note, with what's built and where it goes.
- [KORZ-DISPATCH.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-DISPATCH.md): the design, including
  [specificity](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-DISPATCH.md#specificity), [layers and `next`](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-DISPATCH.md#layers-and-next),
  [the resolver](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-DISPATCH.md#step-2-the-resolver), and the showcases for
  [the Type 340](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-DISPATCH.md#showcase-the-type-340) and
  [the Turing machine](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-DISPATCH.md#showcase-the-turing-machine).
- [KORZ-CPU.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-CPU.md): the CPU kit, rungs, and
  [stacking instruction sets](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-CPU.md#stacking-instruction-sets).
- [KORZ-COMPILER.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-COMPILER.md): templates on slots, invalidation, and
  [results](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-COMPILER.md#results).
- [KORZ-INSPECT.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-INSPECT.md): named slots, `why`, projections, and
  [the Korz IDE in the paper, and what it takes here](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-INSPECT.md#the-korz-ide-in-the-paper-and-what-it-takes-here).
- [KORZ-PRIME.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-PRIME.md): warm-up runs, profiles, and overlays in git.
- [BENCHMARKS.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/BENCHMARKS.md): every number, how to rerun it, and
  [what isn't measured yet](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/BENCHMARKS.md#not-measured-yet).
- [A voyage through the sea of slots](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/SEA-OF-SLOTS-VOYAGE.md): the source, port by port,
  with exercises.
- [MANIFESTO.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/MANIFESTO.md): why every part of the machine is a slot someone can replace.

**The machine room, in source**

- [`src/korz/`](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/src/korz): the sea, the kits, the CPUs, the compilers, and the tests.
  [`korz.ts`](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/korz/korz.ts), [`cpu.ts`](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/korz/cpu.ts), [`device.ts`](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/korz/device.ts),
  [`iop.ts`](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/korz/iop.ts), [`pdp7.ts`](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/korz/pdp7.ts), [`compile7.ts`](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/korz/compile7.ts),
  [`m6502.ts`](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/korz/m6502.ts), [`compile65.ts`](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/korz/compile65.ts),
  [`type340.ts`](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/korz/type340.ts), [`forth-device.ts`](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/korz/forth-device.ts),
  [`inspect.ts`](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/korz/inspect.ts), [`ca.ts`](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/korz/ca.ts), [`tm.ts`](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/korz/tm.ts),
  and the Apple's motherboard in [`apple2/`](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/src/korz/apple2/README.md).
- [`src/cabinet.ts`](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/cabinet.ts) and [`src/bus.ts`](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/bus.ts): the backplane and the bus.
  Line links above are pinned to one commit, so they stay put while the code moves on.

**The machine room, live**

[hyperties.org/machine](https://hyperties.org/machine/):
[UNIX](https://hyperties.org/machine/unix/), [Forth](https://hyperties.org/machine/forth/),
[PIXIE](https://hyperties.org/machine/symelec/),
[the Ultimate Machine](https://hyperties.org/machine/ultimate-hand/),
[Turing](https://hyperties.org/machine/turing/),
[the Apple \]\[+](https://hyperties.org/machine/machines/apple-ii/).

**The history behind this letter**

- [The October 2025 email](sources/2025-10-26-korz-email-hn-rollup.md) that pointed me to Korz.
- [The 2006 Laszlo letter](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/david-ungar/sources/2006-08-21-don-to-tom-lord-ungar-at-laszlo.md).
- [trajectory.md](trajectory.md), how the Korz-Prime design grew in one evening.

↑ [Korz cauldron](README.md) · [Korz-Prime](korz-prime/README.md) ·
[KORZ-MACHINES.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-MACHINES.md)
