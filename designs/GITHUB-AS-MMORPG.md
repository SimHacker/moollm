# GitHub as MMORPG Engine

**Status:** Design Document  
**Date:** 2026-01-31  
**Author:** Don Hopkins  
**Related:** [GIT-AS-FOUNDATION.md](GIT-AS-FOUNDATION.md), [DIGITAL-TOPOLOGY-REPLY.md](DIGITAL-TOPOLOGY-REPLY.md), [STANFORD-GENERATIVE-AGENTS-WELCOME.md](STANFORD-GENERATIVE-AGENTS-WELCOME.md)

---

## The idea

GitHub already has the mechanics of a massively multiplayer online role-playing game (MMORPG).
They just aren't used that way yet. Each GitHub feature can stand for something in a shared
game world:

- Issues: quests, newspapers, town criers, bulletin boards
- Pull requests: proposals to merge one timeline into another, which the players negotiate
- Branches: parallel universes, what-if scenarios, alternate histories
- Forks: school-owned instances, franchise worlds, player shards (separate copies of a world)
- Teams: political factions, guilds, permission hierarchies
- Discussions: town halls, tavern conversations, public debates
- Actions: non-player characters (NPCs) that wake up and do things when triggered
- Projects: campaign boards, quest logs, faction objectives
- Releases: seasons, chapters, major world events
- Stars and watches: followers, subscribers, faction loyalty
- Blame: provenance, who said what and when

A repository's `.git` directory contains every version of every file that ever existed, so going
back to any earlier state of the world is built in.

---

## Why this works

### 1. Already multiplayer

GitHub handles collaboration among millions of developers, who already know how it works. Nobody
has to be taught what `git commit` does.

### 2. Already persistent

Unlike game servers that reset, git history is permanent. Every decision is recorded, every
conversation is archived, and every change to a character is tracked.

### 3. Already free

There are no server costs, hosting fees or scaling problems for the world's owners: Microsoft
pays for the infrastructure. Education accounts get unlimited private repos.

### 4. Already auditable

Every change has an author, a timestamp and an explanation. That suits classrooms, where
students need to show their work, and AI safety, where agent behavior needs to be audited.

### 5. Already forkable

To run your own instance, fork it. To bring in something that happened in another school's
instance, cherry-pick it. To reset to an earlier state, check it out.

---

## Characters as GitHub actors

In this model, characters (human or AI) act through GitHub's own mechanisms:

| A character... | On GitHub |
|---|---|
| Posts to a newspaper | Creates an issue with the `newspaper` label |
| Proposes a city policy | Opens a PR modifying the city's constitution file |
| Joins a faction | Gets added to a GitHub team |
| Remembers something | Commits to their memory file |
| Has a conversation | Comments on an issue, replies in a discussion |
| Takes an action | A GitHub Action triggers, modifies world state, commits the result |
| Dies | Branch archived, tombstone issue created, memories preserved |

---

## The multiverse model

Every branch is a timeline. The game world can fork into parallel versions:

```
main (canonical timeline)
├── what-if/mayor-rejected-railroad
├── what-if/fire-department-never-built
├── classroom/mrs-johnson-period-3
├── classroom/mr-smith-period-5
└── player/alice-solo-exploration
```

Players can explore counterfactuals. Teachers can run controlled experiments. Researchers can
A/B test interventions.

Merging branches reconciles timelines, and resolving the merge conflicts becomes part of the
story.

---

## Educational applications

- History class: fork the 1906 San Francisco earthquake scenario. Students make different
  decisions, and the class compares outcomes across branches.
- Civics class: run a simulated city council. Every vote is a commit and every debate is in the
  issue tracker, so the decision process can be audited.
- Economics class: give different student groups forks of the same starting conditions. Watch
  how different policies lead to different outcomes, and merge the ideas that worked.
- Computer science class: the game is the curriculum. Students learn git by playing and learn
  collaboration by governing a city together.

---

## AI agent integration

AI characters act through the same mechanisms as human players:

1. The agent reads world state (checks out the repo).
2. The agent decides on an action (LLM reasoning).
3. The agent proposes a change (opens a PR or commits).
4. The change is reviewed (by a person or automatically).
5. The change is accepted or rejected (merged or closed).
6. World state updates (a new commit on main).

Each step is a natural place for human oversight. Every AI action leaves a record, and every
decision can be audited, reverted, or learned from.

---

## Relationship to MOOLLM

MOOLLM provides the character simulation layer:
- Personality, memory, relationships, goals
- K-lines for character consistency (Marvin Minsky's term for a memory that reactivates a set
  of related ideas; in MOOLLM, a name that brings a bundle of context back into play)
- Consent and ethics frameworks
- The NO-AI-* skills for quality control (rules against common AI failures such as slop,
  sycophancy and bias)

GitHub provides the world simulation layer:
- Persistence, history, collaboration
- Access control, permissions, moderation
- Forking, branching, merging
- Free hosting at very large scale

Together they combine The Sims (character simulation), LambdaMOO (the text-based shared virtual
world started at Xerox PARC in 1990, which players built from inside) and GitHub.

---

## Proof of concept

Working implementations exist. Characters already interact through GitHub mechanics: newspapers
are published, factions debate, and memories accumulate. What remains is deciding what stories
to tell with it.

---

## Prior art and related work

Many of the pieces exist separately. We haven't found a project that combines them.

### GitHub gamification (exists)

Projects that gamify GitHub contributions:

- Space Commit: winner of the GitHub Actions Hackathon 2021. Contributors become heroes.
- Commit Conquest: leaderboard competition for commits.
- Git-Gamify: a CLI that turns the git workflow into an RPG with levels and achievements.
- GitHub Achievements (2022): official badges for milestones (first commit, Mars missions).
- Profile games: Pacman and Snake played on contribution graphs, dynamic trophies.

Gap: these gamify individual developer metrics, not collaborative world-building.

### GitHub collaborative fiction (exists)

Projects using git for branching narratives:

- Gitaverse Odyssey: each commit is one sentence and branches are parallel universes. It calls
  itself a "gitaverse" of interconnected narratives.
- Collaborative-Fiction: a Rust app for group storytelling.
- Try-Writing-a-Story: learn git by adding to story.md through PRs.
- Passages: a platform for branching collaborative narratives.
- Living Story World: AI-generated illustrated story chapters across universes.

Gap: these lack persistent characters, world simulation, or AI agents.

### GitHub as social simulation (academic research)

The DARPA SocialSim Challenge (2019) treated GitHub as a complex techno-social system:

- 3 million simulated agents producing 30 million actions across 6 million repositories
- The best models sampled from stationary probability distributions per agent
- Finding: GitHub users change behavior slowly, so modeling individuals matters
- Stigmergy approaches (coordination through traces left in a shared environment, as ant
  colonies do) model how developers coordinate

Research on GitHub's network structure:
- Power-law distributions in contributions, followers and watchers
- Geographic distance influences collaboration patterns
- Low reciprocity in social connections

Gap: these simulate developer behavior, not fictional characters role-playing.

### Stanford Generative Agents / AI Town (2023)

The Smallville simulation:

- 25 LLM-powered agents in a virtual town
- An architecture of memory, reflection and planning
- Emergent Valentine's Day party: one agent decides to throw a party, invitations spread, dates
  form, and everyone attends
- Human evaluators found the agents more believable than human role-players

Gap: not on GitHub. It uses a custom simulation engine and has no collaborative forking model.

### Git history as narrative (emerging)

Tools that treat commit history as a story:

- GitNarrative: analyzes repos to generate development stories in several styles
- GitStory: turns repos into cinematic narratives, anime epics and Shakespearean monologues
- git-story: video animations of commit history

Gap: these treat commits as documentation of work, not as fiction.

### LLM training on GitHub (research)

PhD research by Steve Kommrusch, now at Leela AI:

- Training LLMs to fix bugs using GitHub commits, PRs and discussions
- Learning from the conversation around code changes, not just the code
- Understanding why changes were made from issue context
- Extracting repair patterns from commit messages and PR reviews

This connects to GitHub-as-MMORPG: agent characters can learn from the game history of past
players (their commits) and improve their strategies over time.

### Autonomous AI coding agents (2024-2025)

AI that works through GitHub directly:

- Devin AI: an autonomous developer that plans, edits files, runs tests, opens PRs and asks for
  clarification
- GitHub Copilot Workspace: AI-assisted PR creation
- Cursor agents: background tasks that commit and create PRs

Gap: these are coding assistants, not characters in a world simulation.

### What GitHub-as-MMORPG adds

No project we found combines all of these:

| Component | Exists? | In MOOLLM? |
|-----------|---------|------------|
| GitHub gamification | ✓ | ✓ |
| Branching narrative | ✓ | ✓ |
| Social simulation research | ✓ | ✓ (applied) |
| Generative agents with memory | ✓ | ✓ |
| Autonomous AI on GitHub | ✓ | ✓ |
| Fictional characters as GitHub actors | ✗ | ✓ |
| Educational simulation with forkable worlds | ✗ | ✓ |
| Newspapers and quests as issues | ✗ | ✓ |
| Timelines as branches, with merges negotiated by players | ✗ | ✓ |
| Free MMO infrastructure at very large scale | ✗ | ✓ |

---

## See also

- [PROSTHETICS.md](PROSTHETICS.md): the same mechanics described as remedies for a problem
  rather than as material for building a game. There GitHub serves as a substitute for a
  community, for the case where people drift away from a discussion (peers die, retire or fall
  out with you) while it still seems to the person left that the arguments are going well.
  Asynchrony lets people join late. Disagreement in public writing lets people settle it
  without anyone losing face. The repository holds the state, so nothing is lost when someone
  leaves. And anyone who forks a project has the same access to it as its founder. Speaking
  through a character risks less than speaking under your own reputation, and the rules for
  portraying real people keep characters based on them from being made to say things they
  wouldn't.
- [GIT-AS-FOUNDATION.md](GIT-AS-FOUNDATION.md): git as the place MOOLLM keeps state and history
- [STANFORD-GENERATIVE-AGENTS-WELCOME.md](STANFORD-GENERATIVE-AGENTS-WELCOME.md): how this relates
  to Park et al.
- [skills/micropolis/](../skills/micropolis/): SimCity integration plans
- [skills/adventure/](../skills/adventure/): room-based exploration

---

## Implementation notes

Skills for using GitHub as a stage exist in a related project that isn't public:
- github-simulation: the stage
- github-user: the actors

---

## MOOLLM gaps and potential skills

### Current gaps

| Gap | Description | Priority |
|-----|-------------|----------|
| Issue as Quest | No skill for treating GitHub Issues as quests with objectives and rewards | High |
| Newspaper Publisher | No skill for generating in-world news from repository activity | High |
| Timeline Manager | No skill for managing parallel branch narratives | Medium |
| Faction System | No skill for GitHub Teams as political factions | Medium |
| Merge Negotiation | No skill for treating a PR as a negotiation between timelines | Medium |
| Character Death | No skill for archiving characters and creating tombstones | Low |
| Achievement System | No skill for tracking and awarding accomplishments | Low |

### Proposed skills

#### `skill:github-quest`
Turn GitHub Issues into structured quests:
- Parse issue labels for quest type (main quest, side quest, daily)
- Extract objectives from the issue body and checklist items
- Track completion through issue state and comments
- Award XP or reputation when the issue closes

#### `skill:github-newspaper`
Generate newspapers from repository activity:
- Collect commits, PRs and issues from a time period
- Classify events into news categories (politics, crime, economy)
- Write narrative summaries with an LLM
- Publish as an issue with the `newspaper` label

#### `skill:github-timeline`
Manage parallel-universe branches:
- Track `what-if/*` branches as counterfactual timelines
- Show where timelines diverge and converge
- Support narratives for merging timelines
- Cherry-pick interesting developments across timelines

#### `skill:github-faction`
Model GitHub Teams as political factions:
- Track faction membership through the team APIs
- Model relationships between factions (ally, rival, neutral)
- Generate faction objectives as milestone issues
- Track faction influence through contribution metrics

#### `skill:github-merge-negotiation`
Model PRs as negotiations between timelines:
- Characters with stakes in different branches
- Structured debate in PR comments
- Voting through reactions
- Conflict resolution protocols

### Integration points

These skills should work with existing MOOLLM infrastructure:

- K-lines: quest objectives as K-line bundles that can be activated
- Character memory: quest history saved in character files
- Adventure rooms: the repository as a space to explore
- Consent framework: NO-AI-DESTROY for irreversible actions

### Anti-patterns to avoid

From reports of chaotic experiences with Gas Town (Steve Yegge's multi-agent coding system) on
GitHub:
- Automation that hides what people intended
- PRs touching hundreds of files that can't be reviewed
- Bots fighting each other when automated processes conflict
- The story losing coherence when too many changes happen in parallel

---

## Media coverage and references

### Academic papers

- Park et al. (2023), "Generative Agents: Interactive Simulacra of Human Behavior"
  - 25 LLM agents in the Smallville simulation
  - Memory, reflection and planning architecture
  - The emergent Valentine's Day party

- DARPA SocialSim Challenge (2019)
  - 3 million simulated agents, 30 million actions, 6 million repos
  - GitHub as a techno-social system
  - Finding: modeling individuals matters

### Related projects

- Space Commit (2021): GitHub Actions Hackathon winner
- Gitaverse Odyssey: each commit is one sentence, branches are parallel universes
- Devin AI (2024): autonomous developer that opens PRs
- GitHub Copilot Workspace: AI-assisted PR creation

### Blog posts and articles

- [Don Hopkins on Pie Menus](https://medium.com/@donhopkins/pie-menus-936fed383ff1): UI patterns that apply to game menus
- [Gesture Space](https://medium.com/@donhopkins/gesture-space-842e3cdc7102): input model concepts for character control

### DevOps to MooOps

The sequence runs DevOps, then GitOps, then MooOps (MOOLLM Operations):

- DevOps: developers doing operations
- GitOps: git as the single source of truth for infrastructure
- MooOps: MOOLLM characters as autonomous operators, with GitHub as the stage

Characters maintain infrastructure, respond to alerts, propose fixes through PRs, and learn from
past incidents through their memory.
