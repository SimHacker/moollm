# Where to look in the machine room's Korz source

*A tour for David Ungar and the Korz authors, from
[Promethean: Self stole fire, Korz stole lightning](promethean-fire-and-lightning.md#where-to-look-in-the-source).
Line links are pinned to one commit, so they stay put while the code moves on. Part of the
[Korz cauldron](README.md).*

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

↑ [Promethean](promethean-fire-and-lightning.md) · [Korz cauldron](README.md)
