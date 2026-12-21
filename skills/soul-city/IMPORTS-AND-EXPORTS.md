# Imports and exports: values from a game's save, bound into a character

Proposed by Don Hopkins, 12 December 2026. Not built yet.

A character in Soul City can read any game's save data, pick a value by its path, and pull it
into her own data. The import stays in place: it records where the value came from, and when
the save changes, her copy changes too. Your household's funds in The Sims become the simoleons
your Soul City character can spend. Exports go the other way, from the character into a save.

This is the sense of the words, as in a File menu or a shipment, that
[SOUL-BRIDGES.md](SOUL-BRIDGES.md#who-is-crossing-and-why-the-words-matter) keeps for them. An
import moves a value, a number or a trait, into a character who stays where she is. A character
who goes into another game is still migrating, under the rules in that document.

## 1. Pick a value by its path

A path names a value in a save, at one of two levels:

- Raw: the data as the game wrote it, such as a field in a chunk of an IFF file, read by the
  bridge's parser. Everything the game saved can be reached.
- Cooked: the YAML a bridge generates from the raw data, holding the values someone actually
  needs, with plain names. This is what Maxis's Transmogrifier did for IFF objects: it showed a
  builder the parts of the file worth editing and hid the rest. In MicropolisCore the cooked
  level for The Sims is `sims-io`'s L3 (a family's `funds`, a Sim's `personality.nice`).

Use cooked paths where they exist; raw paths cover what nobody has cooked yet. Either kind can
also point at something that isn't a save at all: an archetype well (an archetype the language
model already knows by name), as in [SOUL-MODEL.md's inheritance](SOUL-MODEL.md#inheritance-optional-depth).
Love from Jesus and tenacity from Satan are imports too.

## 2. What an import holds

Each import is a small record kept in the character's own files, so it persists, travels with
her, and shows up in `git log`:

```yaml
# Illustrative; the field names are not settled.
imports:
  - name: spendable-simoleons
    from: sims1:neighborhood/families/3/funds     # cooked path; household 3's funds
    to: wallet.simoleons
    converter: copy                               # same unit, no rate
    update: live                                  # live | on-load | on-request
    paired_export: spent-simoleons                # spending here is spending there
    enabled: true

  - name: tenacity
    from: well:satan/tenacity
    to: soul.traits.tenacity
    converter: resolve                            # judgment, not arithmetic
    method: imagined                              # linear | learned | imagined
    weight: 0.3
    enabled: true
```

- The source path and, after each resolve, a hash of what it read, so Soul City knows when the
  import is out of date.
- The target in the character: a field, a trait, an inventory slot, a mind's private data.
- The converter and its parameters.
- When it updates: live, whenever the save changes; when the character loads; or only on
  request.
- Whether it is enabled, and where it came from: a bridge's default, a copy of one, or the
  player's own.

## 3. Converters and resolvers

- Copy: the value unchanged.
- Rates: a unit conversion, a scale, a cap. One game's money in another game's money is the
  [exchange rate](CHARACTER-ENDOSYMBIOSIS.md#diffusion-constraints-and-the-exchange-rate).
- Game-specific converters, written for one game by someone who knows it: a Sims skill's points
  as a Soul City skill, a Micropolis city's funds and evaluation as a mayor's record.
- Resolvers, for values that need judgment, such as what tenacity from Satan means for this
  character. They use the methods in
  [Three ways to compute a transform](CHARACTER-ENDOSYMBIOSIS.md#three-ways-to-compute-a-transform):
  linear by default, learned or imagined when the player asks, and the result arrives as a
  proposal that names its method.

## 4. Conserved values are links, not copies

Money must not double when it crosses ([conservation](SOUL-BRIDGES.md#1-three-operations-on-a-save-file)).
An import of a conserved value, such as funds, is a view of the save, paired with an export:
what the character spends in Soul City is taken from the household the next time the bridge
writes the save. Until then the spending is pending, and shown as pending. A bridge's defaults
pair the import and export for every value that has to balance. Copying instead is allowed, but
the result is marked as a copy, and the copy can't be spent while the original still can.

Exports follow the bridge's write rules: they go through the same step that edits the save, and
never into a save that can't hold them, such as a world that no longer loads.

## 5. Tracking

Imports and exports form a graph of dependencies: save values into characters, characters back
into saves, characters into each other. When a save changes (a new commit in the player's
[git-managed Sims directory](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/soul-city.md#git-managed-user-sims-directory)),
everything that depends on it is resolved again. An export that feeds an import that feeds the
same export is a loop, and the bridge refuses it when it's created, naming the loop.

## 6. Defaults that come with a bridge

Every game bridge comes with a default set of imports and exports that suits that game. On the
first day with a new game you get them already working: a Sims household brings its funds and
its Sims' personalities, skills and relationships, each to a sensible place on the character.
You can disable any of them, change their parameters, copy one and change the copy, or write
your own. The bridge's set is a prototype the character inherits from, so a player's changes
are overrides on top of it, and when a bridge improves its defaults, everyone who hasn't
overridden them gets the improvement.

## 7. Order of work

1. Defaults, no editor. The Sims 1 bridge ships its default set as files, on by default, with
   funds and personality first. Players can read the files and edit them by hand.
2. Tracking: hashes, staleness, live updates from the git-managed Sims directory, paired exports
   for funds.
3. The editor: browse a save's cooked tree (and the raw one beneath it), pick a value, pull it
   into a character, and set the converter, its parameters and when it updates.
4. More bridges, each with its own defaults: Micropolis first, then the games in
   [federation-peer-games.md](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/federation-peer-games.md).

## See also

- [SOUL-MODEL.md](SOUL-MODEL.md#inheritance-optional-depth): imports from archetype wells, on a soul or a mind.
- [CHARACTER-ENDOSYMBIOSIS.md](CHARACTER-ENDOSYMBIOSIS.md): membranes and exchange rates.
- [SOUL-BRIDGES.md](SOUL-BRIDGES.md): the operations on a save file, and conservation.
- [PORTABLE-NPCS.md section 6, customs](PORTABLE-NPCS.md#6-customs-the-trolls-luggage): value depends on the world.
- MicropolisCore's [soul-city.md](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/soul-city.md): where it is built.
