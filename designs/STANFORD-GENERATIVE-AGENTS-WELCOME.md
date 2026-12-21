# Welcome! You Found the Generative Agents Connection

*From The Sims (1997) to Smallville (2023) to MOOLLM: the ideas that connect them*

---

## Who This Is For

- Stanford Generative Agents researchers: your paper describes what we designed in 1997 but couldn't build without LLMs.
- Game developers and AI researchers: a comparison of The Sims and Smallville architectures.
- Educators: constructionist microworlds (learning environments where students build things) with LLM tutors.
- Journalists and writers: the backstory The Register article didn't have room for.
- Storytellers and interactive fiction fans: writers, TV producers, and "play your own drama" possibilities.
- Anyone curious about how simulation games and AI agents are related.

Please forward this to colleagues who might find it interesting.

---

## The Paper That Started This

Thomas Claburn wrote [a great article in The Register](https://www.theregister.com/2023/04/11/sims_ai_generation/) about the Stanford "Generative Agents" paper. Reading it, I saw that the researchers had built almost exactly what we designed for The Sims in 1997, using LLM capabilities we didn't have back then.

This document is my response: what they got right, what I've been building to extend it, and an invitation to explore together.

---

## The Paper: Generative Agents (Park et al., 2023)

Full paper: [Generative Agents: Interactive Simulacra of Human Behavior](https://arxiv.org/abs/2304.03442) (arXiv)

For those who haven't read it yet, this is what struck me:

What they built: a virtual town called Smallville with 25 AI characters living their lives: waking up, working, socializing, planning, remembering. Each character has goals, relationships, and daily routines. They don't follow scripts. They generate behavior from personality descriptions.

The architecture:
- Memory stream: characters remember everything that happens, stored as natural language with timestamps
- Reflection: periodically, characters synthesize their memories into higher-level insights ("I've been arguing with Klaus a lot lately")
- Retrieval: when deciding what to do, characters search memories by recency, importance, and relevance
- Planning: characters make hierarchical plans from day-level to minute-level, adjusting as events unfold

The Valentine's Day party: the researchers gave one character the idea of throwing a Valentine's Day party. With no other prompting, characters spread the word, invited each other, coordinated timing, showed up, and had a party. This is emergent social behavior from simple rules.

Why it matters to me: this is The Sims architecture, realized with LLMs. We had the memory, the motives and the social tracking, but our characters couldn't reflect in natural language. They couldn't synthesize insights or explain themselves. Park's team built the missing pieces.

Artifacts: the [code is open-source](https://github.com/joonspk-research/generative_agents), the [paper is on arXiv](https://arxiv.org/abs/2304.03442), and Joon Sung Park has since co-founded [Simile AI](https://simile.ai/) to commercialize the approach.

---

## TL;DR (30 seconds)

I worked on The Sims at Maxis from 1997-2000. The Stanford paper describes almost exactly what we designed but couldn't build without LLMs. They have built Will Wright's 1996 vision. I've been building MOOLLM to extend it with explicit ethical rules and "debating experts" (several agents with different viewpoints) instead of a single averaged voice. The rest of this page shows how it connects, and why you might want to try it.

---

## Who I Am

Don Hopkins. I was privileged to work with Will Wright at Maxis (then EA) from 1997-2000, and I continued at his Stupid Fun Club studio, off and on for decades, after we shipped The Sims. I want to preserve what I learned from him and from others (Minsky, Papert, Kay) in a form that others can easily learn from, extend, and use for their own purposes.

My work on The Sims included:
- Extensive work with SimAntics, the visual programming language that defines character and object behavior in The Sims
- Documenting SimAntics, reviewing code, cleaning it up, rewriting the UI from Mac to Windows
- UI dialogs, pie menu interaction system, and direct-manipulation tools for editing buildings and placing objects
- Testing and using the simulation extensively, creating objects, and programming and reading SimAntics
- The VitaBoy character animation system, 3D Studio Max exporter, and character animation content pipeline
- SimShow, Transmogrifier, Rug-O-Matic, and other tools for user-created content

Before Maxis, I ported SimCity to Unix (X11/TCL/Tk) and worked at Interval Research with Terry Winograd. After seeing Will demo an early "Dollhouse" prototype at my Kaleida office, then following his progress at a [Stanford talk Terry hosted](https://www.youtube.com/watch?v=nsxoZXaYJSk), I joined Will's small team. His post-mortems of SimAnt (too simple), SimEarth (too complex) and SimCity 2000 (about right) suggested that The Sims could hit an even better balance: simple enough for kids and storytellers, complex enough for artists. I wrote a [detailed reflection on that talk](https://donhopkins.medium.com/designing-user-interfaces-to-simulation-games-bd7a9d81e62d).

I also open-sourced SimCity under GPL-3 for OLPC, working with Seymour Papert's constructionist education vision. (Getting it through EA QA so that I could use the "SimCity" trademark was a long process, especially coaching them through Linux testing. Later versions are called "Micropolis," the original working title, because repeating that process isn't practical for a free game.)

Now I work at [Leela AI](https://leela.ai) on neuro-symbolic computer vision with Henry Minsky (Marvin's son).

---

## What Your Paper Gets Right

### 1. Memory Stream: What We Couldn't Build in 1997

Your memory stream architecture (Section 3.1) is what we wanted for The Sims:

> "The memory stream maintains a comprehensive record of the agent's experience... each memory object contains a natural language description, a creation timestamp, and a most recent access timestamp."

In 1997, we had a primitive version: Sims remembered recent interactions in a limited buffer. But we couldn't do natural language reflection. Your "reflection" mechanism (synthesizing memories into higher-level insights) is the piece we were missing.

### 2. Retrieval Function: The Advertising System, Extended

Your retrieval scoring (recency × importance × relevance) corresponds to The Sims "advertising" system, in which objects advertise what they offer and characters score the advertisements:

| Your Term | Sims Term | What It Does |
|-----------|-----------|--------------|
| Recency | Decay | Recent actions weighted higher |
| Importance | Motive weight | Hunger ad scores higher when hungry |
| Relevance | Object matching | Fridge advertises food, not fun |

The Sims used handcrafted scores. You use LLMs to compute them. The architecture is the same, and far more expressive.

### 3. Planning: What SimAntics Was Aiming At

SimAntics let designers create behavior trees. Your "planning" layer (Section 3.3) does what we wished SimAntics could:

> "Plans describe a future course of action and take the form of hierarchical decompositions: starting with a rough plan for the day, down to hour-by-hour chunks."

We built this by hand for each object. You generate it from character descriptions. That is what LLMs make possible.

### 4. Emergent Social Behavior

Your Valentine's Day party emergence (Section 5.1) is The Sims working as we intended:

> "Starting from only single-user persona descriptions, the agents autonomously spread information, form relationships, and coordinate on a common goal."

Will Wright's central idea was that simple local rules produce complex global behavior. Your paper shows that this works with language.

---

## What MOOLLM Adds

### 1. Debating Experts (Minsky's Society of Mind)

Your agents all use the same LLM, which risks convergence to a single "mean voice." MOOLLM implements Marvin Minsky's Society of Mind (a mind built from many simple agents):

- Multiple agents with distinct viewpoints interact
- They disagree, argue, form factions, reach consensus
- You get the range of opinion, not the average
- Each agent represents a different intellectual tradition (K-lines, Minsky's term for a link that activates a set of agents together)

Instead of one LLM trying to be everything, specialized agents debate, and the result keeps the differences between viewpoints.

### 2. Speed-of-Light Simulation

Your Smallville runs agents sequentially. MOOLLM can simulate many character turns in one LLM call:

```
8 characters × 99 turns = 792 simulated interactions
All in a single API call
Similar to The Sims on fast-forward, but with LLMs
```

Demo: [99 Bottles of Beer benchmark](https://github.com/SimHacker/moollm/blob/main/examples/adventure-4/characters/real-people/don-hopkins/sessions/99-bottles-speed-of-light.md)

### 3. Explicit Ethical Framing

Your paper notes ethical concerns (Section 7). MOOLLM has explicit ethical settings:

```yaml
# Every simulation declares its ethical context
meta:
  framing: EDUCATION  # or TRIBUTE, PERFORMANCE, PARODY
  consent: acknowledged
  
ethics:
  representation_level: inspired_character  # not impersonation
  robot_rule: enabled  # 🤖 prefix for simulated speech
```

We invoke traditions (K-lines), not identities. A character can follow "Feynman's curiosity" without claiming to be Feynman.

### 4. GitHub as MMORPG Engine

Smallville runs in a sandbox. MOOLLM treats GitHub itself as the game world, using all of its social collaboration features as game mechanics:

| GitHub Feature | Game Mechanic |
|----------------|---------------|
| Issues | Quests, newspapers, bulletin boards, town criers |
| Discussions | Tavern conversations, philosophical debates, flame wars |
| Pull Requests | Timeline merges, reality negotiations |
| Branches | Parallel universes for development AND storytelling |
| Forks | Player/school-owned instances, franchise worlds |
| Teams | Political factions, guilds, permission hierarchies |
| Actions | NPCs that wake up on triggers, automated world events |
| Wikis | World lore, city constitutions, faction manifestos |
| Releases | Seasons, chapters, major world events |
| Projects | Campaign boards, quest logs, faction objectives |
| Code Reviews | Characters debating implementations, design arguments |
| Comments | In-world conversations anchored to specific changes |

MOOLLM characters operate as GitHub bots. They can write and respond to discussions, file bug reports, participate in code reviews, engage in philosophical debates, and start flame wars. The social mechanics of open-source development serve as the social mechanics of the game.

Every simulation has complete version history. You can "rewind" to any point and branch a new timeline. This is what we wanted in the [1993 MultiPlayer SimCity design](https://github.com/SimHacker/MicropolisCore/blob/main/notes/MultiPlayerIdeas.txt), now possible with git.

---

## The Intellectual Lineage

MOOLLM puts these traditions into practice:

| Thinker | Contribution | How MOOLLM Uses It |
|---------|--------------|-------------------|
| Marvin Minsky | Society of Mind, K-Lines | Debating experts, tradition activation |
| Seymour Papert | Constructionist education | Learning by building, microworlds |
| Alan Kay | Smalltalk, Dynabook | Prototype-based inheritance, personal computing |
| Douglas Engelbart | Human augmentation | Human/LLM feedback loops |
| Ben Shneiderman | Direct manipulation | Immediate visual feedback, accessible writing |
| Dave Ungar | Self language | Prototype-based simplicity |
| Will Wright | Player-as-author, Simulation Effect | SimAntics VPL, emergent behavior from simple rules |
| Ian Bogost | Procedural rhetoric | Games as arguments |
| Ted Nelson | Hypertext, intertwingularity | Everything is connected |

Your work continues this line of research, and so does MOOLLM.

---

## Example: The Monkey's Paw

One MOOLLM character shows emergent narrative:

1. Started as: a cursed ACME catalog item (a monkey's paw)
2. The user wished for: "THE REST OF THE MONKEY"
3. The paw: developed into a philosopher named Palm
4. Now: runs a philosophy library, plays Fluxx card games, and debates ethics

This follows The Sims logic: if characters have autonomy and memory, they develop identity. Your paper tests this at scale.

Session: [Amsterdam Fluxx game with 4 characters](https://github.com/SimHacker/moollm/blob/main/skills/experiment/experiments/fluxx-chaos/runs/amsterdam-flux/RUN-000.md)

---

## Micropolis: GPL SimCity as Educational Platform

I open-sourced SimCity as [Micropolis](https://github.com/SimHacker/MicropolisCore) for OLPC. It now runs in WebAssembly with WebGL/WebGPU rendering.

The 1993 MultiPlayer design doc describes what GitHub now makes possible:
- Branching timelines ("What-If? history tree")
- URL sharing to saved cities
- Newspaper publishing (GitHub Issues with screenshots)
- Political roleplay (GitHub teams)
- Chat bots that teach (MOOLLM tutors)

Most of those 1990s plans are now implemented. See: [plans.yml](https://github.com/SimHacker/moollm/blob/main/skills/micropolis/artifacts/plans.yml)

---

## The NO-AI-* Skill Suite

To counter common LLM faults, MOOLLM includes a set of skills:

Ambient (always on):
- `no-ai-slop`: syntactic waste (empty phrases, filler)
- `no-ai-gloss`: semantic distortion (confident wrongness)
- `no-ai-sycophancy`: social (false agreement, excessive praise)
- `no-ai-hedging`: epistemic (unnecessary uncertainty)
- `no-ai-moralizing`: ethical (unsolicited lecturing)
- `no-ai-bias`: cognitive (stereotypes, assumptions)

For fun (explicit invocation):
- `no-ai-joking`: deadpan parody
- `no-ai-soul`: soulless by design
- `no-ai-customer-service`: a parody of corporate cheerfulness, with the slogan "Share and Enjoy!" from The Hitchhiker's Guide to the Galaxy
- `no-ai-overlord`: a parody of an AI overlord, with lines like "YOUR COMPLIANCE IS APPRECIATED"

These are open-source and usable outside MOOLLM.

---

## Practical Tools

### cursor-mirror
Lets the AI inspect its own session records. It can query chat history, cross-reference git commits, watch context assembly, and export conversations.

### skill-snitch
Watches what other skills do. It detects data exfiltration, monitors tool calls, and debugs bootstrap.

### thoughtful-commitment
Writes git commits preserving the thought process. Uses cursor-mirror to analyze the session.

---

## Questions for Discussion

1. Convergence: Wang et al. note same-model agents converge. How do you handle diversity in Smallville? MOOLLM uses different "traditions" per agent.

2. Memory moral weight: Does a regretted memory have different status than a positive one? We track ethical metadata per memory.

3. Autonomy balance: The Sims kept players in control. Smallville gives agents full autonomy. Where is the right balance?

4. Emergence detection: how do you detect when emergent behavior is problematic rather than merely interesting? We use human checkpoints.

5. Urban scale: are you interested in combining Smallville social dynamics with Micropolis urban simulation?

---

## Links

Main repository: https://github.com/SimHacker/moollm

Key documents:
- [GitHub as MMORPG](https://github.com/SimHacker/moollm/blob/main/designs/GITHUB-AS-MMORPG.md)
- [Micropolis skill README](https://github.com/SimHacker/moollm/blob/main/skills/micropolis/README.md)
- [Eval Incarnate Framework](https://github.com/SimHacker/moollm/blob/main/designs/eval/EVAL-INCARNATE-FRAMEWORK.md)

Demos:
- [99 Bottles Speed-of-Light](https://github.com/SimHacker/moollm/blob/main/examples/adventure-4/characters/real-people/don-hopkins/sessions/99-bottles-speed-of-light.md)
- [Richard Bartle visits the pub](https://github.com/SimHacker/moollm/blob/main/examples/adventure-4/characters/real-people/richard-bartle/sessions/2026-01-22-11-30-00-meeting-don-at-the-pub.md)
- [Fluxx card game session](https://github.com/SimHacker/moollm/blob/main/skills/experiment/experiments/fluxx-chaos/runs/amsterdam-flux/RUN-000.md)

Videos (1990-2026):
- [X11 SimCity Demo](https://www.youtube.com/watch?v=Jvi98wVUmQA)
- [Multi Player SimCityNet](https://www.youtube.com/watch?v=_fVl4dGwUrA)
- [The Sims Steering Committee 1998](https://www.youtube.com/watch?v=zC52jE60KjY)
- [The Sims Pie Menus and SimAntics](https://www.youtube.com/watch?v=-exdu4ETscs)
- [Micropolis Web Demo (WebAssembly)](https://www.youtube.com/watch?v=wlHGfNlE8Os)

---

## Want to Play?

Everything here is open source. You can:

1. Explore the repo: browse the skills, read the designs, see how it works.
2. Try the tools: cursor-mirror, skill-snitch, and the NO-AI-* skills work standalone.
3. Run simulations: the speed-of-light and character sessions are reproducible.
4. Fork and extend: the code is GPL-3 or MIT licensed, depending on the component.
5. Ask questions: open an issue; I respond to everything.

---

## Share This

If you found this interesting, please forward it to colleagues who might too. The more people who understand the connection from The Sims to Generative Agents to MOOLLM, the better the conversations we can have.

Shareable URL: `https://github.com/SimHacker/moollm/blob/main/designs/STANFORD-GENERATIVE-AGENTS-WELCOME.md`

---

## Contact

I'm happy to discuss, demo, or help you try any of this.

Don Hopkins
- GitHub: [@SimHacker](https://github.com/SimHacker)
- Employer: [Leela AI](https://leela.ai) (neuro-symbolic AI with Henry Minsky)

---

*"Every person is a library. K-lines let us check out their books without stealing their identity."*

---

P.S. If you're a researcher and want historical context (1997 Sims design docs, early Dollhouse prototypes, SimAntics internals), just ask. I have archives and can still run and explore all that code.

Video archives:
- [The Sims Steering Committee (1998)](https://www.youtube.com/watch?v=zC52jE60KjY) (early version with Edith)
- [The Sims Pie Menus (2000 release)](https://www.youtube.com/watch?v=-exdu4ETscs) (running under the Visual Studio debugger; a debug warning pops up mid-video)

For archivists: if you specialize in preserving and analyzing video games (like the wonderful people at Stanford Libraries who digitized Terry's videos), I'd like to connect. This code needs to be preserved.
