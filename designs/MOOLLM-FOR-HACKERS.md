# MOOLLM: A Tour for Hackers

This page is a technical tour of MOOLLM for people who like to take systems apart: what the
pieces are, how they fit, and which files to read.

## What it is

MOOLLM uses a git repository as a world that a language model runs. The model plays the part
that `eval()` plays in Lisp: it reads text and carries it out.

| In the world | In the repo |
|----------|---------|
| The world | the filesystem |
| Rooms | directories |
| Object and character state | YAML files |
| Walking around | changing directories |
| Looking at things | reading files |
| Changing the world | writing files |

Skills are Markdown and YAML instructions that the model reads and follows, much like programs.
Characters are files that the model can play. If you have written Lisp macros, built or played
a [MUD or MOO](https://en.wikipedia.org/wiki/MOO), or designed games where players did things
you didn't plan, much of this will look familiar.

## Many characters in one model call

In most multi-agent systems, each agent is a separate model call. Agent A's output is turned
into text, sent to the API, and parsed by agent B, and so on. Every hop adds latency and cost,
and some detail is lost each time something is summarized for the next agent.

MOOLLM can instead simulate several characters inside a single model response. They share one
context, so they can interrupt and answer each other directly. The project calls this
speed-of-light simulation, and calls the one-call-per-agent approach "carrier pigeon".

One example: a 33-turn game of [Fluxx](https://en.wikipedia.org/wiki/Fluxx) with a dozen
characters (including cats), run in one API call where a call per turn would have needed 33
([transcript](../examples/adventure-4/characters/real-people/don-hopkins/sessions/marathon-session.md#33-turns-of-pure-gezelligheid)).
The full argument and the numbers are in
[SPEED-OF-LIGHT-VS-CARRIER-PIGEON.md](SPEED-OF-LIGHT-VS-CARRIER-PIGEON.md), and the protocol is
the [speed-of-light](../skills/speed-of-light/) skill.

## Skills

There are over 150 skills, listed in [skills/INDEX.md](../skills/INDEX.md). Some groups:

### Inspecting what the model did

| Skill | What it does |
|-------|--------------|
| [cursor-mirror](../skills/cursor-mirror/) | Reads Cursor's local database to show what the model read, what it reasoned, and which tools it called. 73 commands. |
| [skill-snitch](../skills/skill-snitch/) | Audits skills: scans their files for risky patterns and compares what a skill says it will do with what it did. |
| [thoughtful-commitment](../skills/thoughtful-commitment/) | Git commits that link to the reasoning that produced them. |

### Rules against common model habits

```
no-ai-slop       no-ai-bias        no-ai-joking
no-ai-sycophancy no-ai-hedging     no-ai-gloss
no-ai-moralizing no-ai-ideology    no-ai-customer-service
no-ai-overlord   no-ai-soul
```

These skills don't add abilities. Each one describes a habit to avoid, such as padding, flattery,
hedging or moralizing, with examples. [no-ai-slop](../skills/no-ai-slop/SKILL.md) is the main one.

### Several viewpoints at once

| Skill | What it does |
|-------|----------|
| [adversarial-committee](../skills/adversarial-committee/) | Several characters with conflicting values argue a question out. |
| [society-of-mind](../skills/society-of-mind/) | Marvin Minsky's model of the mind as many small agents ([*The Society of Mind*](https://en.wikipedia.org/wiki/Society_of_Mind)). |
| [speed-of-light](../skills/speed-of-light/) | How to run many turns in one call. |

Asking a model a question once tends to get the most typical answer. A committee of characters
with different priorities shows the range of answers and where they disagree.

## Reading a skill at the right level of detail

Each skill has files at several sizes, so the model can read only as much as it needs. The idea
is borrowed from [mipmaps](https://en.wikipedia.org/wiki/Mipmap), the smaller copies of a
texture that graphics hardware uses for distant surfaces.

```
File          Size            Question it answers
─────────────────────────────────────────────────
GLANCE.yml    5-70 lines      Is this relevant?
CARD.yml      50-200 lines    What can it do?
SKILL.md      200-1000 lines  How does it work?
README.md     500+ lines      Why was it built?
```

Read them in that order and stop when you have enough. All the GLANCE files together are small
enough to put in every prompt. The rules are in
[constitution-core.md §15](../kernel/constitution-core.md#15-the-semantic-image-pyramid-concentrated-not-dry-universal).

## Where the ideas come from

| Source | What MOOLLM takes from it |
|-----------|-------------------|
| [Colossal Cave Adventure](https://en.wikipedia.org/wiki/Colossal_Cave_Adventure), [Zork](https://en.wikipedia.org/wiki/Zork), [LambdaMOO](https://en.wikipedia.org/wiki/LambdaMOO) | A world made of rooms you move between, which players can extend. Here the rooms are directories. |
| [Logo](https://en.wikipedia.org/wiki/Logo_(programming_language)) (Seymour Papert) | [Microworlds](https://en.wikipedia.org/wiki/Microworld): small worlds you learn by exploring. |
| [*The Society of Mind*](https://en.wikipedia.org/wiki/Society_of_Mind) (Minsky, 1986) | [K-lines](https://en.wikipedia.org/wiki/K-line_(artificial_intelligence)), cues that bring back a whole set of related ideas. In MOOLLM, names do that for the model. Also the idea of a mind as many agents. |
| [Self](https://en.wikipedia.org/wiki/Self_(programming_language)) (Ungar and Smith, 1987) | Objects made by copying other objects, with no classes. See [object-system/](object-system/README.md). |
| [The Sims](https://en.wikipedia.org/wiki/The_Sims_(video_game)) (Will Wright, 2000) | Advertisements: each object announces what it can do for a character, and the character picks the best offer. A simple simulation that leaves the rest to the player's imagination. |
| [Constructionism](https://en.wikipedia.org/wiki/Constructionism_(learning_theory)) (Papert, Resnick) | Learning by building things. Play first and formalize later. |

[MOO-HERITAGE.md](MOO-HERITAGE.md) goes into the MOO side in more detail.

## YAML with meaningful comments

MOOLLM stores state in YAML, and the comments matter. A normal parser drops them, but the model
reads them:

```yaml
character:
  name: Marcus
  traits:
    - cynical           # but secretly wants to believe
    - well-read         # quotes obscure authors
    - protective        # of those he considers family
```

The model reads `# but secretly wants to believe` and plays Marcus that way. The project calls
this YAML Jazz; see the [yaml-jazz](../skills/yaml-jazz/) skill.

## Play, learn, lift

This is how new skills get made:

```
PLAY  → Try things with no spec. Mistakes are cheap.
LEARN → Notice what worked and what failed. Write it down for yourself.
LIFT  → Turn it into something others can reuse: a skill.
```

An example is the Confetti Crawler, which sprinkles emoji into the comments of YAML files.
Written as prose instructions, the model kept getting it wrong: it skipped passes, lost state
between steps and made up rules. The procedure was moved into a Python script that the skill
calls, and now it gives the same result every time
([case study](../skills/cursor-mirror/docs/CASE-STUDY-CONFETTI-CRAWLER.md)). The method is
described in the [play-learn-lift](../skills/play-learn-lift/) skill.

## Inspecting a session

cursor-mirror shows what happened in a Cursor session after the fact, much as
[strace](https://en.wikipedia.org/wiki/Strace) shows what a process did:

```bash
cursor-mirror timeline @1         # Every event, in order
cursor-mirror thinking @1         # The model's reasoning blocks
cursor-mirror context-sources @1  # What went into the context
cursor-mirror tools @1 -v         # Every tool call
```

`@1` means the conversation with the most messages, `@2` the next, and so on. The full command list is in
[skills/cursor-mirror/docs/COMMANDS.md](../skills/cursor-mirror/docs/COMMANDS.md).

## Auditing skills

skill-snitch checks a skill before and after you use it:

- It scans the skill's files for patterns such as embedded secrets, sending data off the
  machine, or dangerous commands.
- It compares the tools a skill declares with the tools a session shows it used.
- It assigns a trust level, from GREEN for core skills through BLUE, YELLOW and ORANGE to RED.

The patterns and rules are YAML files you can add to; see
[SKILL-SNITCH-EXTENSIBILITY.md](SKILL-SNITCH-EXTENSIBILITY.md). The name comes from
[Little Snitch](https://www.obdev.at/products/littlesnitch/), the macOS tool that shows which
programs make network connections.

## Getting started

```bash
git clone https://github.com/SimHacker/moollm.git
cd moollm
cursor .
```

In Cursor, the rules in `.cursorrules` and `.cursor/rules/` load automatically. Drivers for
other tools, including Claude Code and GitHub Copilot, are in
[kernel/drivers/](../kernel/drivers/README.md).

Suggested reading order:

1. [skills/INDEX.md](../skills/INDEX.md): every skill, with a short description
2. [skills/bootstrap/CARD.yml](../skills/bootstrap/CARD.yml): what happens at the start of a session
3. This page
4. [SPEED-OF-LIGHT-VS-CARRIER-PIGEON.md](SPEED-OF-LIGHT-VS-CARRIER-PIGEON.md): running many characters in one call

Something to try:

```
"Invoke the adversarial-committee skill to debate whether MOOLLM is useful"
```

Then use cursor-mirror to see what the model read and did.

## FAQ

**Is this prompt engineering?**

Prompt engineering tunes a single prompt. MOOLLM keeps state in files between sessions:
characters remember what happened, skills use other skills, and objects inherit from other
objects.

**Is this The Sims in text?**

Partly. It borrows The Sims' approach: objects advertise what they offer, the simulation stays
simple, and the player's imagination fills in the rest.

**Why not use MCP or function calling for each agent?**

With [MCP](https://modelcontextprotocol.io/) or function calling, each step goes back out to the
orchestrator and then into a new model call. Speed-of-light simulation runs many turns inside one
response. For the Fluxx game above, that was one call instead of 33.

**Does it work outside Cursor?**

Yes. Skills are plain Markdown and YAML, and the world is the filesystem, so any tool that lets a
model read and write files can run it. The [drivers](../kernel/drivers/README.md) describe the
differences between tools.

## More

| Where | What |
|-------|------|
| [skills/INDEX.md](../skills/INDEX.md) | All skills |
| [examples/adventure-4/](../examples/adventure-4/) | The main example world: a pub, a street, a maze, many characters |
| [skills/cursor-mirror/](../skills/cursor-mirror/) | The inspection tool |
| [designs/](.) | Design documents |
| [SPEED-OF-LIGHT-VS-CARRIER-PIGEON.md](SPEED-OF-LIGHT-VS-CARRIER-PIGEON.md) | Many characters in one call |
| [SKILL-ECOSYSTEM.md](SKILL-ECOSYSTEM.md) | A package registry for skills, like npm |
