# Portable NPCs: how characters and games travel between worlds

How can non-player characters (NPCs), and the games they carry, travel between worlds and work
together, the way Sims objects share a house? The maze in the adventure-4 example world already
does this: a wumpus, a grue, superbats, a bottomless pit and an ACME vending machine from three
different games (Hunt the Wumpus 1973, Zork 1980, Colossal Cave 1977) share one network of rooms
without knowing about each other in advance.

This document describes the protocol they use.

## 1. The interface: advertisements

The interface is the one The Sims used: objects carry their own behavior and advertise it. A
Sims object comes with its code and announces scored offers, each an action, a score, a
condition and an effect, and each character compares those offers against her motives and picks
one. The house doesn't know what a hot tub is, and doesn't need to. It only processes
advertisements.

MOOLLM characters do the same. From Snorax's
[`GAME.yml`](../../examples/adventure-4/characters/fictional/wumpus-snorax/GAME.yml):

```yaml
advertisements:
  - action: EMANATE-SMELL
    score: 100
    condition: "always (when instance exists)"
    effect: "Adjacent rooms get 'I smell a wumpus!' warning"
  - action: DEVOUR
    score: 100
    condition: "player enters lair"
    effect: "Instant kill. Game over."
```

A world only has to evaluate conditions and carry out effects. That small contract is why a 1973
wumpus and a 1980 grue can share a maze written in 2026: neither needs the other's source code,
only the other's advertisements. It's also why Sims expansion packs worked: new objects fit into
old houses because the interface never changed.

## 2. The character carries the game (instanced pattern: Snorax)

Hunt the Wumpus doesn't run on the maze. It arrives inside the wumpus.
[Snorax's directory](../../examples/adventure-4/characters/fictional/wumpus-snorax/) is a
complete game that travels with its character, like a game cartridge:

| File | What travels |
|---|---|
| `CHARACTER.yml` | The soul: personality, philosophy, relationships |
| `GAME.yml` | The complete rules: Gregory Yob's 1973 mechanics plus extensions |
| `topologies/` | Six alternative caves plus a manifest; `DODECAHEDRON.yml` is the default |
| `sources/wumpus1-yob.bas` | The original BASIC source, kept as a record of where it came from |
| `hazards/` | The game split into plugin parts (see section 4) |
| `instances/` | State for each world: where Snorax actually lives |

A room that wants a wumpus writes a pointer file
([`maze/room-e/wumpus.yml`](../../examples/adventure-4/maze/room-e/wumpus.yml)): `prototype:`
points at the character, and `instance_data:` points at this world's saved state. The prototype
is shared and never changes; the instance holds local memory, local wealth and local grudges.
One Snorax prototype can have any number of lairs in any number of worlds, and each instance
changes over time independently, like a save file.

The game also declares its system requirements as a contract for porting: any network of rooms
with defined adjacency, at least 7 rooms, and one safe starting position. That is the whole
porting guide. Meet those requirements and the wumpus game runs in your world: the pub, a
generated dungeon, or any `ROOM.yml` network.

An instance's game state also includes the character's territory, which works like chroot for
characters (chroot is the Unix command that confines a process to one directory subtree).
`confined_to:` is an array of directory subtrees the instance may live in and move around
(relative to the world, like `lair:`). One entry confines the wumpus to the maze; several
entries let a character move between subtrees (the troll commutes between two dungeons). It is
an allow list by default; add `never:` for places explicitly forbidden, and `visiting_rights:`
for places reachable by invitation rather than freely. Because territory is stored in the
instance, not the prototype, the same character can be confined to the maze in one world and
free to roam in another. And because each move is checked against the listed subtrees at the
time of the move, there is no separate flag to forget to update when the territory changes:
edit the array and the boundaries change.

Live example: [Snorax's maze instance](../../examples/adventure-4/characters/fictional/wumpus-snorax/instances/maze-room-e.yml),
confined to `maze/`, with visiting rights at the pub, and never in the house.

Topology files are whole worlds embedded in one file, and locations in them work like browser
URLs. The [six caves](../../examples/adventure-4/characters/fictional/wumpus-snorax/topologies/)
(dodecahedron, Möbius strip, string of beads, hex torus, dendrite, one-way lattice) sit side by
side as interchangeable plugins, each holding a complete network of rooms inside one YAML file,
with no directories needed. An instance points into one with a file-plus-fragment reference
(`lair: topologies/MOBIUS-STRIP.yml#room-7`), recording position the way a browser records
state in a URL; a `history:` array works as the back button. Most game state belongs in the
instance file; locations are only pointers into whichever topology the session loaded. Swap the
topology file and the same game runs on a Möbius strip. (Cave #6 in Wumpus 2, "enter your own
cave", did this in 1975: the topology is a parameter, not part of the game.)

Embedded worlds can also live inside characters. Having an interior doesn't depend on size. In
Iain M. Banks's Culture novels a ship is a character that contains a city, but a troll can
contain rooms just as easily, because containment is only directories.
[Two-Toll's realms](../../examples/adventure-4/characters/fictional/troll/realms/) reproduce each
of his minds' home areas (Zork's Troll Room, Adventure's chasm bridge) as embedded topologies
inside him. They are memory palaces he retreats into
(`location: realms/ADVENTURE-CHASM-BRIDGE.yml#beneath-the-bridge`), with exits that fade into fog
where his memory ends. His
[sorting stomach](../../examples/adventure-4/characters/fictional/troll/stomach/STOMACH.yml)
is his other interior: a small separate world with a placement protocol that sends what he eats
into typed sub-rooms. Small characters carrying their own maps and small worlds follow the same
pattern as ships carrying cities, and a world may include a realm as a place to visit, so
players can meet a character in its own surroundings.

A realm works like a quotation from another game, an excerpt in what Ian Bogost calls
procedural rhetoric (making an argument through rules and processes). It reproduces the part
that matters, not the whole map; the fog at its boundary works like an ellipsis, and the
`canon:` fields work like a citation. Disneyland dark rides and holodeck reenactments do the same thing at
other scales: they let you walk through the famous parts of a story. See
[the troll's realms README](../../examples/adventure-4/characters/fictional/troll/realms/README.md)
for the full mapping to quotation, ellipsis and citation.

## 3. Ambient games (field pattern: the grue)

The grue is the other kind of portable character, and the contrast explains the design.
[The grue has no instances](../../examples/adventure-4/characters/fictional/grue/CHARACTER.yml):

> Snorax is ONE creature in ONE room. The grue is THE darkness in ALL dark rooms.
> There is no grue.yml file to move around. The grue simply EXISTS wherever darkness exists.

The grue travels by matching conditions: it attaches to any room matching `lighting: none` and
any moment matching `player.lamp.lit = false`. Nothing needs installing; the grue is already in
your world if your world has darkness. It is a game (a three-turn countdown, warnings, teeth)
implemented as a field rather than an entity. It is a monster designed backward from a rule,
which is how Dave Lebling invented it: as the answer to "why does the dark kill you?"

That gives three patterns:

- Instanced beast: travels by copying a pointer and growing a save file. (Wumpus, thieves, vendors.)
- Ambient field: travels by matching properties of the world. (Grue, weather, curses, economies themselves.)
- Instanced border: a beast whose instance is attached to an edge in the graph of rooms, not to
  a room; where he is defines a rule. ([Two-Toll the Troll](../../examples/adventure-4/characters/fictional/troll/);
  see section 6 for his luggage.)

## 4. Games split into plugin hazards

Snorax doesn't carry Hunt the Wumpus as one piece. The game is split into objects that each
implement one mechanic, so other games can adopt them separately:
[`hazards/SUPERBATS.yml`](../../examples/adventure-4/characters/fictional/wumpus-snorax/hazards/SUPERBATS.yml)
and
[`hazards/BOTTOMLESS-PIT.yml`](../../examples/adventure-4/characters/fictional/wumpus-snorax/hazards/BOTTOMLESS-PIT.yml).
The maze uses them independently of the wumpus: the bats in
[room-b](../../examples/adventure-4/maze/room-b/bats.yml) (a colony of about 200 under Old
Leatherwing, "regal but cranky"), and the pit in
[room-g](../../examples/adventure-4/maze/room-g/pit.yml) (The Silent Drop, "deeper than
light travels").

Hazards from different games have already combined during play, as recorded in the bats'
instance memory:

```yaml
memory:
  relocations:
    - victim: Sir Reginald
      to: room-f
      outcome: "Found treasure. Also found grue."
```

A 1973 Wumpus hazard teleported an adventurer into a room with a 1980 Zork monster. Nobody wrote
that crossover; it happened because the plugins combined.

## 5. Treaties: when games overlap

Games that run together need a way to resolve conflicts, and the maze does it with explicit
treaties written into both characters. The grue's `parallel_play` and Snorax's
`grue_integration` contain the same clause:

> The grue won't enter the wumpus's lair (too smelly).
> The wumpus ignores the grue (can't eat what isn't there).

The two games have different mechanics (a spatial puzzle and a timing puzzle) and the same
adventurer, and the treaty makes sure the two ways of dying never conflict. The combination also
creates tension that neither game has alone: "Your lamp dies adjacent to the wumpus room. Do you
stumble into the wumpus, or wait for the grue?" That worst case shows the games are interacting,
not just running side by side.

Treaties are the agreements layered on top of advertisements. When you import an NPC, you get
its treaties too; when treaties are missing, the border crossing (section 6) is where you write
them.

## 6. Customs: the troll's luggage

(The troll is no longer hypothetical: he lives at
[examples/adventure-4/characters/fictional/troll/](../../examples/adventure-4/characters/fictional/troll/)
as Two-Toll, a third kind of portable character, the instanced border, whose instance is attached
to an edge in the graph of rooms rather than to a room. He is also this skill's working example
of one soul with two minds: a zork-mind that charges for passage in violence and an
adventure-mind that charges in treasure, and he fronts (puts in control) whichever one matches
the currency the destination world uses.)

The hard problem is economics, not behavior. A troll who has taken one treasure per crossing for
forty years, arriving in a starter dungeon, carries enough wealth to wreck the local economy.
Letting NPCs move between worlds without customs causes inflation.

The maze already has a local price reference: the
[ACME Dungeon Supply Depot](../../examples/adventure-4/maze/room-j/lamp-vendor.yml)
(a tribute to the battery vending machine Don Woods put in Colossal Cave's maze) posts fixed
prices in local gold. Imported wealth has to be valued at that market's prices, not those of the
world it came from. The separation of prototype and instance gives these rules:

1. Wealth lives in the instance, never in the prototype. A traveling copy of the troll arrives
   with the prototype's personality and the empty pockets of a new instance, unless the
   destination world explicitly accepts an import manifest.
2. Customs declaration at the border. The pointer file is the visa; an optional `imports:` block
   is the declaration. The receiving world sets the exchange rate and the duty, including a rate
   of zero ("your Zork zorkmids are souvenirs here").
3. Value depends on the world and is not conserved. There is no global gold standard; a
   hundred-trillion-dollar note is worth a business card in the right world. Exchange rates are
   each world's policy, and "division by zero" is a legal rate (a gift from the right person is
   beyond price).
4. Provenance travels with it. Like the bats' memory of relocations, imported treasure keeps
   its history. The luggage is also a biography, which is why a traveling troll's hoard still
   matters to the story when customs reduces its purchasing power to zero.

## 7. Earlier construction sets

The idea is old in games, and each generation refined it:

- Pinball Construction Set (Bill Budge, 1983): the game is a document, built from a palette of
  parts plus physics.
- Adventure Construction Set (Stuart Smith, EA 1984): whole adventures as data: regions, rooms,
  creatures and things with attributes, built in an editor, saved to disk and traded between
  players. Creatures were records, not code, the first widely sold demonstration that an NPC
  could be a portable piece of data.
- The level editor for Raid on Bungeling Bay (Will Wright, 1984): the editor was more fun than
  the game, and that led to SimCity.
- The Sims (2000): a construction set that stayed open while the game ran, with objects as
  self-contained behavior plus advertisements, and expansion packs showing that the interface
  held.
- MOOLLM: directories as the construction set. A character directory is a larger version of
  Stuart Smith's creature record: soul, rules, topology, source and its history, hazard plugins
  and instances, all readable by people, language models and programs.

## 8. A name activates what the model already knows

The cheapest part of portability is latent-space inheritance: inheriting from a name the
language model already knows. You don't send the grue's implementation to a new world. "Grue"
works as a K-line (Minsky's term for a link that reactivates a set of knowledge) and brings up
everything the model has learned from forty-five years of Zork in its training data. The
`CHARACTER.yml` doesn't teach the model what a grue is; it fixes the canonical parameters (three
turns, light repels it, it hates being SEEN) so that the grue in every world is recognizably the
original and not an invented variant. Prototype files set parameters; they don't need to teach.

That's why a character can move between worlds with one line, `prototype: ../wumpus-snorax/`,
and arrive complete. The directory carries what is specific, the name carries what is
general, and the instance holds what is local.

## See also

- [SOUL-MODEL.md](SOUL-MODEL.md): souls, minds, personas; multi-person personas as Sims-style
  objects that own activities
- [Snorax](../../examples/adventure-4/characters/fictional/wumpus-snorax/) ·
  [the grue](../../examples/adventure-4/characters/fictional/grue/) ·
  [Two-Toll the Troll](../../examples/adventure-4/characters/fictional/troll/): the three kinds (beast, field, border), running
- [adventure-4 maze](../../examples/adventure-4/maze/): the shared world where they work together
- skills/adventure, skills/character, skills/incarnation: the construction-set skills
