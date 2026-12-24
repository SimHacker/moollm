# GitHub as an MMORPG Engine

## The idea

GitHub already has most of the mechanics of a
[massively multiplayer online role-playing game](https://en.wikipedia.org/wiki/Massively_multiplayer_online_role-playing_game)
(MMORPG). Nobody uses them that way yet. Each GitHub feature can stand for something in a shared
game world:

- Issues: quests, newspapers, bulletin boards
- Pull requests: proposals to merge one timeline into another, which the players negotiate
- Branches: parallel versions of the world, what-if scenarios, alternate histories
- Forks: separate copies of a world, such as one per school or one per player
- Teams: factions, guilds, permission levels
- Discussions: town halls, public debates
- Actions: non-player characters (NPCs) that wake up and do things when triggered
- Projects: campaign boards, quest logs, faction goals
- Releases: seasons, chapters, major world events
- Stars and watches: followers and subscribers
- Blame: who wrote each line, and when

A repository's `.git` directory contains every version of every file that ever existed, so going
back to any earlier state of the world is built in.

## Why GitHub suits this

### It is already multiplayer

GitHub handles collaboration among millions of developers, who already know how it works. Nobody
has to be taught what `git commit` does.

### It is already persistent

Game servers get reset. Git history doesn't. Every decision, every conversation and every change
to a character is recorded.

### It is already free

The world's owners don't run servers. Public repositories, issues and discussions cost nothing,
and private repositories are free for individual accounts. GitHub, owned by Microsoft, pays for
the infrastructure.

### It is already auditable

Every change has an author, a timestamp and an explanation. That suits classrooms, where
students need to show their work, and AI safety, where agent behavior needs to be audited.

### It is already forkable

To run your own copy of a world, fork it. To bring in something that happened in another
school's copy, cherry-pick it. To go back to an earlier state, check it out.

## Characters as GitHub users

Characters, human or AI, act through GitHub's own features:

| A character... | On GitHub |
|---|---|
| Posts to a newspaper | Creates an issue with the `newspaper` label |
| Proposes a city policy | Opens a PR that changes the city's constitution file |
| Joins a faction | Gets added to a GitHub team |
| Remembers something | Commits to their memory file |
| Has a conversation | Comments on an issue or replies in a discussion |
| Takes an action | A GitHub Action runs, changes the world's files and commits the result |
| Dies | Their branch is archived, a tombstone issue is opened, and their memories are kept |

## Branches as timelines

Every branch is a timeline, so the game world can split into parallel versions:

```
main (canonical timeline)
├── what-if/mayor-rejected-railroad
├── what-if/fire-department-never-built
├── classroom/mrs-johnson-period-3
├── classroom/mr-smith-period-5
└── player/alice-solo-exploration
```

Players can explore what would have happened otherwise. Teachers can run controlled experiments.
Researchers can compare interventions.

Merging two branches reconciles their timelines, and resolving the merge conflicts becomes part
of the story.

## Uses in teaching

- History: fork a scenario set at the 1906 San Francisco earthquake. Students make different
  decisions, and the class compares the outcomes across branches.
- Civics: run a simulated city council. Every vote is a commit and every debate is in the issue
  tracker, so the whole decision process can be checked afterward.
- Economics: give student groups forks with the same starting conditions, see where different
  policies lead, and merge the ideas that worked.
- Computer science: students learn git by playing, and learn collaboration by governing a city
  together.

## AI characters

AI characters act through the same steps as human players:

1. The agent reads the world's state (checks out the repository).
2. The agent decides what to do (a language model reasons about it).
3. The agent proposes a change (opens a PR or commits).
4. The change is reviewed, by a person or automatically.
5. The change is accepted or rejected (merged or closed).
6. The world's state updates (a new commit on `main`).

A person can step in at any of these steps. Every AI action leaves a record that can be read,
reverted or learned from.

## How this fits with MOOLLM

MOOLLM simulates the characters:

- Personality, memory, relationships and goals, kept in character files
- [K-lines](../skills/k-lines/README.md): Marvin Minsky's
  [term](https://en.wikipedia.org/wiki/K-line_(artificial_intelligence)) for a cue that brings
  back a set of related ideas. In MOOLLM it is a name that brings a bundle of context back into
  play, which helps a character stay consistent.
- Rules for consent and for portraying real people
  ([representation-ethics](../skills/representation-ethics/))
- The `no-ai-*` skills, rules against common AI failures such as
  [slop](../skills/no-ai-slop/SKILL.md), [sycophancy](../skills/no-ai-sycophancy/) and
  [bias](../skills/no-ai-bias/)

GitHub simulates the world:

- Persistence, history and collaboration
- Access control, permissions and moderation
- Forking, branching and merging
- Free hosting at very large scale

Together they combine [The Sims](https://en.wikipedia.org/wiki/The_Sims) (character simulation),
[LambdaMOO](https://en.wikipedia.org/wiki/LambdaMOO) (a text-based shared world started at Xerox
PARC in 1990, which players built from inside) and GitHub.

## Prototype

A prototype exists in a related project that isn't public: characters publish newspapers as
issues, debate in comments, and accumulate memories in committed files. It has two skills,
`github-simulation` for the world and `github-user` for the characters.

## Prior art

Many of the pieces exist separately. We haven't found a project that combines them.

### Games built on GitHub activity

- [Space Commit](https://dev.to/paulasantamaria/using-github-actions-to-turn-contributors-into-heroes-of-an-open-source-game-4cei),
  an entry in the 2021 GitHub Actions hackathon on DEV: a GitHub Action puts each contributor
  into the game as a character.
- [GitHub Achievements](https://github.blog/news-insights/product-news/introducing-achievements-recognizing-the-many-stages-of-a-developers-coding-journey/)
  (2022): official profile badges for milestones.
- Games such as Snake and Pac-Man played on a profile's contribution graph.

These reward individual developers. None of them is a world that people build together.

### Stories told in git

- [cyoa-git](https://github.com/AvyChanna/cyoa-git) builds choose-your-own-adventure stories in
  git, with each story path as a separate commit.

Projects like this have no persistent characters, no simulated world and no AI agents.

### GitHub as a social system (research)

The DARPA SocialSim program asked teams to predict a month of GitHub activity by simulating its
users ([Blythe et al., 2019](https://arxiv.org/abs/1908.05437)):

- About 3 million simulated users performing 30 million actions on 6 million repositories
- One of the more successful models drew each agent's actions from a fixed probability
  distribution for that agent
- The authors found that GitHub users change their behavior slowly, so modeling individuals
  matters

[Lima, Rossi and Musolesi (2014)](https://arxiv.org/abs/1407.2535) studied GitHub as a social
network. The numbers of contributors, followers and watchers have power-law-like distributions,
few follow relationships are returned, and the paper also measures how geographic distance
affects collaboration.

These studies simulate developers, not fictional characters.

### Stanford's generative agents (2023)

Park et al.,
["Generative Agents: Interactive Simulacra of Human Behavior"](https://arxiv.org/abs/2304.03442)
([code](https://github.com/joonspk-research/generative_agents)), put 25 language-model agents in
a small simulated town called Smallville:

- Each agent has a memory, reflects on it, and plans its day
- Told only that one agent wants to throw a Valentine's Day party, the agents spread the
  invitations, ask each other on dates, and arrive at the party together
- In the paper's evaluation, people rated the full agents' behavior as more believable than
  that of human crowdworkers playing the same characters

It runs on its own simulation engine, not on GitHub, and has no way to fork a world.
[STANFORD-GENERATIVE-AGENTS-WELCOME.md](STANFORD-GENERATIVE-AGENTS-WELCOME.md) covers how MOOLLM
relates to it.

### Commit history as a story

- [GitNarrative](https://dev.to/grudged/i-built-gitnarrative-turn-your-git-commits-into-stories-ka0)
  writes a story of a project's development from its commits.
- [git-story](https://github.com/initialcommit-com/git-story) animates commit history as video.

These treat commits as a record of work, not as fiction.

### Training models on GitHub

Steve Kommrusch, now at [Leela AI](../skills/leela-ai/README.md), co-wrote
[SequenceR](https://arxiv.org/abs/1901.01808) (2019), which trained a model to fix one-line bugs
using fixes collected from commits to open-source projects. In the same way, AI characters could
learn from the recorded commits of past players.

### AI coding agents on GitHub (2024-2025)

- [Devin](https://en.wikipedia.org/wiki/Devin_AI): an autonomous coding agent that plans, edits
  files, runs tests, opens PRs and asks for clarification
- [GitHub Copilot Workspace](https://github.blog/news-insights/product-news/github-copilot-workspace/):
  AI-assisted PR creation
- Cursor background agents, which commit and open PRs

These are coding assistants, not characters in a world.

### What this design adds

| Component | Exists elsewhere? | In this design? |
|-----------|---------|------------|
| Games built on GitHub activity | yes | yes |
| Branching stories | yes | yes |
| Social simulation of GitHub | yes | yes, applied |
| Generative agents with memory | yes | yes |
| AI agents working on GitHub | yes | yes |
| Fictional characters as GitHub users | no | yes |
| Classroom simulations with forkable worlds | no | yes |
| Newspapers and quests as issues | no | yes |
| Timelines as branches, merged by negotiation between players | no | yes |
| Free hosting for a multiplayer world at large scale | no | yes |

## Skills MOOLLM doesn't have yet

| Missing skill | What it would do | Priority |
|-----|-------------|----------|
| Quests | Treat issues as quests with objectives and rewards | High |
| Newspaper | Write in-world news from repository activity | High |
| Timelines | Manage parallel branches as story timelines | Medium |
| Factions | Treat GitHub teams as political factions | Medium |
| Merge negotiation | Treat a PR as a negotiation between timelines | Medium |
| Character death | Archive a character and open a tombstone issue | Low |
| Achievements | Track and award accomplishments | Low |

### Proposed skills

#### `github-quest`

Turn issues into quests:

- Read the quest type (main quest, side quest, daily) from the issue's labels
- Take the objectives from the issue body and its checklist
- Track progress through the issue's state and comments
- Award experience points or reputation when the issue closes

#### `github-newspaper`

Write a newspaper from repository activity:

- Collect the commits, PRs and issues from a period
- Sort the events into sections (politics, crime, economy)
- Have a language model write the stories
- Publish the paper as an issue with the `newspaper` label

#### `github-timeline`

Manage branches as parallel timelines:

- Track `what-if/*` branches as alternate timelines
- Show where timelines split and where they join
- Tell the story of a merge between timelines
- Cherry-pick interesting events from one timeline into another

#### `github-faction`

Treat GitHub teams as political factions:

- Track membership through the teams API
- Record relationships between factions (ally, rival, neutral)
- Post faction goals as milestone issues
- Measure a faction's influence by its contributions

#### `github-merge-negotiation`

Treat a PR as a negotiation between timelines:

- Characters with a stake in each branch
- A structured debate in the PR comments
- Voting with reactions
- Rules for settling the dispute

### How they would use what MOOLLM has

- K-lines: a quest's objectives saved as a named bundle of context a character can call up
- Character memory: quest history saved in character files
- [Adventure](../skills/adventure/) rooms: the repository as a place to explore
- Consent: ask a person before any action that can't be undone

### Problems to avoid

Steve Yegge's [Gas Town](https://steve-yegge.medium.com/welcome-to-gas-town-4f25ee16dd04), a
system that runs many coding agents at once, shows what goes wrong when agents work on GitHub
in bulk ([comparison with MOOLLM](gastown/GASTOWN-VS-MOOLLM-ANALYSIS.md)):

- Automation that hides what people meant to do
- PRs touching hundreds of files, too large to review
- Bots undoing each other's work when automated processes conflict
- The story falling apart when too many changes happen at once

## Running operations the same way

The same setup could run operations work, the next step after
[DevOps](https://en.wikipedia.org/wiki/DevOps) and
[GitOps](https://en.wikipedia.org/wiki/GitOps) (keeping a system's configuration in git as the
single source of truth). Characters would watch for alerts, propose fixes as PRs, and remember
past incidents in their memory files.

## See also

- [PROSTHETICS.md](PROSTHETICS.md): the same GitHub features as a way to keep a group of peers
  together over years. Discussions are asynchronous, so people can join late. Disagreements are
  written down in public, so they can be settled without anyone losing face. The repository
  keeps the work when someone leaves, and anyone with a fork can propose changes on the same
  terms as the founder. Speaking through a character risks less than speaking under your own
  name, and the [rules for portraying real people](../skills/representation-ethics/) keep
  characters based on them from being made to say things they wouldn't.
- [GIT-AS-FOUNDATION.md](GIT-AS-FOUNDATION.md): how MOOLLM keeps state and history in git
- [DIGITAL-TOPOLOGY-REPLY.md](DIGITAL-TOPOLOGY-REPLY.md): git as a way to keep users' data in
  their own hands
- [skills/micropolis/](../skills/micropolis/): plans for SimCity
- [skills/adventure/](../skills/adventure/): room-based exploration
- Don Hopkins on [pie menus](https://medium.com/@donhopkins/pie-menus-936fed383ff1) and
  [gesture space](https://medium.com/@donhopkins/gesture-space-842e3cdc7102): menu and input
  designs that could apply to controlling characters
