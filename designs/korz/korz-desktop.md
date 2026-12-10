# A Korz desktop: rebuilding the factory

*Written for David Ungar and the Korz authors, as part of
[Promethean: Self stole fire, Korz stole lightning](promethean-fire-and-lightning.md#rebuilding-the-factory-a-korz-desktop),
and moved here so the letter could stay short. Part of the [Korz cauldron](README.md).*

> The view is not the model.

Paul David's lesson is that the payoff came when the factory was redesigned around the motor,
not when the motor was bolted to the old shaft. In software, the factory floor is the user
interface toolkit, the desktop and the application stack, and all of them are still laid out
along the shaft. An event goes to one receiver, the focused widget. Behavior lives in a widget
class hierarchy. Everything else that decides what should happen, such as the mode, the tool,
the device, the user, the theme, the locale and accessibility needs, gets threaded through by
hand as flags, preference objects and special cases.

A user interface event is already a multidimensional dispatch: which pointer, which button,
over what, in which window, in which mode, for whom. The Korz paper's own IDE examples are user
interface examples: a `drawPixel` guarded on `screenParent` and a location, and a subjective cut
filtered on `isColorblind ≤ true`. So I wonder what a toolkit, a desktop and an application
stack would be like if they were built around context from the start. That's the direction I
want to take this. Here is what I'd build it from, and what I think it might look like.

## First, an IDE worthy of Korz

You built Korz on Self and gave it an interactive development environment in Self's own
environment, and the paper is plain that Korz needs one: it doesn't reify layers, and "relies on
the IDE to group slots as needed"
([what the paper's IDE does](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-INSPECT.md#the-korz-ide-in-the-paper-and-what-it-takes-here)).
I take that as a problem to solve.

For now the IDE here is mostly a language model. The cabinet is text files in directories in
git: YAML and Markdown for designs, TypeScript modules for the seas and slots, JSON for data. That
dovetails with editors like Copilot, where the model gathers any grouping of slots on request,
reads a guard, or explains a dispatch. The model and the editor carry much of the weight your Self
IDE carried, over plain files ([hosting Korz on MOOLLM](korz-prime/hosting-moollm.md)). But I want
to bootstrap an IDE worthy of Korz.

The first small steps are the KORZ panels in the emulators. They show the CPU definition itself,
each slot with its guard, body and code template, and beside it the JavaScript the compiler
generated, each block as a disassembly above its code, with counts and a log of the blocks
dropped when their code changed
([what's built](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-INSPECT.md#built)).
They're read-only. What comes next:

- **One listing for everything.** Tie the KORZ panel into the disassembler, the source and the
  original line-printer listings. The cabinet already maps each line of SYMELEC's 1972 listing to
  its rectangles on the scanned page and outlines the line the program is running
  ([the scan map](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/heinz-lemke/sources/pixie-assembler-listing-1972/README.md#geometric-source-map-scanmap)).
  A slot, the block compiled from it, the instruction it decodes, the source line and the paper
  it was printed on should be one click apart, and editable while the machine runs.
- **Nothing hidden.** Everything the TypeScript Korz objects use under the hood (tables,
  generated dispatchers, templates, compiled blocks, counts, invalidations) should be open to
  people and other tools to view, edit and analyze. The Dump button writes it all out today, for
  reading and diffing
  ([KORZ-DUMP.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-DUMP.md)). The next step is reading a dump back in, so
  a machine starts warm from its compiled code instead of compiling it all again.
- **A deeper why.** Today `why` says, for each slot of a selector, whether it ran, lost or didn't
  match, and on which dimension. "Why" has more meanings than that: why this slot is here and who
  installed it, why a block was compiled or dropped, why the machine is in this state and what
  earlier event caused it, and why not something else. I want the why tool to reach down through
  the rungs to the generated code, and around through history and the people who installed
  things.
- **Do to Korz what Snap! did to Scheme.** [Snap!](https://snap.berkeley.edu/), Jens Mönig and
  Brian Harvey's "Build Your Own Blocks" at Berkeley, took Scheme's ideas, such as first-class
  procedures, lists and continuations, and made them blocks you can see and drag, so a beginner
  can grasp them before learning to read Scheme. Korz needs that even more, because the hard part
  isn't its syntax but the change in thinking. Guards you can see, dimensions you can gather along
  by dragging, and dispatch you can watch.

The steps, in order, are in
[KORZ-INSPECT.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-INSPECT.md#plan).

## What there is to build from

- **The machine room's interface.** Each machine page is
  [a deep outline of everything](https://github.com/SimHacker/WillWrightShowForFood/blob/main/apps/ties/OUTLINE-AND-TOOLBAR.md): every control and view has a home
  in the outline, and a person pins the ones a task needs to the toolbar, the way HyperLook's
  warehouses let you take a copy of a ready-made widget. The Korz CPU model is the aisle where
  breakpoints, watches and memory views are made, and each one becomes something to pin. The
  source is [`Outline.svelte`](https://github.com/SimHacker/WillWrightShowForFood/blob/main/apps/ties/src/lib/Outline.svelte),
  [`Pinnable.svelte`](https://github.com/SimHacker/WillWrightShowForFood/blob/main/apps/ties/src/lib/Pinnable.svelte) and
  [`MachineToolbar.svelte`](https://github.com/SimHacker/WillWrightShowForFood/blob/main/apps/ties/src/lib/MachineToolbar.svelte). The plan to grow it into
  [neoPSIBER](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/ROADMAP.md#18-neopsiber-the-outline-grows-into-psiber), a successor to my 1989
  PostScript debugger for NeWS, adds window modes (outline, tiled, overlapping, tabbed, zooming,
  pie menus) and views that persist, can be shared, and interpolate.
- **The Korz IDE from your paper.**
  [The Korz IDE in the paper, and what it takes here](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-INSPECT.md#the-korz-ide-in-the-paper-and-what-it-takes-here)
  maps each of its features onto the cabinet: the slot view, objects as views, navigation by
  dimension, the slot space, subjective cuts saved as named views, and the debugger opened by a
  failed or ambiguous dispatch. In a Morphic-style outliner, dragging a slot from one object to
  another edits its guard, and the view it's dropped into says which binding changes.
- **ECG.** [Embedded Constraint Graphics](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/ecg/README.md), Tom Ngo's technique from Interval
  Research, now free since its patent expired, blends example pictures placed at the corners of
  glued simplices. You drag any part of the result and the solver finds the blend that follows
  your hand ([try the face](https://hyperties.org/ecg/toward-a-blend-you-can-push/)).
  [Blending views](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/ecg/VIEW-BLENDING.md) applies it to screens:
  [a view is a configuration](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/ecg/VIEW-BLENDING.md#a-view-is-a-configuration) of window
  positions, sizes, scrolls, zooms, panels and camera poses, and
  [resizing one window moves you through the saved views](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/ecg/VIEW-BLENDING.md#resizing-a-window-moves-you-through-the-views),
  with the rest of the layout following
  ([try it](https://hyperties.org/ecg/arranging-views/)). The views you were moving toward
  become [targets](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/ecg/VIEW-BLENDING.md#targets-you-were-moving-toward) you can click to keep
  going, and the system can [find saved views near where you are](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/ecg/VIEW-BLENDING.md#finding-views-to-add-near-where-you-are)
  and add them to the map.
- **The PIXIE ring outliner.** A small one that works: the ring structure PIXIE's RSPPIX builds
  in a PDP-7's core, as a tree and in 3D, with one word picked across both and memory
  ([the ring outliner](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/TINY-TITAN.md#the-ring-outliner)).
  The views are kept apart from the words. Each is named and tagged with its kind: a tree view
  is the rows a person opened and closed and the one picked, a 3D view its camera and pick.
  They're kept as the person works, and they go out beside the words in a YAML file that reads
  as the tree does, comments and all. When the structure changes underneath, a view keeps
  what no longer matches as a ghost rather than losing it.
- **The webtop.** The [webtop](../webtop/README.md) is
  [a top laid over documents you didn't write](../webtop/README.md#the-name-is-the-architecture):
  a view is a separate artifact with its own address, diffable and shareable, and the
  substrate stays recoverable without it. Its view model is
  [sparse view overlays](../pie-stack-views/SPARSE-VIEW-OVERLAYS.md), trees of view settings
  that inherit and override, and [views as testimony](../pie-stack-views/VIEWS-AS-TESTIMONY.md)
  is what views mean when people share them. [HyperLook](../webtop/HYPERLOOK.md) is the
  1992 receipt: SimCity's controls, editable while the city kept running.

## Discrete and continuous, guards and rooms

Korz and ECG turned out to share a vocabulary. Both work in the Cartesian product of named
dimensions, one coordinate from each
([dimensions of interpolation](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-DISPATCH.md#dimensions-of-interpolation),
[the shape, in the words it arrived in](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/ecg/NAMES.md#the-shape-in-the-words-it-arrived-in)):

- A Korz **guard** is the region where one behavior answers, and the most specific guard
  containing the point wins.
- An ECG **room**, a simplex, is the region where a mix of its corners is legal: the continuous
  cousin of a guard.
- A **target** is a coordinate someone chose. A **blend** is a point between targets. A
  **door** is the face two rooms share, the coordinates they already agree on.
- An axis a room never varies is don't-care, exactly like a dimension a guard never mentions.

The machine room's music engine is where the two are designed to meet: on its Apple card, a
slot guards the byte, and a push moves the float that the byte stands for. "Korz answers from the byte. The
blend moves the number."

## What it might look like

These are questions more than designs, and I'd like your judgment on them.

- **Widgets as slots, not classes.** `draw`, `press` and `drag` guarded on the kind of thing,
  the mode, the device, the user, the theme and accessibility needs. A theme is a layer of
  slots. A person's customizations are slots with their name in `by`, and `why` answers "why
  does this button look like this?"
- **Events dispatched on the whole context.** Pointer, target, mode and tool, symmetrically,
  with no privileged receiver. A pie menu's items come from
  [advertisements](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/TAGS-AND-PIES.md#the-idea-in-one-paragraph): everything that knows
  something about the thing under the pointer offers items. A pie is then a `view` over the
  slots that answer "what can I do with this?", the same mechanism The Sims used for objects.
- **Even an ordinary web page.** The machine room's pages are SvelteKit components, with Svelte
  5's runes for reactive state and `{#if}` and `{#each}` blocks in the markup deciding what
  shows. In Korz terms a page or a form is an object, and an object is a perspective: a view
  gathered from a sea of slots along the user's coordinates, such as role, device, locale, task,
  what's selected and how much they already know. Each slot brings its own piece of interface,
  the most specific one answers, and the `if`/`else` chains become guards. Reactivity would
  gather the view again when a coordinate changes, the way `$derived` recomputes when its inputs
  do. Rendering could also be more than binding one field to one widget: a list rendered by
  dispatching on each item's own context, a tree rendered by recursing through dispatch, and the
  same data traversed along different dimensions for different readers.
- **A view as a point with both kinds of coordinates.** The discrete ones, such as which
  windows exist, which article each shows, and which window mode, are Korz coordinates that
  guards match. The continuous ones, such as positions, sizes, scroll, zoom and camera, are ECG
  configurations that blends move. Korz picks the room, ECG moves you through it, and you cross
  to another room through a door where they share coordinates.
- **User-created views that persist and interpolate.** A saved view is a target. A view you made
  by hand becomes a new place on the map, connected to the views you came from. A view is a file
  with its own address, as on the webtop, so it can be shared, diffed and reviewed. A person's
  view is a subjective cut in exactly the paper's sense.
- **A desktop from the warehouse.** The window manager isn't built beside the outline; it's taken
  from it: containers with edges, title bars, tabs and controls, each itself something to pin.
  Tiled, overlapping, tabbed and zooming are coordinates on a mode dimension, and moving between
  two layouts can be a blend rather than a jump.
- **One sea for the machine and its interface.** The emulator, its debugger and its interface
  dispatch in the same kind of sea, so instrumenting, extending and reskinning are the same
  operation: install a slot. Korz-Prime overlays, written offline and reviewed in git, could
  propose views and slots the same way they propose accelerators.

Open questions I don't have answers to yet:

- What happens when a blend carries a continuous coordinate across a guard's boundary? A door
  is where rooms agree, but a guard boundary is where behavior changes. Do they coincide?
- Install-time ambiguity checks work because the machines' domains are finite. A user interface
  has floats, objects and people as coordinates. Which parts can still be resolved into tables?
- Is the subjective cut the right unit of sharing, so that I send you my view of a system as a
  set of slots and a point in a space of views?

## Status

Built: the outline and pinning, the read-only KORZ panels with the generated JavaScript and the
Dump button, the scan map from a listing line to its printed page, the ECG engine with its
[course](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/ecg/COURSE.md) and the live view-arranging demo, and the Korz machines
underneath. Designed but not built: neoPSIBER's window modes, views saved as files and shared,
the editable Korz IDE with its why browser and one listing for everything, starting warm from a
dump, ECG view blending in the machine pages, and widgets as slots.

↑ [Promethean](promethean-fire-and-lightning.md) · [Korz cauldron](README.md)
