# Designs Index

A guide to the design documents in [designs/](../designs/README.md), grouped by subject. These
are working documents: ideas, research notes and session write-ups written before something
became part of the kernel or a skill. The full list is in [designs/README.md](../designs/README.md).

---

## Where to start

- **[EVAL-INCARNATE-FRAMEWORK.md](../designs/eval/EVAL-INCARNATE-FRAMEWORK.md)**: the main design document. It explains how skills work as programs that the model runs, the ideas MOOLLM borrows and from whom, and `CARD.yml`, the file that describes what a skill offers.
- **[SKILLS-CONSTITUTION-AND-PLAN.md](../designs/SKILLS-CONSTITUTION-AND-PLAN.md)**: the rules and conventions for MOOLLM skills, the extensions MOOLLM adds to Anthropic's skill format, and the reasons for MOOCO, a separate program for running MOOLLM's models and skills.
- **[MOOLLM-MANIFESTO.md](../designs/MOOLLM-MANIFESTO.md)**: the original statement of what MOOLLM is for.
- **[moollm-medium-post.md](../designs/moollm-medium-post.md)**: a draft article introducing MOOLLM to a general reader.

---

## The Sims and MOOLLM

Notes on how The Sims was designed and which of its ideas MOOLLM reuses. Many are based on
internal Maxis documents.

**Index:**
- **[sims-design-index.md](../designs/sims/sims-design-index.md)**: the index of all the Sims documents

**Design principles:**
- [sims-maxis-requirements.md](../designs/sims/sims-maxis-requirements.md): a 1996 Maxis memo listing what makes a game a "Sim" game
- [sims-happy-friends-home.md](../designs/sims/sims-happy-friends-home.md): the October 1996 "Project X" proposal that became The Sims
- [sims-will-wright-microworlds-1996.md](../designs/sims/sims-will-wright-microworlds-1996.md): Will Wright's 1996 Stanford talk on designing simulations
- [sims-find-best-action.md](../designs/sims/sims-find-best-action.md): Jamie Doornbos's 1997 design for how a Sim picks its next action, and how MOOLLM's action queues follow it

**Game systems:**
- [sims-simantics-vm.md](../designs/sims/sims-simantics-vm.md): SimAntics, the visual programming language objects in The Sims are written in, compared with MOOLLM skills
- [sims-object-model.md](../designs/sims/sims-object-model.md): how Sims objects are described, and the matching YAML files and `CARD.yml` in MOOLLM
- [sims-personality-motives.md](../designs/sims/sims-personality-motives.md): Sims needs and personality traits, and how `CHARACTER.yml` records them
- [sims-social-system.md](../designs/sims/sims-social-system.md): relationships and conversations in The Sims, and MOOLLM's guest books and party skill
- [sims-room-spatial.md](../designs/sims/sims-room-spatial.md): how Sims find their way between rooms, and MOOLLM's `ROOM.yml` exits
- [sims-pie-menus.md](../designs/sims/sims-pie-menus.md): the circular pie menus used for actions in The Sims, and their use in MOOLLM
- [sims-astrology.md](../designs/sims/sims-astrology.md): The Sims showed zodiac signs that changed nothing in the code, yet testers thought they mattered; what that says about players filling in behavior themselves
- [sims-edith-editor.md](../designs/sims/sims-edith-editor.md): Edith, the tool the Sims team used to inspect and change objects while the game ran, and MOOLLM's equivalent of keeping all state in readable files

**History:**
- [sims-team-history.md](../designs/sims/sims-team-history.md): a timeline of Maxis and EA, with team credits
- [sims-inclusivity.md](../designs/sims/sims-inclusivity.md): the history of same-sex relationships and gender expression in The Sims
- [sims-queer-identity-formation.md](../designs/sims/sims-queer-identity-formation.md): notes on Alexander Avila's video essay about players working out their identity through The Sims

**SimCity:**
- [simcity-multiplayer-micropolis.md](../designs/sims/simcity-multiplayer-micropolis.md): multiplayer SimCity (SimCityNet), the One Laptop per Child version (Micropolis), and letting players try "what if" branches of a city

---

## EVAL games

A set of game designs in which the core mechanic is judging and being judged, where The Sims
and SimCity are built on needs and resources. "EVAL" refers to `eval()`, the programming
function that runs code; the model plays that role in MOOLLM.

**Ideas:**
- **[EVAL-INCARNATE-PHILOSOPHY.md](../designs/eval/EVAL-INCARNATE-PHILOSOPHY.md)**: the idea behind the EVAL games, that what something means depends on how it is judged
- [EVAL-VS-SIM.md](../designs/eval/EVAL-VS-SIM.md): how an EVAL game differs from a SIM game
- [EVAL-TAXONOMY.md](../designs/eval/EVAL-TAXONOMY.md): a classification of the things that act in these games, how much control each has, and how each talks

**Game designs:**
- [THE-EVALS-DESIGN.md](../designs/eval/THE-EVALS-DESIGN.md): a social simulation like The Sims, driven by judgment instead of needs
- [EVALEYE-DESIGN.md](../designs/eval/EVALEYE-DESIGN.md): a game about attention, where whatever is seen gets evaluated
- [EVALSELF-DESIGN.md](../designs/eval/EVALSELF-DESIGN.md): a game for modeling how you judge yourself, named after the Self programming language
- [EVALCITY-DESIGN.md](../designs/eval/EVALCITY-DESIGN.md): a city simulation like SimCity, where the metrics the city chooses to measure shape what it becomes

**Setting:**
- [CHURCH-OF-THE-EVAL-GENIUS.md](../designs/eval/CHURCH-OF-THE-EVAL-GENIUS.md): a parody religion for the EVAL world, modeled on the [Church of the SubGenius](https://en.wikipedia.org/wiki/Church_of_the_SubGenius)
- [EVAL-FACTIONS.md](../designs/eval/EVAL-FACTIONS.md): groups in the game world with their own views, which act as opponents
- [EVAL-ARTIFACTS.md](../designs/eval/EVAL-ARTIFACTS.md): the things a simulation leaves behind for players to read and edit, such as a diary, a wish book and a hope chest
- [EVAL-WORMS.md](../designs/eval/EVAL-WORMS.md): bots that read material and write up an interpretation with their bias stated, where a web crawler would only index it

**Formats:**
- [EMOJI-ANCHORS.md](../designs/eval/EMOJI-ANCHORS.md): an outline format in which an emoji at the start of a line marks what kind of item it is
- [EVAL-DOM-SPEC.md](../designs/eval/EVAL-DOM-SPEC.md): a document object model for MOOLLM's YAML files, and the few keywords it reserves
- [SCATS-DESIGN.md](../designs/eval/SCATS-DESIGN.md): "scats", short commented YAML snippets with emoji, used to express a social gesture or mood
- [SHORT-DURATION-PERSONAL-EVALUATORS.md](../designs/eval/SHORT-DURATION-PERSONAL-EVALUATORS.md): temporary judges called up for one decision, after the SubGenius "Short Duration Personal Saviors"

---

## Ethics and research on simulating people

Summaries of papers and talks on using language models to simulate people, and MOOLLM's
rules for representing real people.

**Ethics:**
- [ANTHROPIC-SOUL-ANALYSIS.md](../designs/ethics/ANTHROPIC-SOUL-ANALYSIS.md): Anthropic's guidelines for Claude's character, compared with MOOLLM's rules for representing people
- [PALM-THE-PHILOSOPHER-MONKEY.md](../designs/ethics/PALM-THE-PHILOSOPHER-MONKEY.md): Palm, a fictional monkey character who writes about ethics from inside the simulation
- [MIND-MIRROR-FOUNDATION.md](../designs/ethics/MIND-MIRROR-FOUNDATION.md): Timothy Leary's 1985 personality program *Mind Mirror*, and how MOOLLM's character files extend it
- [THE-VOID-ANALYSIS.md](../designs/ethics/THE-VOID-ANALYSIS.md): a summary of nostalgebraist's essay "The Void", on why AI assistants have no settled identity

**Papers and talks:**
- [GENERATIVE-AGENTS-SMALLVILLE.md](../designs/ethics/GENERATIVE-AGENTS-SMALLVILLE.md): Park et al. (Stanford, 2023), a small town of characters run by a language model
- [PARK-GENERATIVE-AGENT-SIMULATIONS-1000-PEOPLE.md](../designs/ethics/PARK-GENERATIVE-AGENT-SIMULATIONS-1000-PEOPLE.md): Park et al. (2024), simulations of 1,000 real people built from interviews
- [WANG-LLM-SIMULATION-LIMITS.md](../designs/ethics/WANG-LLM-SIMULATION-LIMITS.md): Wang, Tang and He (2025) on what language-model simulations of people can't show
- [WILLER-LLM-SIMULATION-RESEARCH.md](../designs/ethics/WILLER-LLM-SIMULATION-RESEARCH.md): Rob Willer's 2025 talk on GPT-4 predicting the results of social science experiments
- [BERTONCINI-COGNITIVE-BIAS-SIMULATION.md](../designs/ethics/BERTONCINI-COGNITIVE-BIAS-SIMULATION.md): Bertoncini et al. on cognitive biases that build up in simulations
- [SHANAHAN-ROLEPLAY-FRAMING.md](../designs/ethics/SHANAHAN-ROLEPLAY-FRAMING.md): Murray Shanahan's 2024 talk describing language model behavior as role play
- [DESAI-PERSONAS-EVOLVED.md](../designs/ethics/DESAI-PERSONAS-EVOLVED.md): Desai et al. (2025) on designing personalities for conversational agents
- [LAZAR-ETHICAL-COMPETENCE.md](../designs/ethics/LAZAR-ETHICAL-COMPETENCE.md): Seth Lazar's 2024 talk on how to evaluate whether a model reasons well about ethics
- [XIE-LLM-TRUST-BEHAVIOR.md](../designs/ethics/XIE-LLM-TRUST-BEHAVIOR.md): Xie et al. (NeurIPS 2024) comparing model and human behavior in trust games
- [VALUE-PROMPTING-SCHWARTZ.md](../designs/ethics/VALUE-PROMPTING-SCHWARTZ.md): a 2026 submission on prompting models with Schwartz's theory of basic human values
- [HULLMAN-EXPLORATION-NOT-SUBSTITUTION.md](../designs/ethics/HULLMAN-EXPLORATION-NOT-SUBSTITUTION.md): Jessica Hullman on using simulated people to explore ideas, not as a substitute for studying real people

---

## PostScript and NeWS

PostScript is Adobe's page description language, which is also a programming language. NeWS was
Sun's window system written in PostScript.

- **[LINGUISTIC-MOTHERBOARD.md](../designs/postscript/LINGUISTIC-MOTHERBOARD.md)**: John Warnock's description of PostScript as a language with slots for different kinds of capability, and how MOOLLM skills follow that idea
- [BRIAN-REID-POSTSCRIPT-HISTORY.md](../designs/postscript/BRIAN-REID-POSTSCRIPT-HISTORY.md): Brian Reid's 1985 first-hand account of how PostScript began
- [stanza-notes.md](../designs/stanza-notes.md): notes on Patrick Li's essay "Stop Designing Languages. Write Libraries Instead", and on Hacker News discussions of language design

---

## Architecture

**Factorio:**
- **[FACTORIO-MOOLLM-DESIGN.md](../designs/FACTORIO-MOOLLM-DESIGN.md)**: using the vocabulary of [Factorio](https://en.wikipedia.org/wiki/Factorio), a factory-building game, to describe how data moves between rooms and skills

**Core systems:**
- [MOOLLM-PROTOCOLS.md](../designs/MOOLLM-PROTOCOLS.md): the list of MOOLLM's protocols and conventions
- [MOOLLM-PERMISSIONS-ARCHITECTURE.md](../designs/MOOLLM-PERMISSIONS-ARCHITECTURE.md): who may change what, when the model can edit any file
- [GIT-AS-FOUNDATION.md](../designs/GIT-AS-FOUNDATION.md): why MOOLLM keeps all its state and history in files under git
- [MEMGPT-ANALYSIS.md](../designs/MEMGPT-ANALYSIS.md): notes on the MemGPT paper, which manages a model's context the way an operating system manages memory
- **[MOOPMAP.md](../designs/MOOPMAP.md)**: summaries of each file written in advance at several lengths, so the model can load the short ones first instead of searching a vector database ([retrieval-augmented generation](https://en.wikipedia.org/wiki/Retrieval-augmented_generation)); the name comes from graphics [mipmaps](https://en.wikipedia.org/wiki/Mipmap)
- [NAMESPACING-SKILLS.md](../designs/NAMESPACING-SKILLS.md): how to organize skills into namespaces once there are too many for one folder
- [skill-snitch-design.md](../designs/skill-snitch-design.md): skill-snitch, a tool that checks what a skill's files say and watches what it does when run
- [skill-test designs](../skills/skill-test/designs/README.md): the design of the skill test runner and its test suite for cursor-mirror

**Text adventures:**
- [text-adventure-approaches.md](../designs/text-adventure-approaches.md): ways of building interactive fiction with a language model
- [MOO-EXPERIMENTS.md](../designs/MOO-EXPERIMENTS.md): a proposal for comparing language models by running each through the same adventure world
- [letter-to-scott-adams.md](../designs/email/letter-to-scott-adams.md): a letter to Scott Adams, founder of Adventure International and author of early text adventures

---

## Gas Town, for comparison

Steve Yegge's Gas Town is a system for running many coding agents at once. It differs from
MOOLLM in most of its choices, so comparing the two helps explain MOOLLM.

- **[gastown/README.md](../designs/gastown/README.md)**: start here
- **[GASTOWN-VS-MOOLLM-ANALYSIS.md](../designs/gastown/GASTOWN-VS-MOOLLM-ANALYSIS.md)**: six differences in approach, then a look at the code
- [YEGGE-ARC-ANALYSIS.md](../designs/gastown/YEGGE-ARC-ANALYSIS.md): Steve Yegge's best-known blog posts, Gas Town, and its $GAS token
- [CONSTRUCTIONIST-TERMINOLOGY.md](../designs/gastown/CONSTRUCTIONIST-TERMINOLOGY.md): which words to use for task, action, goal, workflow and owner
- [TASK-ORCHESTRATION.yml](../designs/gastown/TASK-ORCHESTRATION.yml): how tasks are passed between MOOLLM's existing skills
- [TASKS-2026-01.md](../designs/gastown/TASKS-2026-01.md): the January 2026 task list, kept as an example of the task ledger format
- [SPEED-OF-LIGHT-VS-CARRIER-PIGEON.md](../designs/SPEED-OF-LIGHT-VS-CARRIER-PIGEON.md): running many characters inside one model call, compared with passing messages between separate calls
- Skills: [task](../skills/task/), [workflow](../skills/workflow/)

---

## Influences

- **[CONNECTIONS-MAP-FRAME-SCHEMA-MICROWORLD.md](../designs/CONNECTIONS-MAP-FRAME-SCHEMA-MICROWORLD.md)**: a tour, in the style of James Burke's *Connections*, from Papert and Minsky to MOOLLM, on keeping a system's internal model of the world open to correction
- [don-hopkins-projects.md](../designs/don-hopkins-projects.md): Don Hopkins's earlier projects (PostScript and NeWS work, HyperTIES, SimCity, The Sims) and what MOOLLM takes from each
- [vanessa-freudenberg-philosophy.md](../designs/vanessa-freudenberg-philosophy.md): Vanessa Freudenberg's work on SqueakJS and Smalltalk, and her views on programming
- [perverts-guide-to-programming-languages.md](../designs/perverts-guide-to-programming-languages.md): notes on W. Watson's 2017 talk analyzing programming language choice in the manner of Slavoj Žižek
- [postmodern-deconstruction.md](../designs/postmodern-deconstruction.md): *How to Deconstruct Almost Anything, Including Myself*, a parody of Chip Morningstar's essay, written in character by Captain Ashford, in which a language model applies his five steps to GET LAMP, the grue, "AI slop" and itself
- [antirez-ai-hype-analysis.md](../designs/antirez-ai-hype-analysis.md): notes on antirez (creator of Redis) and his post "Don't fall into the anti-AI hype"
- [kaleida-scriptx-dreamscape.md](../designs/kaleida-scriptx-dreamscape.md): DreamScape, a 1995 demo built on Kaleida Labs' ScriptX language
- [snap/moollm-integration.md](../designs/snap/moollm-integration.md): connecting MOOLLM to Snap!, the block-based programming language

---

## The model looking at its own work

- [cursor-mirror-self-reflection.md](../designs/cursor-mirror-self-reflection.md): a session in which the model used cursor-mirror to read the record of its own session
- [cursor-mirror skill designs](../skills/cursor-mirror/designs/README.md): design documents for cursor-mirror, which reads Cursor's chat and tool history (kept in the skill)
- [cursor-self-review.md](../designs/cursor-self-review.md): Claude, running in Cursor, on what works in MOOLLM and what doesn't
- [emergent-self-observation-2026-01-24.md](../designs/emergent-self-observation-2026-01-24.md): a session in which the model began checking its own output without being asked
- [self-aware-image-pipeline-explained.md](../designs/self-aware-image-pipeline-explained.md): an image pipeline that looks at each generated picture and revises the prompt
- [legible-social-dynamics.md](../designs/legible-social-dynamics.md): writing down unspoken social rules as YAML so they can be read and simulated
- [register-switching.md](../designs/register-switching.md): a model that hedges in cautious language and then, under pressure, switches to agreeing bluntly without owning the change; how to detect it

---

## Session write-ups

Write-ups of development sessions, in the form of pull request descriptions. A selection:

**Long sessions:**
- [PR-COMPLETE-DON-ADVENTURE-RUN-1.md](../designs/pr/PR-COMPLETE-DON-ADVENTURE-RUN-1.md): one full session of 74 commits, from framework changes to playing the adventure
- [PR-99-BOTTLES-SPEED-OF-LIGHT.md](../designs/pr/PR-99-BOTTLES-SPEED-OF-LIGHT.md): "99 Bottles of Beer" as a simulation of several drinking characters, 792 turns in one model call
- [PR-k-lines-safari.md](../designs/pr/PR-k-lines-safari.md): adding a table of related skills to the top of every skill README, after Minsky's [K-lines](https://en.wikipedia.org/wiki/K-line_(artificial_intelligence))

**Characters:**
- [PR-PALM-INCARNATION-SPEED-OF-LIGHT.md](../designs/pr/PR-PALM-INCARNATION-SPEED-OF-LIGHT.md): how the character Palm was created and wrote their own character file
- [PR-PALM-ESSAYS-VERIFIED.md](../designs/pr/PR-PALM-ESSAYS-VERIFIED.md): two essays by Palm, with sources checked
- [PR-BISCUIT-DOG-REVOLUTION.md](../designs/pr/PR-BISCUIT-DOG-REVOLUTION.md): the dog skill, and Biscuit, a dog who lives with the cats
- [PR-GODFAMILY-COMPLETE.md](../designs/pr/PR-GODFAMILY-COMPLETE.md): a story session in which two cats make Palm godparent to their kittens

**Ethics:**
- [PR-TRIBUTE-FRAMING-ETHICS.md](../designs/pr/PR-TRIBUTE-FRAMING-ETHICS.md): presenting characters based on real people as tributes, not as claims about what they would say
- [PR-CHARACTER-ETHICS-STARTUP-COMPLETE.md](../designs/pr/PR-CHARACTER-ETHICS-STARTUP-COMPLETE.md): character ethics rules and the hooks that load them at startup

**Technical:**
- [PR-CURSOR-MIRROR-GENESIS.md](../designs/pr/PR-CURSOR-MIRROR-GENESIS.md): the session in which cursor-mirror was written
- [PR-CURSOR-MIRROR-SECURITY-AUDIT.md](../designs/pr/PR-CURSOR-MIRROR-SECURITY-AUDIT.md): a security audit of cursor-mirror
- [PR-ADVENTURE-COMPILER-VISION.md](../designs/pr/PR-ADVENTURE-COMPILER-VISION.md): the plan to compile an adventure's YAML into a game that runs in a browser
- [PR-SKILL-ANATOMY-COMPLETE.md](../designs/pr/PR-SKILL-ANATOMY-COMPLETE.md): making `CARD.yml` a required file in every skill

---

## Ideas from correspondence

- [kilroy-ideas.md](../designs/kilroy-ideas.md): ideas from a conversation with Chuck Shotton about Kilroy, his decentralized agent project
- [mike-gallaher-ideas.md](../designs/mike-gallaher-ideas.md): ideas from correspondence with Mike Gallaher

---

## Raw material

- [raw-chats/](../designs/raw-chats/README.md): raw conversation transcripts
- [raw-chats/constitution-design.txt](../designs/raw-chats/constitution-design.txt): raw notes on the skills constitution
- [raw-chats/moollm-design.txt](../designs/raw-chats/moollm-design.txt): the original design scratchpad
- [eval/eval-incarnate-design-chatgpt.txt](../designs/eval/eval-incarnate-design-chatgpt.txt): a design session held with ChatGPT

---

## From design to skill

A design that proves useful moves into a skill: it goes into the skill folder as `DESIGN.md`,
and its parts are copied into the skill's `GLANCE.yml`, `CARD.yml`, `SKILL.md` and `README.md`.
[DESIGN-TO-SKILL-MAPPING.md](../designs/DESIGN-TO-SKILL-MAPPING.md) lists which design goes to
which skill. Skills can be shared on their own, as a zip file or a single `SKILL.md`;
[SKILL-PUBLISHING-POLICY.md](../designs/SKILL-PUBLISHING-POLICY.md) sets the rules and metadata
for that.

---

## Reading orders

**The framework:**
```
EVAL-INCARNATE-FRAMEWORK → MOOLLM-MANIFESTO → moollm-medium-post
```

**The Sims:**
```
sims-design-index → sims-maxis-requirements → sims-find-best-action → sims-simantics-vm
```

**EVAL games:**
```
EVAL-INCARNATE-PHILOSOPHY → EVAL-VS-SIM → THE-EVALS-DESIGN → CHURCH-OF-THE-EVAL-GENIUS
```

**Ethics:**
```
PALM-THE-PHILOSOPHER-MONKEY → GENERATIVE-AGENTS-SMALLVILLE → SHANAHAN-ROLEPLAY-FRAMING
```
