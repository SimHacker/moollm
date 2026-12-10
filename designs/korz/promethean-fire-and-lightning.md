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
whole chain, with sources, is in
[A sea of slots](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/SEA-OF-SLOTS.md).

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
Onward! 2014) removes the shaft:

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
work they do instead of by their distance from the shaft.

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
lightning is generated by the fire.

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
  but name ([case-life-sims.md](case-life-sims.md)).
- **Cellular automata.** A CA rule is a table of slots guarded on the neighborhood, total and
  unambiguous: Korz with every dimension frozen, fully crystallized into a lookup table
  ([case-cellular-automata.md](case-cellular-automata.md)).
- **Emulators.** An emulator is a dispatcher on small, finite, fully known coordinates: address,
  read or write or fetch, opcode bits, device code, memory configuration. Every emulator encodes
  that dispatch by hand in switch statements and page tables.

## The proof of concept: the machine room

Emulators were the case I could test, so I built one. Starting on 13 November 2026, the
[machine room](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/don-hopkins/machine-room.md)
put every handler, mapping, opcode, device gate, trap, watch and accelerator into one Korz sea,
in TypeScript, running in Node and in the browser
([live](https://hyperties.org/machine/)). The design is
[KORZ-DISPATCH.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-DISPATCH.md),
and the note asking for your feedback is
[KORZ-MACHINES.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-MACHINES.md).

What runs on it:

- **PDP-7 UNIX v0,** at four levels kept in lockstep: a switch-statement port of SIMH as the
  reference, the Korz interpreter, a resolver that turns the sea into tables, and a compiler
  that composes slot templates into JavaScript basic blocks.
- **The Type 340 display's own instruction set,** and Mitch Bradley's PDP-7 Forth, on the same
  image.
- **An Apple ][+** on a 6502 sea, running Little Computer People.

The numbers, from
[BENCHMARKS.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/BENCHMARKS.md):

- On the UNIX boot, the compiler runs 189 million instructions a second, against 92 million for
  the switch statement and 1.3 million for the plain interpreter.
- On a Turing engine that needs attention every three cycles, the compiler only ties the switch.
- The Apple runs 15 to 52 times as fast as microM8's WebAssembly build, mostly because of how
  microM8 is built rather than because of WebAssembly.

What it showed:

- **Finite coordinates make Korz compilable.** Because the machines' coordinates are small
  integers, ambiguity can be decided when a slot is installed, and the sea can be resolved ahead
  of time into the same tables a hand-written emulator uses, then compiled.
- **Extending, instrumenting and optimizing become the same operation: install a slot.** A
  watch on one 15-bit address turns `read` from a 1-entry table into a 32,768-entry one, and
  removing the watch turns it back.
- **`why` names the slots that answered any access and who installed them.** The subjective cuts
  are real: everything on device 05, everything one person installed, everything DEC didn't
  build.
- **Self's fire and Korz's lightning cooperate.** The generated code runs fast because V8, a
  descendant of Self, compiles it. Sharing one set of slot functions across machines mattered:
  per-machine closures made a second machine 25% slower, because V8's call sites saw a second
  target.

What it doesn't show: the paper's coordinates are elements of any partial order, objects and
people as easily as bits, and dispatch searches. This stack numbers every coordinate. A
dimension whose order is objects or floats would stay a search beside these tables. Machines
are the easy case for Korz, which is why they make a good first proof.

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

The bridge goes both ways. A model can install a slot in a running machine, and `why` will name
it as the model's. A machine can bind a context the model reads. Neither one has to pretend to
be the other.

Korz-Prime is a design, and I want to be plain about its status. The deterministic tier runs. The
first evaluation battery, which asks whether a model can be a dispatcher or only an improviser,
is written and ready but hasn't been run
([korz-eval](korz-prime/experiments/korz-eval/EXPERIMENT.md)). The soft tier is not yet wired
into the machine room.

## Thank you

Fire, then lightning, then the signal. You and your colleagues did the first two, and the first
has been running the industry for more than twenty-five years without most of the industry knowing whose
fire it is. The second is waiting for people to rewire their factories. I'd like to help, and I'd
like you to tell me where I've got it wrong.

— Don

↑ [Korz cauldron](README.md) · [Korz-Prime](korz-prime/README.md) ·
[KORZ-MACHINES.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-MACHINES.md)
