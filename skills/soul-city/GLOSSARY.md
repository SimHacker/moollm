# Glossary

Almost none of these words were coined here. For each term, "Known" gives what the word means
in general use, and "Here" gives what it means in this skill.

The core MOOLLM vocabulary (skill, CARD, K-line, yaml-jazz) is defined in
[PROTOCOLS.yml](../../PROTOCOLS.yml).

---

## Religion, myth, and the crossing

**Transmigration**

Known: metempsychosis, a soul passing out of one body and into another. The idea appears in
Pythagoras and the Orphics, as *saṃsāra* in Hindu and Buddhist thought, and in the *Phaedo*,
where Plato has Socrates consider it. Philip K. Dick's last completed novel, *The Transmigration
of Timothy Archer* (1982), is about the survivors of a dead bishop deciding whether he came back
in somebody else; it is narrated by his daughter-in-law, who keeps the record and never decides.
Separately, "migration" is the word database administrators use for moving data between systems.

Here: the act this skill is about, in all of those senses: a soul leaves one game and arrives in
another. We use it instead of "import/export" for anything with a name. Dick's novel describes
the part that stays hard: transmigration is a claim the living make about the dead, and no
amount of record-keeping settles it. The same problem comes up in
[fork-and-sync](SOUL-BRIDGES.md#6-identity-fork-and-sync-never-move): both incarnations are
alive, neither is the copy, and there is no test for which one is really her.

**Soul**

Known: the part of a person that animates them and persists. Religions disagree about it and
philosophers argue over it. Also a genre of music, and an adjective for depth of feeling.

Here: the continuity layer: the history, albums, and record of what happened to a being across
worlds. In practice it is the set of files that define a thing and that you can inspect and
edit: its `CHARACTER.yml`, its `README.md`, and the other files that hold its persistent state.
So the statement "everything in the multiverse has a soul" is true by definition, not by
doctrine: everything has files that you, and it, can read and change. A thing with no state of
its own inherits a soul from its surroundings, by [prototype](../prototype/) delegation up the
directory tree, and can also add a local organelle of its own (see Organelle below).

The system makes no claim in either direction. It does not say that a soul is immaterial,
immortal, or unique, and it does not say that this folder is all a soul ever was. Whether the
thing your faith means by the word is present in a character, or in you, is a question this
design doesn't need answered, and it never answers it for you. See BYOB.

**BYOB: Bring Your Own Belief**

Known: "bring your own bottle" (or beer), the convention where the host supplies the room and
the guests bring their own drinks.

Here: the standing answer to what any of this means. "We don't believe for you. We just believe
in you." The system supplies the room (files, continuity, a place for a character to persist)
and attributes souls to nothing. Belief is something a player annotates; the system never
records it. A Christian designer and an atheist designer can use the same schema without either
having to concede anything: one can hold that a soul is real and this is a modest model of it,
the other that "soul" is a good word for a folder. The code can't tell the difference and never
asks. The only thing ruled out is the software taking a position on the question.

**Psychopomp**

Known: a guide of souls between worlds: Hermes, Charon, Anubis, the valkyries, the angel of
death in many traditions. In Jung, a guide between the conscious and the unconscious.

Here: the character who meets an arrival at the border, reads both sides, translates, and takes
them to a room that suits them. It has scoped permissions that anyone can inspect, and it lives
in a directory under git like every other character. It is not a hidden agent or a tutorial
overlay.

**Liminal / liminality**

Known: from Latin *limen*, a threshold. Arnold van Gennep's *Rites of Passage* (1909) divided
any rite of passage into three phases: separation, the liminal middle, and incorporation. Victor
Turner developed the idea of the middle phase: a person in it is no longer what they were and
not yet what they will be, stripped of rank and for a while equal with everyone else in the same
condition, which Turner called *communitas*. In everyday speech: airports, waiting rooms, the
corridor between two places that matter.

Here: the condition of Soul City (the shared hub that bridged games trade through; see Soul City
below). Van Gennep's three phases map onto a bridge: `drain` (removing people from a save) is
separation, Soul City is the liminal middle, and `squirt` (adding them to a save) is
incorporation. A character in transit is between formats and between worlds. That is a real
state with its own rules, not a gap in a pipeline.

This matters for design because liminal places tend to become permanent. Caravanserais became
towns, ports became cities, waiting rooms add shops, and refugee camps become settlements with
markets, schools, and grandchildren. Any place every traveler passes through gathers regulars,
businesses, and history until it is a place in its own right. That is why Soul City has
streets, a plaza, shops and a pub instead of an import queue. Build the transit lounge expecting
it to become a destination.

**Bifrost**

Known: the burning rainbow bridge of Norse myth, joining Midgard (the human world) to Asgard.
Heimdall guards it, and it is fated to break under the riders at Ragnarök. Also the bridge in
the Marvel films.

Here: MicropolisCore's name for the machinery that moves data between a shipped game and a
richer representation. This skill defines the types of what crosses; Bifrost is the transport.

**Karma train**

Known: karma as moral causation carried between lives; a train as scheduled mass transit.

Here: not our term. It is a mechanic in *Afterlife* (LucasArts, 1996), where souls ride karma
trains to be reincarnated "if they believe in such a thing". It is cited because it shows a game
that shipped a way for souls to leave, as part of its own fiction.

## Biology, by way of Lynn Margulis

**Endosymbiosis**

Known: the accepted account of how complex cells arose. A large cell engulfed a smaller
free-living microbe and, instead of digesting it, kept it alive and used it. Mitochondria and
chloroplasts still carry their own DNA. Lynn Margulis argued for the theory through decades of
rejection; it describes evolution by merger and cooperation, not only by competition.

Here: the model for content moving between games. Each game is a cell, Soul City is the shared
cytoplasm, and content lives behind membranes and is exchanged across them. See
[CHARACTER-ENDOSYMBIOSIS.md](CHARACTER-ENDOSYMBIOSIS.md).

**Organelle**

Known: a compartment inside a cell, enclosed by a membrane, with its own specialized job. The
ones that arose by endosymbiosis also have their own genome.

Here: one game's version of a character, kept in that game's own format without converting it.
A Sims mind is an organelle: it keeps working in motives and integer-slotted traits, and nothing
forces it into a common schema. On disk an organelle is a subdirectory, so organelles can nest
without any extra mechanism.

**Membrane / selective permeability**

Known: the cell boundary controls what crosses, in which direction, and under what conditions,
through channels, pumps, and gradients.

Here: a game's import/export boundary. Which fields cross is a design decision, and stating it
explicitly is most of what a bridge specification consists of.

**Diffusion**

Known: a concentration in one compartment spreading into its neighbors, down a gradient.

Here: a trait, mood, or story event spreading into related content, such as a personality
reading that affects a whole household instead of one character.

## Chemistry

**Hydrogen** (as in "characters are the hydrogen")

Known: element 1, the lightest element and by far the most abundant in the universe. It forms
one bond and is present in most of the molecules life is built from. On its own, an ordinary
gas.

Here: a comparison for why characters are the first kind of content to make portable: they are
the most plentiful, they connect to the most other things, and everything else attaches to them.
Lots, objects, behaviors, appearances, memories, and stories are the other elements. The full
periodic table is in MicropolisCore's
[characters-as-hydrogen.md](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/characters-as-hydrogen.md).

## Borders, migration, and standing

**Refugee**

Known: in the 1951 Refugee Convention, a person outside their country who cannot return because
of a well-founded fear of persecution. In ordinary speech, someone who did not choose to leave
and has nowhere to go back to. It is a legal status that confers protection, not a synonym for
migrant.

Here: the status of most souls this skill would move: stranded in delisted games, retired
servers, undocumented formats, account-bound licenses, and closed studios. Their world became
unusable while they were in it, and the ways out were closed on purpose. The word sets the
obligation: asylum, not asset recovery.

**Asylum**

Known: protection a state grants to someone who cannot safely return. Older senses: a place of
refuge, and an institution for the mentally ill.

Here: what the destination world offers a displaced population: a place to be, with standing,
without having to accept a return ticket as the price of entry. The older sense applies
literally: Soul City is itself the place of refuge, not only the paperwork for one, and like
other camps that outlast the emergency it turns into a town (see Liminal).

**Non-refoulement**

Known: the core prohibition of refugee law: a state may not return a person to a place where
they face harm. It binds even states that grant no other rights.

Here: the design rule that a round trip is offered only where the origin game still runs and is
usable. Sending a soul back into a save that no longer loads amounts to deleting it.

**Visitor / vacationer / traveler / explorer**

Known: a journey with a return built into it. The guild journeyman who travelled for years and
came home a master; the Grand Tour that sent young aristocrats abroad to come back cultivated;
the pilgrim who brought back a scallop shell as proof of reaching Santiago; the naturalist home
from a voyage with notebooks and specimens; the exchange student; the tourist with a tan and a
camera. Homer's word for the homecoming is *nostos*, the root of "nostalgia", which originally
meant longing for the return.

Here: the common case, and the friendliest one. Most players won't want to move a character
permanently. They want to send her somewhere, have something happen, and get her back with
something new: skills, relationships, souvenirs in the inventory, photographs in the album, a
story she didn't leave with. Sims went on vacation and came home with memories and souvenirs in
2002. This is the same thing, between games that were never built to know about each other.

Two consequences follow. The bridge has to run customs in both directions, because what comes
home is the reason for the trip, and the origin world must be able to accept it. And what she
brings back converts at the same exchange rates as everything else: a skill learned abroad may
be worth nothing at home, while a memory, a souvenir object, or a friendship usually survives
the trip. A refugee needs asylum; a traveler needs a return ticket and somewhere to put the
photographs, which is what [SOUVENIRS.md](SOUVENIRS.md) covers.

**Expat / immigrant**

Known: the same act, moving to another country to live, described from two class positions. An
expat keeps citizenship, salary, and social distance and expects to be called an expat; an
immigrant is expected to naturalize. Which word a person gets depends on status, not on distance
travelled.

Here: an expat is the organelle case: a character living in one world while keeping another
game's format and currency, and never naturalizing. An immigrant gives up citizenship and takes
a seat, with what she owns valued at local prices.

**Errand**

Known: a short trip for a specific purpose, with the return assumed. Historically also a message
carried for someone else, which is where "knight-errant" comes from: a knight-errant travelled
under commission.

Here: the cheapest crossing that brings something back. A character leaves for another game,
does one bounded thing there, and returns changed. Meanwhile the world she left suspends her
instead of continuing to run her, so nothing diverges and nothing has to be merged. The
commission is the important part: she leaves with a short list of possible outcomes and comes
home with one of them. See [SOUL-BRIDGES.md § The errand](SOUL-BRIDGES.md#the-errand-a-job-in-another-game).

**Souvenir**

Known: French for "to remember", from Latin *subvenire*, to come to mind. A thing kept for what
it reminds you of: the pilgrim's scallop shell, the holiday snapshot, the ticket stub in a
shoebox. Its value is rarely in the object itself; a pebble matters because of the beach it came
from.

Here: the kind of object that can cross between any two games, and the main reason a round trip
is worth taking. It is an object with a title, a payload, a description, and metadata. It gets
through customs when skills and currency don't, because it needs nothing from the destination
except somewhere to put a picture. The album is a sequence of souvenirs. See
[SOUVENIRS.md](SOUVENIRS.md).

**Customs**

Known: the border authority that inspects luggage, charges duty, and forbids some goods
outright. The word also means a people's habits, an unrelated sense.

Here: what may cross with a traveler, and at what exchange rate. Souls are conserved; value is
not. Wealth, rank, and skill are relative to a world and are revalued at the destination's
prices, possibly to zero. See [PORTABLE-NPCS.md](PORTABLE-NPCS.md).

**Visa / seat / office**

Known: a visa is permission to enter for a stated purpose and length of time. A seat is a
position in a governing body. An office is a post whose duties belong to the post, not the
person.

Here: how a named character enters a game that has no individuals in it. The visa states the
scope: a character can enter as something as large as a mayor or as small as three minutes at a
public microphone, and every scope counts as a seat.

**Byline**

Known: the line naming who wrote a piece. In newsrooms it is negotiated and fought over, because
credit is what a reporter is paid in besides money.

Here: the smallest standing a character can hold in a world, and also the routing key. A
correspondent doesn't need a body in a game to cover it, only her name on what she files.
Because every capture carries that name, a session's events can be sorted into one story per
correspondent without anyone writing a dispatcher. The credit line works as the index.

**Factory / fondaco / kontor** (in the older, trading-post sense)

Known: before "factory" meant a place that manufactures things, it meant a compound for foreign
merchants at a port. Examples: the Thirteen Factories at Canton; the Hanseatic *kontore*, such as
the Steelyard in London and the Peterhof at Novgorod; the Venetian *fondaci*, including the
Fondaco dei Tedeschi for German traders; and Dejima, the artificial island in Nagasaki harbour
where Dutch trade was confined for two centuries. Foreign trade happened at the water's edge,
each partner in its own compound, while the host city's own life went on inland.

Here: the layout Soul City uses, for the same reason those cities used it. Each bridged game
arrives at its own port, and that game's formats, adapters, and vocabulary are kept in the
district behind it. The general services (editors, generators, albums, shops, the GUID registry,
provenance and rights) are inland. The farther a service is from the water, the more general it
is. In software this pattern is called ports and adapters; here the ports are drawn as actual
ports.

**Cargo**

Known: freight: goods moved by someone else's decision, with no standing of their own. ("Cargo
cult" is unrelated.)

Here: what souls are not, and the reason "export" is the wrong verb for anyone with a name.

## Engineering

**Hydraulics** (`measure` · `drain` · `squirt`)

Known: power and motion transmitted through a confined fluid; also the everyday vocabulary of
plumbing.

Here: population crossing as a conserved quantity, thousands at a time, because a city
simulation stores a single integer where a crowd would be. The fluid vocabulary describes the
limits of the receiving system, not the travelers. It is also the vocabulary institutions use
for displaced people (flows, waves, influx), and it is marked as such wherever it appears.

**Conservation**

Known: in physics, a quantity that a process leaves unchanged.

Here: nothing is created or destroyed at a bridge. In moral terms: nobody disappears at the
border. A crossing whose counts don't balance is one where people were lost, and the rule makes
that checkable.

**Fork / sync / merge**

Known: version control terms. A fork is a divergent copy that stays alive; syncing exchanges
changes; merging reconciles them. Neither side is "the original" in any sense the tool cares
about.

Here: the identity rule. A character crossing a border is forked, not moved: both incarnations
stay alive, shared fields sync, and each side keeps what only it can represent.

**Egg**

Known: two unrelated things, both useful here. In programming, a promise or future: an object
that stands for a result that hasn't arrived yet and is filled in later. And a coat-check
ticket: proof that something of yours is elsewhere, and the means of getting it back.

Here: the object that stands in a game where a character used to be while she is out on an
errand. It is visible and clickable and means "a call is outstanding, and this is where she
returns". It is drawn large and color-coded so that both the player and the layer watching the
game can see which eggs have news. Its menu of possible outcomes is the return type, written by
the content author in advance. That is how a result gets back into a game nobody can patch: the
result is one of the answers the game already knows how to receive.

**Save file**

Known: a game's state written to disk, in whatever format its authors chose.

Here: the border itself. Usually undocumented, written by a program that has never heard of us
and may never be updated again. This is the hard case [SOUL-BRIDGES.md](SOUL-BRIDGES.md) is
about.

**Dublin Core**

Known: the fifteen-element metadata standard from a 1995 invitational workshop in Dublin, Ohio:
title, creator, subject, description, publisher, contributor, date, type, format, identifier,
source, language, relation, coverage, rights. It was designed to be small and generic, and much
of the web's cataloguing now uses it.

Here: shared media metadata using the
[published DCMI definitions](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/).
Game coordinates, character references, and build instructions need documented
extensions. Rights, provenance, and location are distinct; do not infer
publication permission from a source citation.

**Page graph and edition**

Known: a directed graph stores nodes and links. A walk is an ordered sequence
following links and may revisit nodes; an edition fixes selected content.

Here: media pages are reusable nodes. An album, slideshow, or book selects
a bounded walk with a start, branch choices, and a length. Published editions
record the resolved page revisions. See [SOUVENIRS.md](SOUVENIRS.md#3-pages-form-a-graph-editions-select-routes).

**Generated object and placed instance**

Known: an asset definition can be referenced by multiple instances in saved
worlds; editing the definition and migrating instance state are different tasks.

Here: a build record maps source pages and a recipe to allocated game object
IDs. Rebuilds retain those IDs; intentional forks allocate new ones. Save
placement records track individual copies. See
[content generation](SOUVENIRS.md#6-use-pages-as-inputs-to-content-creation-tools).

## Games and interfaces

**Advertisement**

Known: a broadcast offer of something. In game AI specifically, the architecture of *The Sims*:
objects broadcast scored offers, and characters choose among them according to their motives.

Here: the interface between games. Objects carry their own behavior and advertise it; a world
only has to evaluate conditions and apply effects. The contract is small enough that games from
different decades can work together without knowing about each other.

**Bicameral mind**

Known: two chambers. In government, an upper and a lower house that must agree. In Julian
Jaynes's 1976 theory, an early form of mind in which one part issued instructions that the other
part heard as an outside voice.

Here: we use the picture, not Jaynes's history. One soul can run a mind inside a game and
another in the layer watching the game, and the two perceive different things. The inside mind
perceives only what the world models; the outside one sees the screen, the clock, the album and
every other game, but can't walk across a room. Neither is the real one. See
[CHARACTER-ENDOSYMBIOSIS.md § Two minds, two layers](CHARACTER-ENDOSYMBIOSIS.md#two-minds-two-layers).

**Microworld**

Known: Seymour Papert's term from the Logo tradition for a world small and consistent enough
that a learner can form real theories inside it; Marvin Minsky used the word in a related sense.
Will Wright titled his 1996 Stanford lecture *Interfacing to Microworlds*.

Here: what each bridged game is: a small, consistent world worth being a citizen of.

**Transporter problem**

Known: the Star Trek transporter, and the personal-identity puzzle it raises: if the original is
destroyed and a copy assembled elsewhere, was that travel or death? Derek Parfit's *Reasons and
Persons* works through the argument; Larry Niven's "The Theory and Practice of Teleportation"
(*Galaxy*, March 1969) works through the practical consequences instead, assuming people will
keep using it while the philosophers argue.

Here: the model this design rejects, by name. Fork and sync, never transport.

## Names that collide with something better known

**Soul City**

Known: first, a real place: the community Floyd McKissick began building in Warren County,
North Carolina, in 1969, a Black-led new town meant to offer economic independence in the rural
South. It received federal backing, then lost it, and the project was largely abandoned by the
mid-1970s. The name is also used in soul music culture and by several records and venues.

Here: the shared hub that bridged games trade through. It is a liminal space between games that
is becoming a game space itself, since a place everybody passes through stops being only a
corridor. It is unrelated to McKissick's Soul City and makes no claim on that name.

**Afterlife**

Known: the general religious concept; also many films, albums, and games.

Here: specifically *Afterlife* (LucasArts, 1996), a SimCity-style game based on Dante, in which
you zone Heaven and Hell. It is the worked example of a population gate:
[afterlife-soul-bridge.md](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/afterlife-soul-bridge.md).

**SimCity / The Sims / Micropolis**

Known: Maxis's city simulator (1989) and life simulator (2000), both trademarks of Electronic
Arts. *Micropolis* is the GPL release of the original SimCity engine, renamed because the
trademark was not licensed with the code.

Here: the names are used only to say which game is meant. No affiliation or endorsement is
implied, and no engine code or assets are redistributed.

---

## See also

- [README.md](README.md): the skill's introduction, and Wright's 1996 request
- [SOUL-MODEL.md](SOUL-MODEL.md): the model of souls that these words describe
- [SOUL-BRIDGES.md](SOUL-BRIDGES.md): the two kinds of crossing, and the migration vocabulary in use
- [CHARACTER-ENDOSYMBIOSIS.md](CHARACTER-ENDOSYMBIOSIS.md): the biology, in detail
- [PORTABLE-NPCS.md](PORTABLE-NPCS.md): advertisements, treaties, customs
