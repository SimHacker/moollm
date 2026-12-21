# Git as Foundation: Where MOOLLM Keeps State and History

**Status:** Design Document  
**Date:** 2026-01-21  
**Author:** Don Hopkins, with Claude  
**Related:** [DIGITAL-TOPOLOGY-REPLY.md](DIGITAL-TOPOLOGY-REPLY.md) (git as the answer to data enclosure), MOOCO tools notes (unpublished), [kernel/](../kernel/), [skills/plain-text/](../skills/plain-text/)

---

## Overview

MOOLLM uses git for more than version control. All persistent state, the record of how each part
of a story came about, and the ability to go back to any earlier point all depend on it.

In this document, a MOOLLM adventure is a directory of plain text files (YAML and Markdown)
describing rooms and characters, and the Coherence Engine is the language model that reads and
writes those files while running the story.

---

## Part 1: Why Git Is Foundational

### 1.1 The whole history is in the directory

A MOOLLM adventure directory holds much more than its current files show, because the `.git`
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

### 1.2 Files as state, git as history

MOOLLM's design principle is that the files are the state.

| Other Systems | MOOLLM |
|---------------|--------|
| Database stores state | YAML files store state |
| Queries return current state | `cat` returns current state |
| History in logs (maybe) | History in git (always) |
| Branching in application logic | Branching via `git branch` |
| Undo via application feature | Undo via `git revert` |

This is a deliberate choice:

1. Plain text lasts: no format lock-in, no binary corruption, no migrations between formats.
2. Diffs are readable: you can read a git diff and see what changed in the story.
3. Branches cost nothing: one command starts an alternate version of the world.
4. Merging is built in: alternate versions can be reconciled with existing tools.
5. Collaboration is built in: storytellers push and pull between each other.

### 1.3 Narrative provenance

Every property of every character has a complete history:

```bash
# Who gave Terpie this relationship?
$ git blame characters/animals/cat-terpie/CHARACTER.yml

abc123 (Don Hopkins 2026-01-06) relationships:
def456 (Coherence   2026-01-15)   biscuit:
def456 (Coherence   2026-01-15)     feeling: "He's family now"
```

Every line was written by someone (a person or the Coherence Engine) at some moment for some
reason.

The commit message records the intent:

```
commit def456
Author: Coherence Engine
Date: 2026-01-15

    Incarnation Ceremony: Cat Council votes Biscuit into family
    
    After three hours of deliberation (mostly napping), the cats
    rendered their verdict on Biscuit's petition for family membership.
    
    - Terpie: Abstained (was meditating)
    - Stroopwafel: Yes (he catches the good crickets)
    - Motion carried. Biscuit is family.
```

We call reading this history soul archaeology: tracing how every character came to be the way
they are now. (In MOOLLM a character's soul is the part that holds its history and continuity.)

---

## Part 2: Git Operations as Narrative Operations

### 2.1 What each git operation means in a story

| Git Operation | Narrative Meaning |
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
abc123 Incarnation Ceremony: Kittens receive emoji souls
def456 Midnight Prowl: Cats explore the garden
ghi789 Biscuit arrives at the Cat Cave

# Create alternate timeline
$ git checkout -b what-if-biscuit-rejected
$ # Edit characters/animals/dog-biscuit/CHARACTER.yml
$ git commit -m "Alternate: Cat Council rejects Biscuit"

# Now two universes exist
$ git branch
* main
  what-if-biscuit-rejected
```

Each branch is an alternate version of the world that can:
- Develop independently
- Be merged back if it turns out well
- Stay as an alternate canon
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

---

## Part 3: Coherence Engine + Git Integration

### 3.1 The commit message as a record of intent

When the Coherence Engine makes changes, it writes commit messages that explain what happened in
the story and why, not just which files changed:

Bad commit (mechanical):
```
Updated CHARACTER.yml
```

Good commit (narrative):
```
Midnight Prowl: Terpie achieves zen state in moonlit garden

Terpie led the expedition but spent most of it meditating
on a warm stone. Stroopwafel did the actual hunting.
Myrcene fell asleep in a flower bed.

- Added memory: midnight_prowl
- Updated location: returned to cat_cave
- Mind mirror adjustment: stable +1 (garden was peaceful)
```

The commit message tells what happened. The diff is the mechanical record. Together they give
the full provenance of each change.

### 3.2 Linking git and cursor-mirror

MOOLLM has two ways to look back at what happened. Cursor-mirror is a MOOLLM skill that reads the
Cursor editor's own records of an agent session: what the model was thinking and which tools it
called.

| System | What It Sees | Records |
|--------|--------------|-----------|
| Git | Every timeline, branch and earlier version of the world | History of the world |
| Cursor-mirror | The orchestrator's reasoning and tool calls | History of the model's reasoning |

The two are linked by commit IDs:

```
┌─────────────────────────────────────────────────────────────┐
│                     CURSOR-MIRROR                           │
│                     (Mind History)                          │
│                                                             │
│  [Event 142] Thinking: "The kittens need emoji souls..."    │
│  [Event 143] Tool: write_file(kitten-myrcene/CHARACTER.yml) │
│  [Event 145] Tool: git commit -m "Incarnation..."           │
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
│      Incarnation Ceremony: Kittens receive emoji souls      │
│                                                             │
│                      GIT                                    │
│                 (World History)                             │
└─────────────────────────────────────────────────────────────┘
```

Because the commit ID appears in both systems, it links:
- What the Engine was thinking (cursor-mirror)
- What the Engine did (git)
- The result (the current file state)

### 3.3 Full causal chain

For any piece of state, you can trace the complete chain:

```
User message: "Incarnate the kittens"
     ↓
[cursor-mirror: Event 140]
  User request received
     ↓
[cursor-mirror: Event 141]
  Thinking: "I need to invoke INCARNATION protocol..."
     ↓
[cursor-mirror: Event 142]
  Thinking: "Myrcene's terpene is sedating, so Active should be 0..."
     ↓
[cursor-mirror: Event 143]
  Tool call: write_file(kitten-myrcene/CHARACTER.yml)
     ↓
[cursor-mirror: Event 145]
  Tool call: git commit → abc123
     ↓
[git: commit abc123]
  "Incarnation Ceremony: Kittens receive emoji souls"
  diff: +active: 0  # Myrcene
     ↓
[current state]
  kitten-myrcene/CHARACTER.yml contains active: 0
```

This gives full provenance from the user's request, through the Engine's reasoning and the
change to the world, to the current state.

---

## Part 4: Current Implementation

### 4.1 mooco tools-git package

MOOCO (MOO Custom Orchestrator) is an LLM orchestration framework that implements MOOLLM's
patterns; it isn't published yet. Its `@moollm/tools-git` package provides basic git
operations:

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

Each tool includes:
- A `why` parameter: an explanation of intent, which becomes part of the history
- Zod validation: type-checked inputs
- Workspace scoping: repos must be added explicitly before they can be used

### 4.2 Cursor's shell approach

Cursor runs git through its Shell tool. This works well because:

1. It has all of git: any command, any option.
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

For Cursor, the shell is often enough. The MOOCO tools-git package adds:
- Structured output: parsed results instead of raw text
- Workspace safety: access only to declared repos
- Intent tracking: the `why` is kept in the tool call history

---

## Part 5: Design Principles

### 5.1 Designed around git

MOOLLM is designed to work well with git:

| Design Choice | Git Benefit |
|---------------|-------------|
| Plain text files | Meaningful diffs |
| YAML for structured data | Readable by people and by git |
| One file per entity | Changes are localized |
| Append-only logs | Easy to merge |
| No binary formats | No git-lfs needed |

### 5.2 Commit message protocol

The Coherence Engine should write commit messages in this form:

```yaml
commit_message:
  first_line: "Story beat title (imperative mood, <50 chars)"
  blank_line: true
  body: |
    Narrative description of what happened and why.
    From whose perspective? What were the motivations?
    What changed emotionally, not just mechanically?
  blank_line: true
  changes:
    - "Bullet points of mechanical changes"
    - "For quick scanning"
```

Example:

```
Midnight Prowl: Cats explore the moonlit garden

The Cat Cave family ventured out for their first group expedition.
Terpie led (nominally) while Stroopwafel organized the actual
logistics. The kittens discovered fireflies for the first time.

- Added memory: midnight_prowl to all participating cats
- Updated relationships: pack bonding increased
- Stroopwafel: added "expedition_leader" to roles
- Myrcene: fell asleep in a flower bed (documented in memory)
```

### 5.3 Branch naming convention

For narrative branches:

```
main                          # Canon timeline
what-if/biscuit-rejected      # Alternate scenario
experiment/new-character      # Testing new additions
session/2026-01-21            # Session-specific work
backup/before-ceremony        # Safety checkpoint
```

### 5.4 Earlier versions of characters

Every earlier version of every character still exists in git and can be read back:

```bash
# Summon Terpie as he was on January 6th
$ git show abc123:characters/animals/cat-terpie/CHARACTER.yml
```

The Coherence Engine can:
- Diff a past version against the present one to see how a character changed
- Branch from a past version to try a different path
- Read any earlier state
- Trace how each property changed over time

---

## Part 6: Extended Git Tools (Proposed)

### 6.1 Narrative-aware operations

Beyond basic git, MOOLLM could use wrappers that present git history as story events:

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
        // Returns narrative-formatted history
        // Not just git log, but story beats
    },
};

// git_branch_universe
// Create a "what if" branch with narrative framing
export const gitBranchUniverse: ToolDefinition = {
    name: 'git_branch_universe',
    description: 'Create an alternate timeline for exploration',
    inputSchema: withWhy(z.object({
        name: z.string().describe('Branch name (will be prefixed with what-if/)'),
        premise: z.string().describe('The alternate premise to explore'),
        from: z.string().optional().describe('Starting point (default: HEAD)'),
    })),
    async execute(input, context) {
        // Creates branch and documents the premise
    },
};

// git_merge_timelines
// Merge branches with narrative conflict resolution
export const gitMergeTimelines: ToolDefinition = {
    name: 'git_merge_timelines',
    description: 'Reconcile two timelines into one',
    inputSchema: withWhy(z.object({
        source: z.string().describe('Branch to merge from'),
        strategy: z.enum(['canon', 'alternate', 'reconcile']).default('reconcile'),
        narrative: z.string().optional().describe('How to frame the reconciliation'),
    })),
};
```

### 6.2 Soul archaeology tools

```typescript
// git_soul_archaeology
// Deep dive into a character's evolution
export const gitSoulArchaeology: ToolDefinition = {
    name: 'git_soul_archaeology',
    description: 'Analyze the complete evolution of a character',
    inputSchema: withWhy(z.object({
        character: z.string(),
        property: z.string().optional().describe('Specific property to trace'),
    })),
    async execute(input, context) {
        // Returns structured analysis:
        // - Creation date and circumstances
        // - Major evolution points
        // - Relationship changes over time
        // - Memory accumulation
        // - Who wrote each part of their soul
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

---

## Part 7: Implementation Notes

### 7.1 Cursor already handles git well

For MOOLLM work in Cursor, the Shell tool is often enough:

```bash
# Status
git status --porcelain

# History
git log --oneline -n 20

# Blame
git blame characters/animals/cat-terpie/CHARACTER.yml

# Time travel
git show abc123:characters/animals/cat-terpie/CHARACTER.yml

# Branch
git checkout -b what-if/experiment
```

Dedicated git tools are mainly useful for:
1. Structured output for programs
2. Workspace safety boundaries
3. Keeping the `why` in tool call history
4. Wrappers that present history as story events

### 7.2 Extending mooco tools-git

The current `@moollm/tools-git` package can be extended with:

1. History visualization: timeline and graph output
2. Blame parsing: structured blame results
3. Show parsing: file content from any commit
4. Narrative wrappers: operations that present history as story events
5. Cursor-mirror integration: links from commits to the reasoning behind them

### 7.3 The protocol symbol

MOOLLM names its protocols with short symbols that a model can be told to apply. This one is:

```yaml
GIT-AS-FOUNDATION
```

Invoke it when discussing why git matters, designing state management, or explaining how to
move through a world's history.

---

## Part 8: Comparison with Chris Crawford's approach

Chris Crawford, a game designer, spent 30 years trying to build interactive storytelling with a
custom engine that encoded branching narratives in algorithms.

MOOLLM takes a different approach:
- The filesystem holds the state.
- Git holds the history.
- The Coherence Engine reads and writes plain text files.
- Branching happens in git, not in application code.

Crawford's approach required artists to learn algorithms. MOOLLM's approach asks them to learn
nothing new: git is already the standard version control system, YAML is readable as it is, and
the infrastructure already exists.

---

## Summary

Git provides MOOLLM with:

| Capability | Git Feature |
|------------|-------------|
| Going back in time | `git checkout`, `git show` |
| Alternate timelines | `git branch` |
| Reconciling timelines | `git merge` |
| Soul archaeology | `git blame`, `git log` |
| Narrative provenance | Commit messages |
| Collaboration | Push/pull |
| Undo | `git revert` |
| Setting work aside | `git stash` |

Combined with cursor-mirror, it also gives:
- A record of both the world and the model's reasoning
- Commit IDs as the keys that link the two
- A way to trace any state change back to the reasoning behind it

---

## References

- The MOOCO app (unpublished): current implementation
- MOOCO tools notes (unpublished): tool system design
- [skills/plain-text/](../skills/plain-text/): why plain text matters
- [skills/cursor-mirror/](../skills/cursor-mirror/): reading the orchestrator's own session records
- [kernel/](../kernel/): core protocols
