# Designs

> *Raw source material and historical archives.*

Where ideas are born before they crystallize.

> [!NOTE]
> **This is the PLAY archive.** Raw material that crystallized into kernel and skills. Read for context, not for current specs.

---

## 🗺️ You Are Here

```
moollm/
├── README.md           ← Project entrance
├── PROTOCOLS.yml       ← Symbol index
├── kernel/             ← Core protocols (refined)
├── skills/             ← Userland protocols (refined)
├── schemas/            ← Data formats (refined)
└── designs/            ← YOU ARE HERE (the archives)
    ├── README.md       ← This file
    └── *.md, *.txt     ← Raw material
```

---

## 📚 Document Index

### EVAL Design Documents (NEW)

The **[eval/](./eval/)** subdirectory contains design documents for the EVAL game genre and philosophy:

| Document | Description |
|----------|-------------|
| [eval/README.md](./eval/README.md) | Index to all EVAL documents |
| [eval/EVAL-INCARNATE-PHILOSOPHY.md](./eval/EVAL-INCARNATE-PHILOSOPHY.md) | Core philosophy: meaning arises through judgment |
| [eval/EVAL-BRAND-FAMILY.md](./eval/EVAL-BRAND-FAMILY.md) | Full catalog of EVAL titles |
| [eval/THE-EVALS-DESIGN.md](./eval/THE-EVALS-DESIGN.md) | Social simulation (The Evals) |
| [eval/EVALEYE-DESIGN.md](./eval/EVALEYE-DESIGN.md) | Attention interface (EvalEye) |
| [eval/EVALSELF-DESIGN.md](./eval/EVALSELF-DESIGN.md) | Inner life (EVALSelf) |
| [eval/EVALCITY-DESIGN.md](./eval/EVALCITY-DESIGN.md) | Civic simulation (EvalCity) |
| [eval/SCATS-DESIGN.md](./eval/SCATS-DESIGN.md) | Emoji-rich YAML Jazz expressions |
| [eval/EVAL-WORMS.md](./eval/EVAL-WORMS.md) | Two-ended interpretive bots |
| [eval/EVAL-FACTIONS.md](./eval/EVAL-FACTIONS.md) | In-world ideological actors |
| [eval/EVAL-ARTIFACTS.md](./eval/EVAL-ARTIFACTS.md) | Diary, Wish Book, Hope Chest, etc. |
| [eval/EMOJI-ANCHORS.md](./eval/EMOJI-ANCHORS.md) | Outline syntax with emoji |
| [eval/EVAL-DOM-SPEC.md](./eval/EVAL-DOM-SPEC.md) | MOOLLM DOM, reserved keywords |
| [eval/EVAL-VS-SIM.md](./eval/EVAL-VS-SIM.md) | How EVAL differs from SIM |
| [eval/EVAL-TAXONOMY.md](./eval/EVAL-TAXONOMY.md) | Entity types, autonomy levels, dialects, code-switching |
| [eval/CHURCH-OF-THE-EVAL-GENIUS.md](./eval/CHURCH-OF-THE-EVAL-GENIUS.md) | The official EVAL religion (SubGenius parody/tribute) |

> *"EVAL is the next game genre designing token since SIM — now with LLMs we can EVALuate instead of SIMply SIMulating."*

---

### Gas Town, as a foil

The **[gastown/](./gastown/)** subdirectory compares Steve Yegge's Gas Town with MOOLLM. Gas Town is the opposite design on almost every axis, which makes it useful for explaining why MOOLLM is the way it is.

| Document | Description |
|----------|-------------|
| [gastown/README.md](./gastown/README.md) | **Start here.** What's in the directory and why |
| [gastown/GASTOWN-VS-MOOLLM-ANALYSIS.md](./gastown/GASTOWN-VS-MOOLLM-ANALYSIS.md) | Six philosophical differences, what Gas Town gets right, what the code shows |
| [gastown/YEGGE-ARC-ANALYSIS.md](./gastown/YEGGE-ARC-ANALYSIS.md) | The Yegge posts worth reading, Gas Town, and the $GAS episode |
| [gastown/CONSTRUCTIONIST-TERMINOLOGY.md](./gastown/CONSTRUCTIONIST-TERMINOLOGY.md) | The settled vocabulary: task, action, goal, workflow, owner |
| [gastown/TASK-ORCHESTRATION.yml](./gastown/TASK-ORCHESTRATION.yml) | How tasks ride postal, action-queue, return-stack, data-flow; derived views |
| [gastown/TASKS-2026-01.md](./gastown/TASKS-2026-01.md) | The January 2026 backlog, kept as a ledger-form record |
| [SPEED-OF-LIGHT-VS-CARRIER-PIGEON.md](./SPEED-OF-LIGHT-VS-CARRIER-PIGEON.md) | Why simulation in one context beats IPC between processes |

The vocabulary is implemented in [skills/task](../skills/task/) and [skills/workflow](../skills/workflow/).

---

### Factorio-Inspired Architecture

| Document | Description |
|----------|-------------|
| [FACTORIO-MOOLLM-DESIGN.md](./FACTORIO-MOOLLM-DESIGN.md) | **Factory automation as cognitive model.** Maps Factorio concepts (belts, inserters, assemblers, logistics networks, backpressure) to MOOLLM rooms, mooco dataflows, and Leela's real video analytics infrastructure |

> *"The factory must grow."* — Leverages Factorio's massive training data representation for richer LLM understanding of dataflow architecture.

| Document | Description |
|----------|-------------|
| [TECH-TREE.md](./TECH-TREE.md) | **One mechanism for everything you unlock.** A tech tree (really a DAG — same artifact as a runbook dependency graph, a scrum board, or a conspiracy board with red string) is a buff with a progress guard instead of a timer: tech, spells, abilities, modifiers and runbooks are one node type. Unlock = a card merge into the advertisement pool. The cauldron is the engine — its playbooks already ship the guard evaluators, so the frontier is computed, not tracked |

---

### Snap!, cellular automata, and teaching without a manual

Material that used to live in a private character repo and belongs here, because
it is general design work rather than anything about a particular person:

| Document | Description |
|----------|-------------|
| [snap/](./snap/) | Brian Harvey and Jens Mönig's Snap! — first-class procedures, lists and continuations in a language you drag; the Y combinator in blocks; Morphic.js; the SnapCon 2025 Karlström address transcript; and Snap! wired to a live city simulator |
| [cellular-automata/](./cellular-automata/) | The CAM6 lineage: rule composition, turn tables, iteration order as a plug-in, partial evaluation, reading the anneal boundary, and indefinitely scalable local routing |
| [teaching-complicated-systems-without-a-manual.md](./teaching-complicated-systems-without-a-manual.md) | Implication beats simulation; Goldilocks complexity; objects advertise and people scan; masking; multiple toys in one box — with the Papert, Kay, McCloud, Norman and Bogost reading behind each |
| [kaleida-scriptx-dreamscape-multimedia-lisp-machine.md](./kaleida-scriptx-dreamscape-multimedia-lisp-machine.md) | ScriptX and DreamScape: an object-oriented multimedia Lisp machine, live objects and time-based media, and the sparse-shadow-tree pattern it prefigures |

### Korz and Korz′

The **[korz/](./korz/)** subdirectory holds everything about Korz — David Ungar,
Harold Ossher and Doug Kimelman's subjective, context-oriented language (Onward!
2014), the third step of a subtraction that ran Smalltalk → Self → Korz: classes
go, then objects go, and what remains is a sea of slots dispatched against a
context of dimensions. **Korz′** is the LLM-age reading, in a subdirectory of its
own, standing to Korz as MOOLLM stands to Self:

| Document | Description |
|----------|-------------|
| [korz/README.md](./korz/README.md) | **Start here.** What Korz is, the papers, and the Self : MOOLLM :: Korz : Korz′ analogy |
| [korz/deconstruct-oriented-programming.md](./korz/deconstruct-oriented-programming.md) | Declassification and deobjectification; Oriented versus Disoriented Programming |
| [korz/case-zork.md](./korz/case-zork.md) | Zork and Adventure as shipped five-dimensional dispatch, 1979 |
| [korz/case-cellular-automata.md](./korz/case-cellular-automata.md) | Cellular automata as Korz at absolute zero: Margolus blocks, GPU crystallization |
| [korz/korz-notes.md](./korz/korz-notes.md) · [korz/ask-david.md](./korz/ask-david.md) | Working notes on the papers, and the open questions collected as an agenda |
| [korz/korz-prime/](./korz/korz-prime/) | **Korz′** — one semantics, two dispatchers: a strict tier (exact guards, ambiguity is an error) and a soft tier (the LLM — semantic matches, prose guards, improvisation from latent space), with crystallize/deoptimize between them. KORZ spells ZORK: Korz compiles, Zork improvises |
| [korz/korz-prime/llm-evals.md](./korz/korz-prime/llm-evals.md) | The evaluation ladder: can a model *be* a dispatcher, or only an improviser? Mechanical battery, anti-Korz control, latent inheritance, the advertisement economy |
| [korz/sources/](./korz/sources/) | The paper deep-dive and MOOLLM mapping, Lang.NEXT notes, and the email that started it |

Used in anger by [revolutionary-chess/AGENCY.md](./revolutionary-chess/AGENCY.md),
where a pie menu is a dispatch that takes the viewer as a context dimension.

### Revolutionary Chess

The **[revolutionary-chess/](./revolutionary-chess/)** subdirectory documents Don
Hopkins' chess variant in which checkmate is a change of subject rather than an
ending, and eliminated aristocrats' move-sets are deposited into a commons that
only commoners inherit:

| Document | Description |
|----------|-------------|
| [revolutionary-chess/README.md](./revolutionary-chess/README.md) | **Start here.** The design: one invariant (bottom-up inheritance), capture as enfranchisement, move-sets as data held by delegation, monotonic politics as an append-only ledger, the modes and phases, and the layering that keeps the game model independent of any simulation of the people playing it |
| [revolutionary-chess/AGENCY.md](./revolutionary-chess/AGENCY.md) | Work in progress: the pie menu as a Korz subjective dispatch with the viewer as a context dimension, clicking a square to ask which pieces can reach it, Civ-style standing goals whose routes shorten as the commons grows, the clock as a clickable object, and the workshop of triggers by which a piece stops being anyone's to move |
| [revolutionary-chess/RULES.md](./revolutionary-chess/RULES.md) | Normative spec: setup, the intercepted end condition, the pawn's additive widening, capture policy per mode, the aristocrats' three options, end conditions, and the opt-in variant axes |
| [revolutionary-chess/BRINGING-IT-HOME.md](./revolutionary-chess/BRINGING-IT-HOME.md) | What the game is a model of: the frontier is half the job and the return trip is the other half. Inheritance read as pedagogy, where the metaphor breaks, and Jens Mönig's Snap! 11 perceptron as the existence proof that the frontier can be brought home to children |

> *"When you see a checkmate, don't see an ending. See the first move of what comes next."*

---

### Migration & Legacy Systems

| Document | Description |
|----------|-------------|
| [LEGACY-MIGRATION.md](./LEGACY-MIGRATION.md) | **Resurrection, then reimagination.** Getting a decades-old app running is the only honest spec; the data contract is one owner per table; subtract before you rewrite (erase / stub / **decapitate** — keep the decision, drop the transport); the backup test for content vs state; flattened filenames are a directory tree in disguise, so let directories delegate Self-style with an inspectable chain; **GitHub is the CMS**, and teaching version control far and wide is the feature, not the tax |

> *"Restore last month's backup. Should this be last month's version, or today's?"* — the test for whether a thing is state or content.

---

### Object System (Self, latent-space inheritance)

The **[object-system/](./object-system/)** subdirectory documents MOOLLM's object model:

| Document | Description |
|----------|-------------|
| [object-system/README.md](./object-system/README.md) | Index, heritage one-liners, skill/kernel cross-references |
| [object-system/SELF-AND-MOOLLM.md](./object-system/SELF-AND-MOOLLM.md) | Self as OO RISC (via SOAR); Flavors/CLOS/MOP; Drescher→Leela schemas; NeWS/TNT/HyperLook/patent lineage; Anthropic skill extensions |
| [object-system/LATENT-SPACE-INHERITANCE.md](./object-system/LATENT-SPACE-INHERITANCE.md) | **Core discovery:** multiple inheritance from named concepts in training data — the LLM as universal resolver; inherit whole systems by name |
| [object-system/YOUTRACKDB-VS-MOOLLM.md](./object-system/YOUTRACKDB-VS-MOOLLM.md) | Case study: JetBrains' class-based OO graph DB, compared in order to inherit from it |
| [korz/](./korz/) | Korz and Korz′ — subjective, context-oriented dispatch; see the section below |
| [object-system/LIVE-OBJECTS-EXAMPLES.md](./object-system/LIVE-OBJECTS-EXAMPLES.md) | The system running: Soul City / MicropolisCore + adventure-4 |
| [object-system/HUMANSPLAINING.md](./object-system/HUMANSPLAINING.md) | The anti-pattern: wasting tokens telling an LLM what it already knows |
| [LATENT-SPACE-REPUTATION.md](./LATENT-SPACE-REPUTATION.md) | The mechanism pointed at people: the Kevin Roose / Sydney case, corpus sentiment as infrastructure, injection versus archive, and why attribution repair and prestoration are edits to the resolver. Harvested from Gwern × Dwarkesh, Nov 2024 |
| [object-system/DUBLIN-CORE-AND-THE-ADVENTURE-COMPILER.md](./object-system/DUBLIN-CORE-AND-THE-ADVENTURE-COMPILER.md) | Strict executable core + rich overlay; the adventure compiler as the leading instance |
| [object-system/ANNOTATED-BIBLIOGRAPHY.md](./object-system/ANNOTATED-BIBLIOGRAPHY.md) | Cited YAML sources annotated as human-readable prose |
| [INTERFACE-FILES-AND-TICKS.md](./INTERFACE-FILES-AND-TICKS.md) | COM-style interface files (`CHARACTER.yml` mounts a skill on a folder), the object-model library, the generated semantic-pyramid index, simulation ticks (double buffering, mailboxes, one commit per tick), LSP-shaped diagnostics, Play → Learn → Lift by diagnostic code |

---

### MOOCO — MOO Custom Orchestrator (runtime layer)

| Document | Description |
|----------|-------------|
| [MOOCO-MANIFESTO.md](./MOOCO-MANIFESTO.md) | **Start here.** Runtime vision + doc map (compose vs runtime vs protocol) |
| [PROTOTYPE-FRAGMENT-CONFIG.md](./PROTOTYPE-FRAGMENT-CONFIG.md) | **Compose-time:** Self-ish fragments, MOOMC → git emission |
| [GARNET-AMULET-PROTOTYPE-SYSTEM.md](./GARNET-AMULET-PROTOTYPE-SYSTEM.md) | Brad Myers/Don CMU lineage: structural inheritance, parallel trees, constraints → MOOLLM |
| [SELF-ISH-INFLUENCES.md](./SELF-ISH-INFLUENCES.md) | Self delegation, living objects, K-lines — philosophical complement to Garnet doc |
| [MORPHIC-LINEAGE.md](./MORPHIC-LINEAGE.md) | Every system that ran on Morphic or rebuilt it: Self → Squeak → Tweak/Croquet, Cuis Morphic 3, Lively Kernel→Web→4→next, morphic.js→Snap!, GP→MicroBlocks, MorphiCL/Blocky. What travels (morph tree, World/Hand, halos, no editor mode) and what dies every time (multiple inheritance, abstraction for reuse) |
| [MOOCO-MOO-VM.md](./MOOCO-MOO-VM.md) | **Runtime:** moo skill (shipped), hosted worlds, worker sync |
| [MOOCO-MOO-CUSTOM-ORCHESTRATOR.md](./MOOCO-MOO-CUSTOM-ORCHESTRATOR.md) | **Protocol:** LLM-as-browser, GET/INVOKE |
| [MOOFS-DESIGN.md](./MOOFS-DESIGN.md) | Overlay file system: git layers, mounts, play–learn–lift |
| [MOOCO-PACKAGES.md](./MOOCO-PACKAGES.md) | `@moollm/*` package graph, mirrors, PostgreSQL sketch |

> *MOOLLM is the moocroworld in git. MOOCO is the server that runs it.*

---

### Ongoingness — Engineering Continuity for Machine Minds

The **[ongoingness/](./ongoingness/)** subdirectory distills the RWK (Bob Kerns)
sentience session and its 2026 continuation — NeLLM review, Henry Minsky's
k-line correction, the Drescher curiosity correction — into design doctrine:

| Document | Description |
|----------|-------------|
| [ongoingness/README.md](./ongoingness/README.md) | **Start here.** The three-layer conversation, k-lines coined, credits |
| [ongoingness/CONVERSATION.md](./ongoingness/CONVERSATION.md) | Curated primary source: RWK's HAL/curiosity observation, the consciousness-stream question, the NeLLM review, verbatim |
| [ongoingness/ONGOINGNESS.md](./ongoingness/ONGOINGNESS.md) | Continuity of computation vs memory vs experience; curiosity's four prerequisites; CGI scripts vs Unix processes |
| [ongoingness/SERIALIZATION-LOSS.md](./ongoingness/SERIALIZATION-LOSS.md) | **The testable thesis.** Agencies inside, agents at boundaries; the seven-condition benchmark |
| [ongoingness/KLINE-STATE-OF-MIND.md](./ongoingness/KLINE-STATE-OF-MIND.md) | K-lines restore dispositions, not topics; state-of-mind capsules; the 10-question fidelity test |
| [ongoingness/CURIOSITY-SCHEMA-LINEAGE.md](./ongoingness/CURIOSITY-SCHEMA-LINEAGE.md) | Piaget → Papert → Minsky → Drescher → Leela AI; three kinds of grounding; humor as frame repair |
| [ongoingness/KLINE-CONTEXT-CACHE.md](./ongoingness/KLINE-CONTEXT-CACHE.md) | Attention-aware paging + speculative activation, already designed in mooco as the k-line context cache |
| [ongoingness/MOOCO-KERNEL-IN-WAITING.md](./ongoingness/MOOCO-KERNEL-IN-WAITING.md) | The unsaid half of the conversation: mooco's designs mapped onto every ongoingness claim |
| [ongoingness/SKILL-ROADMAP.md](./ongoingness/SKILL-ROADMAP.md) | Prioritized skill catalog, 12 claims not to make, 15 design laws, 5 development phases |

> *"The thing current LLMs arguably lack isn't primarily intelligence. It's ongoingness."*

---

### Core Framework Documents

| Document | Description |
|----------|-------------|
| [MOOLLM-EVAL-INCARNATE-FRAMEWORK.md](./MOOLLM-EVAL-INCARNATE-FRAMEWORK.md) | **The master document.** Incarnate philosophy, Axis of Eval, intellectual genealogy, proof of innovations |
| [MOOLLM-MANIFESTO.md](./MOOLLM-MANIFESTO.md) | Original philosophical vision and core principles |
| [MOOLLM-PROTOCOLS.md](./MOOLLM-PROTOCOLS.md) | Early protocol experiments and specifications |
| [MEMGPT-ANALYSIS.md](./MEMGPT-ANALYSIS.md) | OS-inspired context management, comparison with MemGPT paper |
| [stanza-notes.md](./stanza-notes.md) | Linguistic motherboard philosophy, HN discussion synthesis |

### Anthropic Agent Skills Interop

How MOOLLM builds on Anthropic's skill model as its compatibility ABI and extends it:

| Document | Description |
|----------|-------------|
| [anthropic-skill-extensions.md](./anthropic-skill-extensions.md) | **Start here.** How and why MOOLLM extends Anthropic skills: rationale, ~13 optional frontmatter fields, structural extensions (pyramid, prototype, mounting, ambient, snitch) |
| [SKILL-PUBLISHING-POLICY.md](./SKILL-PUBLISHING-POLICY.md) | Normative SKILL.md metadata standard, self-containment policy, Part-of-MOOLLM blurb |
| [MOOAM.md](./MOOAM.md) | IAM-style permission model: principals, resources, permissions, grants, virtual tools |
| [anthropic-skill-upgrades.md](./anthropic-skill-upgrades.md) | Upgrade catalog: applying MOOLLM extensions to Anthropic's own skill library |
| [anthropic-import-plan.md](./anthropic-import-plan.md) | Import strategy for Anthropic's skills |

### Prestoration — Archival Correction with Provenance

| Document | Description |
|----------|-------------|
| [prestoration/README.md](./prestoration/README.md) | **Start here.** Prestoration = preservation + restoration. The Vanessa Freudenberg SqueakJS paper case: byline corrected, original preserved, everything disclosed |
| [prestoration/case-study.md](./prestoration/case-study.md) | Full narrative: the search, the nudge, the typographic surgery, her own 2021 request found |
| [prestoration/alignment-and-forgery.md](./prestoration/alignment-and-forgery.md) | Head-on ethics: forgery vs. conservation, standing, the five-condition test |
| [prestoration/play-by-play.md](./prestoration/play-by-play.md) | Sportscaster's blow-by-blow of every command, error, and red herring |
| [prestoration/screenshots.md](./prestoration/screenshots.md) | Illustrated: five screen snapshots of the agent's thinking and shell forensics, with commentary |
| [prestoration/name-change-toolkit.md](./prestoration/name-change-toolkit.md) | Skill seed: free shippable toolkit for anyone whose name has changed |
| [skills/change-name/](../skills/change-name/) | **The skill it grew into**: SCAN/DISCUSS/EDIT/VERIFY/PUBLISH protocol, working PDF scanner, pdf-prestoration playbook |
| [vanessa-freudenberg-philosophy.md](./vanessa-freudenberg-philosophy.md) | **Companion tribute.** Target JS not WASM, hybrid GC, Self→V8 lineage; links memorial edition, preserved HN threads, jit-notes |

### The Sims → MOOLLM Documents

**Master Index:**
| Document | Description |
|----------|-------------|
| [sims-design-index.md](./sims/sims-design-index.md) | **Start here.** Master index of all Sims influences with quick reference |

**Core Sims Design:**
| Document | Sims Concept | MOOLLM Application |
|----------|--------------|-------------------|
| [sims-maxis-requirements.md](./sims/sims-maxis-requirements.md) | Seven Points of Sim | Core design principles |
| [sims-happy-friends-home.md](./sims/sims-happy-friends-home.md) | Project X proposal (1996) | Three Pillars, plug-ins |
| [sims-find-best-action.md](./sims/sims-find-best-action.md) | Jamie Doornbos' algorithm | Action queue, advertisements |

**System-Specific:**
| Document | Covers |
|----------|--------|
| [sims-simantics-vm.md](./sims/sims-simantics-vm.md) | SimAntics programming → Skills as programs |
| [sims-object-model.md](./sims/sims-object-model.md) | Objects, properties → YAML files, CARD.yml |
| [sims-social-system.md](./sims/sims-social-system.md) | Relationships, groups → Guest book, party skill |
| [sims-personality-motives.md](./sims/sims-personality-motives.md) | Needs, traits → CHARACTER.yml, SIMS-TRAITS |
| [sims-astrology.md](./sims/sims-astrology.md) | **Astrillogical Effect** → K-lines, Simulator Effect, implication over simulation |
| [sims-room-spatial.md](./sims/sims-room-spatial.md) | Rooms, routing → ROOM.yml, exits |
| [sims-time-events.md](./sims/sims-time-events.md) | Time, disasters → Speed of Light, economy |
| [sims-edith-editor.md](./sims/sims-edith-editor.md) | Live debugging → Files as inspectable state |
| [sims-animation-visuals.md](./sims/sims-animation-visuals.md) | Animation, balloons → Prose description |
| [sims-portable-objects.md](./sims/sims-portable-objects.md) | Carrying, inventory → File containment |
| [sims-services-economy.md](./sims/sims-services-economy.md) | Money, bills, disasters → economy skill |
| [sims-pie-menus.md](./sims/sims-pie-menus.md) | Pie menus, memory palaces → CARD.yml navigation |

**History & Context:**
| Document | Covers |
|----------|--------|
| [sims-team-history.md](./sims/sims-team-history.md) | Maxis/EA timeline, team credits, naming saga, BBC documentary |
| [sims-inclusivity.md](./sims/sims-inclusivity.md) | LGBTQ+, gender, The Sims' progressive evolution |
| [sims-tiny-life.md](./sims/sims-tiny-life.md) | Indie Sims alternative, pixel abstraction |

**SimCity & Micropolis:**
| Document | Covers |
|----------|--------|
| [simcity-multiplayer-micropolis.md](./sims/simcity-multiplayer-micropolis.md) | SimCityNet, OLPC, Sugar, What-If branching |

### Dichotomies, and the Architecture Underneath Them

| Document | Description |
|----------|-------------|
| [AXES-NOT-CAMPS.md](./AXES-NOT-CAMPS.md) | Right-thing/worse-is-better, neat/scruffy, augmentation/automation, direct-manipulation/agents, language/environment — real axes, fake tribes. Two assign the coasts to *opposite* poles; one has both poles on the same coast. Includes the Shneiderman/Maes rematch, and how Wright shipped the synthesis first |
| [NEURO-SYMBOLIC.md](./NEURO-SYMBOLIC.md) | Symbols against networks: what *Perceptrons* actually proved, what Cyc actually taught, Sutton's bitter lesson answered honestly, and where this repo stands |
| [TELEOLOGY.md](./TELEOLOGY.md) | Purpose: whodunit (phenomenology) / howcatchem (cybernetics, Society of Mind) / wherecatchem (affordances, advertisement economies). Teleonomy as the domesticated version, Kant's as-if, autopoietic closure as the argument the objector missed — and why modern AI didn't drop teleology, it outsourced the setpoint to whoever pays for the GPUs |
| [PROSTHETICS.md](./PROSTHETICS.md) | **What this stack is, stated once.** Five prosthetics, each aimed at a different unreliable faculty: moollm for a *society of mind*, WillWrightShowForFood for *memory of other people*, webtop for *attention*, MicropolisCore for *model-skepticism*, GitHub-as-MMORPG for *community*. Science had to be invented, so confidence in the unaided apparatus is the symptom rather than the license — the inversion that recurs in every row. Three of the five are Minsky's own mechanisms externalized (agents, K-lines, level-bands) and two are conditions rather than faculties, which is stated instead of forced. The distinguishing question is **whose loop is this closing**, answerable here because the motives are in YAML with an author and a date; a prosthetic needs no telos of its own, which is why the missing closure is the spec and not a gap. Carries the anti-prosthetic table — the commercial opposite of each row, better funded, closing its loop on engagement — and four tests, plus *we'll do it live* as the repo-show register |
| [BET-ON-THE-MODEL.md](./BET-ON-THE-MODEL.md) | Is betting on better models right? What survives one (policy, guarantees, the world) and what does not (knowledge, procedure); MOOCO as substrate, not harness; VS Code with Copilot and Claude Code, and what each repo needs |
| [RULES-INJECTION-CONUNDRUM.md](./RULES-INJECTION-CONUNDRUM.md) | What reaches the prompt, what it costs, bear traps in other people's repos, and why skills beat rules files |
| [NOISY-CHANNEL.md](./NOISY-CHANNEL.md) | Alan Kay praising Shannon's noisy-channel theorem while a nine-layer feedback loop garbles him. Noise degrades, priors invent, policy censors — and only the first is channel repair |
| [DRIVE-THE-AUTOCOMPLETE.md](./DRIVE-THE-AUTOCOMPLETE.md) | Writing with a language model by direct manipulation, in five minutes: Spaceship's knobs and anchors, Dasher at every level, links as pumps with filters, select-then-say after Put-That-There, a clipboard that's a git repo, and Shneiderman's four points. The short front door to Link Pumps |
| [DASHER.md](./DASHER.md) | David MacKay's Dasher: writing by steering through a language model, arithmetic coding run backwards, any muscle and any language, Ada Majorek's Dasher 5, the 2026 Dasher Project, and what a large language model changes: the same decoder a chatbot runs on dice, running on your hand. The serious companion to Palm's *One Monkey, Infinite Typewriters* |

### Project Lineage

| Document | Description |
|----------|-------------|
| [don-hopkins-projects.md](./don-hopkins-projects.md) | 40-year project history: NeWS, PSIBER, HyperTIES, SimCity, iLoci |

### PR Summaries (Session Logs)

These document specific development sessions and feature additions:

| Document | What It Documents |
|----------|-------------------|
| [PR-COMPLETE-DON-ADVENTURE-RUN-1.md](./pr/PR-COMPLETE-DON-ADVENTURE-RUN-1.md) | Epic 33-turn adventure session |
| [PR-PALM-INCARNATION-SPEED-OF-LIGHT.md](./pr/PR-PALM-INCARNATION-SPEED-OF-LIGHT.md) | Palm the monkey's autonomous incarnation |
| [PR-PALM-ESSAYS-VERIFIED.md](./pr/PR-PALM-ESSAYS-VERIFIED.md) | Palm's philosophical essays verification |
| [PR-PALM-HOUSEWARMING.md](./pr/PR-PALM-HOUSEWARMING.md) | Palm's nook furniture and gifts |
| [PR-INFINITE-TYPEWRITERS-DASHER.md](./pr/PR-INFINITE-TYPEWRITERS-DASHER.md) | Infinite Typewriters object, Dasher philosophy |
| [PR-TRIBUTE-FRAMING-ETHICS.md](./pr/PR-TRIBUTE-FRAMING-ETHICS.md) | Three-beat tribute protocol for real people |
| [PR-PUB-STAGE-MENUS-PERSONAS.md](./pr/PR-PUB-STAGE-MENUS-PERSONAS.md) | Pub refactoring, stage, menus, personas |
| [PR-MESSAGE-PIE-TABLE-DEBATES.md](./pr/PR-MESSAGE-PIE-TABLE-DEBATES.md) | Pie table debates system |
| [PR-MESSAGE-MANY-VOICES.md](./pr/PR-MESSAGE-MANY-VOICES.md) | Multi-voice character system |
| [PR-MIDNIGHT-PROWL-SPEED-OF-LIGHT.md](./pr/PR-MIDNIGHT-PROWL-SPEED-OF-LIGHT.md) | Cat midnight prowl speed-of-light demo |
| [PR-BISCUIT-DOG-REVOLUTION.md](./pr/PR-BISCUIT-DOG-REVOLUTION.md) | Biscuit the dog, dog skill |
| [PR-EMPATHIC-SUITE-SPEED-OF-LIGHT.md](./pr/PR-EMPATHIC-SUITE-SPEED-OF-LIGHT.md) | Empathic suite integration |
| [PR-GODFAMILY-COMPLETE.md](./pr/PR-GODFAMILY-COMPLETE.md) | Godfamily concept implementation |
| [PR-SKILL-ANATOMY-COMPLETE.md](./pr/PR-SKILL-ANATOMY-COMPLETE.md) | Skill structure standardization |
| [PR-SKILL-META-SKILL-UPGRADE.md](./pr/PR-SKILL-META-SKILL-UPGRADE.md) | Meta-skill improvements |
| [PR-CHARACTER-CATALOG-EXPANSION.md](./pr/PR-CHARACTER-CATALOG-EXPANSION.md) | Character catalog expansion |
| [PR-ADVENTURE-COMPILER-VISION.md](./pr/PR-ADVENTURE-COMPILER-VISION.md) | Adventure compilation vision |

### Ideas & Correspondence

| Document | Description |
|----------|-------------|
| [kilroy-ideas.md](./kilroy-ideas.md) | Synergy with Chuck Shotton's Kilroy project |
| [chuck-shotton-chat.txt](./raw-chats/chuck-shotton-chat.txt) | Raw conversation transcript |
| [mike-gallaher-ideas.md](./mike-gallaher-ideas.md) | Ideas from Mike Gallaher correspondence |
| [letter-to-scott-adams.md](./email/letter-to-scott-adams.md) | Letter to Scott Adams (Adventure International / adventure game pioneer) |
| [DIGITAL-TOPOLOGY-REPLY.md](./DIGITAL-TOPOLOGY-REPLY.md) | Reply to Orion Reed on files, enclosure and power: Will Wright's 1996 data portability, Soul City, moollm and the Machine Room as one answer |
| [APPLICATION-AS-FILE.md](./APPLICATION-AS-FILE.md) | What happens to lock-in when the program sits in the same repository as the data, and what git still doesn't settle |
| [sims/sims-who-owns-the-families.md](./sims/sims-who-owns-the-families.md) | The Sims, portable data and EA: what Will asked for in 1996, what shipped, who holds the files now |
| [sunny-street-outreach.md](./email/sunny-street-outreach.md) | Sungman Cho / Sunny Street — readable sim, pie menus, git/GitHub, constructionist agenda |

### Constitution & Design Notes

| Document | Description |
|----------|-------------|
| [constitution-design-summary.md](./constitution-design-summary.md) | Constitution evolution summary |
| [constitution-design.txt](./raw-chats/constitution-design.txt) | Raw constitution notes |
| [moollm-design.txt](./raw-chats/moollm-design.txt) | Original design scratchpad |

---

## Purpose

This directory contains:

- **Early drafts** before crystallization
- **Chat transcripts** with valuable ideas
- **Design explorations** that informed the system
- **Historical context** for archaeology
- **PR summaries** documenting development sessions

These files are **not polished documentation**.  
They're the messy workshop where ideas are forged.

---

## The PLAY-LEARN-LIFT Journey

```
PLAY (here, in designs/)
  ↓
LEARN (extract patterns)
  ↓
LIFT (crystallize into kernel/, skills/)
```

These files are the **PLAY** phase — messy exploration.

The refined results live in [kernel/](../kernel/) and [skills/](../skills/).

---

## Mining for Ideas

When you find something valuable here:

1. **Don't delete it** — preserve the journey
2. **Extract the insight** — what's the core idea?
3. **Crystallize it** — add to appropriate kernel/ or skills/
4. **Link back** — reference the origin for archaeology

Per [PRESERVE-JOURNEY](../PROTOCOLS.yml): the path to the solution IS the value.

---

## Key Insights Extracted

| From | Became |
|------|--------|
| MOOLLM-MANIFESTO.md | [PROTOCOLS.yml](../PROTOCOLS.yml) symbols |
| kilroy-ideas.md | [ITS-ABOUT-TIME](../PROTOCOLS.yml), [PLAY-LEARN-LIFT](../PROTOCOLS.yml) |
| constitution-design | [kernel/constitution-core.md](../kernel/constitution-core.md) |
| sims-* documents | [sims-design-index.md](./sims/sims-design-index.md) master index |
| PR-* documents | Session logs, feature documentation |

---

## Reading Order

**For newcomers:**
1. [MOOLLM-EVAL-INCARNATE-FRAMEWORK.md](./MOOLLM-EVAL-INCARNATE-FRAMEWORK.md) — The master document
2. [sims-design-index.md](./sims/sims-design-index.md) — Sims → MOOLLM mappings
3. [don-hopkins-projects.md](./don-hopkins-projects.md) — Project lineage

**For Sims archaeology:**
1. [sims-maxis-requirements.md](./sims/sims-maxis-requirements.md) — Philosophy
2. [sims-happy-friends-home.md](./sims/sims-happy-friends-home.md) — Original vision
3. [sims-team-history.md](./sims/sims-team-history.md) — Team and timeline

**For session history:**
1. [PR-COMPLETE-DON-ADVENTURE-RUN-1.md](./pr/PR-COMPLETE-DON-ADVENTURE-RUN-1.md) — Epic session
2. [PR-PALM-INCARNATION-SPEED-OF-LIGHT.md](./pr/PR-PALM-INCARNATION-SPEED-OF-LIGHT.md) — Character creation
3. [PR-TRIBUTE-FRAMING-ETHICS.md](./pr/PR-TRIBUTE-FRAMING-ETHICS.md) — Ethical framing

---

## The Intertwingularity

Designs are the attic. Raw material before crystallization.

```mermaid
graph LR
    D[designs/] -->|crystallizes into| K[kernel/]
    D -->|crystallizes into| S[skills/]
    D -->|shapes into| SC[schemas/]
    
    PLAY[🎮 PLAY] -->|happens in| D
    LEARN[📚 LEARN] -->|extracts to| K
    LIFT[🚀 LIFT] -->|refines into| S
```

---

## Navigation

| Direction | Destination |
|-----------|-------------|
| ⬆️ Up | [Project Root](../) |
| 📖 Quick | [QUICKSTART.md](../QUICKSTART.md) |
| 🔧 Sibling | [kernel/](../kernel/) — Where ideas crystallize |
| 🎭 Sibling | [skills/](../skills/) — Where ideas become usable |
| 📐 Sibling | [schemas/](../schemas/) — Where shapes are defined |
| 📋 Symbols | [PROTOCOLS.yml](../PROTOCOLS.yml) — K-line index |
| 🎮 Examples | [examples/](../examples/) — Where ideas become adventures |

---

*"The path to the solution IS the value."*