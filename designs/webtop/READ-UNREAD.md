# Read, unread, and the candle you leave burning

The webtop draws a reading layer over documents: what you have looked at, where you are now, and
how much attention each part got. Other documents in this repository already cover most of that.
This one adds the part they leave out: a verdict the reader gives about a passage ("read",
"disputed", "come back to this"), stored as a record that can be linked to, and the gesture that
records it.

The design uses two light sources. A torch is the light a reading cursor carries
([READING-CURSORS.md](READING-CURSORS.md)): it moves with you, lights what you're looking at, and
goes out when you leave. A candle is a mark you place. It stays where you put it, and its height
records how long you spent there. A verdict is something you leave behind, so verdicts are
candles.

## What already exists

| Piece | Where | What it already settles |
|---|---|---|
| Lighting as a separate layer over a map of rooms: unexplored parts drawn dark and remembered once seen (the "fog of war" of strategy games), dimmers whose settings are the levels of detail, a torch for the cursor, coloured light for status | [mind-mirror/HALLS-AND-ROOMS.md](../../skills/mind-mirror/HALLS-AND-ROOMS.md) | Light belongs to the overlay, not to the document. The editing verbs: `DIM` `SPOTLIGHT` `FLOODLIGHT` `DOUSE` `TINT` `FILL-OUT` `KISS` |
| Light intensity as attention. Marvin Minsky called this kind of attention map over a graph a P-pyramid, and a [K-line](https://en.wikipedia.org/wiki/K-line_(artificial_intelligence)) is a record that reopens part of it | [P-PYRAMID.md](../P-PYRAMID.md) · [MicropolisCore overlay](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/p-pyramid-attention-overlay.md) | Minsky's 1979 terms for this overlay, mapped onto a window manager. A saved set of lights that stores every level is not a K-line: Minsky's K-lines cover a middle band, leaving the top free for current goals and the bottom for current facts |
| A reading cursor is a character with a location, a path, and a pen that can be up (not recording) or down (recording) | [READING-CURSORS.md](READING-CURSORS.md) | Saving reading positions, identity, consent, and that a position is more than a yes/no flag |
| `gloom` (unlit, but there) and `moor` (a live link to another reader's current position) | [ROOM-STROLLING.md](ROOM-STROLLING.md) | The terms, and why a moor is better than a bookmark |
| Dwell time on each menu item, recorded as `enterTime`, `exitTime`, `totalTime` | [pie-stack-views/RESELECTION.md](../pie-stack-views/RESELECTION.md) | The idea came from a student project connected to [Ted Selker](https://en.wikipedia.org/wiki/Ted_Selker) at the MIT Media Lab. Don Hopkins implemented it in his [JavaScript pie menus for IE5](https://www.youtube.com/watch?v=R5k4gJK-aWw), crediting the Media Lab [at 4:27](https://www.youtube.com/watch?v=R5k4gJK-aWw&t=267s), and it later shipped in OpenLaszlo and OLPC Micropolis. The same video shows a menu cancelled with no selection still recording dwell [at 5:16](https://www.youtube.com/watch?v=R5k4gJK-aWw&t=316s), the gesture this page uses |
| Detail revealed and hidden by how far the pointer moves from the menu centre | [pie-stack-views/PUMPING-UP-PIE-MENUS.md](../pie-stack-views/PUMPING-UP-PIE-MENUS.md) | Revealing more detail can be undone by moving back |
| `BRIEF` mode: shorter room descriptions on a second visit | [adventure/SKILL.md](../../skills/adventure/SKILL.md) | Text adventures in 1977 already gave a revisited room a different description |
| A saved view is a recorded opinion | [pie-stack-views/VIEWS-AS-TESTIMONY.md](../pie-stack-views/VIEWS-AS-TESTIMONY.md) | Why a reader's state can be published rather than kept as private telemetry |

All of these record where attention went. None records what the reader concluded, and none offers
a way to say it. Dwell time is used to guess interest and then thrown away. `visited` is a flag
the browser sets. Nothing can answer "have I dealt with this?", which decides whether you can come
back to a long thread.

## Read is not visited, and it is not one bit

`visited` is a fact about the browser's history. "Read" is a verdict given by a reader about a
passage. The verdicts don't fall on one scale:

| Verdict | Means | Light |
|---|---|---|
| `gloaming` | Exists, never opened | Unlit |
| `seen` | Opened, no verdict given | Lit, no colour |
| `gloom` | Opened, looked at, and judged not worth the time | Burned down by hand |
| `read` | Dealt with; don't show it again unless it changes | Steady, warm |
| `understood` | I could explain this to someone | Steady, saturated |
| `unread-again` | I read it, and it has changed since | Relit |
| `priority: 1..3` | Must read, ranked | Pulses; faster for higher priority |
| `parked` | Read enough for now, set aside on purpose | Dimmed by hand, which differs from dim by neglect |
| `disputed` | Read, and I disagree | `TINT` red |
| `open-question` | Read, and it raised a question | `TINT` purple, the existing colour for questions |

[READING-CURSORS.md](READING-CURSORS.md) makes the argument this table implements: a browser
colours a link purple whether you skimmed the page or took three quotes from it, and those aren't
the same.

### Why `gloom` and `gloaming` are separate

[ROOM-STROLLING.md](ROOM-STROLLING.md) uses `gloom` for anything unlit. This page splits that
in two, following the words' origins
([Etymonline: gloom](https://www.etymonline.com/word/gloom),
[gloaming](https://www.etymonline.com/word/gloaming)). "Gloom" first meant a sullen look (late
14th century as a verb, "look sullen or displeased"); the sense of darkness was added later, first
recorded in Milton in 1629. "Gloaming" is unrelated: Old English *glōmung*, twilight. So `gloom`
here is a reader's judgement (looked, and wasn't impressed), and `gloaming` is a light level
(never entered). The judgement differs from `disputed` ("I disagree") and from `parked`
("later").

### Unvisited rooms at the side

The path you've walked is lit. Rooms you didn't enter are drawn along the sides as dark doorways,
not left out, which gives [PLAYABLE-CORPUS.md](PLAYABLE-CORPUS.md)'s unvisited exits a light
level. As on a stage, where the wings are dark and things enter from them, new material should
appear at the edge of the path you walked, in the dark, rather than as a badge on a tab. A relit
room is new material arriving from the side.

## The gesture: lingering marks a passage read, the menu changes it

Pointing at a passage and staying there marks it read. That is the default. It costs nothing to
build, because pie menus already measure dwell time per item
([RESELECTION.md](../pie-stack-views/RESELECTION.md)) using the same timer that opens a menu after
a pause. Today that number is used to predict the next item and then discarded. Here it records
the verdict instead.

Three rules keep this from being intrusive:

1. **It can be turned off.** With the cursor's pen up ([READING-CURSORS.md](READING-CURSORS.md)),
   you read without recording, as a Logo turtle moves without drawing.
2. **One action undoes it.** That is the test in
   [view-state-is-the-users](../../skills/design-sense/lenses/view-state-is-the-users.md): if you
   can't get back to where you were in zero or one actions, the state isn't really yours.
3. **Each cursor has its own threshold.** A skimming cursor should need longer before it marks
   something read than a studying one.

The menu is the existing room-editing menu. Most of the actions a reader needs are already verbs
there, which suggests this belongs in the same vocabulary:

| Action | Existing verb | New? |
|---|---|---|
| mark as read | linger (default) | the default is new; the dwell timing isn't |
| mark as unread | none | new: `RELIGHT` |
| mark as needs reading, priority 1/2/3 | `TINT` plus pulse | ranking is new |
| shrink and keep | `DIM` to a less detailed level | existing |
| shrink and hide | `DOUSE` | existing |
| expand and keep | `DIM` up, pinned | existing |
| expand | `SPOTLIGHT` | existing |
| summarize into a new room, linked both ways | `FILL-OUT` + `KISS` | new: `FORK`, which writes a summary into a new room and links it back |

`FORK` should be built first. It is the only verb that creates something rather than marking it,
and the link back keeps the new note from being lost, which is what happens to notes made with
"extract to new note" in most note-taking apps.

## Unread is a change, not a flag

What lets you read a thread a second time isn't an "unread" flag. It is knowing what changed
since you gave your verdict. New comments arrive at particular places in a thread, and what a
reader needs is to see those places relit on a map they already know, not a notification count.

[READING-CURSORS.md](READING-CURSORS.md) already notes that a versioned collection lets an old
reading position report what changed under it. So a verdict records the version it was given
against:

```yaml
verdict:
  by: don                      # whose verdict
  target: quora/agi-answer#haig-shahinian
  state: read
  at: 2026-09-16T11:04:00Z
  corpus_version: 4f1c2ab      # the version I was reading when I said so
```

A verdict is out of date when `corpus_version` no longer matches. Out of date plus `read` means
`unread-again`, and the renderer relights that room and nothing else. You come back to a map where
the four places that changed are lit and the two hundred you already dealt with stay as they were.

Quora works the opposite way: come back to a long thread and it has lost your place, with no
record that you read any of it. The same thread with verdicts opens with your own marks intact and
four rooms newly lit.

## Candles are objects

A candle is not a pixel, a colour or a CSS class. It is an object in the room, with a file, an
author and a history in git. That is what lets it be linked to, shared and argued about, instead
of being telemetry stored in one browser.

```yaml
candle:
  color: purple                # an open question
  author: don                  # a person, not a model
  reason: "Does this answer the objection in the comment above?"
  lit: 2026-09-19
  lit_from: bonnie/three-locks # whose candle this was lit from: directed, recorded once
  kissed:                      # candles touched later: undirected, repeatable
    - {with: bonnie/oedipus-aliasing, on: 2026-09-19}
    - {with: alan/tinkertoy-cora, on: 2026-09-21}
  height: 0.62                 # computed from accumulated dwell time, not set by hand
  guttering: false             # true when the verdict is out of date
  scent: korz/dispatch         # topic tag that reaches neighbouring rooms; see below
```

The two links mean different things. `lit_from` says "I came here because of you". `kissed` says
"we're both here and we agree". The second can be repeated with the same person, and the
repetition is the signal; see [the toast](#touching-two-lit-candles-is-a-toast).

### Height

A candle starts tall and burns down, so its height shows how much time you spent there. The display
and the data are the same thing, and nothing needs a separate counter or a chosen decay curve. A
torch can't record its own history, so a torch-based record would need fields like a lifetime and
a flicker rate. A candle doesn't.

This makes several states visible:

| Candle | State | Replaces |
|---|---|---|
| Tall | Just marked, little time spent | |
| Burned to a stub | Long dwell; this passage took effort | a dwell total nobody displays |
| Guttering | The verdict is going out of date: `corpus_version` has moved | a timestamp you have to compare |
| Blown out | Dismissed on purpose | `DOUSE`, which currently covers both this and decay |
| Burned all the way down | Faded through neglect | a careful reading from years ago still shown as current |
| Relit stub | `unread-again`, burning shorter than a fresh candle | `RELIGHT`, with the cost shown |

Blown out and burned down are different verdicts: "I'm done with this" and "I've forgotten this".
Only the first is something you did.

### Wax builds up

After many visits the leftovers accumulate: stubs and pools of wax. That gives a long-term view
nobody had to compute. A room with a lot of wax is one you keep coming back to. Coloured wax pools
mix, so a passage many readers marked in different ways shows mixed colours, which displays
disagreement without a conflict marker.

Soot does the same upward. Smoke rises, so long attention also shows on the less detailed levels
above it, like a stained ceiling.

### The trail stays lit as you go deeper

A candle lit at the top of a document keeps burning as you go into its sections, so the candles
down through a collection form a tree with a duration at each level. This is the purpose stack
from [../korz/korz-prime/examples/purpose-dimension.md](../korz/korz-prime/examples/purpose-dimension.md):
not just how you got here, but what each step was for and how long it took. It is also what
you'd need to retrace the path backwards.

### Grey Walter did this in 1949 with real candles

[W. Grey Walter](https://en.wikipedia.org/wiki/William_Grey_Walter) built small light-seeking
robots he called tortoises. He mounted lit candles on their backs and photographed them in the
dark with long exposures, so each robot's path drew itself as a line of light. The photographs
were taken at his house around late 1949 or early 1950. Alan Kay calls Walter
["the original turtle guy"](https://github.com/SimHacker/WillWrightShowForFood/tree/main/characters/alan-kay/sources/2026-09-19-grey-walter-minsky-essay).

The photographs match four parts of this design:

| The photograph | This design |
|---|---|
| The path drawn by a carried candle over time | The trail, and height as time spent |
| Two tortoises in one frame, one crossing the other's track | Several readers' candles in one view |
| The headlamp trace and the candle trace both visible in one image | Cursor and verdict shown together |
| The light sensor had to be shielded from the robot's own candle | See below |

Decades later Owen Holland went through the Burden Neurological Institute archives to check
whether the robots really behaved as Walter's papers described, and the candle photographs were
part of the evidence. A drawn path served as the record, which is the argument of
[VIEWS-AS-TESTIMONY](../pie-stack-views/VIEWS-AS-TESTIMONY.md).

The shielding matters for this design. The tortoise steered toward light while carrying a light,
so without a metal screen behind its sensor it would have followed its own candle. Any attention
overlay can have the same bug: a mark left by dwelling attracts more dwelling, and the reader
circles their own marks. A reader's own trail must not feed back into what draws their attention.
One of the photographs shows the screen.

Source: Owen Holland, ["The first biologically inspired robots"](https://cse-robotics.engr.tamu.edu/dshell/cs689/papers/holland02first.pdf),
*Robotica* 21(4), 2003: time-exposure photographs from the institute's archives in which
"tortoises carrying candles trace out their trajectories", taken at Walter's house, probably late
1949 or early 1950, with the sensor shield visible in one.

### Scent reaches the next room

A candle's scent passes through walls. That gives the overlay something lighting can't: a vague,
directional signal that something is happening nearby, without a badge and without saying what.
It works like the advertisements in The Sims, where objects broadcast what needs they satisfy to
characters nearby
([sims-advertisements](../korz/korz-prime/examples/sims-advertisements.md)). You should be able to
tell there's activity in the next room before you can see it.

The scent also carries a topic tag, which is why the field in the record above is a path:
`korz/dispatch` tells you what's going on next door, so you can decide whether to go and look.

### Lighting one candle from another is a citation

You can light your candle from someone else's, and that records who you got it from. The gesture
is familiar from vigils and torch relays, and it builds a record of sources as a side effect.

This is [k-line activation](../../skills/design-sense/lenses/k-line-activation.md) as a physical
act: "I read this because Bonnie's candle was burning here" is recorded when it happens instead of
being reconstructed later. `lit_from` is one field and it provides the whole citation layer.

Thomas Jefferson used the same image in his
[letter to Isaac McPherson of 13 August 1813](https://press-pubs.uchicago.edu/founders/documents/a1_8_8s12.html),
on whether ideas can be owned:

> He who receives an idea from me, receives instruction himself without lessening mine; as he who
> lights his taper at mine, receives light without darkening me.

Because the source loses nothing, the citation costs nothing to make, which is why lighting can be
the basic operation where a checkout or a lock couldn't.

### Touching two lit candles is a toast

Touching two burning candles together is a different act from lighting a new one from an old one,
and it gives a second kind of link:

| | `lit_from` | `kissed` |
|---|---|---|
| Gesture | a new wick held to a burning one | two burning wicks touched |
| Direction | directed: I took the flame from you | undirected: neither is the source |
| When | once, when the candle is lit | any time, as often as you like |
| Meaning | I came here because of you | we're both here, and we agree |
| What it builds | a citation tree | a weighted network of shared attention |
| Comparable to | Jefferson's taper | clinking glasses |

A toast is mutual, costs nothing, and is worth repeating with the same person. A citation link
can't express that last property, and agreement needs it. So two people who keep meeting in the
same rooms and touching candles build up a link with weight, not just a count: a record of
repeated shared attention, which a recommender usually has to infer from behaviour without asking.
Here the readers state it on purpose.

### Build-up has a limit

People leave padlocks on bridge railings to mark a commitment
([love locks](https://en.wikipedia.org/wiki/Love_lock)). On the
[Pont des Arts](https://en.wikipedia.org/wiki/Pont_des_Arts) in Paris, part of the parapet
collapsed under their weight in June 2014, and from 1 June 2015 the city cut them all off, by then
about 45 tons of locks. The gesture was voluntary and meaningful, and it damaged what it was
attached to.

Anything that only accumulates has this problem, including [wax](#wax-builds-up). Wax provides
the long-term view and it is also weight. So the limit goes in the design from the start:

- **Show totals, not every item.** A room shows how deep the wax is, not ten thousand stubs. Each
  candle stays addressable, but the view doesn't draw them all.
- **Old wax settles.** Over time it merges and loses the identity of individual candles while
  keeping the depth.
- **The count is never a score.** A candle count would be a streak, like Duolingo's, and a streak
  measures compliance, not understanding.

### Flame spreads through doors

If flame passes between candles, it passes between rooms, through doors: air and fire move
through an open door and stop at a closed one. The graph of rooms then carries attention as well
as navigation:

- **A door's state is a physical setting, not a permission.** Open, ajar, closed or sealed sets
  how much passes through. The dark `gloaming` and `gloom` rooms are what low flow looks like.
- **A closed door is a firebreak, which is the privacy model.** Private by default and shared on
  purpose becomes the same mechanism as containment. Attention can't leak through a wall you
  didn't open, and you can see which doors you opened.
- **The fuel is unread material.** New material arrives at particular places in the graph, which
  is what [unread as a change](#unread-is-a-change-not-a-flag) computes. A room with new changes
  catches easily; a room you've fully read won't burn again until something changes there.

That makes the model the [forest-fire model](https://en.wikipedia.org/wiki/Forest-fire_model), a
cellular automaton whose behaviour is well studied: fuel regrows, fire spreads to neighbouring
cells that have fuel, burned cells don't reignite, and the system stays near a critical point with
occasional large spreads. That's a fair description of how attention moves through a collection:
mostly local, sometimes sweeping a whole region. It's cheap to simulate, and this repository
already covers the family ([case-cellular-automata](../korz/case-cellular-automata.md)).

In the model's other regime, fire burns everything: all lit, nothing dark, nothing left to read
from the contrast, like marking everything read. Two limits prevent this, both already in the
design: fuel regrows only where something changed, so an unchanged collection stops burning; and
doors start closed, so a spread needs consent to cross into another space.

Open question: can a candle be relit from the wax of someone who has left, as a memorial, or is a
flame that went out final? This is the same question as whether a reader's trail survives when
the reader is gone, and it should be decided together with the memorial case below.

### Memorial candles

A candle lit for a person is the oldest way of marking attention, and the archive this design
serves includes many people who can no longer light their own: Marvin Minsky, Seymour Papert,
Lynn Conway, Hugh Daniel, Tom Lord. A candle in such a person's room, with an author, a reason and
a date, is exactly the verdict record this page specifies. It is also the one case where showing
the total across all readers is clearly right.

The risk needs stating once. The [annotation history in the webtop README](README.md#earlier-annotation-layers)
shows that the layers public by default closed and the one with private and group scopes is still
running. Candles are vivid, which makes a leak worse. So: private by default, sharing on purpose,
and totals anonymous unless someone signs on purpose.

### What follows from candles being objects

**Light shows who made it.** The overlay can be written by people or produced by a simulation or
model. Because a candle has an `author`, a model's guess about what deserves attention and a
person's deliberate mark can be told apart at a glance. An unsigned light is a recommendation
engine.

**Lights can be published.** A set of candles with authors is a statement of how someone read
something ([VIEWS-AS-TESTIMONY.md](../pie-stack-views/VIEWS-AS-TESTIMONY.md)), so "here is how I
read this thread" can be shared. Two readers' sets can be diffed, which settles more than either
restating their position.

**Candles burn down on purpose.** A light that never dims misreports what you understand now: you
read something carefully in 2019 and couldn't explain it today. Fading keeps the overlay accurate,
the same discipline
[reasoning-is-not-science](../../skills/design-sense/lenses/reasoning-is-not-science.md) asks
for: a record you can't quietly lose, including when it counts against you. Fading is chosen per
verdict, and `understood` should fade faster than `read`, because it claims more.

**A convention makes a trail readable.** Minecraft players light caves by putting torches on the
right-hand wall going in, so on the way back the torches are on the left and you can tell which way
is out. A mark that shows direction is more useful than a mark that shows intensity. A `moor`
already records where you started from, and the candle should show it too. Wax drips down, so a
lopsided pool records which way you were facing.

## From dark to colour

The overlay moves from dark and monochrome, to lit, to coloured, to animated. That sequence is a
way of drawing the verdicts, and the colours are the reader's choices, not a completion
percentage:

```text
gloaming  →  seen  →  read  →  understood  →  annotated  →  forked
twilight     cold     warm     saturated     tinted        linked
```

In paint-by-numbers the system picks the colours and you fill them in. In a colouring book the
colours and where they go are yours, which is why `TINT` takes a `reason`. A physical version
exists: a bike ride through De Pijp in Amsterdam where the route colours in the streets and a
finished district fills in
([ebike ride gestures](https://github.com/SimHacker/WillWrightShowForFood/blob/main/apps/ebike-safari/design/sources/ride-gestures-2026-09.md)).
The reverse is OpenStrollMap's `gloom`, the streets you haven't ridden, which belongs to a reader
and not to the city ([OPENSTROLLMAP.md](OPENSTROLLMAP.md)).

## What to build first

1. **The verdict record:** the YAML above, in [CURSOR-STORAGE.md](CURSOR-STORAGE.md)'s format,
   with `corpus_version` so it can tell when it's out of date. Nothing is drawn yet; the data model
   is the first step, and it's small.
2. **Lingering writes `read`**, unless the pen is up. The dwell timer exists; send its output to a
   verdict instead of a prediction. The Svelte `PieMenu` port hasn't restored dwell timing yet,
   which blocks this (noted in the pie-stack-views README).
3. **`RELIGHT` on out-of-date plus read**, drawn as a relit room on a map you already know. This is
   what makes a thread readable a second time.
4. `FORK`, with the link back. Then ranking, then fading.

**See also:** [READING-CURSORS.md](READING-CURSORS.md), the reader these verdicts belong to ·
[../../skills/mind-mirror/HALLS-AND-ROOMS.md](../../skills/mind-mirror/HALLS-AND-ROOMS.md), the
lights they change ·
[../../skills/design-sense/lenses/view-state-is-the-users.md](../../skills/design-sense/lenses/view-state-is-the-users.md),
which treats losing this state as data loss ·
[PLAYABLE-CORPUS.md](PLAYABLE-CORPUS.md), where unvisited exits show there is more

↑ [webtop hub](README.md)
