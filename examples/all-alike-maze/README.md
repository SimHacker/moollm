# The Maze of Twisty Little Passages, All Alike

The famous maze from [Colossal Cave Adventure](https://en.wikipedia.org/wiki/Colossal_Cave_Adventure),
Will Crowther and Don Woods's 1977 text adventure, copied room by room into one YAML file.
The source is Donald Knuth's `advent.w` (1998, with Don Woods), a version of the game written
as a [literate program](https://en.wikipedia.org/wiki/Literate_programming), with the code and
an explanation of it in the same file. The maze is locations q42–q56, q80–q87 and q114 in
Knuth's numbering; the YAML keeps those numbers, and Knuth's comments, as YAML comments.

[`MAZE.yml`](MAZE.yml) is the whole maze: 14 rooms with the same description, the brink of a
pit, and 11 dead ends, 26 locations in all. It includes the `NW` exit from `like13`, which
Knuth's comment calls "a dirty trick!": it leads to `dead2`, the dead end where the pirate
hides his treasure chest.

## Why this maze

This maze is the first piece of an existing game to be translated into the format of Korz′
(Korz-Prime). [Korz](../../designs/korz/README.md) is a programming language by David Ungar
and colleagues at IBM Research in which a value can depend on several things at once (which
object, which user, which situation), and Korz′ is a design for running Korz with a language
model as one of its interpreters. The plan, called Korzork, is to test that design on real
games, Adventure and Zork, by translating them one self-contained part at a time
([case-zork.md](../../designs/korz/case-zork.md#instance-first-korzork),
[cauldron.md §7](../../designs/korz/korz-prime/cauldron.md#7-instance-first-korzork)).

The maze is a good first part because it is nothing but a table of exits. It has no timed
events, no fights and no state that changes, so there is no code to translate. It also works on
its own, without the rest of the game: its two exits to the rest of the cave, `wmist` and
`bird`, are listed as external.

For comparison, `advent.w` is 4,439 lines in one file, including all of Knuth's prose and TeX,
with about 500 decision points. The original [Zork](https://en.wikipedia.org/wiki/Zork) source,
in the [MDL](https://en.wikipedia.org/wiki/MDL_(programming_language)) language, is 20,703 lines
in 19 files, with about 2,200 `COND` clauses.

## What the maze shows

- **One description shared by fourteen rooms.** In the original, `all_alike` is a single
  string, and every room in the maze uses it. In the YAML, the description is set once and
  each room adds only its own exits. Keeping only the values that differ from a shared default
  is what the Korz notes call a
  [sparse shadow tree](../../designs/korz/korz-prime/sparse-shadow-trees.md).
- **The rooms differ only in where their exits go.** They look the same, so the only way to
  tell them apart is by where each direction leads. Knuth: "you can psych out the whole maze of
  14 similar locations."
- **Players add what's missing.** The usual way to map the maze is to drop a different object
  in each room. That gives each room something of its own, written into the world by the player.
- **Some exits lead back to the same room.** `like8` south, `like10` north, and `like11` west
  and south all return you to where you were.

## Sources

- Knuth's `advent.w`: [cs.stanford.edu/~knuth/programs/advent.w.gz](https://cs.stanford.edu/~knuth/programs/advent.w.gz),
  © 1998 Donald R. Woods and Donald E. Knuth. The facts of the exit table are transcribed
  here as data, with Knuth's location numbers and his "dirty trick" comment credited where
  they appear.
- The Zork MDL source used for comparison: [MITDDC/zork](https://github.com/MITDDC/zork).
- The Korz′ design: [designs/korz/korz-prime/](../../designs/korz/korz-prime/README.md).

## Related mazes

[`../all-different-maze/`](../all-different-maze/) is the other maze in the same cave, and the
opposite of this one: eleven rooms, each with its own description, and all ten directions
leading somewhere from every room (an 11×11 Latin square). The pirate connects the two: his
chest is hidden here, at `dead2`, and his taunting message appears there, at `pony`.

[`../adventure-4/maze/`](../adventure-4/maze/) is the maze in MOOLLM's own adventure world,
with a folder for each room, warnings about the wumpus, and cats. This maze is a single flat
file copied from the 1977 original. The adventure compiler is meant to accept both.
