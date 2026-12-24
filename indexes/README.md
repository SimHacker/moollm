# Indexes

The [README](../README.md) links here. Each file in this folder is a list of one kind of thing in
the repository, with a link and a short description for each entry, so that each list is kept in
one place.

---

## Contents

| Index | What it lists |
|-------|--------------|
| [DREAMS.md](./DREAMS.md) | Dream sequences written for characters in the adventure world, and the design notes behind them |
| [DESIGNS.md](./DESIGNS.md) | Design documents: research on The Sims, the theory behind characters, ethics, and system architecture |
| [SESSIONS.md](./SESSIONS.md) | Transcripts and logs of play sessions and writing sessions |
| [ANIMALS.md](./ANIMALS.md) | The animal characters in the adventure world: monkeys, cats, dogs, turtles, worms and others |
| [SLIDESHOWS.md](./SLIDESHOWS.md) | Picture galleries made in the world, with captions and the prompts behind each image |
| [PIONEERS.md](./PIONEERS.md) | The people and systems whose work MOOLLM builds on, with links to sources |
| [XANADU.md](./XANADU.md) | Whether MOOLLM could support the features Ted Nelson's Project Xanadu asked for |
| [FLUXX.md](./FLUXX.md) | A simulated tournament of the card game Fluxx: results, cards made during play, and analysis |

---

## Other indexes

| Index | Location |
|-------|----------|
| **Skills** | [skills/INDEX.md](../skills/INDEX.md): every skill, one line each |
| **Characters** | [examples/adventure-4/characters/](../examples/adventure-4/characters/): the characters in the main adventure world |
| **Rooms** | [examples/adventure-4/](../examples/adventure-4/): the main adventure world and its rooms |
| **Framework** | [designs/eval/EVAL-INCARNATE-FRAMEWORK.md](../designs/eval/EVAL-INCARNATE-FRAMEWORK.md): the overall design, in which skills are programs the model runs and rooms and characters are folders |

---

## How the files are layered

Each level is shorter than the one below it, so a reader or a model can stop at the level of
detail it needs:

```
README.md (introduction)
    ↓
indexes/ (lists)
    ↓
skills/INDEX.md, examples/adventure-4/
    ↓
GLANCE.yml files (a few lines per skill or object)
    ↓
Full SKILL.md, CHARACTER.yml, ROOM.yml
```
