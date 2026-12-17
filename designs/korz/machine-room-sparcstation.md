# The machine room's SPARCstation: work context

The machine room's SPARCstation is the newest machine in WillWrightShowForFood's
[`packages/cabinet`](https://github.com/SimHacker/WillWrightShowForFood/tree/main/packages/cabinet),
served at [hyperties.org/machine/](https://hyperties.org/machine/). This note says what it is and
where it meets the designs in this directory. The full map, from the emulator to the deploy, is
[`sparcstation/WORK-CONTEXT.md`](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/sparcstation/WORK-CONTEXT.md)
there. As of 17 December 2026.

## What it is

- **A sun4c in TypeScript**, running in the browser and in Node: a SPARCstation 1 or 2 from its
  boot PROM through SunOS 4.1.4 and Solaris 2.1, with bwtwo and cgthree frame buffers, keyboard,
  mouse, audio, Ethernet onto the room's virtual network, and snapshots. A patched MAME was the
  reference it was checked against.
- **The NeWS workstation**: Don's SPARCstation 2 environment on SunOS 4.1.4, with OpenWindows
  3.0 as the desktop (TNT pie menus and tab windows, the Open Window Manager, rooms), NeWS 1.1
  beside it running GoodNeWS 1.2 and its demos, and HyperLook, SimCity HyperLook Edition, Multi
  Player SimCity for X11, FrameMaker's NeWS version, Self 4.0, PSIBER and NeMACS.
- **The work now** (Don, 17 December 2026): the NeWS 1.1 demos made excellent, each with a
  snapshot, then NeMACS and PSIBER on OpenWindows 3. WORK-CONTEXT.md's "Now and next" keeps the
  list.
- **Lite 3**, an OpenWindows 3 package that puts NeWS 1.1's lite toolkit and a writable
  `systemdict` under the old programs, so they load unchanged beside TNT. Patch the toolkit,
  not the programs.

## Where it meets Korz

- **`mx`, the machine x-ray CLI** (built), is how a model acts on a running machine: processes,
  sockets and open files read from SunOS's kernel memory, `truss` from outside, serial ports
  with `expect`, keys, clicks and screen shots, breakpoints, and Korz slots installed as data.
  It reaches a live run on the same Mac today; reaching a machine in a browser tab or in
  someone's page over WebRTC is designed
  ([LINES.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/LINES.md),
  "`mx`, the machine x-ray CLI").

- **Korz slots on the SPARC interpreter** (partly built): the interpreter is a hand-written
  V8-tuned switch, with overrides and instrumentation at addresses planned as slots on one sea,
  as for the PDP-7, the 6502 and the Type 340
  ([SPARCSTATION.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/SPARCSTATION.md),
  "Overrides at an address" and "Korz slots on the interpreter";
  [case-instrumentation.md](case-instrumentation.md)).
- **Self on the SPARC**: Self 4.0 runs on the emulated SS2, compilers all the way down; see the
  Christmas present in [promethean-fire-and-lightning.md](promethean-fire-and-lightning.md).
- **NeWS as a Korz ancestor**: PSIBER, the CyberSpace Deck, is a direct-manipulation editor of a
  live PostScript process's objects and stacks, and runs again on OpenWindows 3 through Lite.
  The original can now be run next to neoPSIBER, its planned successor in
  [korz-desktop.md](korz-desktop.md).
- **HyperLook**, whose history is [../webtop/HYPERLOOK.md](../webtop/HYPERLOOK.md), runs on the
  workstation, and HyperLook SimCity driving WASM Micropolis is proposed in MicropolisCore's
  `documentation/designs/one-simcity-api.md`.
