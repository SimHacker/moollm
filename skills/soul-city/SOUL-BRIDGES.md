# Soul bridges: two ways a character enters a game's save file

[PORTABLE-NPCS.md](PORTABLE-NPCS.md) covers characters moving between MOOLLM worlds, where both
ends are YAML and we define the format. This document covers the harder case: a shipped game's
save file on a disk, in its own format, written by a program that has never heard of us and may
never be updated again.

Two different kinds of crossing happen there, and designs that treat them as one usually stall:

| | Who crosses | Received as | Grain |
|---|---|---|---|
| Hydraulics | A population | A count, often in thousands | Statistical |
| The role gate | A named character | An office, a byline, a seat | Individual |

A city simulation has no individual people to receive; a life simulation has no population
count to adjust. Build only one of the two and half the games can't be bridged. Build both and
the same save file can receive either kind of arrival.

One distinction comes first. A bridge moves data; it doesn't depict another game. An object in
one game that plays a toy version of another game is a prop, and many have been built. A bridge
links the actual save files, so that state changed on one side is changed on the other. Only a
bridge can carry a character across.

## Who is crossing, and why the words matter

We call the act transmigration: in religion, a soul moving from one life or world to another,
and in databases, moving data from one system to another (a migration). The
[glossary](GLOSSARY.md#religion-myth-and-the-crossing) explains it and the other borrowed terms
used here.

We don't call it import and export. Those words belong to file conversion and to shipping:
"convert this foreign thing into my format" and "ship this crate". The first is the flattening
this design avoids, since an organelle (a part of a character kept in another game's own
format; see [CHARACTER-ENDOSYMBIOSIS.md](CHARACTER-ENDOSYMBIOSIS.md)) stays in that format.
The second treats a character as property, and property doesn't consent, doesn't arrive
anywhere and can't hold an office. Import and export stay for File menus and for plain values,
such as a number read from a save into a character ([IMPORTS-AND-EXPORTS.md](IMPORTS-AND-EXPORTS.md)).
For anyone with a name, we use the words of migration:

| Status | Left because | Keeps citizenship? | What the destination owes |
|---|---|---|---|
| Traveler, tourist, explorer | Wanted to see it | Yes; a round trip is expected | Customs both ways, a way home, and room for what she brings back |
| Expat | Chose to, comfortably | Yes; never naturalizes | Residency without assimilation |
| Immigrant | Chose to, for good | Gives it up | A place, with what she owns valued at local prices |
| Refugee, evacuee | Didn't choose to; her world became uninhabitable | Her origin can't be reached | Asylum |
| ~~Deportee, trafficked person~~ | Someone else decided | Has no standing | What to avoid. This is what "export" describes |

An expat is the organelle case: a character whose Sims mind lives on in another world, keeps its
own format and its own currency, and never converts. Whether a character is an expat or an
immigrant depends on her status, not on the act of moving, which matters when choosing what to
call her.

The traveler is the case most players want, and the one that makes this worth building for fun
as well as for rescue: send a character somewhere, let something happen, and bring her home with
something new, such as a skill, a friend, a souvenir or photographs for the album. So customs
runs in both directions, because what she brings back is the reason for the trip, and her home
world has to be able to receive it. Values still convert on the way back: a skill learned
abroad may be worth nothing at home, while a memory or a souvenir usually survives the trip.

### Most real cases are refugees

The appealing picture is a traveler with luggage. Most actual cases are displacement.

A game is delisted. A server is shut down and an account-bound license stops working. A format
is undocumented on purpose, a save is bound to hardware, a license agreement forbids taking data
out, a studio closes and its games go with it. The characters in those saves didn't choose to
leave. Their world stopped working while they were in it, and the ways out were closed by
decision, not by technical limits. Sixty thousand characters on a drive nobody can read are not
goods waiting to be shipped. They're a population that can't leave.

That is what a closed platform looks like from inside: its residents have no way out and no
standing to ask for one. Getting them out is closer to granting asylum than to logistics, and it
sets the attitude for everything else: the job is resettling people who lost their world, not
recovering assets.

Two rules follow, and they are the ethics behind rules that otherwise look like bookkeeping:

- Conservation: nobody disappears in transit. The number who leave is the number who arrive. A
  crossing where the counts don't match is one where people were lost, and this rule exists to
  make that checkable.
- Never send a character back to a world that can't hold her. A round trip only makes sense
  while the original game still runs. Pushing a refugee back into a save that no longer loads
  deletes her.

### Why the fluid words describe the receiving game, not the people

Why does half this document talk about pumping fluid by the thousand?

Because that's all the destination can see. A city simulation stores a crowd as one number, so
an arriving population comes in as a quantity, and the words that fit are flows, waves, influx,
surge and drain. Those are also the words institutions use for displaced people, and not by
coincidence: they're the words a system uses when it has no way to represent a person.

So the fluid words stay, and they're always understood to describe what the receiving game
lacks, never what the travelers are. The [role gate](#3-the-role-gate-entering-a-game-that-has-no-individuals)
is the part that gives one of them a name again. Where these words are used for comedy
(consignments, ledgers, artisanal sourcing), the joke is about supply chains, and it only works
if the design underneath treats the characters as people.

The framing is there because it changes the design: asylum, no forced return, standing, nobody
lost in transit. If it ever stops changing the design and becomes decoration, cut it.

## 1. Three operations on a save file

The whole hydraulic interface:

| Operation | What it does |
|---|---|
| `measure` | Counts the population in a save |
| `drain` | Moves population out of a save, counted |
| `squirt` | Moves population into a save, editing it so the city can house and employ them |

Population is conserved: nothing is created or destroyed by the bridge, only moved. That one
rule is what makes the operation mean moving people rather than editing a number, and it's the
rule that has to hold however the save file is edited.

A language model can work directly on an unfamiliar save, reading loosely and writing strictly
([postel](../postel/)), but what's kept is a deterministic script, the
[sister-script](../sister-script/) of the session that worked out the format. The model explores
odd formats; the script repeats the work reliably.

## 2. A squirt grows what's already there and builds nothing new

When sixty thousand people arrive in a small city, it's tempting to build them somewhere to
live. Don't.

A squirt only grows or shrinks the population of what is already built, the same change the
simulation itself would make over time, done at once. It doesn't zone new land, start new
households or add buildings. The player's plan isn't touched.

So a destination without enough room is a real limit, not an error. People who don't fit don't
get a new suburb built for them; they wait. A drain makes the same edit in the other direction:
buildings empty out as their residents leave for another world.

Keeping to that limit is what keeps the bridge understandable. A bridge that changed your map
without asking would be indistinguishable from a cheat.

## 3. The role gate: entering a game that has no individuals

A city simulation doesn't represent its citizens as people. Population is a number, so a named
character can't arrive as one of them. She arrives in a role, and these games usually have
named roles already, because the mayor and the advisors are often the only people a city
simulation ever shows. The role gate lets a character take one of those roles.

Offices aren't the only roles. A city simulation's newspaper has a whole staff: a reporter
writing about your zoning decisions, an advice columnist answering citizens' letters, a
photographer taking the pictures and making the graphs, and letters to the editor, where any
character can arrive as a name and a complaint.

A character doesn't need a home to take part in your city; a weekly column is enough. A letter
is the smallest way in: one voice and one complaint, printed and kept in the save.

### The civic roles

Between the mayor and the letters page are all the roles through which citizens take part, each
at its own scope: council members voting district by district, representatives taking a
neighborhood's complaints to city hall, the school board arguing over one building's budget,
planning commissions, zoning appeals boards, neighborhood associations, parent-teacher
associations and poll workers.

Real cities are governed at many scopes at once: by place (block, district, city), by
institution (schools, transit, parks) and by time (a term in office, a hearing, one public
comment). The role gate supports all of them. A character can arrive as a mayor or for three
minutes at the microphone during public comment.

Roles are conserved too: a city has one mayor, so bringing in a new one means the old one has to
go somewhere. And roles can leave: move a mayor into a life simulation and the voice that spent
forty years saying "Mayor, the citizens demand a stadium" now has to sleep, eat and pay for a
bathroom.

### A role that needs no bridge

Both crossings so far need the game's cooperation: one needs a population number it will let us
change, the other an office it already represents. A third kind of role needs neither, and it
works with the most games.

Some jobs consist entirely of watching and reporting. A reporter needs a view of the screen and a
clock. Family albums are built the same way ([SOUVENIRS.md](SOUVENIRS.md)), so any job made of
capturing pictures, writing captions and telling a story can be done in a game that has no bridge,
no documented save format and no idea anyone is there. The reporter is assigned to the game
rather than entering it. She watches it play, captures what matters to her, and files her story.
Nothing in the game changes, so nothing in the game has to allow it.

Several can work at once, and that's useful, not just a question of scale. Five photographers at
a wedding bring back five different weddings: one photographed the children, one the food, one
the two relatives who weren't speaking. A game session with four reporters on it produces a
sports page, a gossip column, obituaries and an architecture critic's review from the same
footage. Each picture carries a byline, so the stream sorts itself: events credited to one
reporter become that reporter's story, album or column, in her voice and on her subject. MOOLLM
already has a set of photographers with their own styles, in
[`skills/visualizer/photographers/`](../visualizer/photographers/INDEX.yml).

Where a bridge exists, it gives her better facts; she doesn't need it to be there. Without a
bridge she has pixels and a time: something burned down at 14:02. With one she has names,
relationships and causes: the fire destroyed the house two Sims had just moved into, and one of
them was the other's ex. The job is the same; the reporting is better because the facts are.

The reporter can also exist twice. A photographer can be a character inside the game, a Sim
with her own behaviour, walking over to what's worth photographing, while the same soul runs a
mind outside the game, watching the screen and writing. The character in the game takes the
picture; the mind outside knows what it's a picture of, and what it will mean three weeks
later. They are two organelles of one soul, connected by the stream of credited events
([CHARACTER-ENDOSYMBIOSIS.md, Two minds, two layers](CHARACTER-ENDOSYMBIOSIS.md#two-minds-two-layers)).

One rule applies to all of it: a role offers help and never takes the work away from the player.
Anything a reporter can draft, the player can write instead, edit afterwards or write from
scratch with the same tools, and nothing is published just because a model decided it should be.
The reporter works for the player, who decides what's published. This answers the argument
between Pattie Maes and Ben Shneiderman over agents and direct manipulation in favour of both
([INTERFACE-TO-AGENCY.md](../../designs/INTERFACE-TO-AGENCY.md),
[AXES-NOT-CAMPS.md](../../designs/AXES-NOT-CAMPS.md)).

### The errand: a job in another game

One more kind of crossing is the simplest one that brings something back. A character leaves,
does something in another game and comes back changed, while the world she left holds her place
instead of continuing to run her. We call it an errand.

Pausing her is what keeps it simple. Fork and sync (section 6) keeps both copies running and
reconciles them, which is right when both worlds keep playing. An errand doesn't need that: the
home game stops running her and shows a placeholder in her place, an object that means she's out
and this is where she'll come back. Nothing changes in two places, so nothing has to be merged,
and the hardest question fork and sync has to answer never comes up, because only one copy runs
at a time.

The other thing that keeps it simple is that the possible results are few and listed in advance.
The home game doesn't need to understand the other game; it only lists what could come back: a
good day, an ordinary day, a bad day, fired. The other game produces one of those. Anything the
home game can't express, it can't receive. That sounds like a limit, but it's what makes the
exchange work: two games that share no format, engine or decade agree on a list of four
outcomes, and that's enough to carry a life event from one to the other.

So the other game can be anything. A day at the office can be played as a dungeon crawl, or as a
1983 arcade game running in an emulator, which is an organelle still running its own old code
([CHARACTER-ENDOSYMBIOSIS.md](CHARACTER-ENDOSYMBIOSIS.md)). A mapping layer turns the result into
meaning: what the player did is a score, and what it means for her is written by the designer.

The Sims has a gap of exactly this shape. The carpool arrives, the Sim is gone for six hours,
and she comes back with a promotion nobody saw her earn. Every life simulation has that gap,
because building the workplace would mean building a second game. Borrowing one doesn't. It's
worked out in MicropolisCore, in
[`OUT-OF-GAME-JOBS.yml`](https://github.com/SimHacker/MicropolisCore/blob/main/apps/screen-angel/modules/soul-angel/OUT-OF-GAME-JOBS.yml),
with the request and the reply carried by an
[optical channel](https://github.com/SimHacker/MicropolisCore/blob/main/apps/screen-angel/OPTICAL-CHANNEL.yml)
that needs nothing from the game but a picture on the screen and a menu.

One rule holds errands to the same standard as every other crossing: nobody is left in the
placeholder. An errand that never finishes times out with the most ordinary result and gives her
back. Conservation applies to one character on an errand just as it does to a thousand moved at
once: the world she left has to be able to account for her.

And every step can be done either by hand or automatically. The placeholder, its menu, the
dialogs and the request itself are all ordinary game interface, so a person can do the whole
round trip by hand, an automated layer can do it unattended, and the same content serves both. A
player can decide at each step, let a named default apply after a countdown, or approve the whole
trip in advance, and can change that setting while a character is still away. Nothing can only be
done automatically, so nothing breaks when the automation isn't there, and because the manual
path is the same path, it's never the untested one. This is the earlier rule about who does the
creative work, extended to every mechanical step.

## 4. One protocol for two kinds of participant

The role gate is worth building carefully because it isn't only for characters from other
games.

Constructionist learning uses the same interfaces, schemas and data. A character arriving in a
city simulation as mayor and a ten-year-old taking the mayor's seat in a shared classroom city
use the same role schema and the same kind of place in the save file. The newspaper staff is
one interface with two kinds of users: characters from other games get bylines, and so do
fourth-graders.

> The test: a good bridge schema is one where you can't tell from the interface whether the new
> police chief is a character from another game or a nine-year-old.

The game treats both as citizens. Consent and safety are handled where people enter, by deciding
who may take a role, never inside the bridge itself.

Build the role gate once and it serves both purposes: moving characters between games, and
letting people take part in a shared game. Will Wright's 1996 wish, data moving between games,
turns out to need the same machinery as children working together inside games.

> "I want the games to actually be able to have persistent data that can move from one game
> to another, or have a large data set that I can reuse in different ways."
>
> Will Wright, *Interfacing to Microworlds*, Stanford, 26 April 1996
> ([full lecture notes](../../designs/sims/sims-will-wright-microworlds-1996.md))

## 5. Customs applies to crowds too

What [PORTABLE-NPCS.md section 6](PORTABLE-NPCS.md#6-customs-the-trolls-luggage) says about one
traveler's luggage applies to a crowd, with one addition: the number of people is conserved,
but their value isn't. The count that leaves is the count that arrives. What they were worth
(wealth, status, skills, standing) depends on the world, and is revalued at the destination's
prices, possibly to nothing.

Where they came from always travels with them. A population drained from one game keeps its
origin, which is what makes an arriving crowd part of the story rather than a bigger number.

## 6. Identity: fork and sync, never move

A bridge has to answer a question that talk of pumping and flows hides: when a character exists
in two games at once, which one is her?

| Model | What happens | Identity |
|---|---|---|
| Transporter | The original is destroyed and a copy rebuilt | Unclear which is real |
| Fork and sync | Both stay alive, and data flows both ways | Two incarnations, merged the way git merges branches; neither is "the copy" |

Fork, never move. Fields both sides share stay in sync; each side keeps what only it can
represent. A Sims save's array of numeric needs stays on the Sims side; a mind written in full
language, with knowledge of itself, stays on the model's side; the overlap is what the bridge
handles. This is the same prototype and instance rule as
[PORTABLE-NPCS.md section 2](PORTABLE-NPCS.md#2-the-character-carries-the-game-instanced-pattern-snorax),
applied between file formats instead of between rooms, and it's why a character can gain
information as she moves to a richer representation without losing any, while still being
written back to something the original game will load.

It follows that the order of steps matters, and this is the ethical core of the feature: the
character is saved before the ending is played. A player who wants to give a character a final,
irreversible ending in the original game can do so, because the copy that survives was saved
first.

## 7. Arrival: someone should be there

A character who arrives in a new world with nobody to meet her is just imported data. A
character who is met when she arrives is a character.

The psychopomp (from the Greek for a guide of souls) is an ordinary character with limited
permissions that anyone can inspect, a directory in git like every other character. It can read
both games, translate between them, take the arriving character to a suitable room, and tell her
what she can't see yet. It isn't a tutorial overlay, an assistant panel or a hidden agent with
special powers.

For a character whose whole life so far was a few numeric needs and speech nobody could
understand, the first minutes in the new world are her whole experience of the bridge. Design
them as a scene in the story, not as a progress bar.

## 8. How bridges behave

Bridges are tools that run on the player's side and work on documented file formats, the way
game modding communities have worked for decades. The player owns the game they run. A bridge
never links to, embeds or redistributes a game's code or assets, and never needs to defeat a
protection measure to work.

## Where this is implemented, and under what other names

This document defines the protocol and what crosses. The machinery, the story and the work for
each game are in documents that use their own names for the same ideas:

| This document | Named elsewhere | Where |
|---|---|---|
| The crossing, and a character waking up on the other side | The Bifrost; [The Uplift](THE-UPLIFT.md) | [moollm-microworld-os.md](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/moollm-microworld-os.md), [roadmap phase 0](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/soul-city-uplift-roadmap.md) |
| Field-by-field mapping for one game | `PersonData` to and from a soul file, in TypeScript | [`packages/sims-io/`](https://github.com/SimHacker/MicropolisCore/tree/main/packages/sims-io) |
| Richer going up, still loadable going down | Resource layers L0 to L4 | [`packages/vitamoo/`](https://github.com/SimHacker/MicropolisCore/tree/main/packages/vitamoo), [the layered stack](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/vitamoo/OBLITERATOR-TYPESCRIPT.md) |
| Editing one character as the whole demonstration | The Pet Shop: one sick guinea pig | [pet-shop-soul-surgery.md](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/pet-shop-soul-surgery.md) |
| The role gate for one city simulation | Role sheets: a role sheet is an organelle of a soul | [micropolis-role-sheets.md](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/micropolis-role-sheets.md) |
| The bridge SDK, the list of games, the steps of leaving a game | SoulAngel modules | [`soul-angel/`](https://github.com/SimHacker/MicropolisCore/tree/main/apps/screen-angel/modules/soul-angel) |
| Which games get bridges, and which shouldn't | Grading peer games | [federation-peer-games.md](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/federation-peer-games.md) |
| A worked example of moving a population | Draining an abandonware afterlife | [afterlife-soul-bridge.md](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/afterlife-soul-bridge.md) |

## See also

- [README.md](README.md): the skill's front page, and the 1996 lecture this comes from
- [SOUL-MODEL.md](SOUL-MODEL.md): souls, minds, organelles and personas
- [PORTABLE-NPCS.md](PORTABLE-NPCS.md): advertisements, prototypes and instances, treaties, customs
- [sims-will-wright-microworlds-1996.md](../../designs/sims/sims-will-wright-microworlds-1996.md): the case for data portability, from the source
- [DIGITAL-TOPOLOGY-REPLY.md](../../designs/DIGITAL-TOPOLOGY-REPLY.md): who controls a save file, and why bridges only read files players already have
- [skills/micropolis/](../micropolis/), [skills/incarnation/](../incarnation/), [skills/sister-script/](../sister-script/)
