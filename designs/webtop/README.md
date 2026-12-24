# The Webtop

The webtop is a design for a reading and publishing interface laid over existing collections of
documents. It uses the usual desktop parts (tabs, windows, menus) plus
[pie menus](https://en.wikipedia.org/wiki/Pie_menu), rooms you can move between, and
[semantic zoom](https://en.wikipedia.org/wiki/Zooming_user_interface), which shows the same item
at several levels of detail. A language model writes the levels of detail that the author didn't.

`https://github.com/SimHacker/moollm/tree/main/designs/webtop`

This page is the index for the directory. Everything below is here or linked from here.

---

## What the name means

The word comes from [OpenLaszlo](https://en.wikipedia.org/wiki/OpenLaszlo), where "webtop" meant
a desktop in a web browser: Laszlo Mail, a calendar, and windowed apps, written in LZX and compiled
to Flash and later to DHTML. That use copies the desktop into the browser because the desktop was
the familiar model.

This directory uses the word differently: a top laid over the web. It is a thin layer over
documents you didn't write and can't edit. The same documents can be shown through it as pages,
tiled or overlapping windows, popups, outlines, tables, embedded data
([data islands](DATA-ISLANDS.md)), or annotated YAML ([YAML jazz](../../skills/yaml-jazz/)). The
documents stay as they are. The layer belongs to the reader.

The word "topic" fits this too. It comes from the Greek *tópos*, "place". Aristotle's
[*Topics*](https://en.wikipedia.org/wiki/Topics_(Aristotle)) treats lines of argument as places
you go to collect material, a [commonplace book](https://en.wikipedia.org/wiki/Commonplace_book)
is a book of such places, and the
[method of loci](https://en.wikipedia.org/wiki/Method_of_loci) remembers things by putting them in
rooms. So giving a reader's attention a location, as the rooms in
[PLAYABLE-CORPUS.md](PLAYABLE-CORPUS.md) do, uses the older sense of the word. *Topos* is also
used as a term in [SUMMARY-GENRES.md](SUMMARY-GENRES.md).

### What follows from treating the webtop as a layer

A layer laid over documents, rather than a copy of them, settles three questions:

- **The layer is a separate file with its own address.** You can't edit gwern.net, so a saved
  view, a reading position, or a reader's verdict on a passage is stored somewhere else and points
  at the document. That is why each mark in [READ-UNREAD.md](READ-UNREAD.md) can have an author
  and a history.
- **The documents must work without the layer.** Remove it and the document is unchanged. The
  amsterdank project follows the same rule for OpenStreetMap data: refer to it by ID and never
  merge it in, or its licence applies to the whole repository.
- **Layers can be compared and shared on their own.** My reading of a collection and yours are
  two files that can be diffed, and neither reader's marks change the text.

### Earlier annotation layers

[Ted Nelson](https://en.wikipedia.org/wiki/Ted_Nelson) would say a layer like this is only needed
because the web left out [transclusion](https://en.wikipedia.org/wiki/Transclusion) (quoting by
reference, so the quote stays linked to its source) and links that work in both directions, which
his [Project Xanadu](https://en.wikipedia.org/wiki/Project_Xanadu) was designed to have. See
[nelson/](nelson/) and [../PROSTHETICS.md](../PROSTHETICS.md). The history of web annotation
layers supports him, and it shows one specific pattern:

| Layer | Started | Ended | Why |
|---|---|---|---|
| [Third Voice](https://en.wikipedia.org/wiki/Third_Voice) | 1999 | April 2001 | No ad revenue, and a "Say No to Third Voice" campaign by site owners who called it web graffiti |
| Wikalong | 2004 | 2009 | A public wiki page in the margin of every site. Link spam, then the wiki that stored it went offline |
| [Google Sidewiki](https://en.wikipedia.org/wiki/Google_Sidewiki) | 23 Sept 2009 | Dec 2011 | Google dropped it. Its quality fix was tying comments to Google Profiles: "People stop making trivial comments when it ties back to them" |
| [Genius](https://en.wikipedia.org/wiki/Genius_(company)) web annotator | 2016 | about 2022 | Not confirmed: the extensions reportedly went in May 2022 and new annotations in August 2022 |
| [Hypothes.is](https://en.wikipedia.org/wiki/Hypothes.is) | 2011 | still running | Became a non-profit serving institutions, added private and group scopes, and helped standardize the [W3C Web Annotation Data Model](https://www.w3.org/TR/annotation-model/) (Recommendation, 23 February 2017) |

Sources: Third Voice shutdown per Wired, 4 April 2001. Sidewiki dates and the Sengupta quote per
its Wikipedia entry and TechCrunch, 23 Sept 2009. W3C dates per the w3.org publication history
(working group formed 2014, first public draft 11 Dec 2014). Hypothes.is was founded in 2011 after
a Kickstarter. CritSuite, JotBot, ComMentor and Xanadu all predate Third Voice.

Annotation itself didn't fail. The three layers that were public by default closed, and the one
with private and group scopes is still running. Strangers' comments on someone else's page are a
moderation problem with no revenue. A reader's own notes on their own reading are neither. So in
the webtop, verdicts are private by default and sharing them is a deliberate act. That is also
why [SIGNED-ASSESSMENTS.md](SIGNED-ASSESSMENTS.md) treats an assessment as a signed record owned by
its author, not as a shared property of the page.

---

## Two ideas

### The semantic pyramid

[Gwern](https://gwern.net/), in his essay on
[Project Xanadu](https://gwern.net/xanadu), says what Xanadu's interface should have done:

> transclusion ... should have been 'vertical' with popups, and 'zooming in' and 'zooming out' at
> different levels of abstraction (link-icon → title → abstract → section etc.)

That sequence of levels, from a link icon up to the full section, is what this directory calls the
semantic pyramid, and each level is a rung. The webtop adds one level below the link icon, a
single emoji or small SVG glyph, small enough for a pie menu slice, a graph node, or a map symbol.
It adds levels above the section too: a room, a show, a city.

Systems like this were rarely built because the author had to write every level. A footnote in the
same essay says so:

> I think one of the reasons outliner approaches have not caught on for hypertext in general is that
> while useful, they wind up foisting too much work on the author... However, LLMs open up many
> new design opportunities for automatically summarizing/expanding to build a full hierarchy while
> the human author writes just what is necessary, which I think can resurrect many old 'tools for
> thought' ideas and finally make them usable.

The author writes the level they care about, and a model generates the others when they are
needed.

[HyperTIES](https://en.wikipedia.org/wiki/Hyperties), a hypertext system from
[Ben Shneiderman](https://en.wikipedia.org/wiki/Ben_Shneiderman)'s lab at the University of
Maryland, already required these levels in 1988. Every article had a title, a list of synonyms, a
short description, and a body. The web dropped the description. Nobody has brought back the
synonyms, which let an author make a link by writing the phrase instead of pasting an address. See
[hyperties/ARTICLE-SCHEMA.md](hyperties/ARTICLE-SCHEMA.md), which this design takes as its node
format.

### The card

The projects collected here all ended up with the same basic object: a small typed record with a
title, a description, links, other properties, and optional media, which can change over time and
be shown at any size.

| Where | What it's called |
|---|---|
| HyperTIES, 1988 | an article, with a hand-written definition shown before you follow a link to it |
| StoryMaker, 2009 | "A scene is the universal card of StoryMaker — the atom of a story" |
| Urban Safari, 2011 | scene cards tied to GPS locations, navigated like a text adventure while riding a bike |
| eBike Safari | cards placed at a location, linked to each other both by time and by subject |
| ShowMaker | shows as nodes in a graph; "a show is a graph walk over StoryMaker content" |
| moollm | `CARD.yml`, used for rooms and for guest cards |
| [Fernando Borretti](https://borretti.me/article/unbundling-tools-for-thought) | asks for "record templates... having typed fields... links to other records, or lists of links" |
| The webtop | a view record: a saved record of how someone moved through and displayed a document, which can be linked to and cited |

StoryMaker, Urban Safari, eBike Safari and ShowMaker are described under
[the app lineage](#the-app-lineage-one-substrate-many-tenants). The pyramid is that card shown at
every size, and the rest of the webtop is for arranging cards, sending them to windows, and sharing
them.

---

## Who this is for

Not most people. Gwern's
[test for whether you need a Zettelkasten](https://www.lesswrong.com/posts/CoqFpaorNHsWxRzvz/what-comes-after-roam-s-renaissance?commentId=M3qHiKqx48KhWYv5Y)
("are you writing a book? Are you a historian or German scholar? Do you publish a dozen papers a
year?") is the right filter. Gwern and Don Hopkins, who writes these designs, both pass it, having
maintained large collections by hand for decades.

The target is a writer with a large body of work that has to outlive their memory of it. If the
language model makes this useful to more people, good, but that isn't the goal.

Full argument: [hyperties/README.md](hyperties/README.md#who-this-is-for-and-why-that-is-not-a-hedge)

---

## Where to start

Nobody should read this directory in file order. Pick the route that matches why you're here.

### If you are Gwern

Gwern runs [gwern.net](https://gwern.net/). The footnote quoted above is the starting point of
this directory. What's here that you don't already have:

- **Unpublished primary sources on HyperTIES:** the 1988 article schema, the build scripts, who
  wrote which implementation, and how the parts worked together. Don was on the team.
- **A shipped system with your architecture and one difference.** HyperLook (1992) published
  documents that didn't change, inside interface chrome that was put together at run time. A
  reader could switch that chrome into edit mode while it ran, using the same tool that built it.
  SimCity shipped on HyperLook as a locked runtime. Also Alan Kay's view that the browser should
  have been HyperCard.
- **A way to reduce the author's work at build time**, with four shipped examples.
- **Two disagreements:** the pyramid needs a level below the link icon, and gwern.net already
  keeps per-reader state that lasts between visits but uses it only for a toolbar animation.

The reading list:

1. [OBJECTIONS.md](OBJECTIONS.md): Fernando Borretti's "Unbundling Tools for Thought", which you
   endorsed, applied to this work, with what it concedes before it answers.
2. [hyperties/ARTICLE-SCHEMA.md](hyperties/ARTICLE-SCHEMA.md): the levels as a required schema in
   1988 (title, synonyms, description, body), with a build script showing the definition was
   compiled separately.
3. [HYPERLOOK.md](HYPERLOOK.md): HyperCard's model rebuilt on NeWS by Arthur van Hoff and turned
   into a product with Don, with SimCity running in a locked runtime while the authoring
   environment stayed available. Property sheets were themselves stacks, and a plugin was a
   document you opened. Includes Alan Kay on Apple's mistake "by not making the design framework
   the basis of a web browser", and the trade-off where you chose the other side.
4. [../TAGSONOMY-COMPILER.md](../TAGSONOMY-COMPILER.md): how a collection stays navigable with no
   model running when someone reads it. The model runs at build time and the output is static.
5. [GLYPH-BENCHMARK.md](GLYPH-BENCHMARK.md): the lowest level as a proposed model benchmark, and
   why a thousand real documents make a better test than "draw a pelican on a bicycle".
6. [PLAYABLE-CORPUS.md](PLAYABLE-CORPUS.md): your "give the reader agency" taken literally. An
   article doesn't get a room, it is one.
7. [READING-CURSORS.md](READING-CURSORS.md): gwern.net keeps per-reader state in LocalStorage and
   uses it to decide whether to animate a toolbar. Your dark mode setting is remembered, but your
   place in an essay is not.
8. [gwern/NENEX.md](gwern/NENEX.md): your proposal for a wiki that learns from its edit log, read
   as the engine this interface was designed around.

### If you are Said Achmiz

[Said Achmiz](https://github.com/SimHacker/WillWrightShowForFood/tree/main/characters/said-achmiz)
has designed and written much of gwern.net's interface code since 2017. This route is for the
person whose code we read. What's here that you don't already have:

- **Two disagreements with the current design**, one of them expensive to act on.
- **Unpublished HyperTIES primary sources:** the 1988 article schema, the build scripts, the
  MockLisp authoring tool, and who wrote which implementation on which platform.
- **A navigation rule stated so a linter can check it**, which gwern.net's access keys and
  keyboard shortcut table come close to passing.

The credit line used here is "inspired by the publishing and hypertext system developed by Gwern
Branwen and Said Achmiz at gwern.net". It follows gwern's own credit of you as tech co-creator and
doesn't guess which of you thought of what.

1. [../webtop-gwern-inheritance/GWERN-WHAT-TO-INHERIT.md](../webtop-gwern-inheritance/GWERN-WHAT-TO-INHERIT.md):
   pinning a gwern.net popup sets a flag on the same window object, with no rewrapping. The TNT
   OPEN LOOK toolkit's pin-up menus worked the same way decades earlier. X11 window managers, by
   contrast, had to rewrap a window in a separate process. Did you arrive at this independently,
   or is it the only reasonable choice in a DOM?
2. **The two disagreements.** Pinned popups close when you go to another page. If pinning promotes
   a popup to a window, the window should outlive the page, on a saved desktop
   ([READING-CURSORS.md](READING-CURSORS.md)). And desktop popups and mobile popovers are two
   window systems where one adaptive window class would do. If you tried either and rejected it,
   we'd like to know why.
3. [TREE-NAVIGATION.md](TREE-NAVIGATION.md): the rule that every structural operation is reachable
   by keyboard, pie menu and drag, all three calling one named command. This is the document most
   likely to contain a mistake you'll spot.
4. [hyperties/ARTICLE-SCHEMA.md](hyperties/ARTICLE-SCHEMA.md): embedded menus and link previews in
   1988, with a build step that resolved them ahead of time and a schema in which every article
   named itself.
5. [hyperties/FOCUS-FLOW.md](hyperties/FOCUS-FLOW.md): HyperTIES could show every link on a page
   at once. This combines that with animated arrows between tab stops, to show the whole keyboard
   focus order. It makes bad tab order very obvious, which we think is useful.
6. [OBJECTIONS.md](OBJECTIONS.md): the strongest case against all of it.

You can skip the material about collections as places unless it interests you.

### If you are David Temkin

[David Temkin](temkin/README.md) founded Laszlo Systems and now builds Declare and Mesa. Start by
checking what we say about you. Known gaps are marked, and one claim has already been corrected.

1. [temkin/README.md](temkin/README.md): Declare, Mesa, DOMIsland, SimFaux, and
   [what we know we're missing](temkin/README.md#open-and-known-gaps-in-our-own-record).
2. [The two ideas](#two-ideas) above. Mesa is
   [the pyramid laid out in space](temkin/README.md#mesa-is-the-semantic-pyramid-rendered-as-space),
   and the card is what Declare would call a record type.
3. [../pie-stack-views/VIEW-STATE-ANCESTORS.md](../pie-stack-views/VIEW-STATE-ANCESTORS.md): view
   state as authored content. If a view is a set of constraints solved over a document, saving the
   view saves the constraints.
4. [TREE-NAVIGATION.md](TREE-NAVIGATION.md): every structural operation reachable by keyboard, pie
   menu and drag, all calling one named command, written as a checkable rule.
5. [AUTO-FAQ.md](AUTO-FAQ.md): characters in a room answer questions in context, and the answers
   are saved for others to find, like the agent side of Mesa's shared canvas.
6. [CURSOR-STORAGE.md](CURSOR-STORAGE.md): storing readers' state in git. Read the first half;
   after the Postgres bridge it becomes infrastructure nothing else depends on.
7. [OBJECTIONS.md](OBJECTIONS.md): the strongest case that all of it is procrastination.

### If you have twenty minutes

Read [OBJECTIONS.md](OBJECTIONS.md), [the two ideas](#two-ideas), then
[PLAYABLE-CORPUS.md](PLAYABLE-CORPUS.md): the case against, the argument, and what it adds up to.

---

## How the ideas relate

Each piece below depends on the one above it.

```
        THE CARD  ──────── a typed node: title, synonyms, description, body, media
            │              (hyperties/ARTICLE-SCHEMA.md, 1988)
            ▼
      THE PYRAMID  ─────── show that node at every level: glyph → title → abstract → section → room
            │              (SUMMARY-GENRES.md · GLYPH-BENCHMARK.md)
            ▼
   TAGSONOMY COMPILER  ─── a model writes the missing levels at build time, so reading needs no model
            │              (../TAGSONOMY-COMPILER.md)
            ▼
    TREE NAVIGATION  ───── one command set for moving around that structure; Tab order derives from it
            │              (TREE-NAVIGATION.md · ../pie-stack-views/)
            ▼
    PLAYABLE CORPUS  ───── an article becomes a room you can move around in
            │              (PLAYABLE-CORPUS.md)
            ├──────────────► DISPENSERS      taking something out of a room; what you carry records where you went
            ├──────────────► AUTO-FAQ        characters in the room answer questions
            ▼
    READING CURSORS  ───── a reader whose position, identity, inventory and path are saved
            │              (READING-CURSORS.md)
            ├──────────────► EBIKE PATH      the same idea with a city in place of a document
            ▼
    CURSOR STORAGE  ────── where that reader is stored: one git branch per reader
            │              (CURSOR-STORAGE.md)
            ▼
        MOOFS  ─────────── at scale: mount stored objects by name, index them, load on read
                           (../MOOFS-NAMESPACE.md)

    OBJECTIONS  ────────── the case against, alongside all of it
```

Read across instead of down, and the pieces make four claims:

| Claim | Pieces | Based on |
|---|---|---|
| A node can be shown at any size | card, pyramid, summary genres, glyph benchmark | authors wrote descriptions in 1988; a model can write the levels nobody wrote |
| A collection can be navigable with no model running at read time | tagsonomy compiler, tree navigation, view state | build the structure ahead of time and keep it static and readable |
| A reader can act inside it | playable corpus, dispensers, auto-FAQ, reading cursors | a position in a document, with state, history and inventory, behaves like a game character |
| It can be saved and shared without a server | cursor storage, MOOFS, GitHub | git stores the objects and GitHub provides the social features |

Two weak points are marked in the documents. The tagsonomy compiler can resolve a synonym to the
wrong node without any error. And a reading cursor is more sensitive than an inventory, because it
records where you got bored, not just what you liked.

---

## Read the objections first

[OBJECTIONS.md](OBJECTIONS.md) takes Fernando Borretti's
["Unbundling Tools for Thought"](https://borretti.me/article/unbundling-tools-for-thought), which
gwern endorses and which argues that tools like these are an elaborate form of procrastination,
including its joke about building a game engine instead of a game. It says what we concede and
what we answer.

---

## The parts

| Directory or file | What it holds |
|---|---|
| [gwern/](gwern/) | gwern.net's publishing engine: popups that act as windows, annotation, local archives. Also [NENEX.md](gwern/NENEX.md), gwern's proposal for a wiki driven by a model trained on its edit log |
| [hyperties/](hyperties/) | HyperTIES, from Shneiderman's lab, and the features that worked together in 1988: definition previews, links embedded in the text, clicking the background to show every link, pie menu navigation, scriptable applets. Includes a [digest of Hacker News discussions](hyperties/HN-ARCHIVE.md) and [who did what](hyperties/TEAM.md) |
| [kay/](kay/) | [Alan Kay](https://en.wikipedia.org/wiki/Alan_Kay)'s comments on this line of work, mostly from seven 2007 OLPC mailing list threads ([kay/OLPC-2007.md](kay/OLPC-2007.md)). Three ideas here appear there first: a readable format should be "close to natural language but clearly not natural language"; science as map-making, "with annotations for errors and kinds of measurements"; and "gray boxes" that can be opened as the learner progresses. He argues the browser should have been an operating system running real objects, and calls the early-90s web "an atavistic hack". He criticizes two of Don's projects: that his group "missed the significance for personal computing of the design of Hypertalk", and that SimCity hid its simulation where players couldn't change it. Micropolis, the open-source SimCity, answers the second |
| [nelson/](nelson/) | Ted Nelson's ideas: a link should be a visible bridge and not "a diving board into the darkness", transclusion, and interfaces that show their own structure |
| [winer/](winer/) | [Dave Winer](https://en.wikipedia.org/wiki/Dave_Winer)'s outlines as a syntax for code and data, an object database that is an outline, and view state saved in the document. Also [HN-POSTS.md](winer/HN-POSTS.md), 71 of Don's Hacker News comments |
| [temkin/](temkin/) | David Temkin's Declare (constraints that keep holding as data changes) and Mesa (a zoomable canvas shared with an agent) |
| [VIEW-STATE-ANCESTORS.md](../pie-stack-views/VIEW-STATE-ANCESTORS.md) | What you focused on, expanded and zoomed into is content you authored, and can be shared, cited and answered |
| [../TAGSONOMY-COMPILER.md](../TAGSONOMY-COMPILER.md) | How a collection becomes navigable with no model at read time. A model proposes titles, synonyms, definitions and categories at build time, the build compiles them into a static index, and you can turn the index back into editable source to restructure it. Four earlier systems did the same: MDL Zork mapping aliases to one object, HyperTIES compiling storyboards to Forth, the CAM-6 cellular automaton machine compiling Forth rules to lookup tables, and Scott Adams' adventure interpreter with a separate database |
| [DATA-ISLANDS.md](DATA-ISLANDS.md) | The format the webtop reads, shows and edits: typed YAML blocks inside Markdown. The type goes after the language in the code fence (` ```yaml Picture `), which CommonMark allows and which other renderers show as an ordinary code block. References use `$ref` and resolve by name, not path, as HyperTIES storyboards did. Clickable regions can sit on any element that declares a coordinate space (a picture, a map, a Micropolis city grid), and a region with no element to attach to is reported as an error |
| [GLYPH-BENCHMARK.md](GLYPH-BENCHMARK.md) | The lowest level of the pyramid as a model benchmark. "Draw a pelican on a bicycle" has nothing to check the drawing against. A glyph for a real document does: it's right if a reader who knows the document recognizes it and one who doesn't can pick it out of a sheet of glyphs |
| [SUMMARY-GENRES.md](SUMMARY-GENRES.md) | The pyramid's second axis: the same level of detail written in different styles, with the terms used for them, and a sarcastic bingo card as a scoreable example |
| [LINK-PUMPS.md](LINK-PUMPS.md) | Editing by moving text through links. Select text and a pie menu offers expand and summarize, with the pointer's distance setting how much. On a link you can pull a summary of the destination into the page, or push redundant text out to the destination. Each move is a commit and can be undone, and text sent nowhere goes to a visible trash folder. A link carries three texts: the destination's description, a note on why to follow it here, and signs for what's ahead. Text input can also come from speech or [Dasher](https://en.wikipedia.org/wiki/Dasher_(software)). The model runs while writing, so readers don't need one |
| [HYPERLOOK.md](HYPERLOOK.md) | HyperLook, an earlier system this directory keeps reinventing. [Arthur van Hoff](https://en.wikipedia.org/wiki/Arthur_van_Hoff) rebuilt HyperCard's model on [NeWS](https://en.wikipedia.org/wiki/NeWS) at the [Turing Institute](https://en.wikipedia.org/wiki/Turing_Institute) in 1989 as GoodNeWS, later HyperNeWS, and it became the product HyperLook with Don in 1992. You could switch a running SimCity into edit mode, open a slider's property sheet, and read its script. It had a locked runtime for shipping products, property sheets that were themselves stacks, message passing from object to card to background to stack, plugins that were documents, and PostScript as program, graphics and data. Also PdB, van Hoff's C-to-PostScript compiler, and Alan Kay's view that Apple erred "by not making the design framework the basis of a web browser" |
| [FRAMES.md](FRAMES.md) | A frame wraps a view and adds commands for one concern (window management, editing, layout, history, automation) to a shared command menu. An automation agent uses the same commands a person does. In HyperLook the editor was a plugin, and removing it gave the locked SimCity runtime, so the editing feature was absent rather than switched off. The stack of frames is saved in the [view record](../pie-stack-views/README.md). First test: five frames around the [PDP-7 emulator](https://github.com/SimHacker/WillWrightShowForFood/tree/main/packages/cabinet)'s display |
| [WORKFLOWS.md](WORKFLOWS.md) | A pie menu item holds an ordered list of named commands for each event (hover, select, open), following [Kando](https://github.com/kando-menu/kando) 3.0. In the webtop the commands go to views that answer, so a step can wait for a page to load instead of a fixed delay. Workflows are recorded by doing them and saved in the view record. Kando can send commands to a webtop page over a websocket |
| [ROUND-WINDOWS.md](ROUND-WINDOWS.md) | A window's shape belongs to its frame and need not be a rectangle. The PDP-7's Type 340 display had a round screen, so its window is round, drawn in plain black and white. NeWS allowed any shape; X11's shape extension was mostly used for novelty clocks and eyes; in a browser it's one `clip-path: circle()`. On a round window the border can be a pie menu ring. The emulator's devices (display, lamps, teletype, debugger, recorder) are separate windows that can be resized, zoomed and minimized |
| [PLAYABLE-CORPUS.md](PLAYABLE-CORPUS.md) | What this adds to a site like gwern.net: exploring, carrying things, multiple readers, saved reading positions, following gwern's "give the reader agency". An article is a room: a directory that is both a document and a room, with objects and characters, stored in a GitHub repository. Carrying a reference costs nothing; carrying a copy is heavy |
| [AUTO-FAQ.md](AUTO-FAQ.md) | Characters in a room answer questions, and the answers are saved for others. An answer records what was consulted to produce it, which makes it a [K-line](https://en.wikipedia.org/wiki/K-line_(artificial_intelligence)) in Minsky's sense: a record that can bring back the same set of ideas. Named after Philip K. Dick's story "Autofac" as a warning: a factory you can't turn off fills the repository with answers nobody asked for |
| [TREE-NAVIGATION.md](TREE-NAVIGATION.md) | Tab order flattens a tree into a line, and each widget then adds its own way to move in and out. This defines structural commands first (siblings, depth, first and last, history, expand and collapse) and derives Tab order from them. Every operation must be reachable by keyboard, pie menu and drag, all calling the same named command. Earlier examples: ThinkTank, and MORE (1986), which added drag and drop without breaking the keyboard |
| [DISPENSERS-AND-SOUVENIRS.md](DISPENSERS-AND-SOUVENIRS.md) | Every document can hand out items, and what you take is stamped with a link back to where you got it, so your inventory records where you've been. An item can be a ticket to a service. Items can be generated from your own photo, and placed along real bike routes |
| [READING-CURSORS.md](READING-CURSORS.md) | A reading position is stored as a moollm character, because `CHARACTER.yml` already has a `location:` and a location in a collection of rooms is a place in a document. So a reading position gets an identity, an inventory, a path and an owner. A bookmark, by contrast, is like the clipboard: one invisible slot with no history. With a versioned collection, an old reading position can report what changed since you were there |
| [READ-UNREAD.md](READ-UNREAD.md) | Records what a reader concluded about a passage, not just where they looked: seen, read, understood, set aside, disputed, has an open question, needs reading (ranked), or changed since read. Lingering on a passage marks it read, using dwell timing that pie menus already measure. Each mark is a file with an author and a date, can be shared, and fades over time |
| [CURSOR-STORAGE.md](CURSOR-STORAGE.md) | A reader's state is stored as a git orphan branch (a branch with no parent commit), named by type and id (`cursor_<id>`). The commit history is the reader's path, `git worktree` lets one reader be in two documents at once, and forking gives someone a copy of your reader. Leela's alerting system already stores each alert's evidence this way. Custom ref namespaces would be cleaner but GitHub can't show them. Publishing squashes the history |
| [EBIKE-PATH-GRAMMAR.md](EBIKE-PATH-GRAMMAR.md) | The same reading position with a city instead of a document. A bike ride is read as gestures: pausing is the main one, riding a roundabout backwards is undo, and speed sets how much detail to show. Pauses split a ride into segments. A roundabout works like a pie menu: the angle picks the exit, going around again is reselecting, leaving where you came in is cancel. Privacy is an editing pass before anything is shared |
| [ROOM-STROLLING.md](ROOM-STROLLING.md) | Scrolling, applied to a graph of rooms instead of a feed. Up and down moves along the main path, with neighbouring rooms partly on screen; left and right leaves for side rooms; zooming changes the level of detail. The strip is computed from the current room, not stored. Exits are arranged as a pie menu with fixed directions and adjustable widths, and the width of the main direction can be set per collection. Uses weaving terms (warp, weft) for the two axes, and a set of reversed-word names |
| [KISSING-ROOMS.md](KISSING-ROOMS.md) | Linking two rooms by dragging them together, as in DreamScape (1995), [iLoci](../iloci.md) (2009) and MediaGraph (2010). No syntax, no direction names, and the same gesture undoes it. A skein is an ordered list of scenes not yet linked. Rooms in a row touch when linked, and the gap between unlinked neighbours shows how related they are. A link between distant rooms is drawn as a hall, a place you walk through |
| [TOURS-AND-PLAYLISTS.md](TOURS-AND-PLAYLISTS.md) | A tour is an ordered route laid over a map without changing it, using embroidery terms for kinds of route. The shortest route ([travelling salesman](https://en.wikipedia.org/wiki/Travelling_salesman_problem)) is the wrong goal for a visitor; a good tour has opening hours, daylight and pacing, variety, and a planned ending, weighted by the reader's own ratings. A playlist is the same object with durations instead of distances, and a short video is the summary level of the long one |
| [OPENSTROLLMAP.md](OPENSTROLLMAP.md) | A personal layer over [OpenStreetMap](https://en.wikipedia.org/wiki/OpenStreetMap). OSM only accepts facts another mapper could check, which leaves out most of what a ride is. OSM's nodes, ways, relations, tags and changesets map directly onto this design. The layer adds ratings, moods, and the streets you haven't ridden. Checkable fixes (bollards, closed shops) go back to OSM; ratings and dwell times never do |
| [SIGNED-ASSESSMENTS.md](SIGNED-ASSESSMENTS.md) | Ratings as signed records: author, target, dimension, value, date, evidence. Records can conflict and are never a single shared score on the node. The tagsonomy compiler turns them into a static index. Earlier examples: Slashdot's typed moderation and [Timothy Leary's Mind Mirror](https://en.wikipedia.org/wiki/Timothy_Leary%27s_Mind_Mirror) |
| [CONTRIBUTION-BOT.md](CONTRIBUTION-BOT.md) | A bot that turns a reader's contribution into git commits and a pull request, so people without GitHub accounts can take part. Git's separate author and committer fields let the bot hold the credentials while the contributor is credited. A claimed name that matches someone in the archive is rejected. The bot merges only clear cases, such as someone's own signed opinion in their own space; anything touching shared content needs a person |
| [OBJECTIONS.md](OBJECTIONS.md) | The strongest case against all of it |

A related set of documents stays at its original address because it has been shared publicly:
[../webtop-gwern-inheritance/](../webtop-gwern-inheritance/), including
[GWERN-WHAT-TO-INHERIT.md](../webtop-gwern-inheritance/GWERN-WHAT-TO-INHERIT.md),
[MOOLLM-WEBTOP-VISION.md](../webtop-gwern-inheritance/MOOLLM-WEBTOP-VISION.md),
[K-PYRAMID-ATTENTION-MAPS.md](../webtop-gwern-inheritance/K-PYRAMID-ATTENTION-MAPS.md),
[MEMORY-PALACE-PIE-MENUS.md](../webtop-gwern-inheritance/MEMORY-PALACE-PIE-MENUS.md),
[REVERSE-OVER-ENGINEERING.md](../webtop-gwern-inheritance/REVERSE-OVER-ENGINEERING.md).

---

## Earlier work

Each of these solved part of the problem in a working system.

| Who | What they contributed | Where it's used |
|---|---|---|
| [Douglas Engelbart](https://en.wikipedia.org/wiki/Douglas_Engelbart) | Viewspecs: view settings as a control you can set and give to someone else | The view record |
| [Vannevar Bush](https://en.wikipedia.org/wiki/As_We_May_Think) | Trails: "he builds a trail of his interest through the maze of materials" | Views as citations |
| [Ted Nelson](https://en.wikipedia.org/wiki/Ted_Nelson) | Transclusion and two-way links | Transclusion instead of copying |
| [Ben Shneiderman](https://en.wikipedia.org/wiki/Ben_Shneiderman) / HyperTIES | Definition previews, embedded links, clicking the background to show all links, easy authoring | [hyperties/](hyperties/) |
| [Dave Winer](https://en.wikipedia.org/wiki/Dave_Winer) | Outlines as a syntax for code and data; an object database as an outline; `expansionState` saved in the document | [winer/](winer/) |
| [Gwern](https://gwern.net/) / Said Achmiz | Popups that are real windows; annotation and local archives; the semantic zoom levels; Nenex | [gwern/](gwern/) |
| David Temkin | Declarative constraints that stay satisfied; a zoomable canvas shared with an agent | [temkin/](temkin/) |
| [Bill Atkinson](https://en.wikipedia.org/wiki/Bill_Atkinson) / [HyperCard](https://en.wikipedia.org/wiki/HyperCard) | Stacks, cards, direct editing, and a scripting language that many ordinary users wrote | The model for most of this |
| Arthur van Hoff / HyperLook | HyperCard rebuilt on NeWS: every object scriptable, a running program switchable into edit mode, property sheets that were stacks, plugins that were documents, a locked runtime for shipping | [HYPERLOOK.md](HYPERLOOK.md) |
| [Alan Kay](https://en.wikipedia.org/wiki/Alan_Kay) | The browser as an operating system running real objects; readers able to author in the same terms they read in; views that watch without changing what they show; gray boxes that open; a criticism of the NeWS work that still holds | [kay/](kay/) |
| [NeWS](https://en.wikipedia.org/wiki/NeWS) | Windows as scriptable objects; PostScript as code, graphics and data; pie menus throughout | The interface itself |

---

## The app lineage: one substrate, many tenants

StoryMaker, Bar Karma, Urban Safari, eBike Safari and ShowMaker are five apps built on the same
card and graph, each adding a layer instead of starting over.

Before them came Don's earlier work: HyperLook, DreamScape, MediaGraph, iLoci, then StoryMaker.
What participants contributed grew with each one: Bar Karma viewers submitted scenes, Urban Safari
explorers submitted places, and Repo Show guests submit code, documents, simulations and room
descriptions.

StoryMaker's data model has nine layers, from its 2011 architecture slides: Reality, Places,
Assets, Scenes, Links, Storylines, Ratings, Comments, Metadata. Ratings and comments attach to
everything. The webtop's view record would be a tenth layer.

StoryMaker was also specified with five views over one graph: Map, Road, Pie, Album and Branching
Story
([family-album-as-storymaker.md](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/family-album-as-storymaker.md)).
That is the webtop's idea of several views over the same data, written years earlier for this data.

- **StoryMaker**: a story filesystem made of cards. A scene card starts as a written description,
  gets filmed, and the takes are uploaded into it.
  [storymaker-stories-and-scenes.yml](https://github.com/SimHacker/WillWrightShowForFood/blob/main/process/storymaker-stories-and-scenes.yml)
- **[Bar Karma](https://en.wikipedia.org/wiki/Bar_Karma)**: a TV series written with StoryMaker,
  with viewers contributing scenes.
- **Urban Safari**: StoryMaker cards with GPS locations, navigated like a text adventure while
  riding, and performed live.
  [LEGACY-URBAN-SAFARI.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/apps/ebike-safari/LEGACY-URBAN-SAFARI.md)
  documents it as it was; it isn't being extended.
- **eBike Safari**: rebuilt from scratch on OpenStreetMap. Cards link both ways, by time and by
  subject; the bike is the controller; several games share one map and one data store.
  [apps/ebike-safari/design/](https://github.com/SimHacker/WillWrightShowForFood/tree/main/apps/ebike-safari/design)
- **ShowMaker**: StoryMaker with a show layer added; a show is a path through StoryMaker content.
  [showmaker-network.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/process/showmaker-network.md)

The webtop is the interface all five lacked: a way to open a card at any size, put it in a window,
zoom the graph, and give someone your path through it.

Sources, in reading order:
[StoryMaker architectural-overview.md](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/storymaker/architectural-overview.md)
for the data model ·
[amsterdam-gps-lineage.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/apps/ebike-safari/design/sources/amsterdam-gps-lineage.md)
for the 2026 continuation ·
[shneiderman-2011-correspondence.md](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/storymaker/shneiderman-2011-correspondence.md)
for primary sources on the system in use.

---

## Status

Design only. There is no code in this directory. The parts are specified together so they can be
built as one system rather than assembled from separate systems that were never designed to work
together.

↑ [designs](../README.md)
