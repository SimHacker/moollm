# Promethean: Self stole fire, Korz stole lightning

*For David Ungar, Randall Smith, Harold Ossher, Doug Kimelman and Sam Adams, and for Craig
Chambers, Urs Hölzle, Lars Bak and everyone else who carried Self's fire out of the lab. From Don
Hopkins, December 2026. Part of the [Korz cauldron](README.md). Corrections welcome, at any level.*

This is a thank-you, and I've tried to make it out of facts rather than praise. The history
already makes the case; my part is the metaphor and my own experience of it. Here is the
metaphor: Self stole fire, and the industry built steam engines with it. Korz stole lightning,
and the industry hasn't yet noticed it can rewire the factory. The factory I most want to
rewire is the user interface: toolkits, desktops and application stacks
([below](#rebuilding-the-factory-a-korz-desktop)). Korz-Prime is the step after that, into
electronics: the same current carrying signals between deterministic machines and the inference
engines that language models opened up.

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

### A Christmas present: Self 4.0 in a web page

So here is Self running on a web page:
[Self 4.0 on an emulated SPARCstation 2](https://hyperties.org/machine/languages/self-4/), the
1995 Sun Labs release on SunOS 4.1.4 and OpenWindows, opening at its "Welcome to Self 4.0"
window. It's my Christmas present to you, and my tribute to Self. The machine is an emulation of
my own SS2, the one I ran early releases of Self on. The release and its sources were
recovered from the Internet Archive's 1996 captures of `self.sunlabs.com`, and the VM was rebuilt
from source on the emulated machine itself, with gcc built there by Sun's own C compiler. The
[guide](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/guides/sparc-self.md)
has the details.

On that page it's
[compilers all the way down](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/guides/sparc-self.md#compilers-all-the-way-down):
Self compiles Self to SPARC, the emulator runs the SPARC in JavaScript, and V8, whose maps and
inline caches came from Self, compiles that to native code. Self's fire is what makes the
emulator fast enough to run Self. The Self 4.0 README called a SPARCstation 1 or 2 too slow for
its environment and asked for an SS5, 10 or 20. The emulated SS2 runs several times as fast as a
real one: starting OpenWindows, it runs about 150 million instructions a second, against a real
SS2's 28.5
([benchmarks](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/BENCHMARKS.md#openwindows-starting)).

To be precise about what runs it: the SPARC is a hand-written interpreter tuned for V8, not Korz
yet. Its first block compiler is built and turned off, because it was slower
([SPARCSTATION.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/SPARCSTATION.md#compiling-sparc-code-first-try-built-off)).
A SPARC sea and Korz compiler, with the model, processor mode, register window and ASI as
dimensions, are on the
[roadmap](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/SPARCSTATION.md#order-of-work),
checked against the interpreter as the PDP-7's compiler is checked against its switch.

Even if the Korz compiler can't beat the hand-written interpreter, it doesn't have to. The
emulator already runs several times as fast as the machine it emulates, and that headroom pays
for everything Korz makes easy: hooking any address with optimized host code, watching the
machine's activity for debugging, driving a music engine from what it does, painting heat maps
of where it spends its time. Each of those is a slot installed, and the machine still runs at
least in real time.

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
and a prototype. What a rewired factory might look like for user interfaces, the direction I
want to take this, is [below](#rebuilding-the-factory-a-korz-desktop).

One more historical fact fits. The first dynamos were turned by steam engines, and much of the
world's electricity still comes from boiling water. The Korz prototype was built in Self, on the
Self VM. The Korz I built, described below, compiles to JavaScript that V8 compiles again. The
lightning is generated by the fire. How the generated code is written so V8's maps and inline
caches can do their work is in
[what Self and V8 already do for us](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-DISPATCH.md#what-self-and-v8-already-do-for-us)
and [Vanessa's bet](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/SEA-OF-SLOTS.md#vanessas-bet),
after Vanessa Freudenberg's SqueakJS, which generates JavaScript for the host JIT the same way.

## How the idea reached me

### Following Self

I've followed your work since the self-interest mailing list. I was on it from the early days.
I ran early releases of Self on my own
[SPARCstation 2](https://hyperties.org/machine/languages/self-4/).

At Kaleida, the ScriptX object-system team met the Self team to trade prototype ideas. We called
ourselves the "Conscientious Objectors".

### Laszlo, 2006

In August 2006 I ran into you at Laszlo Systems, and you showed me a Self demo. Factorial was
running. You made a live edit to multiplication, so it multiplied by 1,000,000, and the system
recompiled what depended on it.

I argued that JavaScript had taken Self's prototypes and missed three things:

- **Its compilability.**
- **Its dynamic multiple inheritance.** JavaScript gave each object one prototype. A Self object
  can have several parent slots, and they're ordinary slots, assigned while it runs as an
  approved technique. With several parents, an object can swap one of them, such as the parent
  that holds its current mode or state, and keep the rest. JavaScript only standardized changing
  a prototype in 2015, with `Object.setPrototypeOf`, and
  [MDN warns](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/setPrototypeOf)
  that it's "a very slow operation in every browser and JavaScript engine".
- **Its simplicity.** That's the word in the title of your first paper,
  *[Self: The Power of Simplicity](https://bibliography.selflanguage.org/self-power.html)*, and
  it's the handle programmers grasp Self by.

You said JavaScript could be compiled efficiently if you were "really devious enough". V8
shipped two years later
([the letter](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/david-ungar/sources/2006-08-21-don-to-tom-lord-ungar-at-laszlo.md)).

Since then, most of what I've shipped for the web has run on V8 or its cousins: Micropolis in
the browser, the Unity and JavaScript bridge, and now the machine room. I've built a working
life on what Self lit.

### "BTW", October 2025

In October 2025 I sent you a rollup of a Hacker News thread about Self and JavaScript. You
answered it point by point. Near the end, almost in passing, you wrote: "BTW, if you like my
kind of PL design, suggest you look at Korz … The natural extension of Self to multidimensional
(context | subjectivity)"
([digest](sources/2025-10-26-korz-email-hn-rollup.md)).

That "BTW" casually handed over something powerful. It wasn't a device but a way of thinking,
closer to the idea of electricity than to any one machine.

Lynn Conway did that for chips. Her 1978 VLSI design course at MIT, and the Mead and Conway
textbook *Introduction to VLSI Systems*, gave people who weren't chip designers a way to think
about chips. Then they went off and designed them.

### Unlearning objects

A way of thinking has to be learned, and Korz asks you to unlearn something first.
Object-oriented programming has been drilled into most of us until it's water to a fish.

It took me a long way to get my head around objects in the first place. I came from Forth.
PostScript looked to me like Forth with separate operand, execution and dictionary stacks.

Then came a concrete realization, from Owen Densmore's `class.ps` for NeWS
([the PostScript and NeWS era](../../examples/adventure-4/characters/real-people/README.md#-the-postscriptnews-era-1984-1992)).
A dictionary stack and name lookup were the essential primitive you need to implement
object-oriented programming. `class.ps` had single inheritance first, and multiple inheritance
later.

On top of that, I worked on user interface widgets, toolkits and GUI builders: many variations
of pie menus, tabbed windows, TNT (Sun's OPEN LOOK toolkit for NeWS), and HyperLook.

### Months with Korz

It took me months to get my head around Korz. I read the Onward! paper, the FOOL position paper
and the MODULARITY '15 paper, and watched the Lang.NEXT talk *Dancing with Symmetry*. My notes
and questions are in [korz-notes.md](korz-notes.md) and [ask-david.md](ask-david.md).

Once it sank in, I started seeing things from its perspective. Much of what I had worked on, and
had thought of procedurally or as objects, was more elegantly expressed in Korz.

### Korz, already at work

I kept finding Korz already at work, hardwired, in programs I knew:

- **Adventure games.** Zork's parser dispatches every turn on five dimensions, bound
  implicitly: the verb, the direct object, the indirect object, the character acting, and the
  room. The order is fixed, most specific first. That's symmetric context dispatch, frozen into
  the Z-machine in 1979 ([case-zork.md](case-zork.md)). KORZ is an anagram of ZORK.
- **Life sims.** The Sims froze two dimensions in 2000: `me` and the stack object. Every later
  feature had to be threaded through by hand. Its advertisements are guarded slots in all but
  name ([case-life-sims.md](case-life-sims.md),
  [Sims advertisements as Korz](korz-prime/examples/sims-advertisements.md)).
- **Cellular automata.** A CA rule is a table of slots guarded on the neighborhood, total and
  unambiguous. It's Korz with every dimension frozen, fully crystallized into a lookup table
  ([case-cellular-automata.md](case-cellular-automata.md),
  [Margolus rules](korz-prime/examples/margolus-rules.md), and a
  [rule compiler](korz-prime/experiments/rule-compiler/compile.py) that emits the kernels). In
  the machine room, Conway's Life is
  [three slots](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/korz/ca.ts#L16-L46):
  "otherwise dead", "S23: a live cell with two or three neighbors stays", and "B3: a dead cell
  with three neighbors is born".
- **Emulators.** An emulator is a dispatcher on small, finite, fully known coordinates: address,
  read or write or fetch, opcode bits, device code, memory configuration. Every emulator encodes
  that dispatch by hand, in switch statements and page tables
  ([things that were Korz all along](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/SEA-OF-SLOTS.md#things-that-were-korz-all-along)).
- **Instrumentation and dynamic optimization.** Profilers, debuggers and JITs all dispatch on
  context by hand: which address is watched, which tier runs this code, which assumptions still
  hold, which configuration this run has. Breakpoints, watches, counters, JIT and
  ahead-of-time compiling, and switching between emulator levels are each a slot installed on
  the same sea, removed by taking it out. That's more than live coding and visualizing programs
  and data. What the slots record can be analyzed, by procedures and by inference, and the
  results come back as more specific slots to measure, test or optimize
  ([case-instrumentation.md](case-instrumentation.md),
  [Korz′ in the machine room](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-PRIME.md#9-the-loop-propose-slots-replay-explore)).

### Holding the kite string

It felt a little like Franklin flying his kite in a thunderstorm. But the lightning was yours,
and I only held the string.

Franklin didn't make lightning. He went out to see whether it was the same thing as the sparks
he already knew, and then he put it to work. I took Korz out into programs I already cared
about, to see whether what was hardwired in them was the same thing.

Those first explorations have been fruitful, so I'm putting them out as open-source proofs of
concept. Not enough people know about Korz yet. It deserves to be taken seriously and explored.
The way to get attention for it is to show, in working code, what it's good at. I want to tell
people about the work you did after Self.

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
- The DEC Type 340 precision display, which every PDP-7 here draws on. It is nearly a computer
  of its own: it fetches its display file straight out of the PDP-7's core and runs it with an
  instruction set of its own, and that instruction set is a Korz sea of its own, one slot for
  each thing a display word can do in each mode, beside the CPU's sea and lockstepped against a
  switch-statement version
  ([the 340 as a sea](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-DISPATCH.md#showcase-the-type-340)).
  The same sea draws ITS's display files on the PDP-10.
- [Mitch Bradley's PDP-7 Forth](https://hyperties.org/machine/forth/), drawing turtle graphics
  on the 340, and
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

## Rebuilding the factory: a Korz desktop

> The view is not the model.

Paul David's lesson is that the payoff came when the factory was redesigned around the motor,
not when the motor was bolted to the old shaft. In software, the factory floor is the user
interface toolkit, the desktop and the application stack, and all of them are still laid out
along the shaft. An event goes to one receiver, the focused widget. Behavior lives in a widget
class hierarchy. Everything else that decides what should happen, such as the mode, the tool,
the device, the user, the theme, the locale and accessibility needs, gets threaded through by
hand as flags, preference objects and special cases.

A user interface event is already a multidimensional dispatch: which pointer, which button,
over what, in which window, in which mode, for whom. The Korz paper's own IDE examples are user
interface examples: a `drawPixel` guarded on `screenParent` and a location, and a subjective cut
filtered on `isColorblind ≤ true`. So I wonder what a toolkit, a desktop and an application
stack would be like if they were built around context from the start. That's the direction I
want to take this. Here is what I'd build it from, and what I think it might look like.

### First, an IDE worthy of Korz

You built Korz on Self and gave it an interactive development environment in Self's own
environment, and the paper is plain that Korz needs one: it doesn't reify layers, and "relies on
the IDE to group slots as needed"
([what the paper's IDE does](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-INSPECT.md#the-korz-ide-in-the-paper-and-what-it-takes-here)).
I take that as a problem to solve.

For now the IDE here is mostly a language model. The cabinet is text files in directories in
git: YAML and Markdown for designs, TypeScript modules for the seas and slots, JSON for data. That
dovetails with editors like Copilot, where the model gathers any grouping of slots on request,
reads a guard, or explains a dispatch. The model and the editor carry much of the weight your Self
IDE carried, over plain files ([hosting Korz on MOOLLM](korz-prime/hosting-moollm.md)). But I want
to bootstrap an IDE worthy of Korz.

The first small steps are the KORZ panels in the emulators. They show the CPU definition itself,
each slot with its guard, body and code template, and beside it the JavaScript the compiler
generated, each block as a disassembly above its code, with counts and a log of the blocks
dropped when their code changed
([what's built](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-INSPECT.md#built)).
They're read-only. What comes next:

- **One listing for everything.** Tie the KORZ panel into the disassembler, the source and the
  original line-printer listings. The cabinet already maps each line of SYMELEC's 1972 listing to
  its rectangles on the scanned page and outlines the line the program is running
  ([the scan map](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/heinz-lemke/sources/pixie-assembler-listing-1972/README.md#geometric-source-map-scanmap)).
  A slot, the block compiled from it, the instruction it decodes, the source line and the paper
  it was printed on should be one click apart, and editable while the machine runs.
- **Nothing hidden.** Everything the TypeScript Korz objects use under the hood (tables,
  generated dispatchers, templates, compiled blocks, counts, invalidations) should be open to
  people and other tools to view, edit and analyze. The Dump button writes it all out today, for
  reading and diffing
  ([KORZ-DUMP.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-DUMP.md)). The next step is reading a dump back in, so
  a machine starts warm from its compiled code instead of compiling it all again.
- **A deeper why.** Today `why` says, for each slot of a selector, whether it ran, lost or didn't
  match, and on which dimension. "Why" has more meanings than that: why this slot is here and who
  installed it, why a block was compiled or dropped, why the machine is in this state and what
  earlier event caused it, and why not something else. I want the why tool to reach down through
  the rungs to the generated code, and around through history and the people who installed
  things.
- **Do to Korz what Snap! did to Scheme.** [Snap!](https://snap.berkeley.edu/), Jens Mönig and
  Brian Harvey's "Build Your Own Blocks" at Berkeley, took Scheme's ideas, such as first-class
  procedures, lists and continuations, and made them blocks you can see and drag, so a beginner
  can grasp them before learning to read Scheme. Korz needs that even more, because the hard part
  isn't its syntax but the change in thinking. Guards you can see, dimensions you can gather along
  by dragging, and dispatch you can watch.

The steps, in order, are in
[KORZ-INSPECT.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-INSPECT.md#plan).

### What there is to build from

- **The machine room's interface.** Each machine page is
  [a deep outline of everything](https://github.com/SimHacker/WillWrightShowForFood/blob/main/apps/ties/OUTLINE-AND-TOOLBAR.md): every control and view has a home
  in the outline, and a person pins the ones a task needs to the toolbar, the way HyperLook's
  warehouses let you take a copy of a ready-made widget. The Korz CPU model is the aisle where
  breakpoints, watches and memory views are made, and each one becomes something to pin. The
  source is [`Outline.svelte`](https://github.com/SimHacker/WillWrightShowForFood/blob/main/apps/ties/src/lib/Outline.svelte),
  [`Pinnable.svelte`](https://github.com/SimHacker/WillWrightShowForFood/blob/main/apps/ties/src/lib/Pinnable.svelte) and
  [`MachineToolbar.svelte`](https://github.com/SimHacker/WillWrightShowForFood/blob/main/apps/ties/src/lib/MachineToolbar.svelte). The plan to grow it into
  [neoPSIBER](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/ROADMAP.md#18-neopsiber-the-outline-grows-into-psiber), a successor to my 1989
  PostScript debugger for NeWS, adds window modes (outline, tiled, overlapping, tabbed, zooming,
  pie menus) and views that persist, can be shared, and interpolate.
- **The Korz IDE from your paper.**
  [The Korz IDE in the paper, and what it takes here](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-INSPECT.md#the-korz-ide-in-the-paper-and-what-it-takes-here)
  maps each of its features onto the cabinet: the slot view, objects as views, navigation by
  dimension, the slot space, subjective cuts saved as named views, and the debugger opened by a
  failed or ambiguous dispatch. In a Morphic-style outliner, dragging a slot from one object to
  another edits its guard, and the view it's dropped into says which binding changes.
- **ECG.** [Embedded Constraint Graphics](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/ecg/README.md), Tom Ngo's technique from Interval
  Research, now free since its patent expired, blends example pictures placed at the corners of
  glued simplices. You drag any part of the result and the solver finds the blend that follows
  your hand ([try the face](https://hyperties.org/ecg/toward-a-blend-you-can-push/)).
  [Blending views](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/ecg/VIEW-BLENDING.md) applies it to screens:
  [a view is a configuration](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/ecg/VIEW-BLENDING.md#a-view-is-a-configuration) of window
  positions, sizes, scrolls, zooms, panels and camera poses, and
  [resizing one window moves you through the saved views](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/ecg/VIEW-BLENDING.md#resizing-a-window-moves-you-through-the-views),
  with the rest of the layout following
  ([try it](https://hyperties.org/ecg/arranging-views/)). The views you were moving toward
  become [targets](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/ecg/VIEW-BLENDING.md#targets-you-were-moving-toward) you can click to keep
  going, and the system can [find saved views near where you are](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/ecg/VIEW-BLENDING.md#finding-views-to-add-near-where-you-are)
  and add them to the map.
- **The PIXIE ring outliner.** A small one that works: the ring structure PIXIE's RSPPIX builds
  in a PDP-7's core, as a tree and in 3D, with one word picked across both and memory
  ([the ring outliner](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/TINY-TITAN.md#the-ring-outliner)).
  The views are kept apart from the words. Each is named and tagged with its kind: a tree view
  is the rows a person opened and closed and the one picked, a 3D view its camera and pick.
  They're kept as the person works, and they go out beside the words in a YAML file that reads
  as the tree does, comments and all. When the structure changes underneath, a view keeps
  what no longer matches as a ghost rather than losing it.
- **The webtop.** The [webtop](../webtop/README.md) is
  [a top laid over documents you didn't write](../webtop/README.md#the-name-is-the-architecture):
  a view is a separate artifact with its own address, diffable and shareable, and the
  substrate stays recoverable without it. Its view model is
  [sparse view overlays](../pie-stack-views/SPARSE-VIEW-OVERLAYS.md), trees of view settings
  that inherit and override, and [views as testimony](../pie-stack-views/VIEWS-AS-TESTIMONY.md)
  is what views mean when people share them. [HyperLook](../webtop/HYPERLOOK.md) is the
  1992 receipt: SimCity's controls, editable while the city kept running.

### Discrete and continuous, guards and rooms

Korz and ECG turned out to share a vocabulary. Both work in the Cartesian product of named
dimensions, one coordinate from each
([dimensions of interpolation](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-DISPATCH.md#dimensions-of-interpolation),
[the shape, in the words it arrived in](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/ecg/NAMES.md#the-shape-in-the-words-it-arrived-in)):

- A Korz **guard** is the region where one behavior answers, and the most specific guard
  containing the point wins.
- An ECG **room**, a simplex, is the region where a mix of its corners is legal: the continuous
  cousin of a guard.
- A **target** is a coordinate someone chose. A **blend** is a point between targets. A
  **door** is the face two rooms share, the coordinates they already agree on.
- An axis a room never varies is don't-care, exactly like a dimension a guard never mentions.

The machine room's music engine is where the two are designed to meet: on its Apple card, a
slot guards the byte, and a push moves the float that the byte stands for. "Korz answers from the byte. The
blend moves the number."

### What it might look like

These are questions more than designs, and I'd like your judgment on them.

- **Widgets as slots, not classes.** `draw`, `press` and `drag` guarded on the kind of thing,
  the mode, the device, the user, the theme and accessibility needs. A theme is a layer of
  slots. A person's customizations are slots with their name in `by`, and `why` answers "why
  does this button look like this?"
- **Events dispatched on the whole context.** Pointer, target, mode and tool, symmetrically,
  with no privileged receiver. A pie menu's items come from
  [advertisements](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/TAGS-AND-PIES.md#the-idea-in-one-paragraph): everything that knows
  something about the thing under the pointer offers items. A pie is then a `view` over the
  slots that answer "what can I do with this?", the same mechanism The Sims used for objects.
- **Even an ordinary web page.** The machine room's pages are SvelteKit components, with Svelte
  5's runes for reactive state and `{#if}` and `{#each}` blocks in the markup deciding what
  shows. In Korz terms a page or a form is an object, and an object is a perspective: a view
  gathered from a sea of slots along the user's coordinates, such as role, device, locale, task,
  what's selected and how much they already know. Each slot brings its own piece of interface,
  the most specific one answers, and the `if`/`else` chains become guards. Reactivity would
  gather the view again when a coordinate changes, the way `$derived` recomputes when its inputs
  do. Rendering could also be more than binding one field to one widget: a list rendered by
  dispatching on each item's own context, a tree rendered by recursing through dispatch, and the
  same data traversed along different dimensions for different readers.
- **A view as a point with both kinds of coordinates.** The discrete ones, such as which
  windows exist, which article each shows, and which window mode, are Korz coordinates that
  guards match. The continuous ones, such as positions, sizes, scroll, zoom and camera, are ECG
  configurations that blends move. Korz picks the room, ECG moves you through it, and you cross
  to another room through a door where they share coordinates.
- **User-created views that persist and interpolate.** A saved view is a target. A view you made
  by hand becomes a new place on the map, connected to the views you came from. A view is a file
  with its own address, as on the webtop, so it can be shared, diffed and reviewed. A person's
  view is a subjective cut in exactly the paper's sense.
- **A desktop from the warehouse.** The window manager isn't built beside the outline; it's taken
  from it: containers with edges, title bars, tabs and controls, each itself something to pin.
  Tiled, overlapping, tabbed and zooming are coordinates on a mode dimension, and moving between
  two layouts can be a blend rather than a jump.
- **One sea for the machine and its interface.** The emulator, its debugger and its interface
  dispatch in the same kind of sea, so instrumenting, extending and reskinning are the same
  operation: install a slot. Korz-Prime overlays, written offline and reviewed in git, could
  propose views and slots the same way they propose accelerators.

Open questions I don't have answers to yet:

- What happens when a blend carries a continuous coordinate across a guard's boundary? A door
  is where rooms agree, but a guard boundary is where behavior changes. Do they coincide?
- Install-time ambiguity checks work because the machines' domains are finite. A user interface
  has floats, objects and people as coordinates. Which parts can still be resolved into tables?
- Is the subjective cut the right unit of sharing, so that I send you my view of a system as a
  set of slots and a point in a space of views?

### Status

Built: the outline and pinning, the read-only KORZ panels with the generated JavaScript and the
Dump button, the scan map from a listing line to its printed page, the ECG engine with its
[course](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/ecg/COURSE.md) and the live view-arranging demo, and the Korz machines
underneath. Designed but not built: neoPSIBER's window modes, views saved as files and shared,
the editable Korz IDE with its why browser and one listing for everything, starting warm from a
dump, ECG view blending in the machine pages, and widgets as slots.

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

- [case-instrumentation.md](case-instrumentation.md): instrumentation, rungs, readers for every layer, and analysis by procedures and by Korz′.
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
[the Apple \]\[+](https://hyperties.org/machine/machines/apple-ii/),
[Self 4.0 on a SPARCstation 2](https://hyperties.org/machine/languages/self-4/).

**Toward a Korz desktop**

- [OUTLINE-AND-TOOLBAR.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/apps/ties/OUTLINE-AND-TOOLBAR.md) and
  [neoPSIBER](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/ROADMAP.md#18-neopsiber-the-outline-grows-into-psiber): the machine room's
  interface and where it's going.
- [KORZ-INSPECT.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-INSPECT.md) and [TAGS-AND-PIES.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/TAGS-AND-PIES.md): the Korz
  IDE, and pie menus built from advertisements.
- [KORZ-DUMP.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-DUMP.md): everything under the hood, written out; and
  [the scan map](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/heinz-lemke/sources/pixie-assembler-listing-1972/README.md#geometric-source-map-scanmap)
  from a source line to its printed page.
- [Snap!](https://snap.berkeley.edu/), what a visual environment did for Scheme.
- ECG: [README](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/ecg/README.md), [DESIGN.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/ecg/DESIGN.md), [VIEW-BLENDING.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/ecg/VIEW-BLENDING.md),
  [NAMES.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/ecg/NAMES.md), [COURSE.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/ecg/COURSE.md), the
  [source](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/ecg/src), the [HyperTIES ECG database](https://github.com/SimHacker/WillWrightShowForFood/blob/main/apps/ties/examples/ecg), and live:
  [the face](https://hyperties.org/ecg/toward-a-blend-you-can-push/),
  [the mouther](https://hyperties.org/ecg/mouther/),
  [arranging views](https://hyperties.org/ecg/arranging-views/).
- The webtop: [hub](../webtop/README.md), [HyperLook](../webtop/HYPERLOOK.md),
  [pie-stack views](../pie-stack-views/README.md),
  [sparse view overlays](../pie-stack-views/SPARSE-VIEW-OVERLAYS.md),
  [view-state ancestors](../pie-stack-views/VIEW-STATE-ANCESTORS.md), and
  [sparse shadow trees](korz-prime/sparse-shadow-trees.md), from ScriptX's clocks over views.

**The history behind this letter**

- [Self 4.0 on the SPARCstation](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/guides/sparc-self.md), the guide on the page, and
  [SPARCSTATION.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/SPARCSTATION.md), the emulator.
- [The October 2025 email](sources/2025-10-26-korz-email-hn-rollup.md) that pointed me to Korz.
- [The 2006 Laszlo letter](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/david-ungar/sources/2006-08-21-don-to-tom-lord-ungar-at-laszlo.md).
- [trajectory.md](trajectory.md), how the Korz-Prime design grew in one evening.

↑ [Korz cauldron](README.md) · [Korz-Prime](korz-prime/README.md) ·
[KORZ-MACHINES.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-MACHINES.md)
