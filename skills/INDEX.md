# MOOLLM Skill Index

> Version 2 | 156 skills | Updated 2026-10-20

Every skill in one page, grouped by subject. Every **bold term** is the name of a skill
folder in `skills/`, spelled exactly. Bold is used for nothing else in this file.

## How to read a skill

Each skill has files at several lengths. Read the shortest one first and stop when you have
enough:

1. `GLANCE.yml`: 5 to 70 lines. Is this skill relevant?
2. `CARD.yml`: 50 to 200 lines. What can it do? It lists the skill's methods and arguments, the other files to load next, and "advertisements", short descriptions of what the skill offers (after the way objects in The Sims announce what they can do).
3. `SKILL.md`: 200 to 1,000 lines. How does it work?
4. `README.md`: 500 lines or more. Why was it built? Optional background for people working on the skill.

GLANCE files are small enough that they may already be in context. If you have the CARD or
SKILL file, you don't need the GLANCE.

If you know you need a skill, load it right away, and load its CARD along with its SKILL:
the CARD defines the interface (methods, arguments, types), which SKILL doesn't repeat. Load
README.md if you want background or are working on the skill.

The CARD also lists the skill's other files and folders (examples/, plugins/, templates/), so
loading a skill once tells you what to load on the next step.

## Foundation

**moollm** explains MOOLLM itself and answers help and navigation questions. **skill** defines how all skills work: making instances, inheritance, and the eight extensions MOOLLM adds to Anthropic's skill format. **k-lines** is named after Marvin Minsky's [K-lines](https://en.wikipedia.org/wiki/K-line_(artificial_intelligence)): a name that, when mentioned, brings back a whole set of related knowledge. **protocol** is another name for k-lines. **bootstrap** starts a session: it checks the environment and loads the files needed first.

## Ideas MOOLLM borrows

Marvin Minsky: **society-of-mind** (intelligence that comes from many simple agents) and **knowledge-frames** (compares Minsky's frames, Gary Drescher's schemas and K-lines). Seymour Papert: **constructionism** (learning by building things in a small world; here the filesystem is that world). Gary Drescher: **schema-mechanism** (rules of the form context, action, result) and **schema-factory** (tools to build, check, import and combine those schemas). **schema** is a registry of schema formats: Drescher's schemas, frames, K-lines, Society of Mind, SQL and SQLite, and converters between them. Will Wright: **simulator-effect** (players imagine a simulation is far more detailed than it is, so implying something can work better than simulating it) and **needs** (Sims-style needs that decay over time and drive what characters do). Dave Ackley: **robust-first** (keep running first, then make it correct, then fast). Jon Postel: **postel** (accept input generously, produce output strictly, and ask when unsure). David Ungar: **prototype** (make new objects by copying an existing one and delegating to it, instead of from classes). Ian Bogost: **procedural-rhetoric** (the rules of a game or world make an argument of their own).

## Formats

**yaml-jazz**: YAML in which comments carry meaning the model reads, not just notes for people; the same tree can carry different sets of comments for different purposes. **schema**: the schema registry above. **plain-text**: why everything is kept in plain text files. **markdown**: writing Markdown that reads well both raw and rendered. **format-design**: why some formats succeed (simplicity and timing more than technical merit). **naming**: file names that go from general to specific, left to right, so related files sort together. **sniffable-python**: arranging Python so its interface is visible in the first 50 lines. **sister-script**: scripts laid out so the top of the file documents what they do.

Built on those: **empathic-expressions** (the model reads what code is meant to do and writes it in the target language's style), **empathic-templates** (template slots that describe what should go there, such as {{describe_X}}, instead of plain substitution), **subjective** (code written from a character's point of view: `i_have("key")` instead of `world.has("key")`), **speed-of-light** (running many turns of a simulation inside one model call), **coherence-engine** (the model itself keeps the world consistent; no separate orchestrator).

## Writing quality: the NO-AI skills

**no-ai-ideology** is the parent of all the no-ai-* skills. They are written as parody corporate products: each one names a habit of AI models and either forbids it or exaggerates it for effect.

Skills that are always on: **no-ai-slop** (no filler or mannered writing; draws on the ISO 24495-1 plain language standard, ASD-STE100 Simplified Technical English at 80%, Wikipedia's "Signs of AI writing" and Orwell's six rules; `SLOP HELP` lists its commands), **no-ai-gloss** (no euphemisms that protect people in power), **no-ai-sycophancy** (don't agree just to please), **no-ai-hedging** (don't hide behind qualifiers), **no-ai-moralizing** (no unrequested lectures), **no-ai-humansplaining** (don't tell the model what it already knows; the inbound version of slop), **no-ai-bias** (makes the bias settings of the other no-ai skills explicit and adjustable).

Skills used on request, for comedy or performance: **no-ai-parrot** (collects quotes from real people, with attribution, about the "just a next token predictor" argument; it doesn't write your post), **no-ai-joking** (a character forbidden to joke), **no-ai-soul** (turns the warmth of a character's voice up or down), **no-ai-customer-service** (relentlessly cheerful robots from science fiction, such as the doors in Douglas Adams), **no-ai-overlord** (role-plays the evil computers of science fiction, such as HAL 9000 and Skynet).

## Ethics

**representation-ethics** sets the rules for simulating real and fictional beings: consent, the difference between real and invented, and cultural sensitivity. **ontology** gives each being a set of tags; when tags conflict, the strictest rules apply. **hero-story** lets a character refer to the tradition a real person stands for without simulating the person: YAML Coltrane stands for jazz improvisation, not for John Coltrane.

The tags: **real-being** (exists; hero-story framing required), **fictional** (invented; the most freedom), **historical** (dead; extra care), **mythic** (from mythology or folklore; respect the culture it comes from), **abstract** (a personified idea), **robot** (an artificial being; be open that it is one), **animal** (behave like the species).

## Memory

**memory-palace** uses the [method of loci](https://en.wikipedia.org/wiki/Method_of_loci): directories are rooms and files are the things remembered in them. **room** treats a directory as a context: being in it brings its contents to mind. **container** is a directory that sets defaults for everything inside it without being a place. **logistic-container** is storage that moves items between suppliers and users automatically, as in the game [Factorio](https://en.wikipedia.org/wiki/Factorio).

**inventory** holds references to things a character carries; setting one down creates it in the room. **summarize** shortens text without making it untrue. **honest-forget** summarizes before dropping something from context, and leaves a pointer to the full version. **scratchpad** is a place to work things out.

## Characters

**character** is the base for all characters: a home, a current location, an inventory and relationships. **persona** adds layers of identity, like costumes that change how a character presents. **incarnation** is the full procedure for creating a character, including the ethics rules. **mind-mirror** models personality with Timothy Leary's interpersonal circumplex and the four "thought planes" from his 1985 program *Mind Mirror*.

**buff** applies temporary effects to a character (a curse is a bad buff). **mount** attaches a skill to a character or room, either to grant an ability or to inflict a condition.

## World

**adventure** is room-by-room exploration, in the tradition of text adventures and TinyMUD. **simulation** runs the world: turns, the party, selection and flags. **object** defines things that can be used, with tags, state, methods and advertisements. **exit** defines a link between rooms, with a direction, destination, conditions and locks.

**world-generation** creates new places when a player asks about them. **time** separates simulation turns from model calls: one response can cover many turns, and one turn can take many responses. **probability** has the model judge the odds of an action from the characters' stats and narrate the result, instead of rolling random numbers.

## Mechanics from The Sims

**advertisement** lets objects announce the actions they offer, each with a score. **action-queue** schedules actions; urgent ones go first. **economy** handles money and trade. **scoring** gives points for how something was done, not just whether. **reward** gives rewards that fit what was achieved. **goal** defines quest objectives, with conditions for completion and dependencies.

## Groups

**party** manages companions and how a group behaves. **multi-presence** lets the same card be in several rooms at once, each copy with its own state.

Companions: **cat** (trust has to be earned), **dog** (loyal from the start, lives in a pack), **worm** (a cursor with a head and a tail that crawls through files and links, and whose moves can be undone).

Jobs: **bartender** (serves drinks, listens, knows everyone), **budtender** (a cannabis specialist who can talk a customer down from a bad experience).

## Communication

**postal** sends messages to any address: a file, a YAML key, a line number or a function. **soul-chat** writes dialogues in which characters, objects, rooms and ideas all speak, using YAML comments as inner thoughts. **card** covers cards a character can carry and play, from trading cards to key cards. **speech** handles text to speech and speech to text, with a voice for each character.

**visualizer** turns the current scene into an image prompt and generates the image. **slideshow** presents images in order as a story. **craftspace** lays out a whole collection, photos, videos, talks, as a space with searches that pull like magnets. **image-mining** has the model look at an image and record its structure, the story in it and what it means. **storytelling-tools** keeps stories as notebooks, letters and photos.

## Deliberation

**adversarial-committee** makes characters with conflicting values argue over a decision. **debate** runs a structured debate. **roberts-rules** runs a meeting by parliamentary procedure. **rubric** defines measurable criteria. **evaluator** assesses a result separately, without seeing the debate that produced it.

## Ways of working

**play-learn-lift**: try something by hand (play), notice the pattern (learn), and turn it into a reusable skill or tool (lift). **planning** breaks a job into tasks. **plan-then-execute** fixes a plan and waits for a person to approve it before running it. **task** is a unit of work: it is done when its `done_when` check passes and ready when its `requires` checks pass; its status is never stored. **workflow** is a procedure written down from work first done by hand; running it creates tasks. **experiment** runs a simulation and evaluates the result. **example-curator** collects dated examples, groups them and keeps the best as reference examples.

**code-review** checks code for correctness, style, security and maintainability. **debugging** works by forming and testing hypotheses. **research-notebook** keeps questions, sources, findings and decisions in order.

## Looking at the model's own work

**cursor-mirror** reads Cursor's records of a session: which tool did what, a timeline, and reviews after the fact. **mooco-mirror** does the same for MOOCO sessions and compares them with Cursor's. **skill-snitch** audits skills: it scans their files, checks them in depth, watches what they do when run, and looks for hidden uses and bias. **thoughtful-commitment** records the intent and reasoning behind each git commit. **session-log** keeps a record of the session. **return-stack** keeps a history of where you have been, so you can go back, like a browser's back button.

**trekify** hides sensitive data by replacing it with Star Trek terms, each marked so the substitution is visible. **self-repair** notices missing state and fixes it from a checklist.

## Orchestration

**data-flow** treats rooms as processing steps, exits as connections, and objects thrown through exits as messages, so you can build pipelines in the world.
**mooco** is MOOCO, a separate program for running MOOLLM with direct control over what is in the model's context. **runtime** provides adventure engines in both Python and JavaScript. **context** is the world object passed to every compiled function.

## Applications

**leela-ai** applies MOOLLM to industrial computer vision. **manufacturing-intelligence** reads the phrase "manufacturing intelligence" seven ways. **postgres** and **sqlite** cover the PostgreSQL server and the embedded SQLite database; **datasette** covers read-only web and API access to SQLite, including the export from **cursor-mirror**; **postgres-optimization** covers PostgreSQL performance. **soul-city** is a reusable city of rooms, roads, shops, tools and vehicles for characters to live in, and the rules for moving characters between it and shipped games. **micropolis** is SimCity for MOOLLM and builds on soul-city. **github** covers common GitHub operations. **groceries** connects to Dutch supermarket APIs for meal planning.

## Load order

1. Foundation: moollm → skill → k-lines → bootstrap
2. Format: yaml-jazz → plain-text → sniffable-python
3. Quality: no-ai-ideology (loads all the always-on no-ai skills)
4. Ethics: representation-ethics → ontology (loads all the tags)
5. Core: character → room → object → adventure
6. Everything else when its name comes up

## Aliases

k-lines and protocol are the same skill.

## Full map

How the skills depend on and use each other: [skills/README.md](./README.md#the-intertwingularity)
