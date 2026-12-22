# Soul City

A model for characters that outlive the games they were made in, and a protocol for moving
them between save files.

This is one skill inside [MOOLLM](../../README.md), where a directory is the thing it
describes: a character is a folder of YAML and Markdown that a person, a language model and a
program can all read. There is nothing to install in order to read any of it. The design is
the documents and worked examples below, and they are all on disk.

Start with the story. [The Uplift](THE-UPLIFT.md) follows one lonely Sim, saved on a USB stick
in 2001, who wakes up in Soul City twenty-five years later, starts a family, and goes home to
The Sims changed, carrying an album of both lives. It covers the whole design in one page, and
each step names the code that does it.

## It starts with a question from the audience in 1996

On 26 April 1996, Will Wright gave a lecture to Terry Winograd's user interface class at
Stanford. Near the end, a student asked what he was working on now.

> Will Wright: "Oh, God..."

The first thing he said after that was this:

> "Okay, well one thing we're working on, is a — we've been kind of interested in our
> company for a long time about the idea of data portability."
>
> "Really, let me back up just a little bit here, and this might be a little bit more of an
> answer than you were looking for, but…"

The explanation took a while. Most of the industry, he said, runs on a movie model: spend a
lot on one title, launch it, it succeeds or fails, then do the next one, and the only kind of
title that reliably does better is a sequel. Maxis was trying to build a hobby model instead:

> "It's like a train set. You build this train set, and some people get into the building the
> hills, and the cliffs, and the mountains, and the trees, really detailed. They could care
> less about the train. Other people get into the village, or the track switching, and the
> scheduling. Everybody can kind of come into that, take their particular slant on it, their
> interest, and focus in that area in great detail."

Then he came back to where he started:

> "I'd like to see the game industry kind of evolve that way, and part of that is I want the
> games to actually be able to have persistent data that can move from one game to another,
> or have a large data set that I can reuse in different ways."
>
> "Let me show you something real quick here which is kind of along those lines."

He then demonstrated an unreleased prototype called Dollhouse, four years before The Sims
shipped, by loading a city he had built in SimCity and zooming down into it:

> "I could take a city that I built in SimCity and now I can come live in it."

And he ended on what it was for:

> "More of the hobbyist kind of a thing, distributed environment, with objects that can
> move from one game to another."

He gave the demo as evidence for the argument about data portability, not as a separate
preview. Full lecture notes, with the rest of the talk:
[sims-will-wright-microworlds-1996.md](../../designs/sims/sims-will-wright-microworlds-1996.md)
· [video](https://www.youtube.com/watch?v=nsxoZXaYJSk) ·
[Stanford Archive](https://searchworks.stanford.edu/view/yj113jt5999). (Don Hopkins was in
that room, took the notes, and worked with Wright on The Sims at Maxis from 1997 to 2000.)

Thirty years later most of what he asked for still doesn't exist, and the industry moved the
other way: save formats became harder to read, characters became harder to export, and games
are delisted with everything in them. This skill is an attempt to build what he asked for.

## Characters first

Games hold many kinds of content: lots, objects, behaviors, appearances, memories, stories,
sounds. A MicropolisCore design note compares them to chemical elements and calls characters
the hydrogen: the most common element, and the one that bonds with nearly everything else. A
household combines characters, a lot, objects and memories, and what matters is how they are
connected. (The full comparison is in
[characters-as-hydrogen.md](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/characters-as-hydrogen.md).)

So characters come first. They aren't the easiest part. They come first because a character
is what a player misses when a game shuts down, and because once characters can move, other
content has something to attach to. If objects move first, the result is a furniture
exchange. If characters move first, the result is a person with a history who can enter a game
that has never heard of her.

Here is one, on disk at [`examples/characters/robin/`](examples/characters/robin/):

| Path within `robin/` | Role |
|---|---|
| `CHARACTER.yml` | Body on the map: location, inventory, relationships |
| `personas/worn` → `courier/` | Costume: satchel, route patter, delivery voice |
| `soul/` | Continuity: history and albums |
| `soul/minds/navigator/` | Knows the map; fronts while riding |
| `soul/minds/archivist/` | Keeps the albums; fronts at day's end |
| `soul/minds/sims-self/` | Organelle: Robin's Sims traits and album, in Sims format |

That is one body, one costume, one soul and three minds. A mind "fronts" when it is the one
currently in control. Two of the minds were made here, and the third holds another game's
version of Robin in that game's own format, without converting it. (An organelle is a part of
a character kept in another game's own format; [CHARACTER-ENDOSYMBIOSIS.md](CHARACTER-ENDOSYMBIOSIS.md)
explains the term.) Every count can be changed, and the model doesn't prefer any of them. Zero
souls is a parked body, zero minds is a prop, and many minds is how plenty of people already
describe their own thinking.

## Read in this order

| Document | Question it answers |
|---|---|
| [SOUL-MODEL.md](SOUL-MODEL.md) | How are characters layered, and where can there be more than one of something? |
| [CHARACTER-ENDOSYMBIOSIS.md](CHARACTER-ENDOSYMBIOSIS.md) | Why is a game an organelle, and what does it cost to move something across its boundary? |
| [PORTABLE-NPCS.md](PORTABLE-NPCS.md) | How do characters, and the games they carry, travel between worlds? |
| [SOUL-BRIDGES.md](SOUL-BRIDGES.md) | How does anything get into a shipped game's save file? |
| [SOUVENIRS.md](SOUVENIRS.md) | What can a traveler carry, and what can move between any two games? |
| [IMPORTS-AND-EXPORTS.md](IMPORTS-AND-EXPORTS.md) | How does a value in a save (a household's funds, a trait) become part of a character, and stay in step? |
| [THE-UPLIFT.md](THE-UPLIFT.md) | What does one whole crossing look like, from a Sims save to Soul City and home again, and which module does each step? |
| [GLOSSARY.md](GLOSSARY.md) | What did each of these words mean before we borrowed it? |
| [`examples/characters/robin/`](examples/characters/robin/) | What does one of these characters look like on disk? |
| [`examples/adventure-4/maze/`](../../examples/adventure-4/maze/) | What does it look like when characters from different games run together? |
| [GLANCE.yml](GLANCE.yml) · [CARD.yml](CARD.yml) · [SKILL.md](SKILL.md) | Summary, interface and protocol, written for programs |

## Five ideas

A mind can be an organelle. Keep one mind for each game a character appears in. The Sims mind
thinks in motives and relationships; the mayor mind thinks in zones and budgets. Neither is
converted into the other, and neither has to replace the other. Bridges (the tools that move
data between a game's save and a character) carry only what the two have in common. This is
what lets a character keep one identity across games without losing information.

Characters decide what to do next by reading advertisements. This is the mechanism The Sims
used: each object carries its own behavior and offers actions, scored
for the character considering them, and the character compares those offers against her
motives. It also lets a character from elsewhere act right away. Put her in a world she has
never seen and she can act immediately, because the local objects say what they offer and she
scores the offers herself. Nobody has to write code to connect them. A world only has to
evaluate conditions and carry out effects. That contract is small enough that the wumpus from
Hunt the Wumpus (1973), the grue from Zork (1980) and the vending machine from Colossal Cave
Adventure (1977) share one maze without knowing about each other. They do, in
[`examples/adventure-4/maze/`](../../examples/adventure-4/maze/), including a crossover nobody
wrote: a Wumpus hazard teleported an adventurer into a room with the Zork grue, because the
plugins combined that way.

Whether a character can arrive as a person depends on the game. The Sims stores a record for
every individual, so a named character can arrive as an actual Sim in a household, with her
own traits and relationships. SimCity stores a population number, with no individuals in it,
so the only thing that can move is a count: this many people left that game, this many
arrived here, and the receiving city grows the neighborhoods it already has instead of
building new ones. Both cases are worked out in [SOUL-BRIDGES.md](SOUL-BRIDGES.md).

A character can hold a job in a game that has no people in it. SimCity has no bodies to give
anyone, but it does have jobs that change the city: mayor, city planner, the advice columnist
in the newspaper. The game tracks what the job does without tracking the person doing it, so a
named character can affect the city without the game knowing she exists. What she is allowed
to change is decided when she takes the job. Built properly, nothing in the code can tell
whether the new police chief is a character from another game or a nine-year-old in a
classroom sharing the city. Moving characters between games and letting real people take part
in them need the same engineering.

A game can take part through screenshots and captions alone. They let us work with games
without parsing their saves or modifying their code, where capture is available and
permitted. Users can also create pages from scratch.
[Dublin Core](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/) provides
shared metadata; game adapters can preserve additional information.

Pages form a graph, like scenes in StoryMaker. A family album, slideshow, or coffee-table book
is an ordered route through it, beginning at a chosen page and continuing for a chosen length.
Content tools can use that route to build a book, slide projector, or jukebox. The proposed
update records keep source page references and the generated object's game ID, so editing the
collection can update the same object later. See [SOUVENIRS.md](SOUVENIRS.md) for the graph,
metadata, generation, and save-placement design. These are plans; not every adapter or
generator is implemented.

## Fork and sync, never transport

This rule decides whether the design is ethical.

| Model | What happens | Identity |
|---|---|---|
| Transporter | The original is destroyed and a copy rebuilt | Unclear which is real |
| Fork and sync | Both stay alive, and data flows both ways | Two incarnations, merged the way git merges branches; neither is "the copy" |

A character crossing into another game is copied (forked), not moved. The fields both sides
share stay in sync, and each side keeps what only it can represent: a Sims-side `person_data`
array of numbered motive slots stays on the Sims side, a mind written in full language stays
on the MOOLLM side, and the bridge handles the overlap. Nothing has to be destroyed for
something to arrive.

It follows that the order of steps matters, and that order is an ethical rule: the soul is
saved before the ending is played. A player who wants to give a character a final,
irreversible ending in the original game can do so, because the copy that survives was saved
first.

Someone should also be there when a character arrives on the other side. The psychopomp (from
the Greek for a guide of souls) is an ordinary character with limited permissions, stored in a
directory under git. It can read both games, translate between them, and explain to the
arriving character what just happened. It isn't a tutorial overlay, an assistant panel or a
hidden agent. The first one a newly arrived character meets is another character.

## Travelers, migrants and refugees

We call the act transmigration: in religion, a soul moving from one life or world to another,
and in databases, moving data from one system to another (a migration). We don't call it
import and export. Those words belong to file conversion ("convert this into my format", which
is exactly what an organelle avoids) and to shipping ("ship this crate", which treats a
character as property).

The difference matters because the appealing picture of this work is a traveler with luggage,
and most actual cases are displacement. A game is delisted. A server is shut down and an
account-bound license stops working. A format is undocumented on purpose, a save is bound to
hardware, a license agreement forbids taking data out, a studio closes and its games go with
it. The characters in those saves didn't choose to leave. Their world stopped working while
they were in it, and the ways out were closed by decision, not by technical limits. That is
what a closed platform looks like from inside: its residents have no way out and no standing
to ask for one.

So we use the categories that borders use, and each one is owed something different. A
traveler gets customs in both directions and a way home. This is the case most players want:
send a character somewhere, let something happen, and she comes back with something new, such
as a skill, a friend, a souvenir or photographs for the album. An expat gets residency without
having to naturalize; this is the organelle case, a character living here who still keeps the
old format. An immigrant gives up the old citizenship and takes a place in the new game on its
terms. A refugee gets asylum. Two rules follow, and they are the ethics behind what otherwise
look like bookkeeping rules:

- Nobody disappears in transit. If a thousand leave one game, a thousand arrive in the other.
  When the numbers don't match, people were lost, and the count is how you find out.
- Never send a character back to a world that no longer runs. Round trips work only while the
  game she came from still opens.

A game that only counts its population can take in a thousand arrivals and name none of them.
Giving one of them a job is how that person gets a name again.

Every borrowed term, with the meaning it had before we borrowed it:
[GLOSSARY.md](GLOSSARY.md).

## On the word "soul"

In practice it means the files that define a thing and that anyone can inspect and edit: its
`CHARACTER.yml`, its history, the files that are its persistent state. So the statement that
everything in the multiverse has a soul is true by definition, not by doctrine: everything has
files that you, and it, can read and change. Nothing is without one; a thing with no state of
its own inherits one from its surroundings.

Beyond that, the system makes no claim either way. The project's shorthand for this is BYOB,
bring your own belief: the software doesn't hold beliefs on anyone's behalf. Belief is
something a player can annotate, never something the system records, so a Christian designer
and an atheist designer can use the same schema without either giving anything up. One may
hold that souls are real and this is a modest model of one; the other may hold that "soul" is
a good name for a folder. The code can't tell the difference and never asks. What is ruled out
is the software deciding the question.

## Why Soul City is a place and not a queue

Soul City is a place, with streets, rooms, a plaza, shops and a pub, and not a queue of
imports. That follows from where it sits, between games.

The anthropologist Arnold van Gennep divided every rite of passage into three phases:
separation, a transitional (liminal) middle, and incorporation. The bridge has the same three:
`drain` is separation, Soul City is the middle, and `squirt` is incorporation. A character in
transit is, in Victor Turner's phrase, "betwixt and between": no longer what she was and not
yet what she will be. Turner's word for the bond among strangers in that condition is
communitas, and a hub full of arrivals from incompatible games is a case of it.

Transitional places don't stay transitional, though. Caravanserais became towns, ports became
cities, waiting rooms add shops, and camps set up for an emergency end up with markets,
schools and grandchildren. A place every traveler passes through collects regular residents,
businesses and history until it is a place in its own right. So Soul City is built as a
destination on purpose: the transit area will become a game space, and it should be a good
one.

### How the bridges shape the hub

What grows there is a marketplace: services, tools, editors, generators, shops and sharing.
User-created content is made on the Soul City side of the bridge, never inside the games. A
1996 DOS program can't run a modern editor, but it can accept a file. So the tools live in the
hub and produce files in each destination's format.

Each bridge leaves from the hub's edge, and the hub bridges to many games at once, so it takes
the shape of an island, or a continent if enough games join. Each game's bridge lands at its
own port, and what builds up behind that port is specific to that game: its formats, its
adapters, its terms, its quirks. Farther inland, the services become more general.

```mermaid
flowchart TB
    sims["The Sims"] --- simsPort["Sims port"]
    micropolis["Micropolis"] --- micropolisPort["Micropolis port"]
    afterlife["Afterlife"] --- afterlifePort["Afterlife port"]
    stardew["Stardew"] --- stardewPort["Stardew port"]
    subgraph coast["Coast: game-specific quarters"]
        simsPort
        micropolisPort
        afterlifePort
        stardewPort
        adapters["Adapters, format tools, local jargon"]
    end
    simsPort --- adapters
    micropolisPort --- adapters
    afterlifePort --- adapters
    stardewPort --- adapters
    adapters --- shared
    subgraph centre["Centre: universal services"]
        shared["Editors, generators, albums, shops"]
        registry["GUID registry, provenance, rights, distribution"]
        shared --- registry
    end
```

Software design calls this arrangement ports and adapters: translation at the boundary, domain
logic in the core. On the island map the ports are also harbor ports. Trading cities arranged themselves
the same way: Dejima, the Thirteen Factories at Canton, the Hanseatic kontore, the Venetian
fondaci. Each foreign partner got its own compound at the waterfront while the host city's own
life went on inland ([glossary](GLOSSARY.md#borders-migration-and-standing)).

## Who holds the boundary

Orion Reed's essay "Digital Topology & Economic Power" argues that power attaches to the
boundaries of digital objects, and that proprietary formats, internalization and the cloud
moved those boundaries from users to vendors. A Sim's soul is such an object. Soul City keeps
the boundary with the player: a soul is a directory of plain text in git, its history and
authorship travel with every clone, and bridges read only files the player already holds.
The longer reply, covering Will Wright's 1996 talk, what Maxis and EA did with it, moollm and
the Machine Room: [DIGITAL-TOPOLOGY-REPLY.md](../../designs/DIGITAL-TOPOLOGY-REPLY.md).

## Where the rest of it lives

The documents in this skill are listed above. Two other bodies of work continue it.

Elsewhere in MOOLLM, the object system this rests on, and example characters built on it:

| Document | What it holds |
|---|---|
| [DIGITAL-TOPOLOGY-REPLY.md](../../designs/DIGITAL-TOPOLOGY-REPLY.md) | Why souls live in files and git: a reply to Orion Reed on enclosure, and what happened to Will's 1996 data portability at Maxis and EA |
| [A-PLACE-BETWEEN-GAMES.md](A-PLACE-BETWEEN-GAMES.md) | Why characters should live in files nobody can switch off, the town the name comes from, and which games come first |
| [object-system/](../../designs/object-system/) | Self-style prototypes over the filesystem, with the language model resolving names; the machinery under every soul file here |
| [LATENT-SPACE-INHERITANCE.md](../../designs/object-system/LATENT-SPACE-INHERITANCE.md) | Inheriting from names as well as files: "Zork troll" is an ancestor you can delegate to |
| [ENDOSYMBIOSIS.md](../../designs/object-system/ENDOSYMBIOSIS.md) | Where "organelle" comes from, with the examples listed |
| [`characters/fictional/troll/`](../../examples/adventure-4/characters/fictional/troll/) | Two-Toll the Troll: one soul, two minds, two heads. The same gatekeeper works the 1977 Adventure bridge and the 1980 Zork room, each mind an organelle in that game's own terms |
| [`characters/fictional/wumpus-snorax/`](../../examples/adventure-4/characters/fictional/wumpus-snorax/) | Snorax: a character who carries a whole game. The rules, the dodecahedron cave and his own 1973 BASIC source in four editions are stored inside him |
| [`characters/fictional/grue/`](../../examples/adventure-4/characters/fictional/grue/) | The Grue: the countdown and the fear of light are stored in the monster, so the darkness rule goes with it into other worlds |
| [sims-design-index.md](../../designs/sims/sims-design-index.md) | The Sims architecture as MOOLLM inherited it: [objects](../../designs/sims/sims-object-model.md), [portable objects](../../designs/sims/sims-portable-objects.md), [SimAntics](../../designs/sims/sims-simantics-vm.md), [motives](../../designs/sims/sims-personality-motives.md) |

In [MicropolisCore](https://github.com/SimHacker/MicropolisCore), the design and
implementation this skill supports:

| Document | What it holds |
|---|---|
| [soul-city.md](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/soul-city.md) | The product: Micropolis and The Sims together, a world at two resolutions, zone binding, scope and trademark rules |
| [characters-as-hydrogen.md](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/characters-as-hydrogen.md) | Why characters go first, and the comparison of the other kinds of content to chemical elements |
| [soul-city-uplift-roadmap.md](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/soul-city-uplift-roadmap.md) | Phases 0 to 5: one save end to end, then the album server, coupling the two resolutions, federation |
| [moollm-microworld-os.md](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/moollm-microworld-os.md) | The agent layer; the Bifrost, a sync protocol between systems that model the world at different resolutions |
| [micropolis-role-sheets.md](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/micropolis-role-sheets.md) | The role gate, implemented: a mayor's role sheet as a game organelle under a soul |
| [federation-peer-games.md](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/federation-peer-games.md) | Candidate games, graded, including the ones not to target |
| [afterlife-soul-bridge.md](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/afterlife-soul-bridge.md) | The worked population case: draining an abandonware afterlife |
| [pet-shop-soul-surgery.md](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/pet-shop-soul-surgery.md) | The smallest demonstration: curing a sick guinea pig by editing its soul, and the object hot-patch behind it |
| [`packages/sims-io/`](https://github.com/SimHacker/MicropolisCore/tree/main/packages/sims-io) | The field-level mapping, in TypeScript: `PersonData` and neighborhood records decoded into soul files |
| [`packages/vitamoo/`](https://github.com/SimHacker/MicropolisCore/tree/main/packages/vitamoo) · [layered stack](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/vitamoo/OBLITERATOR-TYPESCRIPT.md) | Reading and writing from single resources up to whole saves, in four layers, in the browser and Node, without Python |
| [`apps/screen-angel/modules/soul-angel/`](https://github.com/SimHacker/MicropolisCore/tree/main/apps/screen-angel/modules/soul-angel) | Running code and specs: bridge SDK, game list, album, DVR, the steps of leaving a game |
| [`screen-angel/MEDIAFLOW.yml`](https://github.com/SimHacker/MicropolisCore/blob/main/apps/screen-angel/MEDIAFLOW.yml) | How events and media leave a running game: a graph that consumers pull from rather than a bus that pushes, so nothing takes control away from the player |

### One vocabulary, two repos

The two repositories name the same ideas differently. The mapping:

| This skill | MicropolisCore | Same thing? |
|---|---|---|
| Soul, mind, organelle | Soul file, `CHARACTER.yml`, `sims:` block | Yes; MicropolisCore's soul file is this model, serialized |
| Organelle (one mind per game) | Parallel incarnation | Yes |
| The crossing | The Bifrost | Yes; MicropolisCore names the transition, this skill defines the types of what crosses |
| Role gate | Role sheet · The Uplift | A role sheet is the role gate for one game |
| Hydraulics (`measure`/`drain`/`squirt`) | City-scale operation, separate from character bridges | Yes, and MicropolisCore keeps them separate on purpose |
| Prototype / instance | L0 to L3 resource layers | Related: both only add information going up, and both can be written back down |
| Customs (value depends on the world) | Provenance and permissions (`Au` in the periodic table of content) | Overlapping concerns, different emphases |

## Status

This is a design skill with running examples, not a shipped product. What exists: the model,
written down, with example characters on disk; an example world where three imported games
run together; and the bridge protocol as a specification.

What doesn't exist here is a bridge that reads your Sims saves today. That work (the SDK, the
bridges for each game, the steps of leaving a game, the phased plan) is in MicropolisCore, and
its Phase 0 is deliberately small: get one save file through end to end and back into the game
the player already owns.

Bridges are companion tools that run on the player's side and work on documented formats. The
player owns the game they run. Nothing here embeds or redistributes engine code or assets.

## Construction sets before The Sims

The idea comes from a line of construction sets. Pinball Construction Set (Bill Budge, 1983)
made a game into a document. Adventure Construction Set (Stuart Smith, 1984) made whole
adventures into data, with creatures stored as portable records rather than code. The level
editor for Raid on Bungeling Bay (Wright, 1984) turned out to be more fun than the game and
led to SimCity. The Sims (2000) was a construction set that stayed open while the game ran.
MOOLLM adds only the underlying layer: directories as the construction set, readable by
people, language models and programs.

## Part of MOOLLM

[README](../../README.md) · [skills/](../) · [INDEX.yml](../INDEX.yml) · MIT
