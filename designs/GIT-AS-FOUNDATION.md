# Git as Foundation: Where MOOLLM Keeps State and History

## Overview

MOOLLM uses git for more than version control. All persistent state, the record of how each part
of a story came about, and the ability to go back to any earlier point all depend on it.

In this document, a MOOLLM adventure is a directory of plain text files
([YAML](https://en.wikipedia.org/wiki/YAML) and Markdown) describing rooms and characters. The
Coherence Engine is MOOLLM's name for the language model that reads and writes those files while
running the story ([glossary](GLOSSARY.md)).

## Part 1: Why git is the foundation

### 1.1 The whole history is in the directory

An adventure directory holds much more than its current files show, because the `.git`
directory inside it holds every earlier version:

```
adventure-4/
├── characters/          # Current state of all characters
├── pub/                 # Current state of all rooms
├── sessions/            # Current narrative records
└── .git/                # The full history
    └── objects/         # Every version that ever existed
    └── refs/            # Every timeline (branch) ever created
```

The `.git` directory contains the complete history of the world:

- Every change to every character
- Every change to every room
- Every decision point
- Every branch (an alternate version of the story)
- The ability to go back to any moment

### 1.2 Files hold the state, git holds the history

In MOOLLM, the files are the state.

| Other systems | MOOLLM |
|---------------|--------|
| A database stores state | YAML files store state |
| Queries return the current state | `cat` returns the current state |
| History in logs, maybe | History in git, always |
| Branching in application code | Branching with `git branch` |
| Undo as an application feature | Undo with `git revert` |

This is deliberate:

1. Plain text lasts: no format lock-in, no binary corruption, no migrations between formats.
2. Diffs are readable: a git diff shows what changed in the story.
3. Branches cost nothing: one command starts an alternate version of the world.
4. Merging is built in: alternate versions can be reconciled with existing tools.
5. Collaboration is built in: storytellers push to and pull from each other.

### 1.3 Who wrote what

Every property of every character has a complete history:

```bash
# Who gave Terpie this relationship?
$ git blame characters/animals/cat-terpie/CHARACTER.yml

abc123 (Don Hopkins 2026-01-06) relationships:
def456 (Coherence   2026-01-15)   biscuit:
def456 (Coherence   2026-01-15)     feeling: "He's family now"
```

Every line was written by someone, a person or the Coherence Engine, at some moment for some
reason. The commit message records the reason:

```
commit def456
Author: Coherence Engine
Date: 2026-01-15

    Cat Council votes Biscuit into the family

    After three hours of deliberation (mostly napping), the cats
    gave their verdict on Biscuit's request to join the family.

    - Terpie: Abstained (was meditating)
    - Stroopwafel: Yes (he catches the good crickets)
    - Motion carried. Biscuit is family.
```

Reading this history shows how each character came to be the way it is now.

## Part 2: Git operations as story operations

### 2.1 What each git operation means in a story

| Git operation | In the story |
|---------------|-------------------|
| `git commit` | Record a moment in the world |
| `git log` | Move through time |
| `git show` | Retrieve an earlier state of the world |
| `git diff` | Compare two versions of the world |
| `git branch` | Start an alternate timeline |
| `git checkout` | Switch between timelines |
| `git merge` | Reconcile two timelines |
| `git blame` | Find who changed something, when and why |
| `git stash` | Set aside work in progress |

### 2.2 Branching as "what if"

```bash
# Main timeline
$ git log --oneline
abc123 Kittens get their names and personalities
def456 Midnight Prowl: Cats explore the garden
ghi789 Biscuit arrives at the Cat Cave

# Create an alternate timeline
$ git checkout -b what-if-biscuit-rejected
$ # Edit characters/animals/dog-biscuit/CHARACTER.yml
$ git commit -m "Alternate: Cat Council rejects Biscuit"

# Now two versions of the world exist
$ git branch
* main
  what-if-biscuit-rejected
```

Each branch is an alternate version of the world that can:

- Develop independently
- Be merged back if it turns out well
- Stay as an alternate version
- Be compared with `git diff`

### 2.3 Going back in history to debug

```bash
# Terpie is acting strange. When did this start?
$ git log --oneline -- characters/animals/cat-terpie/CHARACTER.yml

# Go back to before the problem
$ git checkout abc123 -- characters/animals/cat-terpie/CHARACTER.yml

# Or branch from that point to explore
$ git checkout abc123 -b investigate-terpie-bug
```

Debugging a character means going back through its history to find where the change happened.

## Part 3: How the Coherence Engine uses git

### 3.1 Commit messages that explain the story

When the Coherence Engine changes files, its commit messages say what happened in the story and
why, not just which files changed.

A bad commit message:

```
Updated CHARACTER.yml
```

A good one:

```
Midnight Prowl: Terpie meditates in the moonlit garden

Terpie led the expedition but spent most of it meditating
on a warm stone. Stroopwafel did the actual hunting.
Myrcene fell asleep in a flower bed.

- Added memory: midnight_prowl
- Updated location: returned to cat_cave
- Mood: calmer (the garden was peaceful)
```

The message says what happened. The diff shows exactly which lines changed. Together they record
where each change came from.

### 3.2 Linking git to the model's reasoning

MOOLLM has two ways to look back at what happened. Git records the world.
[cursor-mirror](../skills/cursor-mirror/README.md), a MOOLLM skill, reads the Cursor editor's
own records of an agent session: what the model was thinking and which tools it called.

| System | What it sees | What it records |
|--------|--------------|-----------|
| Git | Every timeline, branch and earlier version of the world | The history of the world |
| cursor-mirror | The model's reasoning and tool calls | The history of the model's reasoning |

The two are linked by commit IDs:

```
┌─────────────────────────────────────────────────────────────┐
│                     CURSOR-MIRROR                           │
│                  (reasoning history)                        │
│                                                             │
│  [Event 142] Thinking: "Each kitten needs a personality..." │
│  [Event 143] Tool: write_file(kitten-myrcene/CHARACTER.yml) │
│  [Event 145] Tool: git commit -m "Kittens get their..."     │
│       │                                                     │
│       │ commit_id: abc123                                   │
│       ▼                                                     │
└───────┼─────────────────────────────────────────────────────┘
        │
        │  ← the commit ID appears in both systems
        │
┌───────┼─────────────────────────────────────────────────────┐
│       ▼                                                     │
│  commit abc123                                              │
│  Author: Coherence Engine                                   │
│  Date: 2026-01-15                                           │
│                                                             │
│      Kittens get their names and personalities              │
│                                                             │
│                      GIT                                    │
│                 (world history)                             │
└─────────────────────────────────────────────────────────────┘
```

Because the commit ID appears in both, it connects:

- What the model was thinking (cursor-mirror)
- What it did (git)
- The result (the files as they are now)

### 3.3 The whole chain

For any piece of state, you can trace the chain back to the request that caused it:

```
User message: "Give the kittens their personalities"
     ↓
[cursor-mirror: Event 140]
  User request received
     ↓
[cursor-mirror: Event 141]
  Thinking: "I need to write a character file for each kitten..."
     ↓
[cursor-mirror: Event 142]
  Thinking: "Myrcene is the sleepy one, so activity should be 0..."
     ↓
[cursor-mirror: Event 143]
  Tool call: write_file(kitten-myrcene/CHARACTER.yml)
     ↓
[cursor-mirror: Event 145]
  Tool call: git commit → abc123
     ↓
[git: commit abc123]
  "Kittens get their names and personalities"
  diff: +active: 0  # Myrcene
     ↓
[current state]
  kitten-myrcene/CHARACTER.yml contains active: 0
```

This runs from the user's request, through the model's reasoning and the change to the world,
to the current state.

## Part 4: What exists now

### 4.1 The mooco tools-git package

MOOCO (MOO Custom Orchestrator) is an unpublished program that runs language models using
MOOLLM's conventions. Its `@moollm/tools-git` package provides basic git operations:

```typescript
// packages/tools-git/src/index.ts
export const gitTools = [
    gitStatus,     // Get repo status
    gitDiff,       // Show changes
    gitLog,        // View history
    gitAdd,        // Stage files
    gitCommit,     // Create commits
    gitBranch,     // Manage branches
    gitCheckout,   // Switch branches/restore files
    repoAdd,       // Add repo to workspace
    repoRemove,    // Remove repo from workspace
    repoList,      // List accessible repos
];
```

Each tool has:

- A `why` parameter: the reason for the call, which is kept in the history
- Input checking with Zod, a TypeScript schema library
- Workspace limits: a repository must be added explicitly before it can be used

### 4.2 Cursor runs git through the shell

Cursor runs git through its Shell tool. This works well because:

1. All of git is available: any command, any option.
2. There is no API to maintain; the git command line is stable.
3. Developers already know the commands.

```bash
# Cursor can run any git command via Shell
git log --oneline -n 10
git diff --staged
git commit -m "$(cat <<'EOF'
Narrative commit message here.
EOF
)"
```

For Cursor, the shell is often enough. The tools-git package adds:

- Structured output: parsed results instead of raw text
- Safety: access only to repositories that were declared
- The `why` of each call, kept in the tool call history

## Part 5: Design rules

### 5.1 Designed around git

| Design choice | Why it helps with git |
|---------------|-------------|
| Plain text files | Diffs mean something |
| YAML for structured data | People and git can both read it |
| One file per character, room or object | Changes stay in one place |
| Logs that are only appended to | Easy to merge |
| No binary formats | No need for Git LFS |

### 5.2 Commit messages

The Coherence Engine should write commit messages in this form:

```yaml
commit_message:
  first_line: "Story event title (imperative mood, <50 chars)"
  blank_line: true
  body: |
    What happened and why.
    From whose point of view? What did they want?
    What changed in how characters feel, not just in the files?
  blank_line: true
  changes:
    - "Bullet points of the file changes"
    - "For quick scanning"
```

Example:

```
Midnight Prowl: Cats explore the moonlit garden

The Cat Cave family went out on their first group expedition.
Terpie led (nominally) while Stroopwafel organized the actual
logistics. The kittens saw fireflies for the first time.

- Added memory: midnight_prowl to all participating cats
- Updated relationships: the group is closer
- Stroopwafel: added "expedition_leader" to roles
- Myrcene: fell asleep in a flower bed (recorded in memory)
```

### 5.3 Branch names

For story branches:

```
main                          # The main timeline
what-if/biscuit-rejected      # Alternate scenario
experiment/new-character      # Trying out new additions
session/2026-01-21            # Work from one session
backup/before-ceremony        # Safety checkpoint
```

### 5.4 Earlier versions of characters

Every earlier version of every character is still in git and can be read back:

```bash
# Terpie's file as it was on January 6th
$ git show abc123:characters/animals/cat-terpie/CHARACTER.yml
```

The Coherence Engine can:

- Diff a past version against the present one to see how a character changed
- Branch from a past version to try a different path
- Read any earlier state
- Trace how each property changed over time

## Part 6: Proposed git tools

### 6.1 Tools that present history as a story

MOOLLM could use wrappers that present git history as story events:

```typescript
// git_history_for_character
// Get the complete narrative history of a character
export const gitCharacterHistory: ToolDefinition = {
    name: 'git_character_history',
    description: 'Get the narrative history of a character',
    inputSchema: withWhy(z.object({
        character: z.string().describe('Character ID or path'),
        since: z.string().optional().describe('Starting point'),
        format: z.enum(['timeline', 'changes', 'commits']).default('timeline'),
    })),
    async execute(input, context) {
        // Returns the history as story events,
        // not just git log output
    },
};

// git_branch_universe
// Create a "what if" branch and record its premise
export const gitBranchUniverse: ToolDefinition = {
    name: 'git_branch_universe',
    description: 'Create an alternate timeline for exploration',
    inputSchema: withWhy(z.object({
        name: z.string().describe('Branch name (will be prefixed with what-if/)'),
        premise: z.string().describe('The alternate premise to explore'),
        from: z.string().optional().describe('Starting point (default: HEAD)'),
    })),
    async execute(input, context) {
        // Creates the branch and records the premise
    },
};

// git_merge_timelines
// Merge branches, resolving conflicts in story terms
export const gitMergeTimelines: ToolDefinition = {
    name: 'git_merge_timelines',
    description: 'Reconcile two timelines into one',
    inputSchema: withWhy(z.object({
        source: z.string().describe('Branch to merge from'),
        strategy: z.enum(['canon', 'alternate', 'reconcile']).default('reconcile'),
        narrative: z.string().optional().describe('How to explain the reconciliation'),
    })),
};
```

### 6.2 Tracing how a character changed

```typescript
// git_trace_character
// Trace how a character changed over its whole history
export const gitTraceCharacter: ToolDefinition = {
    name: 'git_trace_character',
    description: 'Analyze how a character changed over time',
    inputSchema: withWhy(z.object({
        character: z.string(),
        property: z.string().optional().describe('Specific property to trace'),
    })),
    async execute(input, context) {
        // Returns:
        // - When and how the character was created
        // - The main points where it changed
        // - Relationship changes over time
        // - Memories added
        // - Who wrote each part of the character file
    },
};
```

### 6.3 Linking commits to reasoning

```typescript
// git_cursor_link
// Find cursor-mirror events for a commit
export const gitCursorLink: ToolDefinition = {
    name: 'git_cursor_link',
    description: 'Find the thinking/reasoning that led to a commit',
    inputSchema: withWhy(z.object({
        commit: z.string().describe('Commit hash'),
    })),
    async execute(input, context) {
        // 1. Get commit timestamp
        // 2. Search cursor-mirror for events around that time
        // 3. Find the git commit tool call
        // 4. Return the thinking blocks that preceded it
    },
};
```

## Part 7: Implementation notes

### 7.1 Cursor already handles git well

For MOOLLM work in Cursor, the Shell tool is often enough:

```bash
# Status
git status --porcelain

# History
git log --oneline -n 20

# Blame
git blame characters/animals/cat-terpie/CHARACTER.yml

# An earlier version
git show abc123:characters/animals/cat-terpie/CHARACTER.yml

# Branch
git checkout -b what-if/experiment
```

Dedicated git tools are mainly useful for:

1. Structured output for programs
2. Limits on which repositories can be touched
3. Keeping the `why` in the tool call history
4. Wrappers that present history as story events

### 7.2 Extending mooco tools-git

The `@moollm/tools-git` package could add:

1. Timeline and graph views of history
2. Parsed `git blame` results
3. File contents from any commit
4. Wrappers that present history as story events
5. Links from commits to the reasoning behind them, through cursor-mirror

## Part 8: Compared with Chris Crawford's approach

[Chris Crawford](https://en.wikipedia.org/wiki/Chris_Crawford_(game_designer)), the designer of
[*Balance of Power*](https://en.wikipedia.org/wiki/Balance_of_Power_(video_game)), left
commercial game development in 1992 to work on
[interactive storytelling](https://en.wikipedia.org/wiki/Interactive_storytelling). His engine,
first called the Erasmatron and later Storytron, has authors express a story as rules and
formulas that the engine runs.

MOOLLM does it differently:

- The filesystem holds the state.
- Git holds the history.
- The Coherence Engine reads and writes plain text files.
- Branching happens in git, not in application code.

Crawford's approach asks authors to learn to write algorithms. MOOLLM's asks them to learn
nothing new: git is already the standard version control system, YAML can be read as it is, and
the infrastructure already exists.

## Summary

Git gives MOOLLM:

| Capability | Git feature |
|------------|-------------|
| Going back in time | `git checkout`, `git show` |
| Alternate timelines | `git branch` |
| Reconciling timelines | `git merge` |
| A character's history | `git blame`, `git log` |
| The reason for each change | Commit messages |
| Collaboration | Push and pull |
| Undo | `git revert` |
| Setting work aside | `git stash` |

With cursor-mirror, it also gives:

- A record of both the world and the model's reasoning
- Commit IDs that link the two
- A way to trace any change back to the reasoning behind it

## References

- [skills/plain-text/](../skills/plain-text/): why plain text matters
- [skills/cursor-mirror/](../skills/cursor-mirror/): reading Cursor's own session records
- [kernel/](../kernel/): MOOLLM's core rules
- [DIGITAL-TOPOLOGY-REPLY.md](DIGITAL-TOPOLOGY-REPLY.md): git as a way to keep users' data in
  their own hands
- [GITHUB-AS-MMORPG.md](GITHUB-AS-MMORPG.md): GitHub's features as the mechanics of a shared
  game world
- The MOOCO app and its tool design notes, which aren't published yet
