# The Sims → MOOLLM Design Index

How the architecture of The Sims influences MOOLLM. The people whose work it draws on: Chris Trottier, Will Wright, Jim Mackraz, Jamie Doornbos, Eric Bowman, Patrick J Barrett III and Don Hopkins.

## The Inheritance

The Sims (1997-2000) had to solve three problems in simulating people: making characters feel alive, balancing player control with the characters' own autonomy, and making a simulation work as storytelling. MOOLLM reuses these solutions, translated for LLMs.

---

## Document Index

### Core Design Documents

| Document | Sims Concept | MOOLLM Application |
|----------|--------------|-------------------|
| [sims-will-wright-microworlds-1996.md](./sims-will-wright-microworlds-1996.md) | Will Wright's Stanford lecture | Toys versus games, distributed AI, Trurl's vision (the machine in Stanislaw Lem's story that builds a whole kingdom inside a box) |
| [MEDIUM-RESCUE.md](./MEDIUM-RESCUE.md) | Getting the writing off Medium | Article layers 1996/2000/2023, recovery from the Wayback Machine, Edith |
| [sims-maxis-requirements.md](./sims-maxis-requirements.md) | Seven Points of Sim | Core design principles |
| [sims-happy-friends-home.md](./sims-happy-friends-home.md) | Project X proposal | Three Pillars, plug-ins |
| [sims-find-best-action.md](./sims-find-best-action.md) | Autonomy algorithm | Action queue, advertisements |
| [sims-astrology.md](./sims-astrology.md) | Astrillogical Signs discovery | K-lines, the Simulator Effect, implication over simulation |

### System-Specific Documents

| Document | Covers | Key MOOLLM Mappings |
|----------|--------|---------------------|
| [sims-pie-menus.md](./sims-pie-menus.md) | Pie menus, memory palaces | CARD.yml, filesystem navigation |
| MicropolisCore `documentation/designs/piecraft/` | Runtime-editable pies, UI design literacy | Prosumer authoring; see interaction-design-articles-index #13 |
| [sims-simantics-vm.md](./sims-simantics-vm.md) | SimAntics programming | Skills as programs, LLM as VM |
| [sims-object-model.md](./sims-object-model.md) | Objects, properties | YAML files, CARD.yml |
| [sims-social-system.md](./sims-social-system.md) | Relationships, groups | Guest book, party skill |
| [sims-personality-motives.md](./sims-personality-motives.md) | Needs, traits | CHARACTER.yml, SIMS-TRAITS |
| [sims-room-spatial.md](./sims-room-spatial.md) | Rooms, routing | ROOM.yml, exits |
| [sims-time-events.md](./sims-time-events.md) | Time, disasters | Speed of Light, economy |
| [sims-edith-editor.md](./sims-edith-editor.md) | Live debugging | Files as inspectable state |
| [sims-animation-visuals.md](./sims-animation-visuals.md) | Animation, balloons | Prose description |
| [sims-portable-objects.md](./sims-portable-objects.md) | Carrying, inventory | File containment, inventory.yml |
| [sims-services-economy.md](./sims-services-economy.md) | Money, bills, disasters | economy skill, events |

### Related Projects

| Document | Covers | Key MOOLLM Mappings |
|----------|--------|---------------------|
| [don-hopkins-projects.md](../don-hopkins-projects.md) | NeWS, PSIBER, HyperTIES, iLoci | Full project lineage |
| MicropolisCore `documentation/designs/piecraft/RELATED-PROJECTS.md` | PieCraft, aQuery, VoyStick, Unity pies | Prosumer UI; canonical in MicropolisCore |
| [simcity-multiplayer-micropolis.md](./simcity-multiplayer-micropolis.md) | SimCityNet, OLPC, Sugar, What-If branching | Collaboration, voting, journaling |

### Academic Descendants

| Document | Covers | Key MOOLLM Mappings |
|----------|--------|---------------------|
| [../ethics/GENERATIVE-AGENTS-SMALLVILLE.md](../ethics/GENERATIVE-AGENTS-SMALLVILLE.md) | Stanford's "Generative Agents" (2023), The Sims with LLMs | Memory, reflection, emergence, ethical scaffolding |

**Note:** Park & Bernstein's "Generative Agents" work explicitly draws from The Sims. Their Smallville has the Sims architecture with LLMs in place of SimAntics, which carries out Will Wright's 1996 microworlds vision 27 years later.

### More Documents

| Document | Covers | Key MOOLLM Mappings |
|----------|--------|---------------------|
| [sims-team-history.md](./sims-team-history.md) | Team credits, naming saga, Maxis/EA timeline | Ethics, books, legacy |
| [sims-inclusivity.md](./sims-inclusivity.md) | LGBTQ+, gender, tolerance | Representation ethics |
| [sims-queer-identity-formation.md](./sims-queer-identity-formation.md) | "Did The Sims Make You Gay?" video essay | Identity, mirror stage, Lacan, Althusser |
| [sims-tiny-life.md](./sims-tiny-life.md) | Indie Sims-like, pixel art, modding | Community, abstraction, solo dev |
| [sims-0-the-missing-game.md](./sims-0-the-missing-game.md) | LCP 1985 to The Sims 2000 | The dropped LCP sequel, Alter Ego, Jones, Tamagotchi, the game Creatures shipping character export in 1996 |
| [pkd/](../pkd/) (moved out of this folder) | Philip K. Dick, 1963/1965/1969/1977 | Layouts as rule sets, the aftermarket, the incompatible-doll wager, the watching mind, captured purpose, the regression of form |

---

## Quick Reference: Sims → MOOLLM

| Sims Concept | MOOLLM Implementation |
|--------------|----------------------|
| **SimAntics tree code** | Skill prose in SKILL.md |
| **Tree tables** | CARD.yml advertised methods |
| **Primitives** | LLM semantic understanding |
| **Object properties** | YAML files |
| **GUIDs** | File paths |
| **Function tables** | CARD.yml methods |
| **Motives (needs)** | [needs](../../skills/needs/) skill |
| **Mood** | Emergent from narrative |
| **Happy weights** | Character priorities |
| **Personality traits** | SIMS-TRAITS.yml |
| **Skills** | Character capabilities |
| **Aspirations** | Long-term goals |
| **Relationship matrix** | relationships in CHARACTER.yml |
| **Room score** | atmosphere in ROOM.yml |
| **Routing** | exits in ROOM.yml |
| **Portals** | Directory structure |
| **Multi-level** | Subdirectories |
| **Advertisements** | CARD.yml satisfies |
| **Check trees** | Preconditions + LLM evaluation |
| **Attenuation** | Location paths + distance |
| **Action queue** | [action-queue](../../skills/action-queue/) skill |
| **Find Best Action** | LLM motivation reasoning |
| **Thought balloons** | MIND-MIRROR.yml |
| **Speech icons** | Actual dialogue |
| **Censor blur** | Tasteful narration |
| **Animation** | Prose description |
| **Edith inspector** | Reading YAML files |
| **Tree tracing** | [return-stack](../../skills/return-stack/) |
| **Simulation constants** | Skill parameters |
| **Fast-forward** | [speed-of-light](../../skills/speed-of-light/) |
| **Cheats** | Direct YAML editing |
| **Portable objects** | inventory.yml, containment |
| **Carrying animations** | Narrative description |
| **Standard heights** | Surface types in ROOM.yml |
| **Money/funds** | economy.yml, semantic wealth |
| **Bills** | maintenance in ROOM.yml |
| **Services (maid, etc.)** | Service NPC patterns |
| **Disasters** | Crisis events, grue pattern |
| **Careers** | career.yml in character |
| **Depreciation** | condition, wear_pattern |
| **Multiplayer SimCity** | Collaborative sessions |
| **Voting dialogs** | party skill, consensus |
| **Journaling** | Session logs, essays |
| **What-If branching** | Git history, fork points |
| **Newspaper publishing** | Session logs as newspapers |
| **Geo-blogging** | ROOM.yml annotations |
| **Sugar activities** | Sessions not applications |
| **Open the hood** | Skills as visible rules |
| **Pie menus** | CARD.yml advertised methods |
| **Mouse-ahead** | CLI command patterns |
| **Build mode** | Directory/file creation |
| **Same-sex relationships** | No identity constraints |
| **Masking (McCloud)** | Abstract characters, rich world |
| **Simulator Effect** | Player imagination completes simulation |
| **Astrillogical Effect** | Perceived effect exceeds computed effect (zodiac = K-line) |
| **Society of Mind** | [skills/society-of-mind/](../../skills/society-of-mind/): Minsky's agents, Sims motives |
| **Constructionism** | Play → Learn → Lift |
| **Procedural rhetoric** | Values encoded in mechanics |
| **Fan Simulation** | Ethical character representation |
| **Heisenberg Headbutt** | Emergent consciousness |
| **Real cat GPS** | Pip's territorial analysis |
| **Tiny Life** | Indie pixel art abstraction |
| **iSmell rejection** | Not every tech needs integration |
| **Patrick Kelly leak** | Online pivot lessons |
| **Maxis Emeryville closure** | Team diaspora, legacy preservation |
| **Mental model compiler** | Skills compile to player understanding |
| **Toys not games** | Open-ended rooms, player-defined goals |
| **Calvin Syndrome** | Let players break things to trust simulation |
| **Julie Doll lesson** | Structural ambiguity, leave room for imagination |
| **Backseat driver** | Social facilitation, dialogue around gameplay |
| **Trurl's invention** | MOOLLM as box with kingdom inside |

---

## The Key Translations

### 1. SimAntics → Skills

Before: visual programming nodes. After: prose instructions in Markdown.

Both are programs for character behavior. The interpreter changed from a custom VM to an LLM.

### 2. Object Model → YAML Files

Before: binary resources with GUIDs. After: text files with paths.

Both define objects with properties and behaviors. The format changed from binary to human-readable.

### 3. Numeric Motives → Semantic Needs

Before: `hunger = 45` (numeric). After: `hunger: moderate, satisfied by breakfast` (semantic).

Both track character motivation. The representation changed from numbers to meaning.

### 4. Tree Tracing → Conversation

Before: step through nodes in a debugger. After: ask the LLM "why did this happen?"

Both enable understanding causality. The interface changed from visual to verbal.

### 5. Animation → Description

Before: 3D mesh and motion data. After: "Palm crossed the room, tail swinging"

Both communicate action. The medium changed from visual to prose.

---

## The Preserved Principles

These principles carry over from The Sims to MOOLLM:

1. Characters have inner lives: needs, personality, goals.
2. Behavior comes from motivation. It isn't scripted.
3. Space shapes behavior: rooms, routing, accessibility.
4. Time matters: decay, schedules, crises.
5. Social dynamics are central: relationships, groups, reputation.
6. The world is inspectable, with no hidden state.
7. The world is editable: any part can be changed.
8. Autonomy and control are balanced: player agency alongside character agency.

---

## The New Capabilities

MOOLLM adds what The Sims couldn't have:

1. Natural language understanding, with no predefined options.
2. Arbitrary reasoning: any logic, with no tree required.
3. Real dialogue in actual words, not icons.
4. Meta-cognition: characters can reflect on themselves.
5. Prose as visualization: description can be as rich as graphics.
6. Unlimited primitives: any operation that can be described in English.
7. Speed of light: 33 turns in one call.

---

## Historical Context

```
1987: Jeff Braun and Will Wright co-found Maxis
1989: SimCity, a city simulation with emergent behavior
1989: Don Hopkins plays SimCity at 5:37 AM and is inspired by it
1993: SimCityNet demonstrated at InterCHI '93
1995: Project X proposal begins
1996: Happy-Friends-Home document
1996-04-26: Will Wright lectures at Stanford, previews "Dollhouse" prototype
1997: EA acquires Maxis
1997: Find Best Action algorithm
1997: Don joins The Sims team at Maxis
1998-1999: SimAntics development, The Naming Saga
2000: The Sims ships, 16 million copies
2000-2020: Expansion packs, sequels, spin-offs
2002: The Sims Online
2004: The Sims 2
2006: Will Wright emails "I'd really like to see this happen"
2006-2008: OLPC Micropolis, Walter Bender correspondence
2008: Will Wright leaves Maxis for Stupid Fun Club
2008: SimCity open sourced as GPL Micropolis
2009: The Sims 3
2012-2013: Patrick Kelly leak reveals Sims 4 online pivot
2014: The Sims 4
2015: Maxis Emeryville shuts down
2016: The Sims 4 gender inclusivity update
2022-2024: LLM capabilities mature
2024: Life by You cancelled
2025: BBC Documentary on The Sims
2025-2026: MOOLLM, the Sims architecture with LLMs
```

---

## The People

### Core Sims Team

| Person | Nickname | Role |
|--------|----------|------|
| **Will Wright** | "Code for Food" / "Immoral Compass" | Creator, game design vision |
| **Chris Trottier** | "Moral Compass" | Lead Designer (1997-2008), Will's essential partner, "Tuned Emergence" |
| **Jim Mackraz** | "Will Whisperer" / "Tricky Bit" | Development Director, CTG Team Leader; Amiga OS lead dev, Amazon Kindle Fire director |
| **Jamie Doornbos** | "Soul of the Sims" | Lead programmer, SimAntics |
| **Eric Bowman** | "Bobo" | C++ architecture |
| **Don Hopkins** | none listed | Pie menus, animation, tools |
| **Patrick J Barrett III** | "Sim Brains" | SimAntics programmer |
| **Ocean Quigley** | "Holodeck" | 3D art director |
| **Charles London** | "Make It Blue" | Zen art director |
| **Jerry Martin** | "Boom Bam Boom" | Composer |
| **Roxy Wolosenko** | "First Sims Mom" | Lead designer |
| **Claire Curtin** | "Second Sims Mom" | Simlish, constructionism |
| **Luc Barthelet** | "Mathamaticagician" | Executive champion |

### Mentors & Influences

| Person | Domain | MOOLLM Influence |
|--------|--------|------------------|
| **Ben Shneiderman** | HCIL, UI research | Pie menus, direct manipulation |
| **Ken Perlin** | Procedural graphics | Noise, spline reticulation |
| **Scott McCloud** | Comics theory | Masking, empathy, abstraction |
| **Stanislaw Lem** | Sci-fi, systems | Cyberiad, consciousness |
| **Philip K Dick** | Sci-fi, paranoia | Perky Pat, the layout doll in his novel, leading to The Sims |
| **Alan Kay** | OOP, education | Constructionism, "open the hood" |
| **Walter Bender** | OLPC, Sugar | Journaling, activities |
| **Seymour Papert** | Constructionism | Play → Learn → Lift |

---

## See Also

- [MOOLLM-EVAL-INCARNATE-FRAMEWORK.md](../MOOLLM-EVAL-INCARNATE-FRAMEWORK.md#simcity-the-sims-and-the-simulator-effect): the full Sims analysis
- [The Simulator Effect](../eval/EVAL-INCARNATE-FRAMEWORK.md#the-simulator-effect): Will Wright's idea
- [marathon-session.md](../../examples/adventure-4/characters/real-people/don-hopkins/sessions/marathon-session.md): Sims principles used in a session

---

## Reading Order

**For newcomers to The Sims:**
1. [sims-will-wright-microworlds-1996.md](./sims-will-wright-microworlds-1996.md) (Will Wright's own explanation)
2. [sims-maxis-requirements.md](./sims-maxis-requirements.md) (philosophy)
3. [sims-happy-friends-home.md](./sims-happy-friends-home.md) (the original vision)
4. [sims-find-best-action.md](./sims-find-best-action.md) (the core algorithm)

**For system-specific deep dives:**
1. [sims-simantics-vm.md](./sims-simantics-vm.md) (the behavior system)
2. [sims-personality-motives.md](./sims-personality-motives.md) (character modeling)
3. [sims-social-system.md](./sims-social-system.md) (relationships)

**For implementation details:**
1. [sims-object-model.md](./sims-object-model.md) (data structures)
2. [sims-room-spatial.md](./sims-room-spatial.md) (world structure)
3. [sims-edith-editor.md](./sims-edith-editor.md) (debugging)
4. [sims-portable-objects.md](./sims-portable-objects.md) (containment)
5. [sims-services-economy.md](./sims-services-economy.md) (economy)

**For context and history:**
1. [sims-team-history.md](./sims-team-history.md) (Maxis/EA timeline, personnel)
2. [sims-inclusivity.md](./sims-inclusivity.md) (gender and identity)
3. [sims-tiny-life.md](./sims-tiny-life.md) (indie Sims alternatives)

---

The Sims was about simulating people. MOOLLM is about understanding them.
