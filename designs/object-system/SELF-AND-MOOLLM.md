# Self and MOOLLM: directories as prototype objects

If you already organize AI work as folders of plain text, MOOLLM adds one rule: treat each
directory as an object. A directory is an object, each file in it is a slot (a named value), an
`inherits:` list names the prototypes it inherits from, copying a directory makes a new instance,
and the instance stores only what differs from its prototype. When a reader, human, model or
script, wants a slot the object doesn't have, it looks in the parents, in the order listed, and
takes the first one it finds.

The rule comes from [Self](https://en.wikipedia.org/wiki/Self_(programming_language)), the
language David Ungar and Randall Smith designed at Xerox PARC and Stanford
([*Self: The Power of Simplicity*](https://bibliography.selflanguage.org/_static/self-power.pdf),
OOPSLA '87). Self has no classes. There are only objects, each object has slots, and some slots
point to parent objects that lookups fall through to.

## An example from this repo

The Hunt the Wumpus maze in [adventure-4](../../examples/adventure-4/maze/) has two bottomless
pits. One prototype file describes what a bottomless pit is and does, and each pit is a short
file that inherits it:

```
examples/adventure-4/characters/fictional/wumpus-snorax/hazards/BOTTOMLESS-PIT.yml   229 lines, the prototype
examples/adventure-4/maze/room-c/pit.yml                                              24 lines
examples/adventure-4/maze/room-g/pit.yml                                              23 lines
```

The whole of the first pit's identity is its differences:

```yaml
# examples/adventure-4/maze/room-c/pit.yml (abridged)
inherits: [../../characters/fictional/wumpus-snorax/hazards/BOTTOMLESS-PIT.yml]

instance:
  name: The Whispering Maw
  shape: jagged
  edges: crumbling
  location: near east wall

memory:
  fallen: 7
```

Everything else, the draft warning in neighboring rooms, what happens when you walk in, how
many pits a maze gets, comes from the prototype. Game moves are file operations, as the
prototype's own comments list them: adding a pit is creating `room-x/pit.yml` pointing at the
prototype; covering one is `mv room-c/pit.yml room-c/pit-covered.yml`; resetting is deleting
the instance files.

The lookup is deterministic, so it's a script, not a prompt.
[resolve.py](../../skills/prototype/scripts/resolve.py) answers it:

```
$ python3 skills/prototype/scripts/resolve.py lookup examples/adventure-4/maze/room-c/pit.yml hazard
found: .../wumpus-snorax/hazards/BOTTOMLESS-PIT.yml  via ../../characters/fictional/wumpus-snorax/hazards/BOTTOMLESS-PIT.yml
  hazard = {canon: wumpus-1, id: bottomless-pit, mobile: false, on_enter: death, ...}
```

An object can have several parents. Bella Goth in
[soul-city](../../examples/soul-city/characters/bella-goth/CHARACTER.yml) inherits from two
skills, in order:

```yaml
inherits:
  - skills/character
  - skills/mind-mirror
```

A slot found in `skills/character` wins over one in `skills/mind-mirror`. The full rules (what
counts as a slot, how directories, files and objects inside YAML files are addressed, which
older spellings such as `parents:` are still read) are in [SCHEMA.md](SCHEMA.md). A small test
object graph with a table of lookups and why each one resolves the way it does is in
[skills/prototype/examples/lookup](../../skills/prototype/examples/lookup/README.md).

Related pages: [LATENT-SPACE-INHERITANCE.md](LATENT-SPACE-INHERITANCE.md) covers parents that
aren't files; [YOUTRACKDB-VS-MOOLLM.md](YOUTRACKDB-VS-MOOLLM.md) compares this with a database
that has inheritance; [LIVE-OBJECTS-EXAMPLES.md](LIVE-OBJECTS-EXAMPLES.md) lists objects in use;
[ANNOTATED-BIBLIOGRAPHY.md](ANNOTATED-BIBLIOGRAPHY.md) describes each YAML file cited below.
Index: [README.md](README.md).

## The mapping

| Self | MOOLLM |
|------|--------|
| Object | Directory (or a single YAML file) |
| Slot | File in the directory (or key in the YAML) |
| Parent slot | An entry in `inherits:` |
| Clone | `cp -r` |
| Listing an object's slots | `ls` |
| Message send | Read the slot; if it's absent, follow the parents in order |
| The world | The repo, with git history as the record of every change |

Each instance contains only its overrides, so it's small and you can diff it against its
prototype to see what is special about it. [empathic-templates](../../skills/empathic-templates/)
applies the same idea to schemas: instances carry only their differences, and that list of
differences doubles as the audit trail
([SKILL-SECURITY-ARCHITECTURE](../SKILL-SECURITY-ARCHITECTURE.md)).

An object's identity is its location. Moving a directory renames the instance, and copying it
makes a sibling ([cauldron CARD, `identity_through_location`](../../skills/cauldron/CARD.yml)).

## Why Self

Self is the smallest object model that works: copy an object, change some slots, and let
everything else fall through to the parents. Class-based systems can be built out of those
operations (Ungar, Chambers, Chang and Hölzle, *Organizing Programs Without Classes*, 1991), and
the reverse is much harder. A model that has read Java, JavaScript, Python and Lua has seen all
of them, and they all reduce to the same few moves:

- **JavaScript**: `Object.create()` is Self's delegation with a single parent.
- **Lua**: a metatable's `__index` is delegation.
- **NeWS object-oriented PostScript and TNT**: ordered `/Parents` lists with multiple
  inheritance, in shipped window-system code (see the NeWS section below).
- **HyperCard**: a message goes from button to card to stack, as a MOOLLM lookup goes from object
  to room to parent directory.
- **Lisp Machine Flavors and CLOS**: mixins are multiple parents.
- **COM**: `QueryInterface` asks whether an object supports an interface, as `test -e
  dir/CHARACTER.yml` does here ([DIRECTORY-AS-IUNKNOWN](../DIRECTORY-AS-IUNKNOWN.md)).
- **Wyvern**: Steve Yegge's multiplayer game, where every object is a property list with one
  parent "archetype", designed before he had heard of Self. He wrote it up as
  ["The Universal Design Pattern"](http://steve-yegge.blogspot.com/2008/10/universal-design-pattern.html)
  (2008).

Self also has a history of being fast because it is small. Before Self, Ungar worked at Berkeley
on [SOAR, Smalltalk On A RISC](https://dl.acm.org/doi/10.1145/800015.808182) (ISCA '84), with
David Patterson, his thesis advisor, as a co-author. His dissertation, *The Design and Evaluation
of a High-Performance Smalltalk System*, won the 1986 ACM Doctoral Dissertation Award. The
approach was the RISC one: find the few operations everything else depends on and make those
fast. Self applies it to the object model, and the compiler work done on Self later went into
Java's HotSpot and JavaScript's V8.

## Multiple parents, in order

Unlike JavaScript's single chain, an `inherits:` entry is a list
([skills/prototype](../../skills/prototype/SKILL.md)). Lookup checks the object's own slots,
then each parent depth-first in the order listed, and the first match wins. A skill can inherit
from a character prototype and a room prototype at once. There's no linearization algorithm to
learn; you read the list left to right.

### Named parents

Self writes a parent as an ordinary named slot with an asterisk, such as `parent*` or
`traits*`. The name says what the parent is for, and you change one parent by assigning that one
slot. YAML allows a trailing `*` in an unquoted key (it only treats a leading `*` as special), so
the Self notation works as is:

```yaml
# skills/prototype/examples/lookup/biscuit/OBJECT.yml
traits*: ../cat        # Self-style named parent slot
mood*: ../sleepy       # reassign this one to change mood, traits untouched
name: Biscuit
```

Named parents have practical advantages over a positional list. You can say which parent should
answer when two of them have the slot. You can change one parent without touching the others.
And in git, two branches that each add a named parent merge cleanly, where the same edits to a
list conflict on line order. A YAML map keeps its keys in the order written, so named parents
still have a lookup order.

A further step is a single parent slot that points to a file listing several parents.
`PROTOTYPES.yml` works this way: replace the file and you replace the whole set of parents at
once. A set of parents chosen to fit a situation is close to what [Korz](../korz/README.md)
calls a context.

### Two ways an object gets its defaults

In Self a parent slot holds the parent object. In MOOLLM a parent entry is a reference: a
relative path, a URL, a skill name, or a plain description such as "Garfield, the comic-strip
cat". The first kinds resolve to files. The last kind has no file, and resolve.py lists it as
unresolved for the model to answer from what it already knows
([LATENT-SPACE-INHERITANCE](LATENT-SPACE-INHERITANCE.md)).

The directory tree supplies a second set of defaults, by where a file sits:

- **Walking up for registries.** A bare name is resolved by climbing the directory tree to the
  nearest `skills/` or `characters/` directory that defines it, the way variables in nested
  scopes shadow outer ones.
- **Plural container directories.** A directory with a plural name (`skills/`, `characters/`,
  `rooms/`) holds objects of one kind. It can carry an `INTERFACE.yml` or `CONTAINER.yml` with
  defaults its children get, so the children only carry their differences
  ([DIRECTORY-AS-IUNKNOWN](../DIRECTORY-AS-IUNKNOWN.md)).

So a file inherits from what its `inherits:` list points at, and from where it sits.

## Anti-taxonomy

The [prototype skill](../../skills/prototype/GLANCE.yml) calls this anti-taxonomy: don't start
with a tree of abstract categories (`Thing → Animal → Dog → Labrador`). Start with concrete
objects and link them to whatever they share (`biscuit ←→ labrador-traits ←→ friendly-traits`).
Add an abstract parent only when you need one, and then you can often name one the model
already knows instead of writing it ([LATENT-SPACE-INHERITANCE.md](LATENT-SPACE-INHERITANCE.md)).

## The Lisp lineage

The Lisp Machine object systems are the other ancestors:

- **Flavors** (Howard Cannon, MIT, around 1979) introduced mixins and method combination:
  `:before`, `:after` and `:around` methods composed from several parents. MOOLLM's ordered
  `inherits:` list is a mixin list. Its always-on skills, such as
  [no-ai-slop](../../skills/no-ai-slop/), which apply to every response, behave like `:around`
  methods.
- **CLOS** (Bobrow, DeMichiel, Gabriel, Keene, Kiczales, Moon), from New Flavors and Xerox's
  CommonLoops, added generic functions with multiple dispatch: a method chosen by the types of all
  its arguments, not just the first. CLOS orders a class's ancestors with a class precedence
  list; MOOLLM uses the simpler first-match rule.
- **The metaobject protocol** (Kiczales, des Rivières and Bobrow, *The Art of the Metaobject
  Protocol*, 1991) implements the object system in itself, so you can change how lookup works by
  subclassing it. MOOLLM's equivalent is that its lookup rules are ordinary files in the same
  repo ([DIRECTORY-AS-IUNKNOWN §Meta-Object Protocol](../DIRECTORY-AS-IUNKNOWN.md)).

MOOLLM doesn't reimplement these. When a design calls for one, naming it ("Flavors mixins",
"CLOS generic functions") is usually enough for the model to apply what it knows about it
([LATENT-SPACE-INHERITANCE.md](LATENT-SPACE-INHERITANCE.md)).

## Drescher's schema mechanism

Gary Drescher's MIT thesis under Marvin Minsky, *Made-Up Minds: A Constructivist Approach to
Artificial Intelligence* (MIT Press, 1991), describes a program that learns from experience
through units of the form context, action, result. It keeps statistics on whether a result
follows an action more often than chance, adds context to schemas that are unreliable, and
invents hidden-state items when nothing it can observe explains a pattern. Henry Minsky
reimplemented the mechanism in Python at Leela AI, which he co-founded with Cyrus Shaoul and
Milan Minsky. The chain of sources is in
[skills/leela-ai/reference/drescher-lineage.yml](../../skills/leela-ai/reference/drescher-lineage.yml)
(described in
[ANNOTATED-BIBLIOGRAPHY.md](ANNOTATED-BIBLIOGRAPHY.md#drescher-lineage--the-piaget-to-leela-chain-with-sources)).

Drescher's items were bits with no meaning attached. With a language model reading them, the
contexts, actions and results can be sentences, which is the extension
[schema-mechanism](../../skills/schema-mechanism/GLANCE.yml) makes.
[schema-factory](../../skills/schema-factory/) splits the work the same way as resolve.py:
deterministic Python does the linting, ingesting and bundling of context, and the model does the
synthesis. Its worked example is
[Henry Minsky's blocksworld](../../skills/schema-factory/examples/henry-minsky-blocksworld.yml).
Minsky's [K-lines](../../skills/k-lines/) and [Society of Mind](../../skills/society-of-mind/)
are skills here too.

## What MOOLLM adds to Anthropic's skill model

Anthropic's Skills are tool definitions written as documentation, and MOOLLM builds on them
([skills/skill](../../skills/skill/SKILL.md) §"Foundation: What We Share with Anthropic" lists
the eight extensions). The ones that matter for the object system:

- **Instantiation.** A MOOLLM skill is a prototype that makes instances.
  `skills/experiment/` holds templates and an `experiments/` directory of instances, each with
  its own state files and history ([artifactory](../../skills/artifactory/)).
- **Multiple inheritance.** Skills declare `inherits:` lists instead of standing alone.
- **Interfaces as files.** UPPERCASE files in a directory are the interfaces it supports. One
  directory can have SKILL, CARD, GLANCE, README, CHARACTER and PROTOTYPES files at once, and
  `ls` shows which ([file-system-object](../../skills/file-system-object/SKILL.md)). Adding one
  file adds an interface: a directory with `ROOM.yml` is a place, and adding `CHARACTER.yml`
  makes it a room you can also talk to. COM needed 128-bit GUIDs because its interface names
  shared one global registry. Here names are scoped by path, so they can be readable words, and a
  readable name like `CHARACTER.yml` also tells the model what the file is.
- **State files.** Skills are stateless instructions; MOOLLM objects keep state in `ROOM.yml`,
  `CHARACTER.yml`, `RUN.yml`, session logs and so on, all in git.

## CARD.yml and The Sims' advertisements

A CARD file is an interface definition, readable YAML where COM had a binary type library
([card skill](../../skills/card/SKILL.md)). It also lists advertisements, a mechanism from
The Sims ([sims-object-model](../sims/sims-object-model.md),
[sims-find-best-action](../sims/sims-find-best-action.md)). Every Sims object advertises what
it offers, such as "satisfies hunger", with a score computed from the Sim's current needs and
personality. When the Sim acts on its own, the game picks the best-scoring advertisement. When
the player clicks the object, the same list appears in a pie menu. Because each object carries
its own advertisements, a new object works in any lot without changes to the game, which is why
thousands of community-made objects could be added.

A MOOLLM advertisement has a `score:` and a `condition:` ("PET-THE-CAT: score 80, condition:
cat is present"), and cards list advertisements before methods, so a reader sees what an object
offers before how it works. The model weighs the advertisements against the situation, with the
number as a starting point; a person browsing the card picks one directly.

## Cheap reflection

Ungar's point about Self is that inspecting an object is just reading its slots, not a
separate metaprogramming facility. In MOOLLM it's opening a file. "What was the author
thinking?" is one file read: a META-PLAN file if someone wrote one, and its absence tells you
no one did ([cauldron META-PLAN §1](../../skills/cauldron/META-PLAN.md)). Because it's cheap,
people and models actually do it.

## Names and layout tell the reader where to look

When the reader is a model, file names and directory layout decide what it reads next. These
conventions are written for that:

- **The tree is the object graph.** Directories nest the way objects contain each other: repo,
  area, skill or room or character, instances, sessions. A skill's `examples/` sit under it and
  follow its rules. The path is the identity
  ([cauldron's `identity_through_location`](ANNOTATED-BIBLIOGRAPHY.md#cauldron-card--identity-through-location-and-the-patron)).
- **File names are search keys.** A well-named file tells a reader what it holds before it is
  opened, so a directory listing works as a menu
  ([yaml-jazz](../../skills/yaml-jazz/GLANCE.yml)). Pirolli and Card call this kind of cue
  [information scent](https://en.wikipedia.org/wiki/Information_foraging).
- **Most significant part first** ([skills/skill CARD, `directories_as_advertisements`](../../skills/skill/CARD.yml)):
  `2026-01-24-description.yml` sorts by date, `RUN-001-name.yml` by sequence, so a sorted `ls`
  reads as an outline. `example1.yml` tells you nothing.
- **UPPERCASE is interface, lowercase is content.** `SKILL.md`, `CARD.yml`, `GLANCE.yml`,
  `ROOM.yml` and `CHARACTER.yml` say what the directory supports; lowercase files are the
  material itself.
- **Read in order of detail.** GLANCE (is this relevant?), then CARD (what can it do?), then
  SKILL (how does it work?), then README (why was it built?). Don't load a level without reading
  the one above. Most questions are settled at GLANCE, a file of about 70 lines, and the
  1000-line SKILL file is read only when the task is centered on that skill. It's the same idea
  as storing a texture at several resolutions and drawing distant objects with the small one.

With these conventions the repo needs no registry or index server: names, listings and the
reading order do that job.

## The Densmore–Rosenthal patent and NeWS

**The patent.**
[US5187786A](https://patents.google.com/patent/US5187786A/en), *"Method and apparatus for
implementing a class hierarchy of objects in a hierarchical file system"*, by Owen Densmore and
David Rosenthal at Sun Microsystems, was filed in 1991, granted in 1993 and expired in 2011. It
implements Smalltalk-style classes with nothing but Unix directories and files: a class is a
directory, a method is a file in it, an instance is a directory of instance-variable files, a
`path` file in each class lists what it inherits from, and messages are sent from the shell
(`SEND aF001 methodA args`). It needs no extra file attributes, which is why it also works in
git, which doesn't store them. [repo-as-everything.md](../korz/repo-as-everything.md) goes
through the patent in detail. It is a direct ancestor of
[DIRECTORY-AS-OBJECT](../../kernel/DIRECTORY-AS-OBJECT.md) and the
[file-system-object](../../skills/file-system-object/SKILL.md) skill.

**NeWS object-oriented PostScript** (Densmore, Sun, from 1986). Densmore wrote the class system
for NeWS, James Gosling and David Rosenthal's PostScript window system: classes as dictionaries
on PostScript's dictionary stack, method lookup by walking the stack. NeWS 1.0 had one parent
per class; TNT added ordered `/Parents` lists, multiple inheritance and lookup caches, the same
shape as MOOLLM's ordered `inherits:`
([LINGUISTIC-MOTHERBOARD](../postscript/LINGUISTIC-MOTHERBOARD.md) §"Owen Densmore";
[Densmore's 1986 Monterey paper](https://donhopkins.com/home/monterey86.pdf);
[The NeWS Book](https://donhopkins.com/home/The_NeWS_Book_1989.pdf), ch. 6).

**TNT, The NeWS Toolkit** (Densmore, Gosling, Hopkins and others, Sun, from 1988), was a full UI
toolkit in that object system: windows, buttons, menus, pie menus and an X11 window manager.

**HyperLook** (Arthur van Hoff and Don Hopkins, Turing Institute, Glasgow, 1989–92) was a
HyperCard-like environment built on NeWS, with real multiple-inheritance objects and
PostScript graphics, and networked
([HyperLook history](https://donhopkins.medium.com/hyperlook-nee-hypernews-nee-goodnews-99f411e58ce4)).
Don Hopkins ported Will Wright's SimCity to it, with the game made of live, editable objects
([don-hopkins-projects](../don-hopkins-projects.md);
[VISUAL-PROGRAMMING-LINEAGE](../VISUAL-PROGRAMMING-LINEAGE.md)).

Related: [GARNET-AMULET-PROTOTYPE-SYSTEM](../GARNET-AMULET-PROTOTYPE-SYSTEM.md) (Brad Myers's
prototype and constraint systems in Lisp at CMU) and [MOO-HERITAGE](../MOO-HERITAGE.md)
(LambdaMOO: live objects, building from inside the world, delegation).

**OpenLaszlo and instance-first development** (Laszlo Systems, from 2001). At Laszlo, Don
Hopkins worked with Oliver Steele and Henry Minsky on OpenLaszlo's prototype-based LZX
language. Steele's [*Classes and Prototypes*](https://blog.osteele.com/2004/03/classes-and-prototypes/)
(2004) describes instance-first development: "implement functionality for a single instance,
then refactor the instance into a class… This avoids premature abstraction… It's easier to
generalize from two examples than from one." MOOLLM's version is
[play-learn-lift](../../skills/play-learn-lift/SKILL.md): work with a concrete instance, learn
where it varies, and turn it into a skill only when a second real use exists.

## Primary sources

The Self bibliography holds nearly every paper as a PDF:
[bibliography.selflanguage.org](https://bibliography.selflanguage.org/)

- [Self: The Power of Simplicity (Ungar & Smith, OOPSLA '87 / LaSC '91, PDF)](https://bibliography.selflanguage.org/_static/self-power.pdf):
  objects, slots, message sends and delegation; even reading a variable is a message send.
- [Architecture of SOAR: Smalltalk on a RISC (Ungar, Blau, Foley, Samples, Patterson, ISCA '84)](https://dl.acm.org/doi/10.1145/800015.808182)
- *Organizing Programs Without Classes* (Ungar, Chambers, Chang, Hölzle, LaSC '91): how to build
  class-like structure from prototypes.
- [Self (Ungar & Smith, HOPL III, 2007, PDF)](https://worrydream.com/refs/Ungar_2007_-_Self_(HOPL).pdf):
  the authors' retrospective.

The compiler papers: *An Efficient Implementation of SELF* (Chambers, Ungar, Lee, OOPSLA '89);
*Polymorphic Inline Caches* (Hölzle, Chambers, Ungar, ECOOP '91); *Debugging Optimized Code with
Dynamic Deoptimization* (Hölzle, Ungar, PLDI '92). All are on the bibliography site.

Randall Smith's papers:

- [Experiences with the Alternate Reality Kit (Smith, CHI+GI '87, PDF)](https://worrydream.com/refs/Smith_R_1987_-_Experiences_With_The_Alternate_Reality_Kit,_An_Example_of_the_Tension_Between_Literalism_and_Magic.pdf),
  from PARC, before Self
- *Programming as an Experience: The Inspiration for Self* (Smith & Ungar, ECOOP '95)
- *Directness and Liveness in the Morphic UI Construction Environment* (Maloney & Smith, UIST '95)
- *Us: A Simple and Unifying Approach to Subjective Objects* (Smith & Ungar, TAPOS '96), which
  lets an object answer differently depending on who is asking. It leads to
  [Korz (Ungar, Ossher, Kimelman, Onward! 2014, PDF)](https://worrydream.com/refs/Ungar_2014_-_Korz_Simple,_Symmetric,_Subjective,_Context-Oriented_Programming.pdf);
  see [designs/korz](../korz/README.md).

Video: [Self: The Movie (1995)](https://www.youtube.com/watch?v=Ox5P7QyL774);
[Self and Self: Whys and Wherefores (Ungar, Stanford EE380, 2009)](https://www.youtube.com/watch?v=3ka4KY7TMTU).

## Next

Self's prototypes were objects in memory. MOOLLM keeps them as files in git, and lets a parent
be a name with no file behind it, which the model fills in from what it already knows. That is
the subject of [LATENT-SPACE-INHERITANCE.md](LATENT-SPACE-INHERITANCE.md).
