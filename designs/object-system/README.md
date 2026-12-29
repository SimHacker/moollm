# MOOLLM Object System

MOOLLM objects work like objects in the [Self](https://en.wikipedia.org/wiki/Self_(programming_language))
language: there are no classes. You make a new object by copying an existing one (its
prototype), change what's different, and let everything else be looked up in its parents. In
MOOLLM an object is a directory or a YAML file, and its parents are listed in the file. A parent
can be another file, or the name of something the model already knows, such as a well-known
character or protocol; the model fills in what the name implies. The pages below describe how
this works, where it came from, and where it falls short.

## The docs

| Doc | What it covers |
|-----|------|
| [SELF-AND-MOOLLM.md](SELF-AND-MOOLLM.md) | The mechanism and where it came from: Self, Lisp object systems, NeWS and HyperLook, Gary Drescher's schema mechanism, and COM. What MOOLLM adds to [Anthropic's skill format](https://docs.anthropic.com/en/docs/agents-and-tools/agent-skills/overview): skills that can be copied into instances, multiple parents, and marker files that say which interfaces an object supports. How file and directory names steer what the model reads next. |
| [SCHEMA.md](SCHEMA.md) | The standard form of an object: files, interfaces, the `inherits:` list, views, objects inside objects, and how defaults cascade. Checked by `skills/prototype/scripts/resolve.py lint --strict`. |
| [VOCABULARY-CLUSTERS.md](VOCABULARY-CLUSTERS.md) | The different YAML keys used for the same idea across the repo (delegation, cascade, placement and others), counted, with options for merging them. Work in progress: [tasks/objsys-001](tasks/objsys-001-reconcile-vocabularies.yml). |
| [LATENT-SPACE-INHERITANCE.md](LATENT-SPACE-INHERITANCE.md) | Parents that are names instead of files: what a named parent gives you, how to choose names, and how it goes wrong. |
| [YOUTRACKDB-VS-MOOLLM.md](YOUTRACKDB-VS-MOOLLM.md) | A comparison with JetBrains' [YouTrackDB](https://github.com/JetBrains/youtrackdb), an object-oriented graph database with classes: what each does better, and what MOOLLM could borrow. |
| [LIVE-OBJECTS-EXAMPLES.md](LIVE-OBJECTS-EXAMPLES.md) | The object system in use in two public projects: Soul City in [MicropolisCore](https://github.com/SimHacker/MicropolisCore), and the adventure-4 example world. |
| [DUBLIN-CORE-AND-THE-ADVENTURE-COMPILER.md](DUBLIN-CORE-AND-THE-ADVENTURE-COMPILER.md) | A small strict core that ordinary programs can run, under the free-form description that only a model reads, after the [Dublin Core](https://en.wikipedia.org/wiki/Dublin_Core) metadata standard. Conditions written in English are compiled by the model into JavaScript (`guard_js`). Compared with [Scott Adams](https://en.wikipedia.org/wiki/Scott_Adams_(game_designer))' adventure games. |
| [HOMOICONICITY.md](HOMOICONICITY.md) | Whether MOOLLM keeps code and data in the same form, as Lisp and [PostScript](https://en.wikipedia.org/wiki/PostScript) do ([homoiconicity](https://en.wikipedia.org/wiki/Homoiconicity)). Mostly yes. The exceptions are the model's weights and the context it was given, which aren't in the repo. Also covers PostScript's dictionary stack, which made the running environment itself data. |
| [ENDOSYMBIOSIS.md](ENDOSYMBIOSIS.md) | Building by including whole working programs in their original language, the way early cells took in bacteria that kept their own DNA ([symbiogenesis](https://en.wikipedia.org/wiki/Symbiogenesis)). Examples from the adventure world. |
| [HUMANSPLAINING.md](HUMANSPLAINING.md) | Wasting the model's context explaining things it already knows, or inventing a private language where a known one would do. Argues that limits on what code can do belong in the runtime, not in the language. |
| [COM-AND-ITS-FAMILY.md](COM-AND-ITS-FAMILY.md) | Microsoft's COM, from Don Hopkins' Hacker News explanations since 2016, refined and brought up to date: VBX, QueryInterface, OLE, dual interfaces, DCOM, COM vs SOM, IFC and Bongo in 1996, Mozilla's XP/COM and deCOMtamination, and WebAssembly's component model. |
| [AFTER-MVC.md](AFTER-MVC.md) | What should come after model-view-controller, from Don Hopkins's conversations with Alan Kay, Brian Harvey and others (2011 to 2018) and his Hacker News comments: views as watchers, the controller nobody can define, maintaining constraints, Garnet and OpenLaszlo, Oliver Steele's instance-first development, Svelte, prototypes after Henry Lieberman, and Etoys' tiles. |
| [ANNOTATED-BIBLIOGRAPHY.md](ANNOTATED-BIBLIOGRAPHY.md) | Every YAML file these pages cite, described in prose, with links to the files. |

Suggested order: SELF-AND-MOOLLM, then LATENT-SPACE-INHERITANCE, then the comparisons. Use the
bibliography when a citation points into a YAML file you don't want to open.

Primary sources in [`sources/`](sources/):

| Source | What it is |
|---|---|
| [2016-com-synopsis.md](sources/2016-com-synopsis.md) | Don Hopkins' summary of Microsoft [COM](https://en.wikipedia.org/wiki/Component_Object_Model), posted to [Hacker News in 2016](https://news.ycombinator.com/item?id=12975257) and archived verbatim. It covers `QueryInterface` (asking an object at run time whether it supports an interface), dual interfaces, why COM's dependence on tooling hurt it, and the suggestion to target the JavaScript engine directly instead of a component layer, which [the kernel](../../kernel/SELFISH-COM-IMPLEMENTATION.md#why-javascript-not-wasm) now does. |

There is also a video of Don Hopkins reading this page with commentary:
[MOOLLM Designs: Object System README](https://www.youtube.com/watch?v=0uBO6ZAcVTE). The
corrected transcript is in
[readings/2026-07-14-object-system-readme-reading.md](readings/2026-07-14-object-system-readme-reading.md),
and a [timestamped YAML file](readings/2026-07-14-object-system-readme-reading.yml) lists the
links and definitions to show at each point in the video.

## Where the ideas come from

- [Self](https://en.wikipedia.org/wiki/Self_(programming_language)) (David Ungar and Randall
  Smith, 1987): copy an object, override some slots, delegate the rest to parents. Everything
  else in MOOLLM's object system can be expressed in these terms.
- [SOAR](https://dl.acm.org/doi/10.1145/800015.808182) (Smalltalk on a RISC, Berkeley, 1984):
  the habit of keeping the set of primitives small, which Self grew out of.
- [Flavors](https://en.wikipedia.org/wiki/Flavors_(programming_language)),
  [CLOS](https://en.wikipedia.org/wiki/Common_Lisp_Object_System) and the
  [Metaobject Protocol](https://en.wikipedia.org/wiki/The_Art_of_the_Metaobject_Protocol): Lisp
  object systems with mixins, multiple dispatch, and an object system you can change from inside.
- [NeWS](https://en.wikipedia.org/wiki/NeWS), [The NeWS Toolkit](https://en.wikipedia.org/wiki/The_NeWS_Toolkit)
  and [HyperLook](https://hyperties.org/machine/applications/hyperlook/): an object-oriented
  PostScript window system with multiple inheritance, and a HyperCard-like environment built on
  it, in which SimCity ran with its interface as editable objects.
- Owen Densmore and David Rosenthal's patent
  [US5187786A](https://patents.google.com/patent/US5187786A/en) (filed 1991), "implementing a
  class hierarchy of objects in a hierarchical file system".
- [Gary Drescher](https://en.wikipedia.org/wiki/Gary_Drescher)'s schema mechanism, from his book
  *Made-Up Minds* (1991), later continued by [Leela AI](https://leela.ai). In MOOLLM the language
  model supplies the everyday knowledge those systems had to learn from scratch.
- [Marvin Minsky](https://en.wikipedia.org/wiki/Marvin_Minsky)'s
  [*Society of Mind*](https://en.wikipedia.org/wiki/Society_of_Mind) and
  [K-lines](https://en.wikipedia.org/wiki/K-line_(artificial_intelligence)) (a cue that brings
  back a whole set of related ideas). In MOOLLM, a name works as that cue for the model.
- [COM](https://en.wikipedia.org/wiki/Component_Object_Model): one object, many interfaces. In
  MOOLLM, asking whether an object supports interface `FOO` amounts to checking whether
  `<dir>/FOO.yml` exists.

## Skills implementing this

[prototype](../../skills/prototype/) · [object](../../skills/object/) ·
[artifactory](../../skills/artifactory/) · [skill](../../skills/skill/) (the skill that
describes skills) · [file-system-object](../../skills/file-system-object/) ·
[k-lines](../../skills/k-lines/) · [society-of-mind](../../skills/society-of-mind/) ·
[incarnation](../../skills/incarnation/) · [character](../../skills/character/) ·
[empathic-templates](../../skills/empathic-templates/) ·
[schema-mechanism](../../skills/schema-mechanism/) · [schema-factory](../../skills/schema-factory/) ·
[schema](../../skills/schema/) · [leela-ai](../../skills/leela-ai/)

Kernel: [DIRECTORY-AS-OBJECT](../../kernel/DIRECTORY-AS-OBJECT.md) ·
[SELFISH-COM-IMPLEMENTATION](../../kernel/SELFISH-COM-IMPLEMENTATION.md) ·
[constitution-core](../../kernel/constitution-core.md)

Earlier design notes: [SELF-ISH-INFLUENCES](../SELF-ISH-INFLUENCES.md) ·
[GARNET-AMULET-PROTOTYPE-SYSTEM](../GARNET-AMULET-PROTOTYPE-SYSTEM.md) ·
[PROTOTYPE-FRAGMENT-CONFIG](../PROTOTYPE-FRAGMENT-CONFIG.md) ·
[DIRECTORY-AS-IUNKNOWN](../DIRECTORY-AS-IUNKNOWN.md) · [MOO-HERITAGE](../MOO-HERITAGE.md) ·
[LINGUISTIC-MOTHERBOARD](../postscript/LINGUISTIC-MOTHERBOARD.md) ·
[VISUAL-PROGRAMMING-LINEAGE](../VISUAL-PROGRAMMING-LINEAGE.md) ·
[SKILL-SECURITY-ARCHITECTURE](../SKILL-SECURITY-ARCHITECTURE.md) ·
[cauldron META-PLAN](../../skills/cauldron/META-PLAN.md), where several of these ideas were
first tried
