# The Tagsonomy Compiler

*Don Hopkins · September 2026*

**Thesis:** Nondeterminism belongs at build time. An LLM reads a corpus and proposes the flexible
parts (titles, synonyms, definitions, tags, parent categories), and the build crystallizes them
into a static artifact that is navigable with one lookup, with no model, no server and no API key.
When the taxonomy needs renegotiating, you melt it back into its editable form and recompile.

The pattern is not speculative. It shipped four times in this lineage between 1977 and 1989, on
hardware that could not have afforded anything else. The LLM changes only the flexible end,
where the source is written and proposed.

---

## Where the terms come from

From the Korz discussion, describing CAM-6 (a cellular automata machine; Korz is David Ungar,
Harold Ossher and Doug Kimelman's language for context-oriented programming, Onward! 2014):

> CAM-6 even shipped the compiler: rules written expressively in Forth, crystallized down into total
> lookup tables. That's exactly the pipeline I want with LLMs — describe the rule in Korz's
> subjective, guarded, dimensional terms, let the model crystallize it into a strict kernel (lookup
> table, or WebGPU compute shader), and when a guard needs renegotiating, **melt it back up and
> recompile.**

Crystallize and melt are the two operations. Everything below applies that pair to meaning
instead of to cellular automata rules. The flexible end also gives authors something the same
passage describes: a guard like `neighborhood: glider-head` instead of enumerating cells. *"Nobody
says 'dead cell with three live neighbors'; they say glider."* Tagsonomy has the same property.
Nobody says "the article whose title matches this string"; they say "the Hubble piece with the
exploded diagram".

## Four precedents

### 1. MDL Zork: aliases intern to one object, and names fit in one word

`makstr.mud` defines three parallel synonym operators, each scoped to its own hash table:

| Operator | Table | Namespace |
|---|---|---|
| `SYNONYM` | `WORDS-POBL` | nouns and general vocabulary |
| `VSYNONYM` | `ACTIONS-POBL` | verbs |
| `DSYNONYM` | `DIRECTIONS-POBL` | directions |

Each works the same way: look the canonical name up once, then point every alias at the
identical value:

```mdl
<DEFINE SYNONYM (N1 "TUPLE" N2 "AUX" VAL (WORDS ,WORDS-POBL))
    <COND (<SET VAL <PLOOKUP .N1 .WORDS>>
           <MAPF <> <FUNCTION (X) <PINSERT .X .WORDS .VAL>> .N2>)>>
```

So `north`, `n` and any other alias are not three entries that need reconciling. They are three
keys interned to one object. Synonym resolution has no runtime cost, because it happened at load
time.

The five-character limit is usually described as truncation, but it is a data structure.
`PSTRING` packs characters at 7 bits each into a 36-bit PDP-10 word. The print routine walks bit
positions 29, 22, 15, 8 and 1, which is exactly five characters. A packed name is therefore one
machine word, so comparing two names is a single word compare with no string traversal. The
vocabulary limit and the lookup speed come from the same design decision.

### 2. HyperTIES: the pyramid rungs are separate compilation units

This is verified on disk, with 1988 timestamps, in the local archive. `compile-all.f` is the
build script; each entry names a unit and then its title:

```forth
.compile-definition ./faintobk/faintobk.st0.d
Faint Object Camera
.compile-article ./faintobk/faintobk.st0.a
Faint Object Camera
```

`compiled.f` is the generated FORTH, 5,170 lines, one word per unit. `compiled.exe` is the saved
memory image, 204,592 bytes, dated 1 July 1988. Don's own description of why:

> HyperTIES can subsequently read in the resulting Forth functions, and compile them into memory.
> Then they can be efficiently executed, to produce identical pages as the storyboards interpreted
> from disk, **without the overhead of the formatter reading the storyboards and laying out the
> page.**

Two details generalize. Definitions and articles compile separately, keyed by name, so the
abstract rung and the body rung are independently addressable compiled units. That is why
definition previews were fast enough to show on a single click. And the authoring form was
deliberately different from the browsing form: one file per object for editing, "smushed together
into one big file for browsing time," with PostScript tokenized so it would load faster.

Authoring is interpreted and slow, and browsing is compiled and fast. They are different
artifacts.

See [webtop/hyperties/LINK-RESOLUTION.md](webtop/hyperties/LINK-RESOLUTION.md) for the resolution
protocol this compiles. Zork used three typed namespaces and HyperTIES independently used three
typed namespaces, and MOOLLM's plural typed containers are a third instance of the same design.

### 3. CAM-6: expressive Forth down to total lookup tables

A rule written in readable Forth is crystallized into a table indexed by neighborhood state. The
table is total: every input is enumerated, and nothing is evaluated at run time. The rule
language is the flexible end and the shipped artifact is a table. This precedent is closest in
spirit to the LLM version, because the source form is more expressive than the compiled form
and not merely more convenient.

The artifacts are in this workspace. `CAM6/javascript/CAM6.js` carries the rules across a
hardware original, Toffoli and Margolus's FORTH, Don's C-plus-FORTH simulator, C++, Python and
JavaScript. `jsforth.js` ships a FORTH interpreter in the browser so the original dialect still
runs, and `twgl-full.js` is present for the move to the GPU. The rule definitions survived every
transition, and the interpreters were all replaced. The source's own aside, to use *"old rule
tables generated by Forth if you can find them"*, supports the melt argument: the compiled
artifact outlived its compiler and then became scarce, so the editable definition should be kept
next to the table instead of shipping only the output.

### 4. Scott Adams: the database outlived every interpreter

Adventure International shipped an interpreter plus a portable database, which separated the
engine from the world. As a result the data files still run, decades later, on interpreters
nobody had written yet when the games were authored. Porting meant reimplementing a small
interpreter, never re-authoring the content.

That is the archival argument for crystallizing: a compiled artifact with a documented format
outlives its runtime, and a live service does not.

## The ground-up version

The seeds are not documents. They are utterances with a location and a timestamp. This part is
already designed, in the eBike Safari pack (a bicycle-ride app in the Will Wright Show For Food
archive), where it is called an impression rather than a seed.
[`speech-track.md`](https://github.com/SimHacker/WillWrightShowForFood/blob/main/apps/ebike-safari/design/speech-track.md)
splits speech into two tiers, and the second is the compiler's input:

- **Commands** are addressed speech, interpreted immediately. *"Hey ebike, remember here."*
- **Impressions** are unaddressed keywords and exclamations, recorded now and interpreted later,
  timestamped onto the same ride track as GPS, photos, scrobbles and gestures.

An impression works as a seed because interpretation is deferred. You are riding and say what
you see. The utterance is recorded at the place where it was spoken, and nothing has been decided
about what it means.

The growth is also already designed, in
[`semantic-taxonomy-pyramid.md`](https://github.com/SimHacker/WillWrightShowForFood/blob/main/apps/ebike-safari/design/semantic-taxonomy-pyramid.md).
The LLM compresses payloads into specific and abstract tags, with yaml-jazz comments weighted
double. Near-duplicate tags merge by embedding distance, and when a cluster's mass passes a
threshold the model proposes a parent tag, which becomes a node one level up. There is no central
ontology: *"New meme pees L0; if popular, parent tag emerges without committee."* The result is a
lexicon built from the bottom up out of peers' yaml-jazz.

The plant metaphor maps onto stages that exist:

| Stage | What it is | Where |
|---|---|---|
| **seed** | a GPS-located, timestamped impression, uninterpreted | `speech-track.md`, [souvenirs](webtop/DISPENSERS-AND-SOUVENIRS.md) |
| **soil** | the street, building, and civic context it landed in | `city-record.md`, the street graph |
| **germination** | LLM proposes tags, synonyms, a definition | `semantic-taxonomy-pyramid.md` |
| **vegetation** | tags accrue mass, merge, coalesce into parents | taxonomy tick |
| **pruning** | human confirms; collisions linted | this document |
| **fruit** | the crystallized artifact: title, synonyms, definition, static index | the build |

The loop closes because fruit contains seeds. A distilled card can itself be planted elsewhere,
which is transclusion (including one document's text in another), reached from the garden rather
than from Xanadu. The community-garden framing in
[`urban-garden-loop.md`](https://github.com/SimHacker/WillWrightShowForFood/blob/main/apps/ebike-safari/design/urban-garden-loop.md)
already holds that the plot is shared and the harvest is collective credit, which is a sensible
social default for a corpus many people contribute impressions to.

## Publishing a life's work as a playable adventure

This is the output format. It applies Scott Adams' architecture to a biography instead of a
treasure hunt. The corpus compiles to a database, a small interpreter walks it in the browser,
and the reader moves through it the way players moved through Adventureland.

The pieces already exist. Rooms are directories. Articles have titles, synonyms, definitions and
bodies. Links are phrases in prose that resolve by name. Views are saved, citable positions. The
semantic pyramid supplies VERBOSE, BRIEF and SUPERBRIEF as semantic zoom: the same room described
at three levels of detail, which shipped as a player preference in 1977 and is now a stated
requirement of the adventure skill, extended with `GLYPH` and `INFODUMP` at the ends
([`skills/adventure/SKILL.md` § The rung selector](../skills/adventure/SKILL.md#the-rung-selector)).

It is a game rather than a website because navigation is the interface and the reader's path is
the record of their visit. It is archival because it crystallizes: no server, no key, no
inference at read time, a documented database format, and an interpreter small enough that
someone can write another one in forty years.

Correspondence with Scott exists and he replied: *"BTW I also captured the original Hacker thread
for my biography"*. That is the same instinct from the other direction. See
[`designs/email/letter-to-scott-adams.md`](email/letter-to-scott-adams.md).

## Costs and open problems

**Crystallized artifacts go stale, and melting is the expensive direction.** Melting a taxonomy,
changing it and recompiling means every downstream reference resolves differently. Renaming is
cheap only because synonyms absorb it. Restructuring a parent tag is not cheap, and the four
historical precedents all had small, closed, hand-authored vocabularies where restructuring was
rare. A grown tagsonomy restructures constantly. This is the unsolved part.

**Build-time nondeterminism is still nondeterminism.** Two builds of the same corpus produce
different synonyms and possibly different parents. That is tolerable only if the build output is
committed and diffed as an artifact, so the changes are visible and reviewable and not
regenerated silently. Commit the compiled artifact, not just the source.

**Mass-based coalescence rewards volume.** A parent tag that emerges because a cluster got heavy
means the taxonomy tracks what people talk about most, not what matters most. Engagement ranking
has the same failure. Whatever guards against it is a policy decision and belongs in
`territory/taxonomy/policy.yml` beside `merge_tau` and `coalesce_min_mass`, written down and open
to argument.

**Generated synonyms drift generic and collide silently.** This failure is documented in
[webtop/hyperties/LINK-RESOLUTION.md](webtop/hyperties/LINK-RESOLUTION.md): a reference resolves
to a plausible wrong node. It can be detected at build time as a lint, and that is the only
reason it is survivable.

**A five-character key fit a 36-bit word well and fits prose badly.** Don't copy the
precedents' details. What generalizes is to intern aliases to one object and compile the index.
No specific packing generalizes.

---

## Related

- [webtop/hyperties/LINK-RESOLUTION.md](webtop/hyperties/LINK-RESOLUTION.md): the resolution protocol and the build-time index
- [webtop/hyperties/ARTICLE-SCHEMA.md](webtop/hyperties/ARTICLE-SCHEMA.md): title, synonyms, definition, body as the node contract
- [webtop/GLYPH-BENCHMARK.md](webtop/GLYPH-BENCHMARK.md): the smallest rung, and why generated distinctness needs measuring
- [webtop/README.md](webtop/README.md): the publishing shell this compiles for
- [pie-stack-views/VIEW-STATE-ANCESTORS.md](pie-stack-views/VIEW-STATE-ANCESTORS.md): views as saved, citable positions
- [email/letter-to-scott-adams.md](email/letter-to-scott-adams.md): the correspondence
- WWSFF `characters/david-ungar/korz/case-cellular-automata.md`: crystallization targets, compiling Korz to kernels
- WWSFF `apps/ebike-safari/design/`: `speech-track.md`, `semantic-taxonomy-pyramid.md`, `urban-garden-loop.md`, `city-record.md`
