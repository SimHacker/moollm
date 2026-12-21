# Soul Model

How characters are layered in Soul City: the full stack, how the parts fit together, and where
there can be more than one of something.

Written for readers new to the model. Skills live under `skills/<name>/`; this page shows how
they fit together.

About the word "soul": it's used here in its everyday sense, the continuity that makes a
character someone, the part that persists and that minds live in. No position is taken on
religion, on whether souls are real, or on whether an AI, robot or game character really has
one, in the same way programmers say "daemon" without any theology. You bring your own
beliefs; the model gives you structures to build with.

## One character

Before the tables, a concrete example. Robin is a courier, invented for this page and stored on
disk at [examples/characters/robin/](examples/characters/robin/) if you'd rather look at the
real files:

| Path within `robin/` | Role |
|---|---|
| `CHARACTER.yml` | Body on the map: location, inventory, relationships |
| `personas/worn` → `courier/` | Costume: satchel, route patter, delivery voice |
| `soul/` | Continuity: history and albums |
| `soul/minds/navigator/` | Knows the map; fronts while riding |
| `soul/minds/archivist/` | Keeps the albums; fronts at day's end |
| `soul/minds/sims-self/` | Organelle: Robin's Sims traits and album, in Sims format |

That is one body, one costume currently worn, one soul and three minds. A mind "fronts" when
it is the one currently in control. Two of the minds were made here, and the third holds
another game's whole version of Robin. Every number in that tree can be changed, and the rest
of this page covers which numbers can change and what each arrangement means.

## The stack

The default layering, from the outside in (map, then wearer, then continuity, then the minds):

```mermaid
flowchart TD
    place["Soul City, room, or vehicle"]
    character["Character: body moving on the map"]
    state["Changing location, inventory, hands, home, relationships"]
    personas["Personas: costumes; usually one current"]
    accessories["Accessory trees: parrot, fleas, etc."]
    soul["Soul: continuity and history; usually one"]
    minds["Resident minds: zero, one, or many"]
    nested["Optional sub-minds, organelles, stubs, nested containers"]
    character -->|Walks or rides in| place
    character --- state
    character -->|Wears| personas
    personas -->|Transclude| accessories
    character --- soul
    soul --> minds
    minds --> nested
```

A character can wear zero or more personas over time. In stories that allow it, a soul can move
between bodies.

| Term | Role | Skill |
|------|------|--------|
| Soul City | A place in between games: rooms, roads, shops, tools, objects, vehicles, parties | [soul-city](../soul-city/) |
| Room | A location on the map; its atmosphere is inherited by the rooms inside it | [room](../room/) |
| Character | The body that walks: location, inventory, relationships; hosts one or more souls | [character](../character/) |
| Persona | A costume the character wears: look, voice, role; may bring accessory trees | [persona](../persona/) |
| Inventory / object | What the body carries; an object may also coordinate several characters (hot tub, maze) | [inventory](../inventory/), [object](../object/) |
| Vehicle | A movable thing with seats that characters embark on; can pair with a multi-person persona ([pantomime horse](images/pantomime-horse.md)) | [vehicle](../vehicle/) |
| Soul | The continuity inhabiting a character: history and `minds[]`; travels with the character or moves to another | [soul](../soul/) |
| Mind | A resident agency under or beside a soul: well, cup, organelle, stub, zombie and others (defined below) | [mind](../mind/) |
| Party | Several characters or souls traveling together | [party](../party/) |

A persona is not a mind. The costume changes how the character appears; the mind is who is
thinking. Changing into pirate clothes doesn't replace the angel on your shoulder.

A character is not a soul. The body walks and has pockets; the soul is the continuity that can
leave the body. The usual case is one soul in one character, walking with its minds.

## How many of each

Every count here is supported.

| Layer | Typical | Also valid |
|-------|---------|------------|
| Character and soul | 1 soul per character | 0: an uninhabited shell (prop, puppet, parked body) · a soul moving between bodies · more than one soul aboard |
| Soul and mind | 1 mind | 0: mindless · many: several minds (shoulders, committees, one mind per game, and so on) |
| Character and persona | One worn at a time | A wardrobe of many; a multi-person persona with a vehicle (two seats, one costume) |
| Mind nesting | Flat under the soul | A mind holds sub-minds, sub-souls or organelles; a Self-style prototype can model any of these |
| Place | One city instance | Many cities; games keep their own rules; souls may know people in other games |

Worked examples: a robot (a soul with optional minds), a zombie (replace `minds[]` with a zombie
mind), remote control (a mind stub connected to an outside pilot), a pantomime horse (one
persona, two characters), a Sims group object (slots, with social interaction on top).

Several minds in one character isn't a special case added for fiction. Plenty of people describe
their own thinking as a society of inner agencies, and Marvin Minsky wrote a book on it
([Society of Mind terms below](#society-of-mind-terms)). The model treats every count as a
normal arrangement you can build.

Where to go for each topic:

| Topic | Section |
|---------------------|-------|
| Many minds in one person | [Minds](#minds): fronting, counsel, shoulders, B-brain, Society of Mind |
| Building characters from parts of other characters | [Examples](#examples) (Jesus Mouse, Duckmouse, `from love import trust`) |
| Costumes, props, group activities (as in The Sims) | [Character](#character) (pirate parrot, pantomime horse, hot tub) |
| Carrying a whole game inside a character without converting it | [Organelles, minds, membranes](#organelles-minds-membranes) |
| Maps and memory | [Adventure as memory palace](#adventure-as-memory-palace) |

---

## Soul

A soul inhabits a character ([soul](../soul/)). It holds history and zero or more minds; one is
the default. It goes wherever the character goes while it inhabits that character. In stories
and models that allow it, it can leave, move to another body, or share one.

| Minds | Shape |
|-------|-------|
| 0 | Mindless: persists with the character, with no resident agency |
| 1 | Single-minded (the default) |
| N | Several minds (shoulders, committees, one mind per game, and so on) |

Robots can have souls. Zombies have a zombie mind in place of their own. Remote control is a mind
stub. You decide the structure; the model supplies the options and doesn't judge between them.

Whose soul do the minds share? That is left open on purpose. The default is one soul with the
minds inside it. Equally valid: each mind with a sub-soul of its own; several souls connected in
one body; one soul spanning characters in several games. If you experience or design it
differently, model it the way it works for you. The directory tree can be arranged to fit.

Souls can know characters, personas and minds that live in other games, in any arrangement.

---

## Minds

A mind is a resident agency: a voice that notices, prefers, argues and acts ([mind](../mind/)).
It usually lives in a soul and shares the soul's location, so it has no separate position on the
map.

| Kind | Meaning |
|------|---------|
| blank | Exists; no parent required |
| inherited | Its parents are a latent well (an archetype the language model already knows by name) and/or an archetype file |
| cup | A personal mind: inherits from a well and holds local changes |
| organelle | Bound to one game's schema; keeps its own data; syncs |
| stub | A thin agency, for example a remote-control connection to an outside pilot |
| zombie | An infecting or replacement mind; often the only one left in `minds[]` |
| made-up / imported | Grown from nothing, or brought from elsewhere |

### One mind per game

In Soul City it's normal, and expected, to keep at least one mind for each game a character
appears in. Each is an organelle: it holds that game's version of you (Sims traits and family
album, a Micropolis mayor sheet, a Crusader Kings III character) in that game's own format, and
it fronts whenever you're wearing that game's persona. The Sims mind thinks in motives and
relationships; the mayor mind thinks in zones and budgets. Neither is converted into the other;
bridges carry what they have in common. Details: [Organelles, minds, membranes](#organelles-minds-membranes).

### How minds get along

| Move | What happens |
|------|---------------|
| Front | One mind steers and speaks for the soul right now; the others come along |
| Counsel | Minds advise the fronting mind over a bridge: suggestions, warnings, jokes |
| Disagree | Two minds argue; the soul, or the person at the keyboard, decides between them (the "player in the middle") |
| Take turns | Fronting rotates: by scene, by game, by mood, by agreement |
| Mute | Either side of a bridge can mute the other; censors and suppressors are permanent mutes |
| Hand off | Fronting passes to another mind in the middle of a scene, like a `goto` between agencies |

None of these rank the minds. Fronting is a role, not a position in a hierarchy.

### Shoulder angel and devil

The familiar cartoon of two minds, worked out:

| Shoulder | Pure well (examples)                             | Personal cup      |
| -------- | ------------------------------------------------ | ----------------- |
| Angel    | `"shoulder angel"`, `"cartoon conscience angel"` | `minds/my-angel/` |
| Devil    | `"shoulder devil"`, `"cartoon temptation devil"` | `minds/my-devil/` |

They may speak over a bridge. The soul is the player in the middle. Either side can mute.

### B-brain: a mind that watches the other minds

Minsky divided a mind into an A-brain, which deals with the world, and a B-brain, which watches
the A-brain. The B-brain can't see the world at all, only the mind in front of it, and that is
why it's useful. It notices what a mind facing the world can't notice about itself: loops
("that's the fourth time you've reread the same page"), agencies that are stuck, one voice
drowning out the rest, a mood affecting every decision without being noticed.

In this model a B-brain is another mind whose subject is the rest of the society. It observes,
describes and suggests: mute this one, hand off to that one, take a break. It doesn't outrank
anyone. A B-brain that takes over fronting is acting as an A-brain. (You can add a C-brain to
watch the B-brain, and so on, but each added level is less useful.)

### Society of Mind terms

| Society of Mind term  | Here                                                         |
| --------------------- | ------------------------------------------------------------ |
| Agents / agencies     | Minds (and skill agents elsewhere in MOOLLM)                 |
| K-lines               | Names that activate latent prototypes or file paths          |
| B-brain               | A mind that watches the society                              |
| Censors / suppressors | Shoulder mute, bridge attenuation, the player-in-the-middle veto |
| Made-up minds         | Blank cups that grow; the name comes from Drescher's book (next section) |

[society-of-mind](../society-of-mind/README.md) · [LIVE-OBJECTS examples](../../designs/object-system/LIVE-OBJECTS-EXAMPLES.md)

### From Minsky to Drescher

The model of minds draws on two books:

| Book | What it gives this model |
|------|--------------------------|
| The Society of Mind, by Marvin Minsky | A mind as a society of agents that have no minds of their own. The source of fronting as a role, B-brains, censors and suppressors, and K-lines. The [Society of Mind terms table above](#society-of-mind-terms) translates his vocabulary into this model's, term by term: agents become minds, the B-brain becomes a mind that watches the society, censors become permanent mutes, K-lines become names that activate prototypes. |
| Made-Up Minds, by Gary Drescher | Minsky's PhD student built the bottom-up half: the schema mechanism, which grows concepts from raw experience. A schema is a context, action and result, with statistics on how reliably the result follows; marginal attribution finds which conditions actually matter; synthetic items create a new internal concept when nothing observable explains the data. That is how a blank cup grows, and it is where the "made-up" kind of mind gets its name. |

The two books connect through Minsky's work on jokes. His AI Memo 603,
[Jokes and their Relation to the Cognitive Unconscious](../no-ai-joking/MINSKY-JOKES.md) (1980),
revises Freud: censors suppress faulty reasoning as well as forbidden content, and this
"negative meta-knowledge… may be a large portion of all we know." In Drescher's terms, a censor
is a schema with the same context, action and result, where the result is marked harmful and the
stored response is to suppress the action. The memo doesn't say how censors are learned.
Marginal attribution supplies a rule for it: run attribution over your own failures, and the
conditions it finds become the censor's trigger. On this reading, laughter is the signal that
creates a new censor.

That is why "Mute" in [How minds get along](#how-minds-get-along) calls censors permanent mutes:
they are learned agents that suppress, the negative half of everything the society knows.

Worked example: a [transcript](../no-ai-joking/examples/2026-07-30-difference-between-a-duck-transcript.md)
of the no-ai-joking skill run at −200%, its setting for deliberate comedy, on the old anti-joke
"What is the difference between a duck?". It explains the memo and works out the connection
between censors and schemas during the conversation. More: [no-ai-joking](../no-ai-joking/).

---

## Character

The body, which is a directory ([character](../character/)). It walks the map, carries things
([inventory](../inventory/)), and can switch personas, meaning put on a look, role or costume
([persona](../persona/)).

For a hat you can equip, trade or drop independently of a persona, make an object (a file or
directory) and put it in the character's inventory ([object](../object/)).

### Personas bring stuff with them

When a character wears a persona, the persona can transclude accessories: whole small
hierarchies that come with it.

The standard example is the pirate persona. You get the clothes, the peg leg, the accent, the
catchphrases ("Yar!" when something triggers it), and a parrot on the shoulder. The parrot is its
own tree: it may have fleas, and the fleas are stored under the parrot. Take off the pirate
persona and the default parrot goes with it, unless you kept a personal one.

| In the pirate persona | What it is |
|-----------------------|------------|
| Clothes, peg leg | Costume and props |
| Accent, catchphrases | Voice: lines said when triggered |
| Generic parrot | Default pet under the persona |
| Fleas (optional) | Nested under the parrot |

The adventure-4 example world uses this for its wardrobe: [personas/](../../examples/adventure-4/personas/)
(for example [Captain Ashford](../../examples/adventure-4/personas/captain-ashford.yml): coat,
scarf, speech modifiers). The coatroom, run by Maurice, is where you try them on.

### Your own parrot

You can use the generic parrot that comes with the pirate persona, or make your own for your
shoulder: a thin layer over the generic parrot with your own data and tricks.

This is the same relationship as well and cup: the shared pirate parrot is the well, and your
shoulder parrot is the cup, with its own lines, methods and fleas. You teach it by example: say
the line you want and it learns a personal response. The stock parrot stays available for
everyone else.

| Path within `character/` | Role |
|---|---|
| `personas/worn` → `pirate/` | Clothes, peg-leg, accent, taglines |
| `personas/worn/parrot/` | Generic parrot from the persona |
| `personas/worn/parrot/fleas/` | Accessories of the generic parrot |
| `shoulder/my-parrot/` | Your thin shell around the generic parrot |
| `shoulder/my-parrot/lines.yml` | Personal taglines you taught it |
| `shoulder/my-parrot/tricks/` | Methods you trained |

### Multi-person personas (pantomime horse)

The pantomime horse is one persona and also a two-character [vehicle](../vehicle/): a movable
costume two characters are inside at once. (A photograph from Transport for London shows one
going wrong; [pantomime horse](images/pantomime-horse.md) has the illustrated case, including
the back end's missed-connections ad.)

- Persona: one horse look, act and voice, shared by whoever is inside
- Vehicle: two seats, front end and back end, that walk the map together
- Roles can switch: "Why do I always have to be the back end? I want to try the front for once!"

| Property of `persona+vehicle/pantomime-horse/` | Meaning |
|---|---|
| Persona | One costume: the horse |
| Vehicle | Walks as one body on the map |
| `roles/front/` | Sees, steers, perhaps talks |
| `roles/back/` | Walks the rear, trusts the front |
| Seats: 2 | Two characters EMBARK / WEAR into the same thing |

The roles can take turns. One shared persona, one vehicle, two characters aboard.

### Group objects (Sims-style orchestration)

This is the same pattern as Sims objects that coordinate several people at once: the hot tub,
the pool table, the maze puzzle in The Sims Online. The object (or multi-person persona) owns the
activity; characters take roles or slots and can rotate.

On top of the group activity, social interaction happens at the same time: talking, joking,
becoming friends or becoming bitter enemies while they soak, shoot pool or solve the maze. The
friendship or feud comes out of the shared activity, not out of a separate meeting.

The same advertisement mechanism (objects announcing what they offer) is what lets characters,
and whole games, travel between worlds and work together the way Sims objects share a house: see
[Portable NPCs](PORTABLE-NPCS.md) (the wumpus, the grue, and the troll's luggage problem).

| Kind | Example | What it orchestrates |
|------|---------|----------------------|
| Persona + vehicle | Pantomime horse | One costume, two seats (front/back); walks as one |
| Group object | Hot tub, pool table, maze puzzle | Several Sims in slots; shared animation or puzzle state |
| Social interaction on top | Chatting while soaking | Relationship changes during the activity |

Any of this can be invented freely: the slots, the turns, the win conditions, the side
conversation.

---

## Soul City

The city: rooms, roads, plazas, shops, tools, objects, vehicles and parties, with characters
walking it and souls aboard.

There can be many cities. The starting map: [adventure-4](../../examples/adventure-4/) ·
[Soul Plaza](../../examples/adventure-4/street/lane-neverending/e2/soul-plaza/) (shops to create,
publish and share).

---

## Examples

A soul or a mind can import parts of famous characters, such as Mickey Mouse, Donald Duck or
Gandalf the wizard: the hat, the mission, how a name sounds, and leave the rest. The same works
for real people, animals and abstract ideas like love.

```
from love import trust, ambiguity
```

That takes two aspects of love, not all of it.

Scope (where you put the import):

| Import into | Who sees it |
|--------------|-------------|
| The soul | Shared by all minds on that soul |
| A mind | Only that mind (and what is nested under it) |

Put shared equipment and a shared mission on the soul. Put the angel's advice on the angel mind,
and the devil's temptations on the devil mind.

Open and closed minds, with the same meaning as in programming languages:

| Term | In languages | Here |
|------|--------------|------|
| Open | A module or class still accepts new imports, mixins, extensions | The mind (or soul) still allows new `from … import …` |
| Closed / sealed | No further extension; the API is frozen | The mind is sealed: no new imports, and it runs with what it has |

Keep a mind open to learn; seal it when that agency should stay fixed (a finished stub, a locked
organelle, a ritual voice that must not change).

### Terms from programming languages

The model uses programming language ideas on purpose:

| Programming idea | Here |
|---------|------|
| `import` / `from … import …` | Take a trait from a well into a soul or mind |
| Scope | Soul scope (shared) or mind scope (private to that agency) |
| Agent | A mind: a small autonomous program with its own bindings |
| Closure | A mind or cup that captured its imports and local state, and carries that environment when it runs |
| Continuation | Where control goes next: the next beat, the next room, the next thought after a bridge returns |
| `goto` / jump | A soul moves to another character; a mind hands off; a story jumps location. All are transfers of control |

The recipes below are not programs to run. Read each line as: from this famous figure, take this
one trait, and call it this.

| Who                           | Combination                                      | What was borrowed                                              | More                                                                                              |
| ----------------------------- | ------------------------------------------------ | -------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| Jesus Mouse                   | Jesus Christ + Mickey Mouse (+ Wizard props)     | One character, one soul: look, mission, mouse costume, wizard gear | [memorial](https://github.com/SimHacker/WillWrightShowForFood/tree/main/characters/jesus-mouse)   |
| Duckmouse (Donald Michie)     | Donald Duck + Mickey Mouse                       | How the names sound, and nothing else from the cartoons        | [memorial](https://github.com/SimHacker/WillWrightShowForFood/tree/main/characters/donald-michie) |

### Jesus Mouse: Jesus Christ and Mickey Mouse in one soul

From a memoir of street performance on Haight Street: Jesus Christ and Mickey Mouse as one
person (two of America's best-known characters), with Wizard props (a scepter and a sequined
spell book) in the same backpack.

In plain words:

- from Jesus: soul, long hair, long beard, mission (sell treasures for the poor)
- from Mickey: mouse soul, hat, long tail
- from the Wizard: walking stick as scepter, sequined spell book
- one body, with all of that as the look

```
from jesus_christ take soul → jesus
from jesus_christ take long hair, long beard
from jesus_christ take mission (liquidate treasures for the poor)
from mickey_mouse take mouse soul, hat, long tail
from the_wizard take walking stick → scepter, sequined spell book → spell_book

JesusMouse is Jesus + MickeyMouse + Wizard
look = hair + beard + hat + tail + scepter + spell_book
body = 1
```

The parents, in short form:

```
inherits: Jesus, Mickey Mouse, Wizard
```

- Full inventory: [latent-imports.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/jesus-mouse/sources/latent-imports.md)
- Memoir: [hn-34398396.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/jesus-mouse/sources/hn-34398396.md)
- HN: [item?id=34398396](https://news.ycombinator.com/item?id=34398396)

### Duckmouse: the sounds of Donald Duck and Mickey Mouse

Donald Michie's nickname was Duckmouse (Telegraph; British Library). The combination is Donald
Duck and Mickey Mouse, but only the sounds of the names:

- "Donald" as in Donald Duck: DON-ald
- "Michie" as in Mickey Mouse: MICK-ee
- nickname: Duckmouse

Nothing else comes from Donald Duck or Mickey Mouse: not the costume, the soul or the mission.

```
from donald_duck take how "Donald" sounds → given name
from mickey_mouse take how "Mickey" sounds → surname
nickname = Duckmouse
```

- Memorial: [donald-michie](https://github.com/SimHacker/WillWrightShowForFood/tree/main/characters/donald-michie)
- Record: [duckmouse-pronunciation-on-the-record.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/donald-michie/sources/duckmouse-pronunciation-on-the-record.md)

### The same two as two minds

Jesus Mouse lived as one soul combining Jesus Christ and Mickey Mouse. You could also put Jesus
Christ and Mickey Mouse in two minds on one soul, where they can advise each other or disagree.
That isn't how he lived; it's another possible arrangement:

```mermaid
flowchart TD
    soul["Soul"] --> minds["Minds"]
    minds --> jesus["jesus-mind"]
    minds --> mouse["mouse-mind"]
    jesus -->|Parent| jesusParent["Jesus"]
    mouse -->|Parent| mouseParent["Mickey Mouse"]
```

Other arrangements exist too (a personal Jesus Mouse mind, the name alone, a blend plus
shoulders, connections to games). These are memorials and design notes, not yet a playable
character in the adventure world.

### Two-Toll the Troll: one soul, two game minds

The two-minds arrangement above, playable:
[examples/adventure-4/characters/fictional/troll/](../../examples/adventure-4/characters/fictional/troll/).
In this example, the Zork troll (Troll Room, bloody axe, 1980) and the Colossal Cave troll
(chasm bridge, one treasure per crossing, 1977) are the same troll: one soul with two organelle
minds, one per game.

| Mind within the soul | Gate | Currency |
|---|---|---|
| `minds/zork-mind.yml` | Combat | Violence |
| `minds/adventure-mind.yml` | Toll | Treasure |

Each mind holds that game's version of him in that game's own format, as in
[one mind per game](#one-mind-per-game). Neither is converted into the other. When he arrives in
a new world, he reads the local advertisements and fronts the mind whose currency that world
uses: combat verbs bring zork-mind forward, treasure scoring brings adventure-mind forward, if
both are present the adventurer chooses how to pay, and if neither is present he asks riddles,
the traditional troll behavior that predates both games. Fronting is a role, not a rank; the
minds stay in [counsel](#how-minds-get-along) and disagree openly ("You take PAYMENT? We had a
REPUTATION." / "You fought a man with a nasty knife for a sack lunch. I own the bridge.").

He also implements the customs example from [PORTABLE-NPCS](PORTABLE-NPCS.md) section 6: fifty
years of tolls stay in his home instance, and at every border he starts with the prototype's
personality and empty pockets.

---

## Inheritance (optional depth)

Imports go onto a soul (shared scope) or a mind (that agency's scope). Open minds accept more
imports; closed or sealed minds don't.

An import can also come from a game's save, by path, and stay linked to it: a household's funds
as a character's spendable simoleons. Those are covered in [IMPORTS-AND-EXPORTS.md](IMPORTS-AND-EXPORTS.md).

### Pure well

```yaml
inherits:
  - "biblical Jesus"
```

Any named archetype works the same way (Buddha, Mary, shoulder angel, shoulder devil, and so on).

### Personal cup

```yaml
inherits:
  - "biblical Jesus"   # the well
  # optional: file archetype + local overrides
  - loves: tacos
  - hates: pickles
```

More: [Latent-Space Inheritance](../../designs/object-system/LATENT-SPACE-INHERITANCE.md) · [Self and MOOLLM](../../designs/object-system/SELF-AND-MOOLLM.md)

---

## What we mean and don't mean

This is a way of organizing data, not a claim that souls are theologically real.

| We mean | We don't mean |
|---------|----------------|
| Character = body that walks, carries things, wears personas | Character and soul are the same thing |
| Soul = continuity that inhabits a character and holds minds | Souls are metaphysical fact |
| Usually one soul per character; moving souls, several souls and soulless shells are possible | Every being has exactly one fixed soul attached to one body forever |
| Several minds are fully supported | Everyone has exactly one indivisible mind |
| Minds may share one soul or have their own; you decide | The model rules on which arrangement is true |
| Soul City = a useful place | Every game must become Soul City |

Default: the character contains the soul, which contains the minds. Also fine: nested minds,
sub-souls, bridges into other games, a soul moving between characters.

---

## Vocabulary

| Term          | Meaning                                                               |
| ------------- | --------------------------------------------------------------------- |
| Character | Body that walks; has an inventory; wears personas; usually hosts one soul |
| Soul      | Continuity that inhabits a character; holds zero or more minds; can move to another character |
| Mind      | A voice or agency living in a soul                                    |
| Fronting  | Which mind is currently steering or speaking for the soul; a role, not a rank |
| B-brain   | A mind whose subject is the other minds: watches the society, suggests, never outranks |
| Soul City | Place: rooms, shops, tools, roads, characters (with souls aboard), and so on |
| Persona   | A costume or role worn by a character; may transclude accessories; may pair with a vehicle (pantomime horse = one persona + two seats) |
| Object    | An item to equip, wear or trade, or a group object that seats several characters (hot tub, pool table, maze) |
| Role / slot | A seat in a multi-person persona or group object; turn-taking allowed |
| Cup / shell | A thin local layer over a shared default (your parrot over the generic parrot) |
| Organelle | A mind (or part of a mind) that keeps a game's own layout and rules inside a character, like a cell's organelle with its own DNA and its own membrane |
| Membrane | A boundary that keeps contents separate. Directories and files are membranes: they keep their structure without mixing contents |
| Endosymbiosis | Something moves in and keeps its own organization and boundaries (mitochondria in a cell; a Sims album, mind, pet or horse end as a folder). Don't convert it into the host's format. Round-trip JSON; round-trip [YAML Jazz](../yaml-jazz/), comments included. Pass through what you don't understand, and don't strip it out. |
| Bridge    | A channel between minds, souls, characters or games; compared below to how cells move material across membranes |
| Well      | A shared archetype the language model already knows (say the name)   |
| Cup       | Your personal mind that inherits from a well and adds local changes   |
| Import    | `from well take trait` into a soul (shared) or a mind (local); the same idea as `import` in a programming language |
| Open mind | Still accepts new imports or extensions (an open module) |
| Closed / sealed mind | No further imports; bindings frozen (a sealed class or closed module) |
| Scope     | Where a binding is visible: the whole soul, one mind, or a nested folder |
| Agent     | A mind treated as a small autonomous program |
| Closure   | A mind or cup plus the environment it captured when imported |
| Continuation | What runs next after a bridge, a thought or leaving a room |
| Goto / jump | Transfer of control: a soul changes character, a story jumps location, a mind hands off |

Bridges work much like the ways cells move material across and between membranes
([vesicle transport](https://en.wikipedia.org/wiki/Vesicle_%28biology_and_chemistry%29),
[endocytosis / exocytosis](https://en.wikipedia.org/wiki/Endocytosis)):

| Biology term | Plain meaning | Here |
|----------|-------|------|
| Vesicle | A small membrane bubble carrying cargo | A package you copy, sync or send (file, album page, part of a save) |
| Endocytosis | Taking in | Import into a soul, organelle or directory |
| Exocytosis | Releasing | Export, publish, or write back to a game |
| Transcytosis | In one side, out the other | Passing through, for example from The Sims through Soul City to Micropolis without breaking either apart |
| Channel / transporter / porin | A selective pore in a membrane | A narrow bridge that lets only some fields through |
| Gap junction / plasmodesmata | Direct pores between cells | A side channel between two minds or two souls while both stay intact |
| Membrane trafficking | The whole transport system | Bridges, sync and round trips; don't strip what you don't understand |

Membrane trafficking is the cell's transport system: carriers, buffers and handoffs that move
material without destroying the packages. Factory-building games such as
[Factorio](https://www.factorio.com/) and
[Dyson Sphere Program](https://store.steampowered.com/app/1366780/Dyson_Sphere_Program/) work
the same way: factories take in, route, transform and output materials while each station keeps
its own buffers. Bridges and sync play the part of the conveyor belts here, JSON and YAML Jazz
packets are the cargo, and unknown fields pass through untouched. A conveyor that destroys the
boxes it doesn't recognize is broken.

### Organelles, minds, membranes

Endosymbiosis is inheritance from the side rather than from parents: mitochondria didn't start
as part of your cells; they moved in and kept their own DNA and membranes. The same applies to a
parrot, fleas, a Sims sheet, the back end of a horse or an album entry: take it in as a folder and
don't convert it.

How to treat the guest once it's inside:

- Round-trip JSON: what goes in comes back out
- Round-trip YAML Jazz, including the comments (comments are data; see [yaml-jazz](../yaml-jazz/))
- If there's a field or file you don't understand, leave it alone. Don't remove unknown keys,
  unknown files or "extra" comments to tidy up
- Preserve first and optimize later. A cell that dissolves its guest's membrane kills the guest

An organelle is a folder that holds one game's way of organizing a person, such as The Sims
album fields, a Micropolis mayor sheet (role sheet) or a Crusader Kings III character, without
merging those games into one shared format. Sync between them; don't convert.

Micropolis mayor and role sheets: Micropolis doesn't (yet) simulate individual citizens. It
imports and exports characters (players and agents) into roles: mayor, architect, bulldozer
driver, zoner, city council, journalist, photographer, GitHub issue creator or reviewer, and
others. Each role is an attachment point for a tool or a group of tools. Experience and city
screenshots go into the character's album ("My time as mayor of Foobaropolis") and travel with
her to other games. This is the same level of detail as a job in The Sims, and it can be driven
through Simplifier (dialog, then screen-scraping, then button calls). Full design:
[micropolis-role-sheets.md](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/micropolis-role-sheets.md)
· skill artifact [`skills/micropolis/artifacts/role-sheets.yml`](../micropolis/artifacts/role-sheets.yml).

Membranes on disk:

| Membrane | What it does |
|----------|----------------|
| Directory | A firm boundary: the contents stay inside; easy to nest |
| File | A boundary around one piece of content |
| Shared filename prefix among siblings | A light grouping: `parrot-body.yml` and `parrot-lines.yml` sort together and can be opened without entering another folder |
| Numbered prefixes (`01-…`, `02-…`, …) | A boundary between each item in a sequence; each numbered item is one slot. Arrays. |

| Shape | On disk |
|-------|---------|
| Parallel minds (angel + devil) | Sibling directories under the soul |
| Nested mind | Subdirectory of the outer mind |
| Game organelle | A directory: that game's boundary |
| Parts, or several games in one mind | Nested organelle directories |
| Loose group of related files | The same prefix in one directory |
| Ordered list | Numbered prefixes |
| Album / blog / playlist / story | Numbered subdirectories, one per entry |

### Ordered collections: album, blog, storybook, playlist

An ordered collection is a view, not the full storage model. Pages can belong to a graph with
branches, merges and shared references. Albums, slideshows and books select a bounded route from
a chosen start. Preserve the resolved sequence and page revisions for reproducible publication
or object generation. See [the page-graph and generation design](SOUVENIRS.md).

These are familiar linear views of that content:

| Name people use | Same shape |
|-----------------|------------|
| Family album | Pages or photos in order |
| Blog | Posts |
| Storybook | Chapters or spreads |
| YouTube playlist | Videos |
| StoryMaker sequence | Beats or scenes |
| Series of numbered folders | `01/`, `02/`, `03/`… |

Naming convention:

| On disk | Means |
|---------|--------|
| Numbered prefix (`01-…`, `02-…`) | An item in an ordered sequence |
| Name without a number | The name says what it is |
| Plural name (`photos/`, `posts/`, `playlists/`) | A collection of the singular type, often backed by a skill that knows that type |
| Container directory | Conventionally the plural of what it holds |

So `family-albums/`, `playlists/` and `storybooks/` are containers. Inside them are items (beats,
tracks, pages) plus files that declare the interface, state, metadata and inherited behaviors,
not only the numbered entries.

Collective views, different ways to present the same collection:

| File / skill | Role |
|--------------|------|
| `FAMILY-ALBUM.yml` / family-album skill | Import and export a Sims Family Album; render it as Markdown, a web page, a flip book, and so on |
| `PLAYLIST.yml` / `STORYBOOK.yml` | The same series, presented differently |
| `RSS.yml` | Optional: how to publish this container as RSS |
| `README.md` / rendered `.md` | A readable view of the whole or of one entry |
| Per-type handlers in the config | "If the item is a photo… if the item is a video link…" |

| Path within `family-albums/my-goths/` | Role |
|---|---|
| `FAMILY-ALBUM.yml` | Interface, state, import/export instructions |
| `RSS.yml` | Optional publishing view |
| `README.md` | Rendered collective view |
| `01-wedding/README.md` | Wedding entry |
| `01-wedding/photo.jpg` | Photograph |
| `01-wedding/meta.yml` | Entry metadata |
| `02-baby/` | Next entry, with its own files |

A family-album skill can own the Sims album bridges and rendering recipes. An RSS config can be
added without the album skill having to know RSS. A pdf skill owns the PDF handling;
[change-name](../change-name/), or any other skill, uses it instead of copying PDF code into
itself.

That kind of composition, where the guest skill keeps its own boundary and the host uses it
through bridges, is endosymbiosis applied to skills.

The same holds whether it's a Sims family album organelle, a memorial storybook or a YouTube
playlist folder: keep the entries separate rather than merging them.

Example layout (minds and organelles):

| Path within `soul/minds/` | Role |
|---|---|
| `angel/` | Sibling membrane |
| `devil/` | Sibling membrane |
| `traveler/` | Mind containing the following structures |
| `traveler/sims/` | Organelle membrane: Sims stays Sims |
| `traveler/sims/family-album/01-wedding/` | First album entry |
| `traveler/sims/family-album/02-baby/` | Next album entry |
| `traveler/micropolis/` | Organelle membrane: city-sim stays city-sim |
| `traveler/dents/` | Nested mind |
| `traveler/parrot-body.yml`, `traveler/parrot-lines.yml` | Shared prefix: a loose group |
| `traveler/01-trick-speak.yml`, `traveler/02-trick-wave.yml` | Numbered entries: an array |

---

## Adventure as memory palace

Maps of rooms and exits work like the old [method of loci](https://en.wikipedia.org/wiki/Method_of_loci),
the memory technique of placing things to remember in imagined rooms (a "memory palace").

Scott Adams, who wrote Adventureland, and Don Hopkins discussed this on Hacker News on 24
November 2021, after COVID vaccines were widely available and about a year before ChatGPT. They
covered adventure games as geographic memory palaces; pie menus as radial exits from a room that
go both ways (unlike hierarchical menus, which go one way); DreamScape, MediaGraph and iLoci as
successive memory palace interfaces; and code as places you walk through.
[HN `29330901`](https://news.ycombinator.com/item?id=29330901). A summary, with notes for the Will
Wright Show For Food project:
[scott-adams/sources/2021-11-24-hn-memory-palace.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/scott-adams/sources/2021-11-24-hn-memory-palace.md).

Soul City is that kind of interface, running as a small simulated world: directories are rooms,
characters walk, souls are continuity (with no religious claim; see
[About the word "soul"](#soul-model) above), and minds are agencies. A believer and an atheist can
share the same map.

---

## Map instances

The starting world: [`examples/adventure-4/`](../../examples/adventure-4/). It is one Soul City
instance, not the prototype itself.

| Place                                                                           | What it is                                                                                                                                     |
| ------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| [Soul Plaza](../../examples/adventure-4/street/lane-neverending/e2/soul-plaza/) | Shops to create, publish and share, on Lane Neverending                                                                                        |
| [adventure-4 README](../../examples/adventure-4/README.md)                      | World layout (pub, coatroom, street, maze…)                                                                                                    |
| [ADVENTURE.yml](../../examples/adventure-4/ADVENTURE.yml)                       | Live simulation state                                                                                                                          |
| Nested minds example                                                            | [don-hopkins/](../../examples/adventure-4/characters/real-people/don-hopkins/): `dents/` and `slats/` under a host                             |
| MicropolisCore                                                                  | The product: the engine plus a Sims companion ([design](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/soul-city.md)) |
| Bridge SDK, album, DVR, leaving a game                                          | [soul-angel modules](https://github.com/SimHacker/MicropolisCore/tree/main/apps/screen-angel/modules/soul-angel)                                |
| Create · publish · share                                                        | [Soul City catalog](https://github.com/SimHacker/WillWrightShowForFood/tree/main/catalogs/soul-city): object shops, content pipeline, GUID registry, distribution and rights |

A directory is a room. A character's directory holds a soul or a mind. YAML comments are data.

There can be many Soul Cities, each with its own rooms, roads, plazas and vehicles.

---

## Cross-game (endosymbiosis)

Inheritance from the side again: a soul in Soul City can carry a Sims family album, a Micropolis
mayor, a Crusader Kings III character or a memorial room, each as its own organelle (directory),
connected by bridges. The Sims data keeps its Sims organization; Micropolis data keeps its
Micropolis organization. You copy and sync; you don't force everything into one large schema.

A soul containing minds is the common case. Also fine: nested minds, sub-souls, several game
organelles under one traveler mind.

- [CHARACTER-ENDOSYMBIOSIS.md](CHARACTER-ENDOSYMBIOSIS.md): where the word organelle comes from: membranes, diffusion, exchange rates
- [SOUL-BRIDGES.md](SOUL-BRIDGES.md): getting into a shipped game's save file: two kinds of crossing, fork and sync

---

## Play

1. Character: `CHARACTER.yml` or a template; it walks, has an inventory, wears a persona.
2. A soul inhabits the character; zero or more minds live in the soul.
3. Rooms are on the map; things are in the character's backpack.
4. Shoulder minds or other minds may speak.
5. Put a game's schema on a mind: bridges, with the player in the middle.

---

## Links

|                      |                                                                                                                                                       |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Jesus Mouse          | [memorial](https://github.com/SimHacker/WillWrightShowForFood/tree/main/characters/jesus-mouse) · [HN](https://news.ycombinator.com/item?id=34398396) |
| Duckmouse            | [memorial](https://github.com/SimHacker/WillWrightShowForFood/tree/main/characters/donald-michie)                                                     |
| Front page           | [README.md](README.md): the 1996 lecture, the map, current status                                                                                      |
| Cross-game           | [CHARACTER-ENDOSYMBIOSIS.md](CHARACTER-ENDOSYMBIOSIS.md) · [SOUL-BRIDGES.md](SOUL-BRIDGES.md)                                                          |
| Soul Plaza / catalog | [Soul City catalog](https://github.com/SimHacker/WillWrightShowForFood/tree/main/catalogs/soul-city): the platform layer: shops, pipeline, GUIDs, rights |
| Adventure and loci   | [HN 29330901](https://news.ycombinator.com/item?id=29330901)                                                                                          |
| Product              | [MicropolisCore soul-city](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/soul-city.md)                                  |
