# Realms: the soul's interiors

Two-Toll carries a mirror of each mind's home territory inside himself. It is not the
whole map of either game, only his own corner of it, stored as an
embedded topology (the same pattern as the
[Wumpus 2 caves](../../wumpus-snorax/topologies/)). He can retreat
into either of his soul's realms, and the `location:` field can name one:

```yaml
location: realms/ZORK-TROLL-ROOM.yml#troll-room        # sulk with the axe
location: realms/ADVENTURE-CHASM-BRIDGE.yml#beneath-the-bridge   # audit in peace
```

| Realm | Mind | Corner mirrored (dilated one move) |
|-------|------|------------------------------------|
| [`ZORK-TROLL-ROOM.yml`](ZORK-TROLL-ROOM.yml) | [zork-mind](../minds/zork-mind.yml) | Trap door → cellar → Troll Room → East-West Passage → Round Room, plus one step into the maze |
| [`ADVENTURE-CHASM-BRIDGE.yml`](ADVENTURE-CHASM-BRIDGE.yml) | [adventure-mind](../minds/adventure-mind.yml) | Winding corridor → chasm → rickety bridge → far side → long corridor → the fork, plus the audit office beneath |

Each realm is dilated one move outward from the home room into its
canonical neighbors, selectively. It has an entrance hall to walk down (the
slamming trap door; the winding corridor with its clink of approaching
treasure), an exit hall to leave through (the East-West Passage; the long
corridor with its faint volcano rumble), and one fork for local
branching (the Round Room, spinning, all exits but one in fog; the fork in the
path, where the left prong is hearsay of a breath-taking view and the right
prong is mist that lumbers). Rooms are tagged with their `role:` (entrance,
exit-hall, branching, one-step-in), so the excerpt can be walked through as a
sequence and isn't only a static model.

Rules of the interior:

- Realms are memory, not the live game. Each mirrors only the rooms the
  mind actually inhabited; exits beyond the corner end in mist (Adventure) or
  sinister black fog (Zork), because memory blurs where he never went.
- The edge becomes a room. In the outside world he is bound to an edge in the world graph
  (his location is a rule). Inside, the bridge is a place he can stand, and he guards it
  with nobody coming.
- Stomach is body; realms are soul. [`../stomach/`](../stomach/README.md)
  holds what he ate. Realms hold where he is from. Both are pocket universes,
  but only the stomach digests anything.
- Interior tourism. Either mind may visit the other's realm. zork-mind
  finds the bridge scenic and the pricing absurd. adventure-mind finds the
  Troll Room's decor ("bloodstains, deep scratches") bad for property value.
  Counsel continues inside (see `counsel_to_sibling` in both minds).
- Fronting from inside is allowed, as it is from the stomach. (Fronting means
  one mind steers and speaks while the other rides along.) Retreating is
  not resigning; the toll booth reopens when he steps out.
- Players can jump in too. A world may mount a realm as a visitable
  microworld, so a player can meet the troll in his home setting, on his own planks,
  by his own bloodstains. There are two games and two habitats, and one troll to interview
  in either.

## The pattern: block quotes of other worlds

A realm is a block quote: a procedural excerpt from another
work of literature (in this case, adventure games). The parts of a quotation
map onto it:

| Quotation | Realm |
|-----------|-------|
| The excerpt | the mirrored rooms: his corner, not the whole map |
| The ellipsis (…) | the fog and mist at the boundary, where the quote ends |
| The citation | `canon:` and provenance fields: game, year, source |
| Fair-use sizing | quote a passage, not the book: seven rooms, not the Great Underground Empire |
| Quoting from memory | descriptions are the mind's recollection, with his own comments ("my decor, my resume") |

The same pattern at other scales:

- Disneyland dark rides. Mr. Toad's Wild Ride, Peter Pan's Flight and Snow
  White's Scary Adventures are rides through a story's famous
  corners, compressed into a track. A realm is a dark ride through a
  character's memory of the game he lived in.
- Holodeck historical reenactments (the Star Trek holodeck is a room that simulates a
  place). Mount the excerpt as a visitable
  simulation, walk in, and interview the inhabitants. The realm's boundary fog
  corresponds to the holodeck wall.
- Cyberpunk 2077 braindances. A braindance is a volumetric recording of a scene that
  a viewer can walk through and scrub back and forth, with glitches at the edge of the recording. A realm
  is a braindance of a game: the capture volume is the dilated excerpt, and
  the fog is where the sensor data ends.
- Prose itself. An epigraph at the head of a chapter is a tiny realm:
  someone else's world, quoted with a citation, changing how you read what
  follows.

Any character can quote any world this way: excerpt the corner that matters,
mark its edge with an ellipsis, cite the source, and let people walk around inside the
quotation.
