# Files, souls and machines: a reply to Orion Reed

**Status:** Open letter, and a guide to what it links to
**Date:** 2026-12-22
**Author:** Don Hopkins
**Replying to:** Orion Reed, ["Digital Topology & Economic Power"](https://www.orionreed.com/posts/app-file-topology/), 26 February 2026

Hi Orion,

Your essay says that power follows the boundary: whoever controls where your data lives, and what can
read it, has power over you. I agree, and I've been working on it from the direction of games, old
machines and menus. Each section below says what I found and why you might want to follow its links.
Start with the one you were fascinated by when we talked in 2024.

-Don

## Embedded Constraint Graphics: grab the face by the lip

**Play with it: [Toward a blend you can push](https://hyperties.org/read/ecg/toward-a-blend-you-can-push/)**

You draw a few examples instead of writing constraints. Then you grab any part of the picture and pull,
and it works out how much of each example to mix so that part follows your hand. Tom Ngo invented it at
Interval Research in 1996, when I worked there. The patent has expired, so I wrote a free version.

- [My essay about ECG](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/don-hopkins/tom-ngo-embedded-constraint-graphics-at-interval.md):
  how it works, Golan Levin's talking faces, the character designer I pitched to Will Wright in 2013
  (touch Ernie's head, pull up, get Bert), and some very silly cartoon body parts I'm delighted to have a
  serious use for.
- [The course](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/ecg/COURSE.md): learn it one small idea at a time, from a mouth with two
  drawings to whole figures.
- [The source](https://github.com/SimHacker/WillWrightShowForFood/tree/main/packages/ecg), in TypeScript.

### Next: The Sims' character animation

**Make the Sims dance: [vitamoo.space](https://vitamoo.space/)**

I worked on The Sims' character animation at Maxis, and I've rewritten it in TypeScript and WebGPU as
[VitaMoo](https://github.com/SimHacker/MicropolisCore/tree/main/packages/vitamoo). Today you pick an
animation from a menu and it plays. Next I want you to take a Sim by the hand and pull, and have the rest
of the body follow, mixing poses an animator made. Whatever your hand isn't holding down is where the
personality goes: a Sim could breathe, or sulk, while you hold its hand.

Both halves run, and joining them isn't built yet. I'd love your ideas on it. I'd also love to introduce
you to Tom. Just say so.

## In short

Each line goes to its section, and each section to the full story.

- [Your argument, and where I agree.](#your-argument-briefly)
- [Will Wright asked for portable game data in 1996](#will-wright-asked-for-this-in-1996), and showed it live.
- [Maxis shipped it a few times](#what-maxis-shipped-and-what-it-didnt), but never for The Sims.
- [Good thing EA never built it.](#why-its-good-that-ea-never-built-it) It would have been a lock.
- [A state that criminalizes queer people now owns The Sims.](#who-owns-the-souls-now)
- [The expansion packs can stay. The families should be able to leave.](#where-the-hobby-model-ended-up)
- [Soul City is where they go between games.](#soul-city-wills-idea-held-in-files)
- [In moollm, the application is a file too.](#moollm-the-application-is-a-file-too)
- [Files aren't enough. Agreed.](#files-are-not-sufficient-agreed)
- [Whole computers, kept as files.](#the-machine-room-the-same-rule-for-old-software)
- [AI and old machines](#ai-and-old-machines): who ends up holding the knowledge?
- [A wizard does its magic once and leaves. An angel stays.](#screen-angels-applications-that-work-for-you)
- [Why these are one thing](#why-these-are-one-thing), and [an invitation](#an-invitation).
- [The time lost to menus](#postscript-the-time-lost-to-menus): the safe triangle is forty years old, and
  it's one slice of a pie.
- [Where we left off in May 2024](#postscript-where-we-left-off-in-may-2024): menus that show you the
  result, menus laid out by language models, and menus you edit in place.

## Your argument, briefly

The file used to sit apart from the application that made it, so your work existed whether or not the
tool did. Incumbents took that away twice: with formats only their program can read, and by moving the
file inside the application, then into the cloud. They bundled it with real improvements, so you can't
take one without the other. And now even a good export leaves behind the versions, the permissions and the
people, because nothing file-shaped can hold them.

[Read Orion's essay](https://www.orionreed.com/posts/app-file-topology/) first if you haven't. The rest of
this answers that last point.

## Will Wright asked for this in 1996

He told a Stanford class he wanted "persistent data that can move from one game to another". Then he loaded
a SimCity city into the prototype of The Sims, live, and zoomed in to the people on the street. I was in
the audience, and it's why I went to Maxis.

- [Watch the talk](https://www.youtube.com/watch?v=nsxoZXaYJSk), for the moment the city turns into a street.
- [The full story](sims/sims-who-owns-the-families.md#will-wright-asked-for-this-in-1996), with what he
  meant by games as a hobby, like a train set.
- [Transcript, slides and figures](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/will-wright/sources/1996-04-26-winograd-interfacing-to-microworlds/README.md).

## What Maxis shipped, and what it didn't

You could fly a helicopter over your own SimCity 2000 city, and drive through it. Spore hid whole creatures
inside pictures of themselves. But The Sims never loaded a city, and when EA switched off the Exchange, the
stories around everyone's families went with the server.

[What moved between games, and what got lost](sims/sims-who-owns-the-families.md#what-maxis-shipped-and-what-it-didnt).

## Why it's good that EA never built it

An EA format would have moved your characters between EA's games and nowhere else, and made leaving cost
more with every game you bought. Word's XML shows how that goes, with settings such as
`autoSpaceLikeWord95` that only Word can really follow.

[Portability used as a lock](sims/sims-who-owns-the-families.md#why-its-good-that-ea-never-built-it).

## Who owns the souls now

In August, EA was sold to Saudi Arabia's Public Investment Fund and its partners. In a 2022 survey, 43% of
Sims players identified as LGBTQIA+. Same-sex relations are a crime in Saudi Arabia. The question isn't
whether the new owners will be kind. It's who controls the files, the formats and the servers.

- [What changed, with sources](sims/sims-who-owns-the-families.md#who-owns-the-souls-now).
- [How inclusivity saved The Sims, and what has to protect it now](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/don-hopkins/sources/qgcon-inclusivity-paper/soul-city-soul-saver-thesis.md).

## Where the hobby model ended up

116 add-ons, $1,600.84 at full price, and a shop where only approved makers may sell. Players stayed because
"their hundreds of dollars of packs were in The Sims 4, and so were their families." Packs are things you
bought. Families are people you made.

[The Sims in 2026, as a case study of your essay](sims/sims-who-owns-the-families.md#where-the-hobby-model-ended-up).

## Soul City: Will's idea, held in files

A place between games, where a character is a folder of plain text in git. A person can read it, a program
can parse it, and a language model can play it. There's no single copy for anyone to own or switch off.

- [A place between games](../skills/soul-city/A-PLACE-BETWEEN-GAMES.md): the town it's named after, how it
  works, and which games come first.
- [The Uplift](../skills/soul-city/THE-UPLIFT.md): the story of one Sim, saved on a USB stick in 2001, waking
  up there. Read this one for fun.
- [Soul bridges](../skills/soul-city/SOUL-BRIDGES.md): how a character gets out of a shipped game's save file.

## moollm: the application is a file too

[moollm](https://github.com/SimHacker/moollm) treats a git repository as a world that people and language
models share, like a text adventure. The programs are text in the same tree as the data, so links hold the
relations, the git log holds the versions, and a clone takes all of it.

[The application is a file too](APPLICATION-AS-FILE.md): how that answers your last paragraph, and the two
places where your critique still bites.

## Files are not sufficient: agreed

You wrote that applications should be users of data instead of containers for it. In moollm, delete every
program and the world is still there to read. What git doesn't settle is governance: a fork gives everybody
the right to leave, but it doesn't say who gets to merge.

- [What the repository adds to files, and what it doesn't](APPLICATION-AS-FILE.md#files-are-not-sufficient-agreed).
- [Our first try at governance](https://github.com/SimHacker/WillWrightShowForFood/blob/main/catalogs/soul-city/membership-model.md). It's the part I'd most like you
  to criticize.

## The Machine Room: the same rule for old software

**Run one: [hyperties.org/machine](https://hyperties.org/machine/)**

A PDP-10 running Zork, a SPARCstation running NeWS, Self and Garnet, an Apple II with a little person living
in it, all in web pages. Their disks and snapshots are files you can download, with the source linked beside
them.

- [Whole computers, kept as files](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/COMPUTERS-AS-FILES.md): the rule, and a 1986 table of
  the ARPANET that became a working network, because it was plain text somebody had emailed me.
- [Upcycling Little Computer People](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/UPCYCLING-LCP.md): running an old program unchanged,
  then giving it what it never had.

## AI and old machines

I made the Machine Room with a lot of help from Claude, and people I respect hate that. So I wrote down where
I agree with them, where I don't, and what would change my mind. It's your question from another side: who
ends up holding the knowledge, the people or the tool?

[AI and Old Machines](AI-AND-OLD-MACHINES.md).

## Screen angels: applications that work for you

A wizard does its magic once and leaves. An angel stays, shows its work, can be undone, and serves you, not
the app's owner. It can read the screen and work the controls of a program that never had an API. You make
one by showing it what to do: programming by demonstration always got stuck on generalizing from one example,
and language models can help with that now.

- [What is a screen angel?](https://github.com/SimHacker/MicropolisCore/blob/main/apps/screen-angel/WHAT-IS-A-SCREEN-ANGEL.md): the idea, what runs today, and
  what it owes to Prefab and Triggers.
- [The collection](https://github.com/SimHacker/MicropolisCore/tree/main/apps/screen-angel/skills/screen-angel/angels),
  one folder for each, to fork and add to.

## Why these are one thing

Will's prototype read a SimCity file. Soul City keeps characters as files that outlive their games. moollm
keeps the programs and the history beside the work. The Machine Room keeps whole computers. Screen angels
work on your data without owning it. In each one the people who made the files keep them, and the history
travels along.

## An invitation

Your work on folkjs and libcomp comes at this from the local-first and malleable side. Mine comes from games
and old machines. I'd love to see where they meet.

The easiest way to judge is to try it. Clone [moollm](https://github.com/SimHacker/moollm), open it in Claude
Code or Cursor, play an adventure, then look at what it wrote to disk. Tell me what's wrong with it, or write
your argument into the world as a room of its own.

## Postscript: the time lost to menus

In February you wondered how much time people have lost clicking on the wrong menu items. The full answer is
[The time lost to menus](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/safe-triangle-and-pie-menus.md). The parts:

### Tog's wedge, 1986

Bruce "Tog" Tognazzini specified the safe triangle for the Mac, because your arm swings in an arc and menus
wanted a straight line. [In his own words](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/safe-triangle-and-pie-menus.md#togs-wedge-1986).

### Frank Leahy's Menu Manager

My friend Frank worked on it, and was touched that someone had noticed.
[How I found out](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/safe-triangle-and-pie-menus.md#frank-leahys-menu-manager).

### Lost, and found again

OS X copied Windows' timer instead. Amazon brought the wedge back, and patented its own version. Now the web is
finding it again. [The whole trail](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/safe-triangle-and-pie-menus.md#lost-and-found-again).

### Why it's still the wrong fix

You can't see the triangle, so you can't tell why the menu stayed open or when it will close.
[The argument](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/safe-triangle-and-pie-menus.md#why-its-still-the-wrong-fix).

### One slice of a pie

A wedge that starts at the pointer and opens the way you're going is one slice of a four-item pie menu, with
the other three wasted. [Use all four](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/safe-triangle-and-pie-menus.md#one-slice-of-a-pie).

### Nothing to tune

A guess needs tuning. A rule you can see and hold in your head doesn't.
[Why that matters](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/safe-triangle-and-pie-menus.md#nothing-to-tune).

### The new pies, and an invitation to break them

The new library is brutalist for now, and made to be reskinned. Only the drawing knows about Svelte, so if
React is your thing, clone them in React!

- [The code](https://github.com/SimHacker/MicropolisCore/tree/main/packages/pie), and
  [the design rules](https://github.com/SimHacker/MicropolisCore/blob/main/skills/pie-menu-design/SKILL.md), for people and coding agents.
- [Everything else I've gathered since 1986](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/safe-triangle-and-pie-menus.md#the-new-pies-and-an-invitation-to-break-them),
  with source for more than a dozen systems.

## Postscript: where we left off in May 2024

We talked on Twitter about ECG, pie menus and direct manipulation. Here's how far each has got.

### ECG is live

It is, and The Sims is next: [see the top of this page](#embedded-constraint-graphics-grab-the-face-by-the-lip).

### Feedback in the world

While you're still choosing, the thing itself shows what each choice would do, and goes back if you move away.
Try it in [Alex Warth's Sketchpad](https://hyperties.org/machine/applications/sketchpad/): put an instance of
one drawing in another, press the right button on it, and pull on Turn or Resize.
[Where that came from](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/pie-menus-in-the-world.md#feedback-in-the-world), with videos.

### Language models as menu designers

A model is good at seeing that two things are opposites and belong across from each other. Alex's program has
Dismember, so now there's Remember.
[The rules, and who wins when they disagree](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/pie-menus-in-the-world.md#language-models-as-menu-designers).

### Edit the menu itself

In place, with no dialog box. It's designed and not built, and it's where I'd most like your ideas.

- ["Keep It Real", the partner "Make It Real" needs](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/pie-menus-in-the-world.md#edit-the-menu-itself).
- [A Korz desktop](korz/korz-desktop.md), my sketch of where it would live. Tell me what you'd do differently!

## Sources

Each linked page lists its own. For this one: Orion Reed, ["Digital Topology & Economic Power"](https://www.orionreed.com/posts/app-file-topology/), 26 February 2026, and his posts of 4 and 5
March 2026 ([@OrionReedOne](https://x.com/OrionReedOne)).
