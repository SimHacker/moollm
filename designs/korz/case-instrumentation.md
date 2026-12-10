# Case study: instrumentation, measurement and dynamic optimization

*Part of the [Korz cauldron](README.md). Profilers, debuggers, tracers, JITs and emulators all
dispatch on context by hand. In Korz each of them is a slot installed on the same sea, and what
the slots record can be analyzed, by procedures and by inference, and fed back as more specific
slots. The proof of concept is the machine room
([promethean-fire-and-lightning.md](promethean-fire-and-lightning.md#the-proof-of-concept-the-machine-room)).*

## The dispatch every tool already does by hand

Every tool that watches or speeds up a running program asks, at each event, questions about
context:

- **Is this address watched?** A debugger keeps a breakpoint table keyed by address, and a
  watchpoint table keyed by address and kind of access.
- **Which tier runs this code?** A JIT keeps a code cache keyed by entry address, with a
  counter that decides when to compile, and V8 moves each function between an interpreter and
  three compilers.
- **Which assumptions still hold?** Optimized code carries the maps it was compiled for, and
  deoptimizes when one breaks.
- **Which configuration is this run?** An emulator keeps page tables, dirty bits and device
  maps, and a tracer keeps the list of probes that are on.

That's multidimensional dispatch, and each tool hardwires its own, in its own tables. It's the
same situation as Zork's five dimensions frozen into the Z-machine
([case-zork.md](case-zork.md)) and The Sims' two
([case-life-sims.md](case-life-sims.md)). And like those, the tools don't compose. A breakpoint
and a JIT disagree about who owns an address. A profiler slows down the code it measures. Two
tracers can't see each other's probes.

## In Korz, every tool is a slot

The machine room puts every handler, mapping, opcode, device gate, trap, watch and accelerator
into one sea
([KORZ-MACHINES.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-MACHINES.md)).
Slots added on top of the machine come in two kinds
([asking `why`](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/SEA-OF-SLOTS.md#asking-why)):

- **An observe slot** sees an access and calls `next` to let it through. A watch, a counter, a
  trace, a heat map, a music engine driven by the machine.
- **A patch slot** replaces the behavior. A breakpoint
  ([a breakpoint is a patch slot](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/SEA-OF-SLOTS-VOYAGE.md#3-a-breakpoint-is-a-patch-slot)),
  an accelerator, an injected fault, a powered-off device: the power switch is a patch-layer
  slot that answers in the device's place.

So the tools that were separate become one operation, installing a slot, and they compose by
Korz's own rule: the most specific slot answers, and `next` hands on to the rest. Three
properties follow.

- **Absent means free.** A watch on one 15-bit PDP-7 address turns `read` from a 1-entry table
  into a 32,768-entry one, and removing the watch turns it back. The resolver turns the sea into
  tables ahead of time, so code that nobody watches pays nothing
  ([the same move as CAM-6's rule tables](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-DISPATCH.md#the-same-move-as-cam-6s-rule-tables)).
- **Every tool is accountable.** A slot carries `by`, who installed it, so `why` on any access
  names the slots that answered and who added each one, and `view` gathers everything one tool
  installed: everything on device 05, everything one person added, everything DEC didn't build
  ([`why` and `view` in the source](https://github.com/SimHacker/WillWrightShowForFood/blob/fcae1044600f7078a0f50563f37e9ea8d5746f2f/packages/cabinet/src/korz/korz.ts#L414-L438)).
- **Compiling is a slot too.** Each slot carries a code template. The compiler asks the sea for
  the chains once per instruction word and composes their templates into a JavaScript basic
  block ([KORZ-COMPILER.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-COMPILER.md#templates-live-on-the-slots)).
  A watch installed on a compiled word changes the chain, so the block is rebuilt with the watch
  in it. A store into code forgets the blocks built from that word
  ([invalidation, per word](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-COMPILER.md#invalidation-per-word)).

## Rungs: switching how a machine runs

The PDP-7 runs at four levels kept in lockstep: a switch-statement port of SIMH, the Korz
interpreter, a resolver that turns the sea into tables, and a compiler
([the four rungs](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/BENCHMARKS.md#the-four-rungs)).
All four end every workload in the same state, so which one runs is a speed decision and
nothing else. On the UNIX v0 boot the compiler runs 189 million instructions a second, the
switch 92 million and the plain interpreter 1.3 million
([BENCHMARKS.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/BENCHMARKS.md#pdp-7)).

That makes a measurement mode cheap: switch a region to the slow, fully observed rung for a
while, collect what happened, and switch back. In an emulator, measuring costs speed and
nothing else, and the machines have speed to spare. The SPARCstation's hand-written interpreter
already runs several times as fast as a real SS2
([BENCHMARKS.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/BENCHMARKS.md#openwindows-starting)),
so hooks, watches and heat maps are affordable while it still runs in real time.

The rungs could themselves come from the sea. Define the CPU as slots with templates, and the
interpreter is the compiler applied to one instruction at a time, ahead of time, for every
opcode, with the hand-written interpreter kept as the oracle
([the interpreter, by Korz hands](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/SPARCSTATION.md#the-interpreter-by-korz-hands)).

## Opening every layer of a machine from outside

An emulator can read all of a machine's memory without the program knowing, so instrumentation
doesn't stop at the instruction set. Each layer of software running on the machine is another
set of dimensions:

- **Data structures in core.** The RINGS panel shows PIXIE's rings in a running SYMELEC's core,
  with changed cells lit
  ([TINY-TITAN.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/TINY-TITAN.md#rings-instead-of-json)),
  and a ring can be lifted out into a file while the PDP-7 runs
  ([every machine can see every other machine](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/MANIFESTO.md#every-machine-can-see-every-other-machine)).
  A ring outliner, planned, shows what the rings mean: any ring generically, and PIXIE drawings,
  Forth's figures and Tiny Titan's messages by their application, the way a schema-aware editor
  shows JSON, with the view chosen by a slot guarded on the application
  ([the ring outliner](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/TINY-TITAN.md#the-ring-outliner)).
  The Apple's readers do the same for Applesoft's tokenized program and variables
  ([TELETYPE-DASHER.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/TELETYPE-DASHER.md#why-only-an-emulator-can-do-this)).
- **Interpreters inside the machine.** SWEET16, Applesoft, Integer BASIC, the p-machine and Forth
  on the Apple; OpenBoot's Forth, PostScript in `xnews` and MLisp in NeMACS on the SPARC. Which
  interpreter is running, and where in its program, become coordinates that slots guard on, so
  a watch on BASIC line 100 or a heat map of p-code procedures is one slot
  ([sub-interpreters](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-PRIME.md#10-sub-interpreters-switching-in-and-out)).
- **A whole window system.** A process browser lists every UNIX process on the SPARCstation,
  recognizes `xnews` as a NeWS interpreter, and opens its canvas tree, its processes with their
  stacks, and any PostScript object or magic dictionary, from outside. A slot on each paint
  operator's machine code records every drawing command a NeWS application makes, and a
  procedure's recorded paints are that procedure partially evaluated
  ([reading NeWS from the inside](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/SPARCSTATION.md#reading-news-from-the-inside),
  [point at the screen, see the code](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/POSTSCRIPT-VIEWS.md#point-at-the-screen-see-the-code)).
- **Back to the source.** Each line of SYMELEC's 1972 listing knows its rectangles on the
  scanned page, so the line the program is running is outlined on the paper
  ([the scan map](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/heinz-lemke/sources/pixie-assembler-listing-1972/README.md#geometric-source-map-scanmap)).

Each layer is a TypeScript module that knows its data structures and turns memory into nodes,
read-only at first, then read-write with commands. The goal for any CPU, application or game is
the same: open whatever is in its RAM as the things the program thinks it has, and drag them
out onto a floppy image, into another program, or through a converter
([PRESERVATION.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/PRESERVATION.md#unpacked-images-an-escalator-not-a-blob)).

## Beyond looking: analyzing what the slots record

Live coding and visualizing programs and data are the start. The records the slots keep are
data in their own right, and two kinds of analysis read them:

- **Procedural analytics**, deterministic tools: coverage of the guest's listing, ahead-of-time
  block lists, idle skips that jump a polling loop to the next device event, and
  specializations for a configuration the profile only ever saw one way
  ([what an overlay holds](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-PRIME.md#3-what-an-overlay-holds)).
- **Inference**, Korz′: a model reads the profile, the listing and the slots, and proposes
  more specific slots to measure, assert or optimize. It edits the session scripts to reach code
  no session has reached, and every passing session becomes a test
  ([the loop](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-PRIME.md#9-the-loop-propose-slots-replay-explore)).

Both answer in slots, and every answer is checked in lockstep against the rung below before it
counts. The model proposes; deterministic checks decide. From there:

- **Part of the build.** Every build replays every session, writes coverage against the listing,
  runs the deterministic tools, and hands the rest to the inference layer
  ([part of the build](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-PRIME.md#11-part-of-the-build)).
- **While the machine runs.** A running machine can fault into the model when a case is hard or
  impossible to decide deterministically, without waiting for the answer, and keep running on
  the rung it has
  ([faulting into the model](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-PRIME.md#7-faulting-into-the-model-while-a-machine-runs)).
  That's Self's deoptimization with the model as the recompiler
  ([deoptimize to the LLM](korz-prime/deoptimize-to-the-llm.md)).
- **Many policies in one machine.** Self's code zone interpreted, the Self VM compiled, and
  NeMACS's MLisp compiled through its own interpreter, side by side in one multitasking SPARC,
  each a slot guarded on what identifies its code.
- **What accumulates.** Overlays pile up until everything a session exercises runs as host code,
  checked against the original, with the guest code still underneath for the rest. At that point
  the overlays are a port, and the emulator is its test harness
  ([a reimplementation](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-PRIME.md#8-what-accumulates-a-reimplementation)).

## Built, and not built

Built in the machine room:

- The sea with `why` and `view`, observe and patch slots, and the power switch as a layer.
- Four rungs in lockstep on the PDP-7; the 6502 sea checked against the switch on all 256
  opcodes in three variants, bus cycle by bus cycle.
- Compilers for the PDP-7 and the 6502, with per-word invalidation, a log of dropped blocks, and
  blocks listed in six orders: by address, hottest, most called, longest per call, newest and
  largest ([what's built](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-INSPECT.md#built)).
- The KORZ panels, read-only, with the CPU definition beside the generated JavaScript, and Dump
  and Copy YAML for everything under the hood
  ([KORZ-DUMP.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-DUMP.md)).
- The RINGS panel, the Applesoft readers and the scan map.

Designed, not built: the why browser, hit counts, projections and the editable IDE
([plan](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-INSPECT.md#plan));
measurement mode; the overlay format and loader; the loop, the build step and runtime faults;
a SPARC sea; the process browser and the NeWS module.

## The hard cases

- **Code that writes code.** Self compiles into its own code zone and rewrites call
  instructions as its inline caches rebind, so a compiler that drops a page on any store into it
  would never warm up
  ([Self writes into its own code](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/SPARCSTATION.md#self-writes-into-its-own-code)).
  Applesoft's CHRGET keeps its text pointer inside its own instruction. The answer in both is a
  policy per word or per page, which is exactly what a slot guarded on the address can be.
- **Coordinates that aren't small integers.** Machines are the easy case: every coordinate is
  a small number, so the sea resolves into tables and ambiguity is decided at install. Objects,
  people and floats stay a search beside the tables
  ([objects, floats and other orders](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-DISPATCH.md#objects-floats-and-other-orders)).
- **What the host hides.** V8's own tiering of a generated block isn't visible from a page.
  Profiling it takes `node --trace-opt --trace-deopt` on the benchmark scripts.
- **Sharing.** Per-machine closures made a second machine in the same process 25% slower,
  because V8's call sites saw a second target. Instrumentation has to share slot functions too
  ([two machines, one process](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/SEA-OF-SLOTS.md#two-machines-one-process)).

## Prior art

- **Aspect-oriented programming** (Kiczales and others, ECOOP 1997). An observe slot is advice,
  and its guard is the pointcut. The FOOL 2014 position paper presents Korz as a foundation for
  object-, aspect- and context-oriented programming at once ([the papers](README.md#what-korz-is)).
- **Self's adaptive optimization** (Hölzle and Ungar): profile, specialize on what was seen, and
  [deoptimize](https://bibliography.selflanguage.org/dynamic-deoptimization.html) when an
  assumption fails.
- **Dynamic instrumentation.** DTrace (Cantrill, Shapiro and Leventhal, USENIX 2004), with probes
  that cost nothing until enabled; Pin (PLDI 2005), DynamoRIO and Valgrind (PLDI 2007), which
  rewrite running code to instrument it; Dynamo (PLDI 2000), which optimized hot traces of a
  running program.
- **Emulator debuggers**, such as MAME's, and microM8's debug WebSocket and MCP tools, which let
  outside programs read and drive a running Apple
  ([MICROM8.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/MICROM8.md)).

What Korz adds to all of them is one mechanism instead of many: the tools are slots in the
program's own dispatch, they compose by specificity, and `why` explains any of them.

## Questions for David

- Is an observe slot exactly advice, with `next` as `proceed`, or is something lost?
- Should instrumentation live in its own layer, ordered above or below the program's own
  patches, or is specificity enough?
- The paper's IDE groups slots on demand. Is "everything one tool installed" a view, or does a
  tool need identity of its own to be turned on and off as a unit?

More questions are in [ask-david.md](ask-david.md).
