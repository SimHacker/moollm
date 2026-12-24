# MOOLLM Quickstart

How to look around, start playing, and add to the world.

## Browse first

You can read everything on GitHub without installing anything:

| Start here | What's there |
|------------|------------------|
| [examples/adventure-4/](./examples/adventure-4/) | The main example world: a pub, a street, a maze, and many characters, including Palm the monkey |
| [skills/](./skills/) | About 150 skills, the instructions the model follows ([index](./skills/INDEX.md)) |
| [designs/eval/EVAL-INCARNATE-FRAMEWORK.md](./designs/eval/EVAL-INCARNATE-FRAMEWORK.md) | How skills work as programs, in depth |

Most directories have a README, and the YAML files are commented.

## Install and run

```bash
git clone https://github.com/SimHacker/moollm.git
cd moollm
cursor .        # or: claude
```

Or ask Cursor: *"Clone https://github.com/SimHacker/moollm.git and open it"*

MOOLLM works in [Cursor](https://cursor.com/), Claude Code and other AI coding tools. The
differences between them are handled by [drivers](./kernel/drivers/README.md).

### Wait for indexing

The first time you open the repo in Cursor, let it finish indexing before you start. Search
and context work much better once it has.

1. Go to **Cursor → Settings → Cursor Settings**
2. Open **Indexing and Docs → Codebase Indexing**
3. Wait until it shows **100% indexed**

Then open a chat.

## Play

Type commands as you would in a text adventure:

```
> LOOK
> GO WEST
> READ NOTE
> GET LAMP
```

The model acts as the game master. Each directory is a room and each file in it is an object
or character. You start in the garden, where the lamp is.

## Build

Tell the model what you want:

> "Clone adventure-4 to my-adventure-1, start me in the pub."

> "Add a herb garden west of the kitchen with a talking flower."

Or copy the files and edit the YAML yourself.

## Example sessions

| Session | What happens |
|---------|------------|
| [marathon-session.md](./examples/adventure-4/characters/real-people/don-hopkins/sessions/marathon-session.md) | Palm the monkey becomes a character, then a 33-turn game of Fluxx |
| [k-line-connections.md](./examples/adventure-4/characters/real-people/don-hopkins/sessions/k-line-connections.md) | Simulated conversations with Ted Nelson, Marvin Minsky, Alan Kay and others about how their ideas connect, labelled as simulations |

These are logs of real play, and the easiest way to see how things work in practice.

## What's in adventure-4

```
examples/adventure-4/
├── characters/         # Players, NPCs, animals
├── garden/             # Where you start, with the lamp
├── kitchen/            # Mother's note, which sets your goals
├── coatroom/           # Change your character's identity
├── pub/                # Games, characters, a stage
├── street/             # Lane Neverending and its shops
├── maze/               # 10 dark rooms and a grue
├── end/                # The treasury
└── home/               # Bring the treasure back here
```

The full layout is in [examples/adventure-4/README.md](./examples/adventure-4/README.md).

## Core ideas

| Idea | What it means |
|---------|---------|
| FILES-AS-STATE | Nothing is kept in hidden memory. All state is in files you can read. |
| [YAML-JAZZ](./skills/yaml-jazz/) | Comments in YAML carry meaning, and the model reads them. |
| [ROOMS](./skills/room/) | Directories are places. |
| [K-LINES](./skills/k-lines/) | A name that brings a whole set of related ideas to mind, after Marvin Minsky's [K-lines](https://en.wikipedia.org/wiki/K-line_(artificial_intelligence)). |
| [SPEED-OF-LIGHT](./skills/speed-of-light/) | Simulating many characters and turns in one model call. |
| [POSTEL](./skills/postel/) | Read input generously and don't fail on small mistakes, after [Postel's law](https://en.wikipedia.org/wiki/Robustness_principle). |

All the named protocols are listed in [PROTOCOLS.yml](./PROTOCOLS.yml).

## Recipes

### Add a room

```yaml
# examples/adventure-4/herb-garden/ROOM.yml
name: The Herb Garden
type: room
description: |
  Rows of herbs grow under a glass roof.
exits:
  east:
    to: ../kitchen/
```

To make it reachable, add a matching `west:` exit to `kitchen/ROOM.yml`.

### Add an object

```yaml
# examples/adventure-4/herb-garden/flower.yml
name: Mysterious Flower
portable: true
actions:
  SMELL:
    description: "Smell the flower"
    effect: "You remember something you forgot..."
```

More in the [room skill](./skills/room/).

## Next steps

| Goal | Read |
|------|-----------|
| What MOOLLM is | [README.md](./README.md) |
| How skills work as programs | [EVAL-INCARNATE-FRAMEWORK.md](./designs/eval/EVAL-INCARNATE-FRAMEWORK.md) |
| A technical tour | [designs/MOOLLM-FOR-HACKERS.md](./designs/MOOLLM-FOR-HACKERS.md) |
| All skills | [skills/INDEX.md](./skills/INDEX.md) |
| All protocols | [PROTOCOLS.yml](./PROTOCOLS.yml) |
