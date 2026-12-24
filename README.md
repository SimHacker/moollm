# MOOLLM 🐒

MOOLLM organizes work for a language model as directories of plain text files in a git
repository, instead of as a framework of agents. Each directory is an object, and directories
inherit from other directories the way objects do in the Self programming language. What the model
knows how to do lives in skills: Markdown and YAML files that it reads and follows, the way an
interpreter runs a program. Everything is text in git, so you can read it, diff it, and change it.

The same structure makes a world people and models can share, like a text adventure or a
[MUD](https://en.wikipedia.org/wiki/Multi-user_dungeon) (a multi-user text game): directories are
rooms, files are the things in them, and characters are files that a person or a model can play.
The name stands for Microworld Operating system for Orchestrated LLM Living Memory, after
[MOO](https://en.wikipedia.org/wiki/MOO), the programmable MUD. It runs inside a coding assistant
such as Cursor or Claude Code.

## Try it

Browse on GitHub, with nothing to install:

| What | Where |
|------|-------|
| The main world: a pub, a street, a maze, 78 characters | [examples/adventure-4/](examples/adventure-4/) |
| A photo archive generated and annotated inside the world | [Lane Neverending slideshow](examples/adventure-4/street/lane-neverending/slideshow/SLIDESHOW.md) |
| MOOLLM interviewing itself | [a session transcript](examples/adventure-4/characters/real-people/don-hopkins/sessions/2026-01-28-moollm-interview.md) |
| A maze of twisty little passages, all alike | [examples/all-alike-maze/](examples/all-alike-maze/) |

Or play it: clone the repo and open it in Cursor or Claude Code, and let the editor finish indexing.
[QUICKSTART.md](QUICKSTART.md) walks through it. Drivers for each tool are in
[kernel/drivers/](kernel/drivers/README.md).

```bash
git clone https://github.com/SimHacker/moollm.git
cd moollm
cursor .        # or: claude
```

Then try commands like these:

```
LOOK                 describe the room you're in
GO north             move through an exit
EXAMINE lamp         look closely at something
GET lamp             pick it up
SUMMON palm          bring a character in
AS palm              play as that character
SPEED-OF-LIGHT 10    simulate ten turns in one model call
```

## How it works

- **Directories are objects.** A directory is an object and each file in it is a slot, a named
  value. An `inherits:` list names other directories to inherit from, in order: anything a
  directory doesn't have is looked up in its parents, as in David Ungar and Randall Smith's
  [Self](https://en.wikipedia.org/wiki/Self_(programming_language)). Copying a directory makes a
  new instance, which only needs to store what is different. Owen Densmore and David Rosenthal at
  Sun patented a way to build a class hierarchy of objects out of a file system's directories
  ([US5187786A](https://patents.google.com/patent/US5187786A/en), 1991, long expired). [SELF-AND-MOOLLM.md](designs/object-system/SELF-AND-MOOLLM.md) explains the
  mapping.
- **Small files route the model.** Each skill has a `GLANCE.yml` of a few lines saying what it is
  for, a `CARD.yml` listing what it offers, a `SKILL.md` with the full procedure, and a README for
  people. The model reads the smallest file that answers its question and goes deeper only when
  it needs to. A room's `ROOM.yml` does the same for a directory.
- **One model plays many parts.** Characters are files, not running processes. A single model
  call can play several characters through many turns, instead of agents passing messages back
  and forth.
- **Scripts do what's settled.** The working method,
  [play-learn-lift](skills/play-learn-lift/README.md), is to try something by hand, notice what
  works, then turn the repeated steps into scripts ([sister-script](skills/sister-script/README.md))
  and skills. The model does the reasoning, and scripts do the repetition.
- **Comments are data.** YAML comments carry reasoning and intent that people and models both read.
- **Git is the history.** Every change is a diff with an author and a date, and branches let you
  try alternatives.

## Start here

| If you want | Read |
|-------------|------|
| The idea in one page | [designs/PROSTHETICS.md](designs/PROSTHETICS.md) |
| A technical tour | [designs/MOOLLM-FOR-HACKERS.md](designs/MOOLLM-FOR-HACKERS.md) |
| Every skill, in one list | [skills/INDEX.md](skills/INDEX.md) (156 skills) |
| How skills work as programs | [designs/eval/EVAL-INCARNATE-FRAMEWORK.md](designs/eval/EVAL-INCARNATE-FRAMEWORK.md) |
| The object system: prototypes, inheritance, and what the model fills in | [designs/object-system/](designs/object-system/README.md) · [Self and MOOLLM](designs/object-system/SELF-AND-MOOLLM.md) |
| Korz, David Ungar's successor to Self, and what it adds | [designs/korz/](designs/korz/README.md) |
| Agents and people sharing the same controls | [designs/INTERFACE-TO-AGENCY.md](designs/INTERFACE-TO-AGENCY.md) · [the 1997 agents debate](designs/AGENTS-DEBATE-1997.md) |
| Who may do what | [designs/MOOAM.md](designs/MOOAM.md) |
| What MOOLLM takes from MOO and LambdaMOO | [designs/MOO-HERITAGE.md](designs/MOO-HERITAGE.md) |
| Writing without AI slop | [skills/no-ai-slop/](skills/no-ai-slop/SKILL.md) |

## Indexes

| Index | What it lists |
|-------|---------------|
| [skills/INDEX.md](skills/INDEX.md) | Skills |
| [indexes/DESIGNS.md](indexes/DESIGNS.md) | Design documents |
| [indexes/SESSIONS.md](indexes/SESSIONS.md) | Play sessions and transcripts |
| [indexes/SLIDESHOWS.md](indexes/SLIDESHOWS.md) | Image galleries |
| [indexes/ANIMALS.md](indexes/ANIMALS.md) | Animal characters, from Palm the monkey to the cats |
| [indexes/DREAMS.md](indexes/DREAMS.md) | Characters' dreams |
| [indexes/PIONEERS.md](indexes/PIONEERS.md) | The people whose ideas this builds on |
| [indexes/XANADU.md](indexes/XANADU.md) · [indexes/FLUXX.md](indexes/FLUXX.md) | Xanadu; the Fluxx card game experiments |
| [indexes/](indexes/README.md) | All of the above |


## Lineage

MOOLLM borrows from [LambdaMOO](https://en.wikipedia.org/wiki/LambdaMOO)
([Pavel Curtis](https://en.wikipedia.org/wiki/Pavel_Curtis)),
[The Sims](https://en.wikipedia.org/wiki/The_Sims)
([Will Wright](https://en.wikipedia.org/wiki/Will_Wright_(game_designer))),
[*The Society of Mind*](https://en.wikipedia.org/wiki/Society_of_Mind) and
[K-lines](https://en.wikipedia.org/wiki/K-line_(artificial_intelligence))
([Marvin Minsky](https://en.wikipedia.org/wiki/Marvin_Minsky)),
[constructionism](https://en.wikipedia.org/wiki/Constructionism_(learning_theory))
([Seymour Papert](https://en.wikipedia.org/wiki/Seymour_Papert)),
[Self](https://en.wikipedia.org/wiki/Self_(programming_language)) (David Ungar and Randall Smith),
and [Colossal Cave](https://en.wikipedia.org/wiki/Colossal_Cave_Adventure) and
[Zork](https://en.wikipedia.org/wiki/Zork). [indexes/PIONEERS.md](indexes/PIONEERS.md) has the full list.

## Contributing

Play an adventure and keep the session, make a skill by copying [skills/skill/](skills/skill/), or
improve a map or index, and send a pull request.

## Related repos

| Repo | What |
|------|------|
| [SimHacker/WillWrightShowForFood](https://github.com/SimHacker/WillWrightShowForFood) | Repo Shows, built on MOOLLM |
| [SimHacker/MicropolisCore](https://github.com/SimHacker/MicropolisCore) | Micropolis (SimCity), with MOOLLM characters as tutors |

MIT License. — Don Hopkins
