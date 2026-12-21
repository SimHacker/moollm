# Character Endosymbiosis

How moving characters, rooms, environments, objects and stories between games follows the same
pattern as the way complex cells formed.

This is where the word organelle, used throughout this skill, comes from.

---

## The idea

Treat each game as a cell. Treat each piece of content (a character, a room, an object, a
story) as something that can live inside a membrane, cross it, and settle somewhere else. Treat
Soul City as the shared medium the cells sit in and trade through, like the cytoplasm inside a
cell. Then moving a Sim into Stardew Valley is a matter of passing content across membranes,
not of converting files.

## The biology

Over a billion years ago, life consisted of simple cells. Then a large cell took in a smaller
free-living microbe and, instead of digesting it, kept it alive and used it. That guest became
the mitochondrion, which produces energy and still carries its own DNA inside your cells today.
Plants got their chloroplasts the same way. This is endosymbiosis, the theory Lynn Margulis
worked to establish: the complex cell is a group of once-independent organisms living together
inside shared membranes. Evolution proceeds by cooperation and merger as well as by
competition.

Three facts from biology apply here:

1. Membranes are selectively permeable. They control what crosses, in which direction, and
   under what conditions.
2. Substances diffuse. A concentration in one compartment spreads into its neighbors.
3. Exchange needs a currency. Cells run on ATP and move value across membranes with carrier and
   exchanger proteins.

## The mapping

| Biology | Here |
|---|---|
| Cell / organelle | A game (The Sims, Spore, Stardew Valley, Mind Mirror, Afterlife…) |
| Cytoplasm / host | Soul City: the hub, checked into git, where everything sits and is traded |
| Organelles, parallel and nested | Subdirectories: the filesystem is the cell, and nesting gives organelles within organelles |
| Membrane | Each game's import/export boundary, which lets only some things through |
| Molecules / genes | Characters, rooms, environments, objects, stories: the content that moves |
| Diffusion | A trait, mood, relationship or story event spreading into related content |
| Selective permeability | Constraints, workflows and transformations the player defines: the channels and pumps |
| Active transport | Import and export: sending content out through Soul City and into another game, and back |
| Currency exchange | Mapping the schema of one game to another when their economies differ: the exchange rate |

The architecture rests on the correspondence between organelles and subdirectories. A directory
is a compartment with a boundary. A directory inside a directory is an organelle inside an
organelle, like a mitochondrion with its own internal structures and its own small genome (its
own files and rules).

## Diffusion, constraints, and the exchange rate

When a character crosses from one game into another, three things happen, as they do at a cell
membrane:

- Permeability decides whether something crosses at all. Your constraints act as the membrane's
  channels: this game accepts faces and relationships but not inventory; that one wants needs and
  skills.
- Diffusion spreads what got through. A personality reading doesn't have to stay with one
  character; it can spread to related characters and shift a whole household, strongly in one
  place and less in another.
- Currency exchange changes the values. Two games rarely use the same units. Crossing means
  converting: a transform maps one game's schema to another's. Recognizing the schema is the
  exchange rate. A lossless round trip is a fair, reversible rate that doesn't take anything
  from the character on the way.

That last point is the biological version of
[PORTABLE-NPCS.md section 6, customs](PORTABLE-NPCS.md#6-customs-the-trolls-luggage), which
reaches the same rule from economics: value depends on the world, wealth is kept in the
instance, provenance travels with the item, and a rate of zero is allowed. The two descriptions
state the same constraint.

One kind of organelle is a running program. An emulated program (for example a real Apple ][
binary running in a web emulator, such as Timothy Leary's Mind Mirror from 1986) is an organelle
still running its own original code: you give it a character, and read the character back
changed.

That case isn't hypothetical, and it is close to being built. The `mind_mirror` block every soul
carries (four thought planes, eight traits each) is named after that program and copies its
model. The first errand worth building is sending a character to see the therapist: the player
edits her mind in the 1986 program, the floppy disk is read back, and the result spreads onto her
Sims stats. (An errand is a trip a character makes into another game and back; see
[SOUL-BRIDGES.md](SOUL-BRIDGES.md#the-errand-a-job-in-another-game).) It's the right first
errand because the mapping going out is almost one-to-one. It also checks our own data: a
`mind_mirror` block that can't survive a round trip through the program it was named after has
drifted from the schema, which the
[62-character survey](../../designs/mind-mirror-survey-2026-02-07.md) found to be the usual
case. The details are in
[`OUT-OF-GAME-JOBS.yml`](https://github.com/SimHacker/MicropolisCore/blob/main/apps/screen-angel/modules/soul-angel/OUT-OF-GAME-JOBS.yml).

### Three ways to compute a transform

The exchange rate above is a policy, and it can be computed in three ways. Turning thirty-two
trait values into five Sims personality axes loses information and has no single correct answer,
so the method is a choice the player should be able to make and see:

| Way | What it is | What you get | What you give up |
|---|---|---|---|
| Linear | A weight matrix, written once | Offline, instant, free, the same on every machine forever, explainable term by term | Interactions between traits, which a matrix can't capture |
| Learned | A small model fitted to examples, including the player's own corrections | Captures those interactions; still local and repeatable | Explaining each step |
| Imagined | A language model reads the whole profile and history and proposes changes, with reasons | Judgment: that this profile on this character means she came home quieter | Determinism, and checking the arithmetic |

Linear is the default and the fallback, because a character's stats shouldn't depend on network
conditions. The other two are used when the player asks for them. Whichever runs, the change
arrives as a proposal that names its method, not as an unannounced side effect. The skill applies
the same rule to arrival, publication and crossing.

## Two minds, two layers

Every organelle so far has been a game. There is one more place a mind can live, and it isn't a
game: the layer that watches the games, meaning the overlay, the recorder, the album, the
software that sees the screen and keeps the time. A soul can keep an organelle there too, and for
some characters it is the more interesting one.

Take a photographer. Inside the game she is a character with her own behavior: she walks to what
is worth photographing and takes the picture the game is able to take. Outside the game, in the
overlay, the same soul runs a mind that watches the screen, picks the moment and writes the
caption. The body in the game takes the picture; the mind outside knows what it's a picture of,
and what it will mean three weeks later as page four of a story.

They aren't duplicates, because they have different senses and different clocks. The mind in the
game perceives only what the game represents. A Sim can't notice that a moment would make a good
opening line for a story, because the game has no concept of one. The mind outside sees the
screen, the history, the album and every other game, but can't walk across a room or exist in a
save file. Neither is the real one. Merging them would lose one of the two sets of senses.

They aren't connected by shared memory. They are connected by a stream of credited events: the
mind in the game raises them, and the mind outside receives them and attaches them to a moment
in the story. The boundary is kept: neither mind reads the other's internals, which is the rule
at every other organelle boundary. Either one works alone: a photographer in the game with no
mind outside still takes pictures in the game, and a correspondent outside with nobody in the
game still watches the screen and files reports.

The word for this arrangement is bicameral: two chambers, with one voice arriving from a place
the other chamber can't see. We take the image from Julian Jaynes, not his theory about ancient
minds.

One job a mind outside the game can do is watch her own household while her body is away: who
came by, who argued, what the children did all afternoon. She comes back with a journal. The novel
about this is Philip K. Dick's A Scanner Darkly, in which an undercover agent is assigned to watch
the house he lives in, reports on himself under a name his superiors can't connect to him, and
eventually can't make the connection himself. His two halves separated because the credit
separated: he wore a "scramble suit", a disguise designed so that the watcher had no identity.

That is why the stream of credited events matters. Both minds publish under one soul's name, into
one album, and a journal entry written by the watching mind says who wrote it and who it is
about. Without that attribution you would be building the scramble suit again
([more on the novel](../../designs/pkd/a-scanner-darkly.md)).

The same structure explains how a character can be away. When she goes on an errand into another
game, what stays behind is an organelle in the game standing in for a mind that is temporarily
elsewhere: a placeholder that can still be talked to
([SOUL-BRIDGES.md, The errand](SOUL-BRIDGES.md#the-errand-a-job-in-another-game)). It also
explains the limit that keeps the arrangement under control: a mind outside the game can do
nothing inside it except what the boundary offers, which is usually a menu.

## Why use this framing

It combines three vocabularies into one picture: the filesystem (directories and data), biology
(cells, organelles, membranes, diffusion) and economics (currency and exchange). With it the
architecture can be explained without a specification: permeable boundaries, diffusion,
selective transport and fair exchange rates.

It also connects data portability to something much older. Complex life didn't grow by one cell
doing everything. It grew by letting independent organisms live together, keep their own nature,
share a medium and trade across membranes. This design proposes the same for games: build larger
worlds by letting content live in many compartments at once, with round trips, diffusion and
trade between them.

> Build the generic hub and spokes first: every game round-trips cleanly with Soul City. Then
> add the shortcuts: direct paths and shared schema recognition between compatible games, the way
> symbiotic organisms develop dedicated channels to the partners they trade with most.

## Lem's Trurl and his worlds in boxes

Stanisław Lem described something similar in fiction. In a passage of The Cyberiad left out of
the English translation, the constructor Trurl tries to build happy worlds: first whole cultures,
then a civilization in a small box, then hundreds of miniature worlds on microscope slides that he
has to watch through a lens. The worlds on the slides even develop travel between slides, and
eventually Trurl builds a computer to do the research, which instead expands itself and produces
smaller copies of Trurl. It has the same parts as this design (small worlds in boxes, traffic
between them, a medium that copies itself), told as a cautionary story. (Summary of the
untranslated passage: [HN 12634472](https://news.ycombinator.com/item?id=12634472).)

## See also

- [SOUL-MODEL.md, Organelles, minds, membranes](SOUL-MODEL.md#organelles-minds-membranes): the model this document explains
- [PORTABLE-NPCS.md](PORTABLE-NPCS.md): the same boundary described in economic terms: treaties and customs
- [SOUL-BRIDGES.md](SOUL-BRIDGES.md): what actually gets into a shipped game's save file
- [MicropolisCore, characters-as-hydrogen.md](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/characters-as-hydrogen.md): the companion document that uses chemistry instead of biology
