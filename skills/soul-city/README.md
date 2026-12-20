# Soul City

A model for **beings that outlive the games they were made in**, and a protocol for moving
them across save-file borders.

This is one skill inside [MOOLLM](../../README.md), where a directory *is* the thing it
describes: a character is a folder of YAML and Markdown, legible to a person, an LLM, and a
program at the same time. There is nothing to install in order to read any of it — the
documents and the worked examples below are the design, and they are all on disk.

**Start with the story.** [The Uplift](THE-UPLIFT.md) follows one lonely Sim, saved on a USB stick
in 2001, who wakes up in Soul City twenty-five years later, makes a family, and goes home to The
Sims changed, carrying an album of both lives. It is the whole idea in one page, and each step
names the code that does it.

## It starts with a question from the audience in 1996

On 26 April 1996, Will Wright gave a lecture to Terry Winograd's user interface class at
Stanford. Near the end, a student asked what he was working on now.

> **Will Wright:** *"Oh, God..."*

What he said next, before anything else, was this:

> *"Okay, well one thing we're working on, is a — we've been kind of interested in our
> company for a long time about the idea of data portability."*
>
> *"Really, let me back up just a little bit here, and this might be a little bit more of an
> answer than you were looking for, but…"*

The backing up took a while. Most of the industry, he said, runs on the **movie model**: spend
a lot on one title, launch it, it lives or dies, then do the next one — and the only genre
that reliably outperforms is sequels. What Maxis was trying to build instead was a **hobby
model**:

> *"It's like a train set. You build this train set, and some people get into the building the
> hills, and the cliffs, and the mountains, and the trees, really detailed. They could care
> less about the train. Other people get into the village, or the track switching, and the
> scheduling. Everybody can kind of come into that, take their particular slant on it, their
> interest, and focus in that area in great detail."*

Then he closed the loop back to where he started:

> *"I'd like to see the game industry kind of evolve that way, and part of that is I want the
> games to actually be able to have persistent data that can move from one game to another,
> or have a large data set that I can reuse in different ways."*
>
> *"Let me show you something real quick here which is kind of along those lines."*

And he demoed an unreleased prototype called Dollhouse — four years before The Sims shipped —
by loading a city he had built in SimCity and zooming down into it:

> *"I could take a city that I built in SimCity and now I can come live in it."*

He closed on what the thing was actually for:

> *"More of the hobbyist kind of a thing, distributed environment, with **objects that can
> move from one game to another**."*

The demo was not a preview that happened to follow a business digression. It was the evidence
for the claim. Full lecture notes, with the rest of the talk:
[sims-will-wright-microworlds-1996.md](../../designs/sims/sims-will-wright-microworlds-1996.md)
· [video](https://www.youtube.com/watch?v=nsxoZXaYJSk) ·
[Stanford Archive](https://searchworks.stanford.edu/view/yj113jt5999). (Don Hopkins was in
that room, took the notes, and worked with Wright on The Sims at Maxis from 1997 to 2000.)

Thirty years later the ask is still mostly open, and the industry drifted the other way:
save formats got more opaque, characters got less exportable, and games get delisted with
everything in them. **This skill is an attempt at the thing he asked for.**

## Characters first — they're the hydrogen

The substrate has many kinds of content: lots, objects, behaviors, appearances, memories,
stories, sounds. **Characters are the hydrogen** — the lightest and most abundant atom, the
one with the highest valence, the one everything else binds to. A household is a molecule of
characters plus a lot plus objects plus memories. Hydrogen alone is just a gas; the
interesting matter is the bond structure. (The full periodic table:
[characters-as-hydrogen.md](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/characters-as-hydrogen.md).)

So souls go first. Not because they're easiest — because a character is the thing a player
actually grieves when a game shuts down, and because once a character is portable, every
other atom has something to bind to. Get objects moving first and you have a furniture
exchange. Get characters moving first and you have a person with a history who can walk into
a game that has never heard of her.

Here is one, live on disk at [`examples/characters/robin/`](examples/characters/robin/):

| Path within `robin/` | Role |
|---|---|
| `CHARACTER.yml` | Body on the map: location, inventory, relationships |
| `personas/worn` → `courier/` | Costume: satchel, route patter, delivery voice |
| `soul/` | Continuity: history and albums |
| `soul/minds/navigator/` | Knows the map; fronts while riding |
| `soul/minds/archivist/` | Keeps the albums; fronts at day's end |
| `soul/minds/sims-self/` | Organelle: Robin's Sims traits and album, in Sims format |

One body, one worn costume, one soul, three minds — two homegrown agencies plus one that
carries a whole other game's version of Robin **in that game's own format, unflattened**.
Every cardinality is adjustable and the model has no opinion about which you should pick.
Zero souls is a parked body; zero minds is a prop; many minds is how plenty of people already
describe their own thinking.

## Read in this order

| Document | Question it answers |
|---|---|
| [SOUL-MODEL.md](SOUL-MODEL.md) | How are beings layered, and where is plurality allowed? |
| [CHARACTER-ENDOSYMBIOSIS.md](CHARACTER-ENDOSYMBIOSIS.md) | Why is a game an organelle, and what does a membrane charge to let something through? |
| [PORTABLE-NPCS.md](PORTABLE-NPCS.md) | How do characters — and the games they embody — travel between worlds? |
| [SOUL-BRIDGES.md](SOUL-BRIDGES.md) | How does anything cross into a *shipped* game's save file? |
| [SOUVENIRS.md](SOUVENIRS.md) | What can a traveler carry, and what crosses between *any* two games? |
| [IMPORTS-AND-EXPORTS.md](IMPORTS-AND-EXPORTS.md) | How does a value in a save (a household's funds, a trait) become part of a character, and stay in step? |
| [THE-UPLIFT.md](THE-UPLIFT.md) | What does one whole crossing look like, Sims save to Soul City and home again, and which module does each step? |
| [GLOSSARY.md](GLOSSARY.md) | What did each of these words already mean, before we borrowed it? |
| [`examples/characters/robin/`](examples/characters/robin/) | What does one of these beings look like on disk? |
| [`examples/adventure-4/maze/`](../../examples/adventure-4/maze/) | What does cross-game interop look like when it actually runs? |
| [GLANCE.yml](GLANCE.yml) · [CARD.yml](CARD.yml) · [SKILL.md](SKILL.md) | Machine-facing summary, interface, protocol |

## Five ideas doing the work

**A mind can be an organelle.** Keep one mind per game you project into. Your Sims-mind
thinks in motives and relationships; your mayor-mind thinks in zones and budgets. Neither
gets flattened into the other, and neither has to win. Bridges carry only what's shared.
This is what makes cross-game identity tractable instead of lossy.

**Characters decide what to do next by advertisement.** The mechanism is the one The Sims
proved at scale: objects carry their own behavior and broadcast personally scored offers, and
characters are markets sampling those offers against their motives. That is also what makes a
stranger usable — drop a character into a world it has never seen and it can act immediately,
because the local objects say what they offer and it scores those offers itself. Nobody writes
glue. A world's only obligation is to evaluate conditions and honor effects, a contract small
enough that a 1973 wumpus, a 1980 grue, and a 1977 vending machine share one maze without
knowing about each other — which they do, in
[`examples/adventure-4/maze/`](../../examples/adventure-4/maze/), including a crossover nobody
wrote: a Wumpus hazard teleported an adventurer into a Zork monster's jaws, because the plugins
composed it.

**Whether a character can arrive as a person depends on the game.** The Sims stores a record
for every individual, so a named character can arrive as an actual Sim in a household, with
their own traits and relationships. SimCity stores a population number, and there is nobody in
there to be — so the only thing that can move is a count: this many people left that game, this
many arrived here, and the receiving city grows the neighborhoods it already has instead of
inventing new ones. Both cases are worked out in [SOUL-BRIDGES.md](SOUL-BRIDGES.md).

**A character can hold a job in a game that has no people in it.** SimCity has no bodies to
give anyone, but it does have work that changes the city: mayor, city planner, the advice
columnist whose column runs in the paper. The game tracks what the job does without ever
tracking the person doing it, so a named character gets to matter there without the game needing
to know they exist. How much they can touch is decided when they take the job. Build this
properly and nothing in the code can tell whether the new police chief is a character from
another game or a nine-year-old in a classroom sharing the city. Moving characters between games
and letting real people into them turn out to be the same piece of engineering.

Screenshots and captions let us work with games without parsing their saves or
modifying their code, where capture is available and permitted. Users can also
create pages from scratch. [Dublin Core](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/)
provides shared metadata; game adapters can preserve additional information.

Pages form a graph, like scenes in StoryMaker. A family album, slideshow, or
coffee-table book is an ordered route through it, beginning at a chosen page
and continuing for a chosen length. Content tools can use that route to build
a book, slide projector, or jukebox. The proposed update records retain source
page references and the generated object's game ID, so editing the collection
can update the same object later. See [SOUVENIRS.md](SOUVENIRS.md) for the
graph, metadata, generation, and save-placement design. These are plans, not
a claim that every adapter or generator is implemented.

## Fork and sync, never transport

One rule decides whether any of this is ethical or merely clever.

| Model | What happens | Identity status |
|---|---|---|
| Transporter | Destroy the original, reconstruct a copy | Crisis: which one is real? |
| **Fork and sync** | Both alive, data flows both ways | Parallel incarnations, git merge semantics, neither is "the copy" |

A character crossing into another game is **forked, not moved**. The shared fields sync; each
side keeps what only it understands — a Sims-side `person_data` array of integer-slotted
motives stays Sims-side, a full-language mind stays on the MOOLLM side, and the overlap is
the bridge's whole business. Nothing has to be destroyed for something to arrive.

The corollary is an ordering constraint that reads like plumbing and is actually ethics: **the
soul is saved before the ending is played.** A player who wants to author a final, irreversible
ending in the original game can do that — precisely because the copy that survives was already
safe. Order of operations is the entire feature.

And someone should be there when a character wakes up on the other side. The **psychopomp** is
a normal character with scoped permissions, living in a directory under git — able to read
both ends, translate, and narrate what just happened. Not a tutorial overlay, not an assistant
pane, no hidden agent. The first face a newly uplifted character meets is a character.

## Travelers, not cargo

The act is **transmigration**: what theology calls a soul moving between worlds, and what
databases call a migration. Both meanings come free. What it isn't is import and export — that
pair belongs to file conversion (*flatten this into my schema*, the exact thing an organelle
refuses) and to freight (*ship this crate*, which makes a character into property).

The distinction is not decoration, because the romantic version of this work is a traveler with
luggage and **the actual corpus is displacement.** A game gets delisted. A server retires and an
account-bound license stops resolving. A format is undocumented on purpose, a save is bound to
hardware, an EULA forbids extraction, a studio closes and takes its worlds along. Those souls
didn't book a trip. Their world became uninhabitable while they were in it, and the exits were
*designed* shut — policy, not a technical limit. That is what a walled garden looks like from
inside: an enclosure whose residents have no exit and no standing to ask for one.

So the statuses are the ones borders actually use, and each one owes something different. A
**traveler** gets customs in both directions and a way home — the case most players actually
want, where you send a character somewhere, something happens, and she comes back *enriched* with
a skill, a friendship, a souvenir, photographs for the album. An **expat** gets residency without
having to naturalize (the organelle case exactly — resident here, still thinking in the old
format). An **immigrant** gives up the old citizenship and takes a place in the new game on its terms. A
**refugee** gets asylum. Two rules follow, and
they are the moral content of what otherwise look like bookkeeping constraints:

- **Nobody disappears in transit.** If a thousand leave one game, a thousand arrive in the
  other. When the numbers don't match, people were lost, and the count is how you catch it.
- **Never send a character back to a world that can't run anymore.** Round trips work only while
  the game they came from still opens.

A game that only counts its population can take in a thousand arrivals and name none of them.
Giving one of them a job is how that person gets a name back.

Every borrowed term, with the meaning it already had before we borrowed it:
[GLOSSARY.md](GLOSSARY.md).

## On the word "soul"

Operationally it means the inspectable, editable artifact that defines a thing — its
`CHARACTER.yml`, its history, the files that are its persistent state. Which makes *"everything
in the multiverse has a soul"* true **by definition rather than by doctrine**: everything has
files you (and it) can read and change. Nothing is soulless; a thing with no state of its own
inherits one from its environment.

Past that, the system claims nothing in either direction. **BYOB — Bring Your Own Belief. We
don't believe for you. We just believe in you.** Belief is a player annotation, never
system-side, so a Christian designer and an atheist one can share the identical schema without
either conceding a thing: one may hold that souls are real and this a humble model of one, the
other that "soul" is a well-chosen word for a folder. The code cannot tell the difference and
never asks. What's ruled out is the software claiming the question for itself.

## Why the waiting room has shops in it

Soul City is a **place** — streets, rooms, a plaza, shops, a pub — and not an import queue.
That's a deliberate consequence of what it is between games.

Van Gennep split any passage into three phases: separation, a liminal middle, incorporation.
That is exactly the bridge — `drain` is separation, Soul City is the liminal middle, `squirt` is
incorporation — and a character in transit is genuinely *betwixt and between*, no longer what
she was and not yet what she will be. Turner's word for what strangers share in that condition
is *communitas*, and a hub full of arrivals from incompatible games is nothing if not that.

But **liminal spaces don't stay liminal.** Caravanserais became towns, ports became cities,
waiting rooms grow shops, and camps raised for an emergency end up with markets, schools, and
grandchildren. Any place every traveler passes through accumulates regulars, businesses, and
history until it is somewhere in its own right. So Soul City is built as a destination on
purpose: the transit lounge is going to become a game space, and it may as well be a good one.

### The shape the bridges force

What grows there is a **marketplace**: services, tools, editors, generators, shops, sharing.
User-created content is authored on the *Soul City side* of the bridge, never inside the games —
a 1996 DOS binary cannot host a modern editor, but it can accept a file. So the tools live in
the hub and compile down to each destination's format.

Bridges leave from edges, and this hub bridges to many games at once, which pushes it into the
shape of an **island** — a continent, if enough games arrive. Each game's bridge lands at its own
port, and what accretes behind that port is that game's particular business: its formats, its
adapters, its jargon, its quirks. Walk inland and things get more universal. **Distance from the
water is generality.**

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

That gradient is the discipline software already calls **ports and adapters** — translation at
the boundary, domain logic in the core — except here the ports are literally ports. It is also
how trading cities actually arranged themselves: Dejima, the Thirteen Factories at Canton, the
Hanseatic *kontore*, the Venetian *fondaci*. Each foreign partner got its own compound at the
waterfront while the host city's own life carried on inland
([glossary](GLOSSARY.md#borders-migration-and-standing)).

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

**Elsewhere in MOOLLM** — the object system this rests on, and the characters that prove it
works:

| Document | What it holds |
|---|---|
| [DIGITAL-TOPOLOGY-REPLY.md](../../designs/DIGITAL-TOPOLOGY-REPLY.md) | Why souls live in files and git: a reply to Orion Reed on enclosure, and what happened to Will's 1996 data portability at Maxis and EA |
| [object-system/](../../designs/object-system/) | Self-style prototypes over the filesystem, with the LLM as universal resolver — the machinery underneath every soul file here |
| [LATENT-SPACE-INHERITANCE.md](../../designs/object-system/LATENT-SPACE-INHERITANCE.md) | Inheriting from *names* as well as files: "Zork troll" is an ancestor you can delegate to |
| [ENDOSYMBIOSIS.md](../../designs/object-system/ENDOSYMBIOSIS.md) | Where "organelle" comes from, with the live specimens listed |
| [`characters/fictional/troll/`](../../examples/adventure-4/characters/fictional/troll/) | **Two-Toll the Troll** — one soul, two minds, two heads: the same gatekeeper working the 1977 Adventure bridge and the 1980 Zork room, each mind an organelle in that game's own terms |
| [`characters/fictional/wumpus-snorax/`](../../examples/adventure-4/characters/fictional/wumpus-snorax/) | **Snorax** — a character who *is* a game: the rules, the dodecahedron, and his own 1973 BASIC source in four editions live inside him |
| [`characters/fictional/grue/`](../../examples/adventure-4/characters/fictional/grue/) | **The Grue** — the countdown and the fear of light live in the monster, so the darkness rule travels with it into other people's worlds |
| [sims-design-index.md](../../designs/sims/sims-design-index.md) | The Sims architecture as MOOLLM inherited it: [objects](../../designs/sims/sims-object-model.md), [portable objects](../../designs/sims/sims-portable-objects.md), [SimAntics](../../designs/sims/sims-simantics-vm.md), [motives](../../designs/sims/sims-personality-motives.md) |

**In [MicropolisCore](https://github.com/SimHacker/MicropolisCore)** — the design and
implementation this skill is the substrate for:

| Document | What it holds |
|---|---|
| [soul-city.md](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/soul-city.md) | The product: Micropolis and The Sims under one umbrella, two-resolution world, zone binding, scope and trademark discipline |
| [characters-as-hydrogen.md](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/characters-as-hydrogen.md) | Why characters go first, and the rest of the periodic table |
| [soul-city-uplift-roadmap.md](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/soul-city-uplift-roadmap.md) | Phases 0–5: one save end-to-end, then album server, two-resolution coupling, federation |
| [moollm-microworld-os.md](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/moollm-microworld-os.md) | The agent layer; the Bifrost as a sync protocol between substrates of different resolution |
| [micropolis-role-sheets.md](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/micropolis-role-sheets.md) | The role gate, implemented: a mayor's role sheet as a game organelle under a soul |
| [federation-peer-games.md](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/federation-peer-games.md) | Candidate games, graded honestly, including the anti-targets |
| [afterlife-soul-bridge.md](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/afterlife-soul-bridge.md) | The worked hydraulics case: draining an abandonware afterlife |
| [pet-shop-soul-surgery.md](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/pet-shop-soul-surgery.md) | The smallest honest demo: curing a sick guinea pig by editing its soul, and the object hot-patch behind it |
| [`packages/sims-io/`](https://github.com/SimHacker/MicropolisCore/tree/main/packages/sims-io) | The field-level mapping, in TypeScript: `PersonData` and neighborhood records decoded into soul files |
| [`packages/vitamoo/`](https://github.com/SimHacker/MicropolisCore/tree/main/packages/vitamoo) · [layered stack](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/vitamoo/OBLITERATOR-TYPESCRIPT.md) | Resource I/O through save domain in four layers, browser and Node, no Python |
| [`apps/screen-angel/modules/soul-angel/`](https://github.com/SimHacker/MicropolisCore/tree/main/apps/screen-angel/modules/soul-angel) | Running code and specs: bridge SDK, game roster, album, DVR, emigration ritual |
| [`screen-angel/MEDIAFLOW.yml`](https://github.com/SimHacker/MicropolisCore/blob/main/apps/screen-angel/MEDIAFLOW.yml) | How events and media leave a running game — pull-based graph rather than a push bus, so nothing hijacks the player |

### One vocabulary, two repos

The same idea is named differently on each side of the fence. The mapping, so nobody has to
guess:

| This skill | MicropolisCore | Same thing? |
|---|---|---|
| Soul, mind, organelle | Soul file, `CHARACTER.yml`, `sims:` block | Yes — MC's soul file is this model, serialized |
| Organelle (one mind per game) | Parallel incarnation | Yes |
| The crossing | **The Bifrost** | Yes — MC names the transition; this skill types the cargo |
| Role gate | Role sheet · The Uplift | Role sheet is the role gate for one game |
| Hydraulics (`measure`/`drain`/`squirt`) | City-scale primitive, distinct from character bridges | Yes, and MC keeps them separate on purpose |
| Prototype / instance | L0–L3 resource layers | Related: both are monotonic-up, round-trippable-down |
| Customs (value is world-relative) | Provenance and permissions (`Au` in the periodic table) | Overlapping concerns, different emphases |

## Status, honestly

This is a **design skill plus running examples**, not a shipped product. What exists: the
ontology, written down, with worked characters live on disk; a walkable example world where
three imported games interoperate; the bridge protocol as a specification.

What does not exist here: a bridge that reads your Sims saves today. The build — SDK,
per-game bridges, the emigration ritual, the phased plan — is in MicropolisCore, and its
Phase 0 is deliberately small: get **one** save file end to end and back into the game the
player already owns.

Bridges are user-side companion tools operating on documented formats. The player owns the
runtime. Nothing here embeds or redistributes engine code or assets.

## The lineage Wright was standing in

Construction sets all the way down: **Pinball Construction Set** (Bill Budge, 1983) made the
game a document; **Adventure Construction Set** (Stuart Smith, 1984) made whole adventures
into data, with creatures as portable *records* rather than code; the level editor for **Raid
on Bungeling Bay** (Wright, 1984) turned out to be more fun than the game and became SimCity;
**The Sims** (2000) was the construction set that stayed open at runtime. MOOLLM's
contribution is only the substrate: directories as the construction set, legible to humans,
LLMs, and machines at once.

## Part of MOOLLM

[README](../../README.md) · [skills/](../) · [INDEX.yml](../INDEX.yml) · MIT
