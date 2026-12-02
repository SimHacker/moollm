# Bet on the model: MOOLLM, MOOCO and the harnesses

Don's question, December 2026: is MOOLLM right to bet on more powerful models, working so that
better models improve it instead of doing it through tooling? And is MOOCO, the MOO Custom
Orchestrator, a good idea, a stopgap, or better done as plugins and extensions to existing
tools?

The occasion was Stanislav Zmiev's "The Bitter Lesson Ate Your AI Factory" and its Hacker News
thread. The essay's claim: procedural scaffolding around coding agents (TDD instructions, plan
modes, pipelines of agent steps) gets beaten by the next model, as hand-built knowledge always
lost to general methods in Sutton's account. The thread's best answers: specs still carry human
intent and memory; reviewers still find bugs; harnesses grew in importance over the year, they
just moved into the vendors' products; factories are about verification, provenance and control
plane invariants, not about making the model smarter; local models still need scaffolding;
owning your loop is a hedge against lock-in; and the frontier models are trained against their
makers' own harnesses.

**Short answer.** MOOLLM's bet is mostly the right one. MOOCO is a good idea as a substrate under
the harnesses and as the runtime for MOOLLM worlds; as a replacement harness that owns the agent
loop it is a stopgap the vendors will outrun. Most of its durable parts can ship now as skills,
hooks and an MCP server inside VS Code with Copilot and Claude Code.

## What survives a better model

[RULES-INJECTION-CONUNDRUM.md](RULES-INJECTION-CONUNDRUM.md) already has the test: *would a
smarter model derive this on its own?* If yes, delete it. [NEURO-SYMBOLIC.md](NEURO-SYMBOLIC.md)
has the other half: use the model for competence and symbols for commitments, because scale
produces competence and never produces a guarantee. Put together, everything in a repo like
this falls in one of four kinds, and they age differently:

| Kind | Example | With a better model |
|---|---|---|
| Knowledge | a skill restating what `git` does | decays; delete it |
| Procedure | "first write a plan, then tests, then code" | decays, and measurably hurts; Zmiev's target |
| Policy | "commit untracked files too", "no AI slop", house voice | stays; the model follows it better |
| Guarantees and record | a check that must pass, a permission, a log, a citation that resolves | stays; not a capability problem |

MOOLLM adds a fifth that the essay does not consider: **the world itself**. Rooms, characters,
inventories, relationships, sessions and their history are data, not scaffolding. A better model
reads the same files better and plays the same characters better. Nothing in the bitter lesson
argues for throwing a world away.

## MOOLLM against the test

What rides the model:

- **Directories as rooms, files as objects, characters as files.** Plain text in git is the
  interface every harness and every model already reads.
- **Skills as text the model executes.** The format is now an open standard
  ([agentskills.io](https://agentskills.io)) that VS Code, Copilot CLI, Claude Code and Codex all
  load. MOOLLM was early to it.
- **Speed of light**, many turns in one call: it gets better as models hold more at once.
- **Policy skills** (`no-ai-slop` and its family, `representation-ethics`, `thoughtful-commitment`):
  facts about us, not about the world.

What is exposed:

- **Skills that cache knowledge.** Each one gets worse with every release.
- **The resolution pyramid as a paging scheme.** GLANCE, CARD, SKILL, README read top down was a
  way to fit small windows. The harnesses now do it themselves: a skill's `description` is the
  glance, its body is loaded on demand, and bigger windows plus compaction do the rest. Keep the
  pyramid where it describes an object (a CARD is an interface, not a cache), and drop it where
  it only rations tokens.
- **Procedural skills.** Anything that tells the model how to think step by step, rather than
  what we want or what must hold.

The test has to be run, not argued. For each new model: a handful of real tasks with and without
each skill, scored by the same checks. A skill that does not win is retired. `skill-test` and
`skill-snitch` are most of the machinery already.

## MOOCO against the test

MOOCO today: about 15,000 lines of TypeScript (`apps/mooco`, a SvelteKit app, and packages for
the conversation schema, streams, providers, tools and the treasure collector `cg`) and about
17,000 lines of design, last committed 19 October 2026.

**Parts no model eats**, because they are position and guarantees, not cleverness:

- the proxy position, recording every message and tool call (Postgres, pgvector);
- tool gating and permissions ([MOOAM.md](MOOAM.md));
- git as the source of truth;
- streams that survive the client;
- `mooco-mirror`, a system reading its own past sessions;
- any provider behind one interface, which is the lock-in hedge.

**Parts the bitter lesson is coming for**: the attention machinery. Heat spreading over the
k-line graph, the treasure collector's prefetch, focus lock and defocus, the orchestrator paging
skills in and out for the model. That is context management done on the model's behalf, the
thing harnesses and models are absorbing fastest.
[MOOCO-KERNEL-IN-WAITING.md](ongoingness/MOOCO-KERNEL-IN-WAITING.md) already says to measure the
k-line cache's hit rate against a baseline first. Keep it that way: an experiment with a control
(the bare model reading files), never a dependency.

**The cost of owning the loop.** Frontier models are trained against their makers' harnesses and
tool formats; the same model does worse in an unfamiliar loop. An orchestrator that drives the
agent loop gives that up, and signs up to chase every feature the vendors ship (subagents,
forked skill contexts, hooks, browser tools, compaction, plugins).

So:

1. **Not a coding harness.** VS Code with Copilot and Claude Code own the loop for coding.
2. **The server half of MOOCO's own metaphor, as an MCP server.** In
   [MOOCO-MOO-CUSTOM-ORCHESTRATOR.md](MOOCO-MOO-CUSTOM-ORCHESTRATOR.md) the orchestrator is a
   server, the LLM a browser, `moollm://` URLs resources. MCP resources and tools are that, almost
   one for one, and the `moo` skill's `read`, `glance`, `resolve` and `focus` would then work in
   every harness.
3. **Hooks for the record and the gates.** Both harnesses run repository hooks before and after
   tool calls (below); that is where recording, `why` logging, append-only enforcement and tool
   gating go, with no proxy needed.
4. **A runtime only where MOOLLM is the product.** Always-on worlds with many characters, the
   Micropolis tutors, repo shows, local models: no IDE in the loop, and there MOOCO is an app
   server for worlds, not a rival to Copilot.

## The harnesses, December 2026

Don has left Cursor and works in VS Code with GitHub Copilot. These repos aim at VS Code with
Copilot and at Claude Code, and spend nothing more on Cursor or Grok. Copilot's chat extension is
open source, now inside `microsoft/vscode` under `extensions/copilot/` (the separate
`vscode-copilot-chat` repository is archived), so what `cursor-mirror` had to reverse-engineer
can be read in the source.

What each loads from a repository:

| | VS Code, Copilot harness | Claude Code |
|---|---|---|
| Always-on instructions | `AGENTS.md`, `.github/copilot-instructions.md`; `.github/instructions/*.instructions.md` by glob | `CLAUDE.md`, which can import `@AGENTS.md` |
| Skills | `.github/skills/<name>/SKILL.md`; the Claude harness inside VS Code uses `.claude/skills/` | `.claude/skills/<name>/SKILL.md` |
| Custom agents | `.github/agents/*.agent.md`; `.claude/agents/*.md` in Claude's format | `.claude/agents/*.md` |
| Hooks | `.github/hooks/*.json`, inline in `.github/copilot/settings.json`, **and the repository's `.claude/settings.json`** | `.claude/settings.json` |
| MCP servers | `.vscode/mcp.json` | `.mcp.json` |
| Transcripts | `~/Library/Application Support/Code/User/workspaceStorage/<hash>/chatSessions/*.jsonl` (the UI's store, sparse); `.../GitHub.copilot-chat/transcripts/*.jsonl` (the agent's event log, written when hooks are configured, newest 20 kept; the same schema as Copilot CLI's `events.jsonl`) | `~/.claude/projects/<path>/*.jsonl` |

`verified:` the Copilot column from code.visualstudio.com's Agent Skills, custom agent and hooks
references and from `chatSessionStore.ts` and `sessionTranscriptService.ts`, December 2026. The
Claude Code column is from memory of its documentation; check it before relying on a detail.

Skill frontmatter is strict in both: `name` must equal the directory name (lowercase letters,
digits, hyphens, at most 64), and `description` is required, at most 1,024 characters. A skill
that breaks either **silently fails to load**.

The layout that serves both, with one source of truth each:

- `AGENTS.md` is canonical; `CLAUDE.md` is the one line `@AGENTS.md`.
- `skills/` stays MOOLLM's tree. `.github/skills/<name>` and `.claude/skills/<name>` are
  symlinks into it, made by a script that links only the skills that pass the frontmatter check
  and reports the rest.
- Hooks live in `.claude/settings.json`, which both harnesses read.
- MCP servers in `.vscode/mcp.json` and `.mcp.json`, the same entries.

## What that means for each repo

Found on 2 December 2026. History stays as it is: sessions, transcripts and designs that mention
Cursor are the record of how the work was done. Only what tells an agent what to do changes.

**moollm.**

- The boot path is Cursor's: `.cursorrules` (240 lines) and four `.cursor/rules/*.mdc` (376
  lines). `moollm-core.mdc`, the always-on identity, becomes `AGENTS.md`; `adventure.mdc` and
  `introspection.mdc` become skills or glob instructions; `markdown-link-guard.mdc` worked around
  Cursor's markdown edit path, and its script stays as a check.
- **41 of the 156 skills would not load** as Agent Skills: 35 have no frontmatter (among them
  `no-ai-slop` and the whole `no-ai-*` family, `moo`, `micropolis`, `representation-ethics`,
  `cauldron`, `experiment`), four have no `description` (`cursor-mirror`, `mail-digest`,
  `quora-harvest`, `showboat`), `k-lines` says `name: protocol`, and `speech` says `Speech` and
  has no `description` either.
- `cursor-mirror` (31 MB, 108 files that name Cursor) is frozen as history. Its successor reads
  the Copilot and Claude Code transcripts above from their documented schemas: a `session-mirror`
  with one reader per harness, beside `mooco-mirror`.
- `kernel/drivers/`: `copilot.yml` exists and is close; its tool names get checked against the
  open source. `claude-code.yml` uses old tool names (`View`, `LS`) and an `.agent/` session root
  where the others use `.moollm/`. `cursor.yml` retires.
- `README.md` says to open the repo "in Cursor or Claude Code"; it becomes VS Code with Copilot,
  or Claude Code.
- [MOOCO-KERNEL-IN-WAITING.md](ongoingness/MOOCO-KERNEL-IN-WAITING.md) says Postgres serves
  MOOCO "the way SQLite serves Cursor"; the reflective tier now reads the harnesses' JSONL.

**WillWrightShowForFood.** `AGENTS.md` exists, so Copilot already reads it; it needs the
`CLAUDE.md` import. `FOR-BOTS.md` welcomes "Cursor agents" by name. `.cursor/rules/` holds the
same link guard. Its own skills (`repo-show`, `ebike-safari`) go through the frontmatter check.

**MicropolisCore.** No `AGENTS.md` at all, though `.claude/worktrees/` shows Claude Code has been
run there (and is not ignored by git). Two skills, `micropolis` and `micropolis-command-bus`.
Needs `AGENTS.md`, `CLAUDE.md`, the skill links, and `.claude/worktrees/` in `.gitignore`.

**mooco.** No agent instructions. Its README promises "SQLite support for Cursor integration via
cursor-mirror"; that becomes the transcript readers. The MCP server of point 2 above is the first
new package.

## Order of work

1. Frontmatter on the 41 skills, and the link script for `.github/skills/` and `.claude/skills/`.
2. `AGENTS.md` and `CLAUDE.md` in all four repos; `moollm-core.mdc` folded into moollm's.
3. The `session-mirror` skill, Copilot's transcripts first.
4. Hooks in `.claude/settings.json`: an event log and the append-only check, the first of
   MOOCO's durable parts to ship without MOOCO.
5. The `moo` MCP server in mooco.
6. The bare-against-skilled comparison, run per model release, and the retirements it calls for.
7. The `.cursor/` and `.cursorrules` files removed once nothing depends on them.

↑ [designs/README.md](README.md)
