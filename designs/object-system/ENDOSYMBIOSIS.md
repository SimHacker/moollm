# Endosymbiosis: Composition the Margulis Way

Lynn Margulis argued in 1967 (*On the Origin of Mitosing Cells*) that
mitochondria and chloroplasts were once free-living bacteria. A larger
cell engulfed them and, instead of digesting them, kept them. They
retained their own DNA, kept dividing on their own schedule, and traded
services (ATP, photosynthesis) for room and board. The theory was
ridiculed for a decade and then confirmed by genetics: mitochondria
really do carry their own genome, closer to bacterial DNA than to their
host's.

The eukaryotic cell (a cell with a nucleus) didn't get its energy subsystem by design. It
engulfed one that already worked. MOOLLM uses that as its composition model, which differs from
the metaphors software usually uses:

| Metaphor | The component is | Co-evolution |
|---|---|---|
| Library | Dead code you link | None; you upgrade versions |
| Service / API | Remote, behind a contract | Independent, negotiated |
| Framework | The host; you are the organelle | You conform to it |
| Organelle | Alive, local, self-describing, running its own genome | Continuous, both directions |

## The mapping

- Engulfment without digestion. A whole working system is taken in
  as a live component. It is not rewritten, not ported, and not wrapped until
  unrecognizable. It keeps its shape and its habits.
- Retained genome. The organelle carries its own source code, in its
  own original language, still readable, still executable. Because the
  genome is retained, the organelle can still replicate (`cp -r`), still
  be studied, still be lifted.
- Metabolic trade. The organelle advertises services to its host
  (Sims-style [advertisements](../GAME-PIECES.md), CARD.yml interfaces),
  and the host supplies context, activation, and a place to live.
- Gene transfer to the nucleus. Over evolutionary time, organelle
  genes migrate into the host's nuclear genome. Software version: rulings
  and behaviors proven inside the organelle get lifted into the host's
  own slot space. Examples are the adventure compiler turning LLM
  improvisations into deterministic guards, and house rules appending organelles to the
  commons. The organelle keeps working while the host absorbs what it
  learned.
- Vertical inheritance. Clone the host and the organelles come along,
  genomes intact.
- Latent-space endosymbiosis. Inheriting by name from training data
  ([LATENT-SPACE-INHERITANCE](LATENT-SPACE-INHERITANCE.md)) engulfs
  an organism that lives in latent space. The host can filter,
  modulate, and rename what it takes in ("inherit Self's clone semantics,
  but rename `clone` to `incarnate` and add consent"), which corresponds to a
  host cell regulating organelle gene expression.

## The specimens

Live examples, in [adventure-4](../../examples/adventure-4/) and beyond:

- The Cross-Platform Troll
  ([characters/fictional/troll/](../../examples/adventure-4/characters/fictional/troll/)):
  one character who took in two game worlds. His zork-mind and
  adventure-mind are organelles with their own
  [realms](../../examples/adventure-4/characters/fictional/troll/realms/):
  small navigable worlds running inside him, each with its own
  ecology and physics.
- Wumpus-Snorax's built-in game cartridge
  ([characters/fictional/wumpus-snorax/](../../examples/adventure-4/characters/fictional/wumpus-snorax/)):
  a character whose genome is his own
  source code, in four editions
  ([sources/](../../examples/adventure-4/characters/fictional/wumpus-snorax/sources/):
  two 1970s BASICs, V7 C, BSD C, each with a code-review sidecar),
  plug-in cave topologies, and templated hazard pieces that instantiate
  into any cave. You can read him, run him, and replicate him.
- The coatroom grue
  ([coatroom/](../../examples/adventure-4/coatroom/)): a creature from
  Zork (the grue, which attacks in the dark) living in another world's closet, its dark-detection
  trigger wired to the host world's light levels. It is a transplanted
  organelle responding to local conditions.
- Cross-game playing pieces:
  [turing-chess](../../skills/experiment/experiments/turing-chess/) and
  its [revolutionary-chess](../../skills/experiment/experiments/turing-chess/plugins/revolutionary-chess/)
  plugin: pieces and characters from different games interoperating in
  one space, house rules arriving as new organelles the game absorbs
  mid-play.
- Ebike safari: a geographic platform
  ([design cauldron](https://github.com/SimHacker/WillWrightShowForFood/tree/main/apps/ebike-safari/design))
  whose host cell is the city map itself. Games, utilities, guides,
  storytelling, and tools run on it as organelles sharing one
  map of places and times.
- Real and imaginary maps, linked: MOOLLM characters play on maps
  of real and imagined spaces and create doors between them. Walk in the
  front door at a real street address and you arrive in a
  MOOLLM map of the home
  ([HOME-AUTOMATION-MEMORY-PALACE](../HOME-AUTOMATION-MEMORY-PALACE.md)),
  where household, pet, and home-automation organelles live. The same
  host organizes its keeper: Don uses MOOLLM to run his home, himself,
  [Will Wright Show For Food](https://github.com/SimHacker/WillWrightShowForFood),
  the repo shows, and Micropolis / Soul City development
  ([LIVE-OBJECTS-EXAMPLES](LIVE-OBJECTS-EXAMPLES.md)).

## Why the biology matters

Margulis's point was that major evolutionary novelty comes from
symbiotic merger more than from gradual mutation: new kinds of organism arise
when previously independent living systems combine and stay alive inside
each other. The Korz paper's conclusion makes the software version of
the claim: a particular combination of concepts, each well known from
the past, can be "more powerful than the sum of its parts." MOOLLM
combines selfish prototypes, leaning into the training, YAML
jazz, empathic templates and K-lines in that way. Each was already a working
system, and each was taken in whole with its genome intact, because they
reinforce each other.

Related: [SELF-AND-MOOLLM](SELF-AND-MOOLLM.md) ·
[LATENT-SPACE-INHERITANCE](LATENT-SPACE-INHERITANCE.md) ·
[GAME-PIECES](../GAME-PIECES.md) ·
[LIVE-OBJECTS-EXAMPLES](LIVE-OBJECTS-EXAMPLES.md) ·
[LEGACY-MIGRATION](../LEGACY-MIGRATION.md) (engulfment applied to a
legacy app: containerize it with its genome intact, then absorb what it knows)
