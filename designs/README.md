# Designs

Design documents for MOOLLM: ideas, research notes, essays, letters and write-ups of
development sessions. Many of them came before the code or skill that now does the job, so for
how things work today, read the skill in [skills/](../skills/) or the [kernel/](../kernel/); read
these for the reasons behind them.

---

## Where this folder sits

```
moollm/
├── README.md           ← Start here
├── PROTOCOLS.yml       ← Index of named protocols
├── kernel/             ← Core rules the model always loads
├── skills/             ← Skills
├── schemas/            ← Data formats
└── designs/            ← This folder
    ├── README.md       ← This file
    └── *.md, *.txt     ← Design documents and notes
```

---

## 📚 Document index

### EVAL game designs

The **[eval/](./eval/)** folder has designs for a family of games in which the main mechanic is
judging and being judged, where The Sims and SimCity are built on needs and resources. "EVAL"
refers to `eval()`, the function that runs code; in MOOLLM the model plays that role.

| Document | Description |
|----------|-------------|
| [eval/README.md](./eval/README.md) | Index of the EVAL documents |
| [eval/EVAL-INCARNATE-PHILOSOPHY.md](./eval/EVAL-INCARNATE-PHILOSOPHY.md) | The idea behind the games: what something means depends on how it is judged |
| [eval/EVAL-BRAND-FAMILY.md](./eval/EVAL-BRAND-FAMILY.md) | The list of planned EVAL titles |
| [eval/THE-EVALS-DESIGN.md](./eval/THE-EVALS-DESIGN.md) | The Evals: a social simulation like The Sims, driven by judgment instead of needs |
| [eval/EVALEYE-DESIGN.md](./eval/EVALEYE-DESIGN.md) | EvalEye: a game about attention, where whatever is seen gets evaluated |
| [eval/EVALSELF-DESIGN.md](./eval/EVALSELF-DESIGN.md) | EVALSelf: a game for modeling how you judge yourself |
| [eval/EVALCITY-DESIGN.md](./eval/EVALCITY-DESIGN.md) | EvalCity: a city simulation where the metrics the city chooses shape what it becomes |
| [eval/SCATS-DESIGN.md](./eval/SCATS-DESIGN.md) | "Scats": short commented YAML snippets with emoji that express a social gesture or mood |
| [eval/EVAL-WORMS.md](./eval/EVAL-WORMS.md) | Bots that read material and write up an interpretation with their bias stated, where a web crawler would only index it |
| [eval/EVAL-FACTIONS.md](./eval/EVAL-FACTIONS.md) | Groups in the game world with their own views, which act as opponents |
| [eval/EVAL-ARTIFACTS.md](./eval/EVAL-ARTIFACTS.md) | Things a simulation leaves for players to read and edit: a diary, a wish book, a hope chest and others |
| [eval/EMOJI-ANCHORS.md](./eval/EMOJI-ANCHORS.md) | An outline format in which an emoji at the start of a line marks what kind of item it is |
| [eval/EVAL-DOM-SPEC.md](./eval/EVAL-DOM-SPEC.md) | A document object model for MOOLLM's YAML files, and the few keywords it reserves |
| [eval/EVAL-VS-SIM.md](./eval/EVAL-VS-SIM.md) | How an EVAL game differs from a SIM game |
| [eval/EVAL-TAXONOMY.md](./eval/EVAL-TAXONOMY.md) | A classification of who acts in these games, how much control each has, and how each talks |
| [eval/CHURCH-OF-THE-EVAL-GENIUS.md](./eval/CHURCH-OF-THE-EVAL-GENIUS.md) | A parody religion for the EVAL world, modeled on the [Church of the SubGenius](https://en.wikipedia.org/wiki/Church_of_the_SubGenius) |

---

### Gas Town, for comparison

The **[gastown/](./gastown/)** folder compares MOOLLM with Steve Yegge's Gas Town, a system for
running many coding agents at once. Gas Town makes the opposite choice on most questions, so
comparing the two helps explain MOOLLM's choices.

| Document | Description |
|----------|-------------|
| [gastown/README.md](./gastown/README.md) | **Start here.** What is in the folder and why |
| [gastown/GASTOWN-VS-MOOLLM-ANALYSIS.md](./gastown/GASTOWN-VS-MOOLLM-ANALYSIS.md) | Six differences in approach, what Gas Town gets right, and what its code shows |
| [gastown/YEGGE-ARC-ANALYSIS.md](./gastown/YEGGE-ARC-ANALYSIS.md) | Steve Yegge's best-known blog posts, Gas Town, and its $GAS token |
| [gastown/CONSTRUCTIONIST-TERMINOLOGY.md](./gastown/CONSTRUCTIONIST-TERMINOLOGY.md) | Which words to use for task, action, goal, workflow and owner |
| [gastown/TASK-ORCHESTRATION.yml](./gastown/TASK-ORCHESTRATION.yml) | How tasks are passed between existing skills (postal, action-queue, return-stack, data-flow) |
| [gastown/TASKS-2026-01.md](./gastown/TASKS-2026-01.md) | The January 2026 task list, kept as an example of the task ledger format |
| [SPEED-OF-LIGHT-VS-CARRIER-PIGEON.md](./SPEED-OF-LIGHT-VS-CARRIER-PIGEON.md) | Running many characters inside one model call, compared with passing messages between separate calls |

The vocabulary is implemented in [skills/task](../skills/task/) and [skills/workflow](../skills/workflow/).

---

### Factorio and tech trees

| Document | Description |
|----------|-------------|
| [FACTORIO-MOOLLM-DESIGN.md](./FACTORIO-MOOLLM-DESIGN.md) | Uses the vocabulary of [Factorio](https://en.wikipedia.org/wiki/Factorio), a factory-building game (belts, inserters, assemblers, logistics networks, backpressure), to describe data flowing between MOOLLM rooms, MOOCO pipelines and Leela's video analytics system. Language models have read a great deal about Factorio, so its terms carry a lot of meaning |
| [TECH-TREE.md](./TECH-TREE.md) | One mechanism for everything a player unlocks. A game's tech tree is really a dependency graph, like a runbook's. Each node is a temporary effect that turns on when its prerequisites are met, instead of after a timer; tech, spells, abilities and runbook steps are all the same kind of node, and unlocking one adds its card to the actions on offer. Which nodes are available is computed from the conditions, not stored |

---

### Snap!, cellular automata, and teaching without a manual

| Document | Description |
|----------|-------------|
| [snap/](./snap/) | Snap!, Brian Harvey and Jens Mönig's block-based language, in which procedures, lists and continuations can be passed around like any other value; the Y combinator built from blocks; Morphic.js, its user interface library; a transcript of the SnapCon 2025 address; and Snap! connected to a running city simulator |
| [cellular-automata/](./cellular-automata/) | Cellular automata and the CAM6 machine: combining rules, lookup tables for rules, update order as a choice, speeding up rules by partial evaluation, measuring where one pattern of behavior turns into another, and routing across a grid that can grow without limit |
| [teaching-complicated-systems-without-a-manual.md](./teaching-complicated-systems-without-a-manual.md) | An essay answering a question about how to teach a complicated system without a manual: hint at things instead of simulating them, keep complexity at the right level, let objects show what they can do, and put several toys in one box, with the reading from Papert, Kay, McCloud, Norman and Bogost behind each point |
| [kaleida-scriptx-dreamscape-multimedia-lisp-machine.md](./kaleida-scriptx-dreamscape-multimedia-lisp-machine.md) | ScriptX, Kaleida Labs' object-oriented multimedia language, and DreamScape, Don Hopkins's 1995 demo built on it: live objects, media that plays over time, and an early case of the [sparse shadow tree](./korz/korz-prime/sparse-shadow-trees.md) pattern |

### Korz and Korz′

The **[korz/](./korz/)** folder is about Korz, a programming language by David Ungar, Harold
Ossher and Doug Kimelman (presented at Onward! 2014). Smalltalk has classes and objects; Self,
Ungar's earlier language, dropped classes; Korz also drops the idea that every value belongs to
one object. A value can depend on several things at once (which object, which user, which
situation), and a lookup matches against all of them. **Korz′** (Korz-Prime) is a design for
Korz with a language model as one of its interpreters, related to Korz as MOOLLM is related to
Self.

| Document | Description |
|----------|-------------|
| [korz/README.md](./korz/README.md) | **Start here.** What Korz is, the papers, and how Korz′ relates to it |
| [korz/deconstruct-oriented-programming.md](./korz/deconstruct-oriented-programming.md) | Removing classes and then objects from a language, explained by applying Chip Morningstar's "How to Deconstruct Almost Anything" to object-oriented programming |
| [korz/case-zork.md](./korz/case-zork.md) | Zork and Adventure read as Korz programs: their command handling already decides what to do from several things at once |
| [korz/case-cellular-automata.md](./korz/case-cellular-automata.md) | Cellular automata as the simplest case of Korz, where everything is fixed and a rule becomes a lookup table; includes Margolus neighborhoods and compiling rules for the GPU |
| [korz/korz-notes.md](./korz/korz-notes.md) · [korz/ask-david.md](./korz/ask-david.md) | Notes on the papers, and a list of open questions for David Ungar |
| [korz/korz-prime/](./korz/korz-prime/) | **Korz′.** One language with two interpreters: a strict one, where a lookup must match exactly and an ambiguous match is an error, and a language model, which can match by meaning, follow conditions written in prose, and make up an answer when nothing matches. A model's answer can be turned into strict code, and strict code can hand a case back to the model |
| [korz/korz-prime/llm-evals.md](./korz/korz-prime/llm-evals.md) | Tests of whether a model can work as a Korz interpreter, step by step: running plain Korz, doing the things only a model can do, and running The Sims' advertisement system on top |
| [korz/sources/](./korz/sources/) | Notes on the Korz paper and how it maps to MOOLLM, notes on the Lang.NEXT talk, and the email that started this work |

[revolutionary-chess/AGENCY.md](./revolutionary-chess/AGENCY.md) uses Korz: there, the pie menu
you get when you click a piece depends on who is asking.

### Revolutionary Chess

The **[revolutionary-chess/](./revolutionary-chess/)** folder describes Don Hopkins's chess
variant. Checkmate doesn't end the game: the game goes on, and the moves of captured noble
pieces go into a shared pool that only pawns (and pieces that have joined them) can use.

| Document | Description |
|----------|-------------|
| [revolutionary-chess/README.md](./revolutionary-chess/README.md) | **Start here.** The design: one rule (pieces inherit moves from below, never from above), capture as gaining rights, move sets as data shared by delegation, a record of political changes that only grows, the modes and phases, and keeping the game separate from any simulation of its players |
| [revolutionary-chess/AGENCY.md](./revolutionary-chess/AGENCY.md) | Work in progress: menus whose contents depend on who is asking, clicking a square to see which pieces can reach it, long-term goals that get easier as the shared pool grows, a clock you can click, and the triggers by which a piece stops belonging to either player |
| [revolutionary-chess/RULES.md](./revolutionary-chess/RULES.md) | The rules: setup, what happens instead of the game ending, how pawns gain moves, capture rules in each mode, the noble pieces' three options, how the game ends, and optional variants |
| [revolutionary-chess/BRINGING-IT-HOME.md](./revolutionary-chess/BRINGING-IT-HOME.md) | What the game is a model of: making new discoveries is half the work, and bringing them back where others can use them is the other half. With Jens Mönig's perceptron in Snap! 11 as an example of advanced ideas made usable by children |

---

### Migrating old systems

| Document | Description |
|----------|-------------|
| [LEGACY-MIGRATION.md](./LEGACY-MIGRATION.md) | How to migrate a decades-old application: first get it running as it is, because a running copy is the only reliable description of what it does, then redesign. Give each database table one owner; remove code before rewriting it (delete it, stub it, or keep the decision and drop the part that acts on it); tell content from state by asking which version a backup should restore; and use GitHub as the content management system |

---

### Object system

The **[object-system/](./object-system/)** folder describes MOOLLM's object model, which works
like the Self language: no classes, and new objects are made by copying existing ones.

| Document | Description |
|----------|-------------|
| [object-system/README.md](./object-system/README.md) | Index, with a line on each influence and links to the matching skills and kernel files |
| [object-system/SELF-AND-MOOLLM.md](./object-system/SELF-AND-MOOLLM.md) | Directories as objects in the style of Self; related systems (Flavors, CLOS, NeWS, HyperLook); Drescher's schemas as used at Leela; and the extensions to Anthropic's skill format |
| [object-system/LATENT-SPACE-INHERITANCE.md](./object-system/LATENT-SPACE-INHERITANCE.md) | Letting an object list, as a parent, the name of something the model already knows (a famous character, a protocol), and what that does and doesn't guarantee compared with a parent file |
| [object-system/YOUTRACKDB-VS-MOOLLM.md](./object-system/YOUTRACKDB-VS-MOOLLM.md) | A comparison with JetBrains' YouTrackDB, an object-oriented graph database with classes |
| [korz/](./korz/) | Korz and Korz′; see the Korz section above |
| [object-system/LIVE-OBJECTS-EXAMPLES.md](./object-system/LIVE-OBJECTS-EXAMPLES.md) | Where the object system can be seen running: Soul City and MicropolisCore, and adventure-4 |
| [object-system/HUMANSPLAINING.md](./object-system/HUMANSPLAINING.md) | A mistake to avoid: spending tokens telling a model what it already knows |
| [LATENT-SPACE-REPUTATION.md](./LATENT-SPACE-REPUTATION.md) | What a model "knows" about a person comes from what was written about them, and the person can't opt out. Based on Gwern Branwen's November 2024 interview with Dwarkesh Patel, with the Kevin Roose and Bing "Sydney" case as an example; why this repository archives primary sources with their provenance |
| [object-system/DUBLIN-CORE-AND-THE-ADVENTURE-COMPILER.md](./object-system/DUBLIN-CORE-AND-THE-ADVENTURE-COMPILER.md) | A small strict vocabulary that programs can run, with richer descriptions layered on top for the model, as the Dublin Core metadata standard does; the adventure compiler is the main example |
| [object-system/ANNOTATED-BIBLIOGRAPHY.md](./object-system/ANNOTATED-BIBLIOGRAPHY.md) | A prose note on each YAML file the object-system documents cite |
| [INTERFACE-FILES-AND-TICKS.md](./INTERFACE-FILES-AND-TICKS.md) | How a folder says what it is (as COM interfaces do: `CHARACTER.yml` attaches the character skill to a folder), how scripts find such folders, the generated index of summaries, how a world advances one step at a time (double buffering, mailboxes, one commit per step), and linters that report to the model in the format editors use for errors |

---

### MOOCO, the MOO Custom Orchestrator

MOOCO is a separate program, not yet published, for running MOOLLM worlds with direct control
over what goes into the model's context.

| Document | Description |
|----------|-------------|
| [MOOCO-MANIFESTO.md](./MOOCO-MANIFESTO.md) | **Start here.** What MOOCO is for, and a map of the other MOOCO documents |
| [PROTOTYPE-FRAGMENT-CONFIG.md](./PROTOTYPE-FRAGMENT-CONFIG.md) | Configuration built from small fragments that inherit from each other, as Self objects do, merged and written out to git |
| [GARNET-AMULET-PROTOTYPE-SYSTEM.md](./GARNET-AMULET-PROTOTYPE-SYSTEM.md) | Garnet and Amulet, Brad Myers's user interface systems at CMU, which Don Hopkins worked on: copying a composite object copies its parts, and constraints keep values in step |
| [SELF-ISH-INFLUENCES.md](./SELF-ISH-INFLUENCES.md) | What MOOLLM takes from Self, Lisp, Smalltalk, MOO and actor systems; a companion to the Garnet document |
| [MORPHIC-LINEAGE.md](./MORPHIC-LINEAGE.md) | Morphic, the user interface framework first written for Self, and every system that reused or rebuilt it: Squeak, Croquet, Cuis, Lively Kernel, morphic.js and Snap!, GP and MicroBlocks, and Lisp attempts. What survives each rewrite and what gets lost |
| [MOOCO-MOO-VM.md](./MOOCO-MOO-VM.md) | How MOOCO runs worlds, using the moo skill (which exists today) to fetch files by address |
| [MOOCO-MOO-CUSTOM-ORCHESTRATOR.md](./MOOCO-MOO-CUSTOM-ORCHESTRATOR.md) | The protocol: the model reads the world the way a browser reads the web, with GET and INVOKE requests |
| [MOOFS-DESIGN.md](./MOOFS-DESIGN.md) | A layered file system: several git repositories stacked at one path, local changes on top, and skills mounted into folders |
| [MOOCO-PACKAGES.md](./MOOCO-PACKAGES.md) | A sketch of the `@moollm/*` npm packages and a PostgreSQL schema |

---

### Ongoingness: keeping a model's work continuous

The **[ongoingness/](./ongoingness/)** folder starts from a November 2023 conversation in which Bob
Kerns questioned ChatGPT about sentience, and Don Hopkins's 2026 continuation of it, with
corrections from Henry Minsky on K-lines and on Gary Drescher's account of curiosity. Its
starting claim is that what current models lack is less intelligence than ongoingness: work that
continues between responses instead of stopping after each one.

| Document | Description |
|----------|-------------|
| [ongoingness/README.md](./ongoingness/README.md) | **Start here.** The conversation in its three stages, the terms it introduced, and credits |
| [ongoingness/CONVERSATION.md](./ongoingness/CONVERSATION.md) | The conversation itself, edited: Bob Kerns on HAL 9000 and curiosity, the question of a model running continuously, and the review of the NeLLM proposal, quoted exactly |
| [ongoingness/ONGOINGNESS.md](./ongoingness/ONGOINGNESS.md) | Three kinds of continuity that get confused (of computation, of memory, of experience); four things curiosity needs; a model that answers once and stops, compared with a process that keeps running |
| [ongoingness/SERIALIZATION-LOSS.md](./ongoingness/SERIALIZATION-LOSS.md) | The claim that can be tested: when parts of one mind pass their working state to each other as chat messages, information is lost. Proposes a benchmark with seven conditions |
| [ongoingness/KLINE-STATE-OF-MIND.md](./ongoingness/KLINE-STATE-OF-MIND.md) | Henry Minsky's correction: a K-line brings back the whole state of mind you were in when you made it, not just documents on a topic. Includes a ten-question test of how well a saved state comes back |
| [ongoingness/CURIOSITY-SCHEMA-LINEAGE.md](./ongoingness/CURIOSITY-SCHEMA-LINEAGE.md) | From Piaget to Papert, Minsky, Drescher and Leela AI; three ways a model's symbols can be tied to the world; humor as fixing a misread situation |
| [ongoingness/KLINE-CONTEXT-CACHE.md](./ongoingness/KLINE-CONTEXT-CACHE.md) | Loading material into context based on what the model is attending to, and loading it ahead of need; both are already designed in MOOCO |
| [ongoingness/MOOCO-KERNEL-IN-WAITING.md](./ongoingness/MOOCO-KERNEL-IN-WAITING.md) | The orchestrator the conversation assumes, matched claim by claim to MOOCO's designs |
| [ongoingness/SKILL-ROADMAP.md](./ongoingness/SKILL-ROADMAP.md) | Skills to build, in priority order, 12 claims not to make, 15 design rules, and 5 phases of development |

---

### Core framework documents

| Document | Description |
|----------|-------------|
| [eval/EVAL-INCARNATE-FRAMEWORK.md](./eval/EVAL-INCARNATE-FRAMEWORK.md) | **The main design document.** How skills work as programs the model runs, the idea that the same text can be code, data or a picture depending on how it is read, and the people and systems MOOLLM borrows from |
| [MOOLLM-MANIFESTO.md](./MOOLLM-MANIFESTO.md) | The original statement of what MOOLLM is for |
| [MOOLLM-PROTOCOLS.md](./MOOLLM-PROTOCOLS.md) | The list of MOOLLM's protocols and conventions |
| [MEMGPT-ANALYSIS.md](./MEMGPT-ANALYSIS.md) | Notes on the MemGPT paper, which manages a model's context the way an operating system manages memory, compared with MOOLLM |
| [stanza-notes.md](./stanza-notes.md) | Notes on Patrick Li's essay "Stop Designing Languages. Write Libraries Instead" and on Hacker News discussions of language design |

### Building on Anthropic's skill format

MOOLLM skills are Anthropic Agent Skills with extra, optional parts, so any Anthropic skill
works in MOOLLM.

| Document | Description |
|----------|-------------|
| [anthropic-skill-extensions.md](./anthropic-skill-extensions.md) | **Start here.** What MOOLLM adds to Anthropic skills and why: about 13 optional front-matter fields, and structural additions (summaries at several lengths, inheritance, mounting, always-on skills, auditing) |
| [SKILL-PUBLISHING-POLICY.md](./SKILL-PUBLISHING-POLICY.md) | The required `SKILL.md` metadata, the rule that a published skill must make sense on its own, and the standard "Part of MOOLLM" note |
| [MOOAM.md](./MOOAM.md) | A permission model for skills and characters, using the terms of cloud identity and access management: principals, resources, permissions, grants |
| [anthropic-skill-upgrades.md](./anthropic-skill-upgrades.md) | What MOOLLM's extensions could add to each of Anthropic's own skills |
| [anthropic-import-plan.md](./anthropic-import-plan.md) | How to bring Anthropic's skills into MOOLLM |

### Prestoration: correcting a record and keeping the original

"Prestoration" (preservation plus restoration) means correcting a historical record to say what
its subject asked it to say, while keeping the original unchanged beside it and listing every
change in public.

| Document | Description |
|----------|-------------|
| [prestoration/README.md](./prestoration/README.md) | **Start here.** The case of Vanessa Freudenberg's SqueakJS paper: the byline corrected to her name, the original kept, and every change disclosed |
| [prestoration/case-study.md](./prestoration/case-study.md) | The full account: the search, the typesetting work, and the finding of her own 2021 request for the correction |
| [prestoration/alignment-and-forgery.md](./prestoration/alignment-and-forgery.md) | The ethics: when changing a document is forgery and when it is conservation, who has standing to ask, and a five-condition test |
| [prestoration/play-by-play.md](./prestoration/play-by-play.md) | Every command, error and dead end, in order |
| [prestoration/screenshots.md](./prestoration/screenshots.md) | Five screenshots of the agent's reasoning and shell work, with commentary |
| [prestoration/name-change-toolkit.md](./prestoration/name-change-toolkit.md) | The design for a free toolkit for anyone whose name has changed |
| [skills/change-name/](../skills/change-name/) | **The skill that came out of it**: a scan, discuss, edit, verify, publish procedure, a working PDF scanner, and a guide to correcting PDFs |
| [vanessa-freudenberg-philosophy.md](./vanessa-freudenberg-philosophy.md) | **A companion tribute.** Her views on targeting JavaScript instead of WebAssembly, on garbage collection, and on the line from Self to V8; links to the memorial edition, saved Hacker News threads and her notes on JIT compilers |

### The Sims and MOOLLM

**Index:**
| Document | Description |
|----------|-------------|
| [sims-design-index.md](./sims/sims-design-index.md) | **Start here.** Index of everything MOOLLM takes from The Sims |

**Design principles:**
| Document | Sims concept | Use in MOOLLM |
|----------|--------------|-------------------|
| [sims-maxis-requirements.md](./sims/sims-maxis-requirements.md) | A 1996 Maxis memo on what makes a "Sim" game | Core design principles |
| [sims-happy-friends-home.md](./sims/sims-happy-friends-home.md) | The 1996 "Project X" proposal that became The Sims | Its three main ideas, and plug-ins |
| [sims-find-best-action.md](./sims/sims-find-best-action.md) | Jamie Doornbos's algorithm for how a Sim picks its next action | Action queues and advertisements |

**Game systems:**
| Document | Covers |
|----------|--------|
| [sims-simantics-vm.md](./sims/sims-simantics-vm.md) | SimAntics, the language Sims objects are written in, and skills as programs |
| [sims-object-model.md](./sims/sims-object-model.md) | Objects and their properties, and the matching YAML files and `CARD.yml` |
| [sims-social-system.md](./sims/sims-social-system.md) | Relationships and groups, and the guest book and party skill |
| [sims-personality-motives.md](./sims/sims-personality-motives.md) | Needs and traits, and `CHARACTER.yml` |
| [sims-astrology.md](./sims/sims-astrology.md) | The zodiac signs in The Sims changed nothing in the code, yet testers thought they mattered: players fill in behavior themselves, which is the [simulator effect](../skills/simulator-effect/) |
| [sims-room-spatial.md](./sims/sims-room-spatial.md) | Rooms and finding a way between them, and `ROOM.yml` exits |
| [sims-time-events.md](./sims/sims-time-events.md) | Time, schedules and disasters, and the speed-of-light and economy skills |
| [sims-edith-editor.md](./sims/sims-edith-editor.md) | Edith, the Sims team's tool for changing objects while the game ran, and keeping all state in readable files |
| [sims-animation-visuals.md](./sims/sims-animation-visuals.md) | Animation and thought balloons, and describing them in prose |
| [sims-portable-objects.md](./sims/sims-portable-objects.md) | Carrying things and inventory, and files inside folders |
| [sims-services-economy.md](./sims/sims-services-economy.md) | Money, bills and disasters, and the economy skill |
| [sims-pie-menus.md](./sims/sims-pie-menus.md) | Pie menus and memory palaces, and navigating with `CARD.yml` |

**History:**
| Document | Covers |
|----------|--------|
| [sims-team-history.md](./sims/sims-team-history.md) | A timeline of Maxis and EA, team credits, how the game got its name, and the BBC documentary |
| [sims-inclusivity.md](./sims/sims-inclusivity.md) | Same-sex relationships and gender expression in The Sims over the years |
| [sims-tiny-life.md](./sims/sims-tiny-life.md) | Tiny Life, an indie pixel-art life simulation by one developer |

**SimCity and Micropolis:**
| Document | Covers |
|----------|--------|
| [simcity-multiplayer-micropolis.md](./sims/simcity-multiplayer-micropolis.md) | Multiplayer SimCity (SimCityNet), the One Laptop per Child version, the Sugar desktop, and "what if" branches of a city |

### Design arguments, and what is under them

| Document | Description |
|----------|-------------|
| [AXES-NOT-CAMPS.md](./AXES-NOT-CAMPS.md) | Five design arguments that people turn into teams: doing it right versus worse is better, neat versus scruffy, augmenting people versus automating them, direct manipulation versus software agents, and whether meaning lives in the language or the environment. Each is a real choice with costs, not a side to join. Includes why the "East Coast versus West Coast" story doesn't match the sources, the Shneiderman and Maes debate, and how The Sims combined both sides first |
| [NEURO-SYMBOLIC.md](./NEURO-SYMBOLIC.md) | Symbolic AI against neural networks: what the book *Perceptrons* actually proved, what the Cyc project taught, an honest answer to Sutton's "bitter lesson", and where this repository stands |
| [TELEOLOGY.md](./TELEOLOGY.md) | What people mean by "purpose" when they talk about minds and machines. Three questions: who is it that wants something (philosophy of mind), how does a system pursue a goal it was given (cybernetics, *Society of Mind*), and is the goal in the creature or in its surroundings (affordances, The Sims' advertisements). Which of these apply to language models and to this project. A reply to a comment on an Alan Kay Quora answer |
| [PROSTHETICS.md](./PROSTHETICS.md) | What these projects have in common. Each is a tool for something people do badly on their own: moollm for arguing with yourself, WillWrightShowForFood for remembering other people's contributions, webtop for keeping track of reading, MicropolisCore for doubting a simulation, and GitHub for keeping a group of peers. Lists the commercial product each competes with, the question to ask of any such tool (whose goal does it serve?), four tests and the limits |
| [COPYING-CREDIT-AND-LEARNING.md](./COPYING-CREDIT-AND-LEARNING.md) | On the ChatGPT clone of the indie racer SPGP, December 2026: copying versus influence, credit, using AI well versus a one-shot clone, the good points people made in the Facebook discussion with sources, an appeal to the developer to keep going, and learning to code with AI in the tradition of Papert, Minsky, Kay and One Laptop per Child |
| [BET-ON-THE-MODEL.md](./BET-ON-THE-MODEL.md) | Is it right to count on models getting better? What a better model doesn't replace (rules, guarantees, the world itself) and what it does (built-in knowledge, step-by-step procedure); MOOCO as a foundation rather than a harness; what VS Code with Copilot and Claude Code each need from these repositories |
| [RULES-INJECTION-CONUNDRUM.md](./RULES-INJECTION-CONUNDRUM.md) | Coding agents add instruction files to every prompt without saying which or what they cost; the traps in other people's repositories, and why skills work better than rules files |
| [NOISY-CHANNEL.md](./NOISY-CHANNEL.md) | Alan Kay, speaking over Zoom about Shannon's theorem on noisy channels, while an audio feedback loop garbled what he said. Sorts the nine ways a message got distorted into noise, guesses that fill gaps, and deliberate filtering, and notes that only noise can be fixed by repairing the channel |
| [DRIVE-THE-AUTOCOMPLETE.md](./DRIVE-THE-AUTOCOMPLETE.md) | A design for writing with a language model by steering it directly instead of chatting with it: Spaceship's knobs and pinned words, Dasher-style steering at every level, select-then-say commands after the "Put-That-There" demo, a clipboard kept in git, and Shneiderman's four principles. A short introduction to [Link Pumps](./webtop/LINK-PUMPS.md) |
| [DASHER.md](./DASHER.md) | David MacKay's Dasher, a way to write by steering through boxes sized by a language model's predictions, usable with any muscle and in any language; Ada Majorek's Dasher 5, the 2026 Dasher Project, and what large language models change. A serious companion to Palm's essay *One Monkey, Infinite Typewriters* |

### Project history

| Document | Description |
|----------|-------------|
| [don-hopkins-projects.md](./don-hopkins-projects.md) | Don Hopkins's earlier projects and what MOOLLM takes from each: NeWS, the PSIBER Space Deck, HyperTIES, SimCity, the iLoci memory palace |

### Session write-ups

Write-ups of development sessions and the features they added, in the form of pull request
descriptions:

| Document | What it covers |
|----------|-------------------|
| [PR-COMPLETE-DON-ADVENTURE-RUN-1.md](./pr/PR-COMPLETE-DON-ADVENTURE-RUN-1.md) | One full session of 74 commits, from framework changes to playing the adventure |
| [PR-PALM-INCARNATION-SPEED-OF-LIGHT.md](./pr/PR-PALM-INCARNATION-SPEED-OF-LIGHT.md) | How Palm the monkey was created and wrote their own character file |
| [PR-PALM-ESSAYS-VERIFIED.md](./pr/PR-PALM-ESSAYS-VERIFIED.md) | Checking the sources in Palm's essays |
| [PR-PALM-HOUSEWARMING.md](./pr/PR-PALM-HOUSEWARMING.md) | Furniture and gifts for Palm's nook |
| [PR-INFINITE-TYPEWRITERS-DASHER.md](./pr/PR-INFINITE-TYPEWRITERS-DASHER.md) | The Infinite Typewriters, a gift to Palm, and their connection to Dasher |
| [PR-TRIBUTE-FRAMING-ETHICS.md](./pr/PR-TRIBUTE-FRAMING-ETHICS.md) | Presenting characters based on real people as tributes, in three steps |
| [PR-PUB-STAGE-MENUS-PERSONAS.md](./pr/PR-PUB-STAGE-MENUS-PERSONAS.md) | Reorganizing the pub, and adding the stage, menus and personas |
| [PR-MESSAGE-PIE-TABLE-DEBATES.md](./pr/PR-MESSAGE-PIE-TABLE-DEBATES.md) | Debates at the pie table |
| [PR-MESSAGE-MANY-VOICES.md](./pr/PR-MESSAGE-MANY-VOICES.md) | Characters speaking in many voices, and moving prototypes to `SKILL.md` |
| [PR-MIDNIGHT-PROWL-SPEED-OF-LIGHT.md](./pr/PR-MIDNIGHT-PROWL-SPEED-OF-LIGHT.md) | The cats' midnight prowl, many characters in one model call |
| [PR-BISCUIT-DOG-REVOLUTION.md](./pr/PR-BISCUIT-DOG-REVOLUTION.md) | Biscuit the dog and the dog skill |
| [PR-EMPATHIC-SUITE-SPEED-OF-LIGHT.md](./pr/PR-EMPATHIC-SUITE-SPEED-OF-LIGHT.md) | The empathic skills, which let the model interpret intent instead of parsing exactly |
| [PR-GODFAMILY-COMPLETE.md](./pr/PR-GODFAMILY-COMPLETE.md) | A story session in which two cats make Palm godparent to their kittens |
| [PR-SKILL-ANATOMY-COMPLETE.md](./pr/PR-SKILL-ANATOMY-COMPLETE.md) | Making `CARD.yml` a required file in every skill |
| [PR-SKILL-META-SKILL-UPGRADE.md](./pr/PR-SKILL-META-SKILL-UPGRADE.md) | Changes to the skill that defines skills |
| [PR-CHARACTER-CATALOG-EXPANSION.md](./pr/PR-CHARACTER-CATALOG-EXPANSION.md) | More characters in the catalog |
| [PR-ADVENTURE-COMPILER-VISION.md](./pr/PR-ADVENTURE-COMPILER-VISION.md) | The plan to compile an adventure into a game that runs in a browser |

### Letters and correspondence

| Document | Description |
|----------|-------------|
| [kilroy-ideas.md](./kilroy-ideas.md) | Ideas from a conversation with Chuck Shotton about Kilroy, his decentralized agent project |
| [chuck-shotton-chat.txt](./raw-chats/chuck-shotton-chat.txt) | The raw transcript of that conversation |
| [mike-gallaher-ideas.md](./mike-gallaher-ideas.md) | Ideas from correspondence with Mike Gallaher |
| [letter-to-scott-adams.md](./email/letter-to-scott-adams.md) | A letter to Scott Adams, founder of Adventure International and author of early text adventures |
| [DIGITAL-TOPOLOGY-REPLY.md](./DIGITAL-TOPOLOGY-REPLY.md) | A reply to Orion Reed's essay on files, who controls them, and power: Will Wright's 1996 wish for portable game data, Soul City, moollm and the Machine Room |
| [APPLICATION-AS-FILE.md](./APPLICATION-AS-FILE.md) | What happens to lock-in when the program is kept in the same repository as its data, and what git still doesn't solve |
| [sims/sims-who-owns-the-families.md](./sims/sims-who-owns-the-families.md) | The Sims and portable data: what Will Wright asked for in 1996, what shipped, and who holds the files now |
| [sunny-street-outreach.md](./email/sunny-street-outreach.md) | A reading list for Sungman Cho of Sunny Street: readable simulations, pie menus, git and GitHub, and learning by building |

### Constitution notes

| Document | Description |
|----------|-------------|
| [constitution-design-summary.md](./constitution-design-summary.md) | A summary of a ChatGPT conversation about building an orchestrator around a model, the source of MOOLLM's constitution |
| [constitution-design.txt](./raw-chats/constitution-design.txt) | Raw notes from that conversation |
| [moollm-design.txt](./raw-chats/moollm-design.txt) | The original design scratchpad |

---

## What is in this folder

- **Drafts** of ideas before they became skills or kernel rules
- **Chat transcripts** with useful ideas in them
- **Design explorations** that shaped the system
- **Background** on where ideas came from
- **Session write-ups**

These are working documents, not polished documentation.

---

## From design to skill

MOOLLM's method is play, learn, lift: try something by hand, notice the pattern, then turn it
into something reusable.

```
PLAY (designs/)
  ↓
LEARN (find the pattern)
  ↓
LIFT (write it into kernel/ or skills/)
```

The finished versions are in [kernel/](../kernel/) and [skills/](../skills/).

When you find something useful here:

1. **Leave the original in place.**
2. **Work out the core idea.**
3. **Add it to the right place** in kernel/ or skills/.
4. **Link back** to the design it came from.

The [PRESERVE-JOURNEY](../PROTOCOLS.yml) protocol asks for this: keep the record of how a
solution was reached.

---

## Where ideas went

| From | Became |
|------|--------|
| MOOLLM-MANIFESTO.md | Symbols in [PROTOCOLS.yml](../PROTOCOLS.yml) |
| kilroy-ideas.md | The [ITS-ABOUT-TIME](../PROTOCOLS.yml) and [PLAY-LEARN-LIFT](../PROTOCOLS.yml) protocols |
| constitution-design | [kernel/constitution-core.md](../kernel/constitution-core.md) |
| sims-* documents | The [sims-design-index.md](./sims/sims-design-index.md) index |
| PR-* documents | Session logs and feature notes |

---

## Reading order

**New to MOOLLM:**
1. [EVAL-INCARNATE-FRAMEWORK.md](./eval/EVAL-INCARNATE-FRAMEWORK.md): the main design document
2. [sims-design-index.md](./sims/sims-design-index.md): what MOOLLM takes from The Sims
3. [don-hopkins-projects.md](./don-hopkins-projects.md): earlier projects

**The Sims:**
1. [sims-maxis-requirements.md](./sims/sims-maxis-requirements.md): design principles
2. [sims-happy-friends-home.md](./sims/sims-happy-friends-home.md): the original proposal
3. [sims-team-history.md](./sims/sims-team-history.md): the team and timeline

**Session write-ups:**
1. [PR-COMPLETE-DON-ADVENTURE-RUN-1.md](./pr/PR-COMPLETE-DON-ADVENTURE-RUN-1.md): one full session
2. [PR-PALM-INCARNATION-SPEED-OF-LIGHT.md](./pr/PR-PALM-INCARNATION-SPEED-OF-LIGHT.md): creating a character
3. [PR-TRIBUTE-FRAMING-ETHICS.md](./pr/PR-TRIBUTE-FRAMING-ETHICS.md): presenting real people ethically

---

## How designs relate to the rest

```mermaid
graph LR
    D[designs/] -->|becomes| K[kernel/]
    D -->|becomes| S[skills/]
    D -->|shapes| SC[schemas/]

    PLAY[🎮 PLAY] -->|happens in| D
    LEARN[📚 LEARN] -->|goes into| K
    LIFT[🚀 LIFT] -->|goes into| S
```

---

## Navigation

| Direction | Destination |
|-----------|-------------|
| ⬆️ Up | [Project root](../) |
| 📖 Quick | [QUICKSTART.md](../QUICKSTART.md) |
| 🔧 Sibling | [kernel/](../kernel/): core rules |
| 🎭 Sibling | [skills/](../skills/): skills |
| 📐 Sibling | [schemas/](../schemas/): data formats |
| 📋 Symbols | [PROTOCOLS.yml](../PROTOCOLS.yml): index of named protocols |
| 🎮 Examples | [examples/](../examples/): example worlds |
