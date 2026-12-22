# Files, souls and machines: a reply to Orion Reed

**Status:** Open letter and design note
**Date:** 2026-12-20
**Author:** Don Hopkins
**Replying to:** Orion Reed, ["Digital Topology & Economic Power"](https://www.orionreed.com/posts/app-file-topology/), 26 February 2026
**Related:** [GIT-AS-FOUNDATION.md](GIT-AS-FOUNDATION.md) · [GITHUB-AS-MMORPG.md](GITHUB-AS-MMORPG.md) · [DIRECTORY-AS-IUNKNOWN.md](DIRECTORY-AS-IUNKNOWN.md) · [kernel/DIRECTORY-AS-OBJECT.md](../kernel/DIRECTORY-AS-OBJECT.md) · [skills/soul-city/](../skills/soul-city/README.md) · [sims/sims-will-wright-microworlds-1996.md](sims/sims-will-wright-microworlds-1996.md) · [sims/sims-portable-objects.md](sims/sims-portable-objects.md)

---

## In short

Each line links to its section.

- [Power follows the boundary.](#your-argument-briefly) Whoever controls where your data
  lives and what can read it has power over you. That's Orion Reed's argument, and I agree with all of it.
- [Will Wright asked for portable game data in 1996.](#will-wright-asked-for-this-in-1996)
  Then he loaded a SimCity file into the prototype of The Sims, live, to show what he meant.
- [Maxis shipped it a few times.](#what-maxis-shipped-and-what-it-didnt) SimCopter and Streets
  of SimCity flew and drove through your SimCity 2000 cities. The Sims never loaded one.
- [Good thing EA never built it.](#why-its-good-that-ea-never-built-it) An EA portability
  format would have let your characters move only between EA's own games, which would have
  tied you to EA more with every game you bought. Word's XML format shows how that goes.
- [A state that criminalizes queer people now owns The Sims.](#who-owns-the-souls-now) In a
  2022 survey, 43% of players identified as LGBTQIA+. The question isn't whether the new owners
  will be kind. It's who controls the files, the formats and the servers.
- [The expansion packs can stay. The families should be able to leave.](#where-the-hobby-model-ended-up)
  Packs are possessions you bought; families are people you made. Players stayed with The
  Sims 4 because "their hundreds of dollars of packs were in The Sims 4, and so were their
  families."
- [Soul City is where they go between games.](#soul-city-wills-idea-held-in-files) A place in
  between, where characters can stay a while and then move on into other games. They're kept as
  plain files in git, readable by people, programs and language models, and no one can take
  them away, because there's no single copy that one owner, company or server controls.
- [In moollm, the application is a file too.](#moollm-the-application-is-a-file-too)
  Programs, data and history in one repository. Clone it and you have all of it.
- [Files aren't enough. Agreed.](#files-are-not-sufficient-agreed) Git adds history, links
  and authorship. Governance is the part still open.
- [Old computers, operating systems, GUIs, games, apps, data and save files, kept as files.](#the-machine-room-the-same-rule-for-old-software)
  A PDP-10 running ITS with Zork and MACSYMA, a SPARCstation running SunOS with the NeWS window
  system and HyperLook, a PDP-7 running PIXIE, an Apple ][ running Little Computer People, all
  in a web page, with their disks, data and save files, snapshots you can download, and source
  pinned to what runs.
- [A wizard does its magic work once and leaves. An angel stays.](#screen-angels-applications-that-work-for-you)
  Screen angels watch over you, show their work, can be undone, and serve you, not the app's
  owner.
- [Show an angel what to do.](#screen-angels-applications-that-work-for-you) Programming by
  demonstration always stalled on generalizing from one example. Language models can do that
  part now.

[Postscript: the time lost to menus.](#postscript-the-time-lost-to-menus) On 16 February,
quoting Soren's video of a web menu with a "safe triangle" (which keeps a submenu open while
the pointer cuts across to it), you wondered how much time people have lost clicking the wrong
menu items. That gets its own postscript:

- [The safe triangle that keeps submenus open is forty years old.](#togs-wedge-1986) Bruce
  "Tog" Tognazzini specified it for the Mac in 1986, and Apple's 1987 Human Interface
  Guidelines documented and illustrated it.
- [It was lost and found again.](#lost-and-found-again) OS X copied Windows' timer. Amazon
  brought the wedge back. Now the web is rediscovering it.
- [It's one slice of a four-item pie menu.](#one-slice-of-a-pie) A cascading menu uses one direction
  and wastes the other three. A pie menu gives every direction a slice.
- [A guess needs tuning. A rule doesn't.](#nothing-to-tune) Pie menus choose by direction, a
  rule you can see and hold in your head, so nothing has to guess what you meant.
- [Try the new pies and tell me what's wrong.](#the-new-pies-and-an-invitation-to-break-them)
  SvelteKit components, brutalist for now, built to be reskinned. You're welcome to clone them in
  React.

[Postscript: where we left off in May 2024.](#postscript-where-we-left-off-in-may-2024) We talked
on Twitter about pie menus, direct manipulation and Tom Ngo's Embedded Constraint Graphics. Here's what I've
done about it since:

- [ECG is live.](#ecg-is-live) Grab a cartoon face by the lip and pull.
- [Menus that show you the result while you choose.](#feedback-in-the-world) Built, and running in
  Sketchpad.
- [Language models laying out pie menus.](#language-models-as-menu-designers) The rules are written
  down, and Claude lays out the Machine Room's menus with them.
- [Editing the menu itself, and "Keep It Real".](#edit-the-menu-itself) Not built yet. That's where
  I'd most like your ideas.

## Your argument, briefly

Power attaches to the boundaries of digital objects. In personal computing the file sat apart
from the application that made it, and that separation gave users agency: your work existed
whether or not the tool did, and switching tools was cheap. Incumbents enclosed it in two
ways. Proprietary formats left the file in your hands but made it unreadable to anyone
else. Internalization moved the file inside the application, as iTunes and Photos did with
their libraries. Cloud platforms then finished the move, putting the work in someone else's
database. They did it by bundling real improvements (versioning, collaboration, access from
any device) with the change in who holds the boundary, so you can't take one without the
other. Your last point is the one this note answers: even a good export no longer carries
the work, because its versions, permissions and collaborative context have nothing
file-shaped to go into.

I agree with all of it. I want to show you three projects of mine that are one project, and
that try to answer your last point directly: games, a microworld operating system, and a
room full of emulated computers. They share one rule. The work, the program and the history
all live in plain files in a git repository that anyone can clone.

## Will Wright asked for this in 1996

On 26 April 1996 Will Wright spoke to Terry Winograd's user-interface class at Stanford. A
student asked what he was working on. He said:

> "We've been kind of interested in our company for a long time about the idea of data
> portability."

He contrasted the game industry's "movie model" (one big title, it lives or dies, then the
next) with a "hobby model", like a train set, where some people build the hills and trees,
others the village or the track switching, and each person goes deep on their own part:

> "I want the games to actually be able to have persistent data that can move from one game
> to another, or have a large data set that I can reuse in different ways."

Then he showed what he meant: "This is a game I call Dollhouse. And if this looks familiar,
it's because I've just loaded a SimCity file into here." He zoomed from a SimCity 2000 city
down to the street, to little people walking around in it. Dollhouse became The Sims four
years later. I was in the audience; the talk is why I went to Maxis to work on The Sims.

The full talk, transcript and figures:
[the 1996 source bundle](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/will-wright/sources/1996-04-26-winograd-interfacing-to-microworlds/README.md)
· [video](https://www.youtube.com/watch?v=nsxoZXaYJSk)
· [my write-up on Medium](https://donhopkins.medium.com/designing-user-interfaces-to-simulation-games-bd7a9d81e62d)
· [moollm's summary](sims/sims-will-wright-microworlds-1996.md).

That's your file-era norm stated as a game design goal. The boundary in the demo is a file,
written by one program and read by another.

## What Maxis shipped, and what it didn't

Maxis delivered on it a few times:

- **SimCopter** (1996) let you fly a helicopter over any city you built in SimCity 2000.
- **Streets of SimCity** (1997) let you drive through them.
- **Spore** (2008) shared every creature, vehicle and building as a PNG picture with the
  creation's data inside it, so you could post a creation anywhere an image could go and
  someone else could drop it into their game.
- **The Sims** (2000) kept characters, houses and objects as files the player held. Maxis
  gave out tools to make more (the Transmogrifier, RugOMatic), and its Exchange website let
  players trade them. Fan sites such as SimFreaks and SimSlice built whole catalogs on those
  files. Steve Alvey's SimSlice even put a working SimCity inside The Sims.

The thing Will demonstrated did not ship. The Sims never loaded a SimCity 2000 city. The
data path from the city to the street, the core of the 1996 demo, stayed a prototype. And
there was never a general way to move a Sim, a house or an object between Maxis games, let
alone to anyone else's.

The sharing that did exist went the way your essay describes. The Exchange ran on the
publisher's servers. When EA released the Legacy Collection of The Sims on Steam, the
Exchange wasn't in it. The files still open, but the layer that held their context (who made
what, which family album story a character came from, which objects a house needs) went with
the server. Our notes on that gap:
[sims1-legacy-collection-exchange-gap](https://github.com/SimHacker/WillWrightShowForFood/tree/main/characters/will-wright/sources/sims1-legacy-collection-exchange-gap).

## Why it's good that EA never built it

If EA had built cross-game data portability, it would have been EA's format, on EA's
servers, under EA's terms: an EA markup language, EAML for short. It would have moved your characters between EA
games and nowhere else, made leaving more expensive with each game you bought, and given EA
one place to decide what every character may be. That is portability used as enclosure.

Microsoft showed how that goes. Word's XML format, standardized as Office Open XML (ECMA-376,
then ISO/IEC 29500 after the most contested ballot ISO had run), is XML on the outside and
Word's own internal structures on the inside. It carries settings such as
`autoSpaceLikeWord95`, `lineWrapLikeWord6` and `footnoteLayoutLikeWW8`, which tell a
program to behave like an old version of Word without saying what that behaviour is. During
the ISO process they were moved into an annex and marked not to be used in new documents. The format is
readable text that only one program can really interpret: your first kind of enclosure,
with a standards body's endorsement. That fight is the ODF fight your footnote 4 points to.

So the absence of an official bridge left room for a better one: a format nobody owns, in a
place nobody can switch off.

## Who owns the souls now

This stopped being abstract on 4 August 2026, when EA's sale to a group of investors
closed: Saudi Arabia's Public Investment Fund, Silver Lake and Jared Kushner's Affinity
Partners, for about $55 billion. The fund is chaired by Crown Prince Mohammed bin Salman.
The US Director of National Intelligence assessed in 2021 that he approved the operation to
capture or kill the journalist Jamal Khashoggi, who was killed and dismembered inside the
Saudi consulate in Istanbul in 2018
([ODNI assessment](https://www.dni.gov/files/ODNI/documents/assessments/Assessment-Saudi-Gov-Role-in-JK-Death-20210226v2.pdf)).
Same-sex relations are a crime in Saudi Arabia, and the law gives trans people no
recognition.

The Sims let same-sex couples fall in love in 2000, and over 25 years it added marriage,
gender-fluid options in character creation, top surgery scars and binders. For many players
it was the first place they could try being who they are. In a 2022 Maxis survey of more
than 18,000 players, 43% identified as LGBTQIA+. Those characters and the stories
players built around them now sit in a company owned by a state that criminalizes them.
Nothing has been removed yet. But under your analysis the question isn't whether the new
owners will be kind. It's who holds the boundary. Today they do: the servers, the formats,
the gallery and the terms. Several of the best-known Sims creators have already left EA's
creator program over the sale
([our notes](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/will-wright/sources/sims1-legacy-collection-exchange-gap/ea-ownership-representation-creators.yml)).

My QGCon paper, "How Inclusivity Saved The Sims", argues that inclusion in The Sims was
built into the game's rules, not painted on top. The follow-on argument is that what keeps
it now has to be built into the infrastructure too
([the thesis](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/don-hopkins/sources/qgcon-inclusivity-paper/soul-city-soul-saver-thesis.md)).

## Soul City: Will's idea, held in files

[Soul City](../skills/soul-city/README.md) is a place between games where characters can live
when the games they came from are gone, and a protocol for moving them across save-file
borders. It's named after Soul City, North Carolina, the Black-led planned town Floyd
McKissick founded in 1969. Its surprising ally was Richard Nixon: in 1972 his administration
made it one of thirteen projects in HUD's New Communities program, with $14 million behind it,
the first new town in America built with federal backing by a Black-led developer. Senator Jesse
Helms attacked it for years and forced a federal audit that froze its funding; the audit
cleared it, but the damage was done, HUD pulled out in 1979, and the town was foreclosed
([the namesake](https://github.com/SimHacker/WillWrightShowForFood/blob/main/repo-shows/will-wright-premiere/soul-city-namesake.md)).
Ours can't be shut down that way: there's no single copy that one owner, company or server controls.

A soul is a directory of YAML and Markdown. A person can read it, a program can parse it, and
a language model can play it. The pieces:

- [SOUL-MODEL.md](../skills/soul-city/SOUL-MODEL.md): what a soul, a mind and a persona are.
- [SOUL-BRIDGES.md](../skills/soul-city/SOUL-BRIDGES.md): the two gates a shipped game's save
  file has, and how a character crosses them.
- [PORTABLE-NPCS.md](../skills/soul-city/PORTABLE-NPCS.md): how characters from different
  games share one world without knowing about each other in advance. Creatures from three
  old text adventures (Hunt the Wumpus from 1973, Zork, and Colossal Cave Adventure) already
  live together in one maze this way.
- [IMPORTS-AND-EXPORTS.md](../skills/soul-city/IMPORTS-AND-EXPORTS.md): a character keeping a
  live link to a value in a game's save, such as a household's funds.
- [THE-UPLIFT.md](../skills/soul-city/THE-UPLIFT.md): the story of one Sim, saved on a USB
  stick in 2001, waking up in Soul City.

The software side is in MicropolisCore
([soul-city.md](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/soul-city.md)),
and the creator catalogs, bridges and community plans are in Will Wright Show For Food
([Soul City catalog](https://github.com/SimHacker/WillWrightShowForFood/blob/main/catalogs/soul-city/README.md),
[the data-portability theme](https://github.com/SimHacker/WillWrightShowForFood/blob/main/bits/theme-data-portability-crown-jewel/theme-data-portability-crown-jewel.md)).
The first bridges go to games whose makers still let players share: Tiny Life first, then
others. Bridges read files the player already holds; they don't break anyone's protection.

Soul City is also what drives the Machine Room: the emulators are there so old characters can
be read out of the disks they live on, by their own programs, running. Three bridges are
partly built
([the cabinet's Apple \]\[ bridges](https://github.com/SimHacker/WillWrightShowForFood/tree/main/packages/cabinet/src/apple2)).
A Little Computer Person's record comes out of his house disk and goes back into another, on
the Apple ][ and the Commodore 64. Timothy Leary's Mind Mirror's saved minds are decoded and
written back. Wizardry's characters and scenario are read and written through the game's own
record layout on its Pascal disk.

Little Computer People is the furthest along: its screen angel already moves him in, talks with
him and looks after him. The next step is an API the bridge uses to read and write everything
that makes him who he is, his dog included: the whole record exported, translated to YAML a
person can read, and imported back so it round-trips unchanged. Every game's characters get
the same treatment, and Soul City's
[endosymbiosis](../skills/soul-city/CHARACTER-ENDOSYMBIOSIS.md) is how a soul carries what it
brought from each game it has lived in.
Next are Tiny Life and Will's Proxi, which already exports to Minecraft: exchanging souls
between them and Soul City is planned, and I've talked it over with Ell, who wrote Tiny Life,
and with Will, who likes the idea.

## moollm: the application is a file too

Your two kinds of enclosure both work on the line between application and file. moollm
removes that line in the user's favour.

moollm treats a git repository as a world that people and language models share, like a
text adventure or a MUD. Directories are rooms, files are the objects in them, and
characters are files a person or a model can play. The programs, which moollm calls skills,
are Markdown and YAML that the model reads and follows, the way an interpreter runs a
program. So the program sits in the same repository as the data, in the same plain text,
under the same history. iTunes absorbed your music into its library. Here, your repository
holds the program along with everything else.

That answers your last paragraph in a specific way. The things you say can't be exported
have no other place to live:

- **Relations** are links between files.
  [DIRECTORY-AS-OBJECT.md](../kernel/DIRECTORY-AS-OBJECT.md) puts it as "the filesystem IS the
  object graph."
- **Versions** are the git log ([GIT-AS-FOUNDATION.md](GIT-AS-FOUNDATION.md)).
- **Authorship** is in the commits.
- **Collaborative context** is kept as files: play sessions, decisions, correspondence.

A clone takes all of it, because there was never a separate store to leave behind. A fork is
both the train-set hobby model Will described (one person adds a skill, another a room, a
third a character, and they send pull requests;
[GITHUB-AS-MMORPG.md](GITHUB-AS-MMORPG.md)) and the right to leave: if the main repository
goes bad, every fork is a complete world.

Two places where your critique still bites, and what we do about them:

1. **GitHub's own database.** Issues, pull request reviews, discussions and stars are rows on
   GitHub's servers, not in git, and a clone doesn't carry them. That's internalization at
   the community layer. Our rule is that anything that matters gets committed as a file,
   not left only in a thread.
2. **The interpreter.** Skills are plain text, but what runs them is usually a hosted model,
   so the dependency moves from the data to the interpreter. Skills are written as ordinary
   prose that any capable model can follow; moollm runs today in both Cursor and Claude Code.
   The rule is never to depend on one vendor's model in a way another model couldn't pick up
   from the text alone. And the model's share is meant to shrink. Skills grow by
   [play-learn-lift](../skills/play-learn-lift/README.md): play a task by hand with the model,
   learn which parts repeat and come out the same every time, then lift those parts into
   TypeScript or Python scripts (or, lord forbid, Bash scripts), modules and command-line
   wrappers that run with no model at all. TypeScript is preferred: the same module runs in
   Node or the browser, and other modules, screen angels and pages can import it and build
   on it, where a Python or Bash script can only be run from outside. What's left for the
   model is the judgment, and everything deterministic becomes ordinary code in the
   repository, which runs anywhere, with no model at all.

## Files are not sufficient: agreed

A week after the essay you wrote that applications should become *users* of data rather than
*containers* for it, the way IBM was made to unbundle software from hardware in the late
1960s. When the replies turned to files, you said filesystems are not entirely the point,
and not sufficient. I agree, and moollm is built on that difference.

A bare file is no better a container for your relational structure than an export is. What
makes the repository sufficient is three things on top of the files: the history and
authorship git keeps; links between files, so the relations are data too; and programs that
are themselves files in the same tree. In moollm a skill reads and writes the world's files
and owns none of them. Delete every skill and the world is still there, readable by a person
or by the next program. That is your "applications as users of data", with the application
unbundled down to a text file you can read.

What files and git don't settle is governance: who may merge, who decides what a shared
character may become, how a commons of souls is run. Forks give everyone the right to leave,
which disciplines whoever runs the main repository, but the right to leave isn't a
governance framework. Soul City's
[membership model](https://github.com/SimHacker/WillWrightShowForFood/blob/main/catalogs/soul-city/membership-model.md)
and [publish gates](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/don-hopkins/sources/qgcon-inclusivity-paper/soul-city-soul-saver-thesis.md)
are our first attempt, and it's the part I'd most like criticized.

## The Machine Room: the same rule for old software

The third part is a room of emulated computers that run in a web page: a PDP-10 running
MIT's ITS (with Zork, Adventure, Haunt, MACSYMA and MacLisp), a SPARCstation running SunOS
with NeWS, HyperLook and the Self language, an Apple II, a PDP-7 running the first Unix and
[PIXIE](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/PIXIE-RESTORATION.md)
(Heinz Lemke's 1969 interactive graphical editor from Cambridge, restored from its 128-page
listing), and more. It's in the Will Wright Show For Food repository under
[packages/cabinet](https://github.com/SimHacker/WillWrightShowForFood/tree/main/packages/cabinet)
and runs at [hyperties.org/machine](https://hyperties.org/machine/).

Its attitude is **upcycling**, a word from April and Melody Ayres-Griffiths's Apple ][
emulator, [microM8](https://paleotronic.com/software/microm8/)
([Upcycling with microM8](https://www.youtube.com/watch?v=DSnVe0xvkos), KansasFest 2018):
run the old machine faithfully, with its original software unchanged, and then give it what it
never had. In microM8 that means 3D graphics, live rewind and a debugger that runs time
backwards. In the Machine Room it means fast emulators, screen angels, pie menus, guides, and
bridges that carry characters out to other games. Little Computer People is the first program
upcycled all the way
([Upcycling Little Computer People](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/UPCYCLING-LCP.md)),
and the Machine Room's
[manifesto](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/MANIFESTO.md#a-federation-of-emulators-after-microm8)
says what it takes from microM8.

It follows the same rule:

- Disk images and machine snapshots are plain files anyone can download, served from our own
  server and cloud storage. Nothing ties them to one host; they could as well live on the
  Internet Archive, though it is slower to serve from, and we haven't yet asked the Archive's
  people whether they'd want that.
- Every program's page links its source, pinned to the exact version that runs
  ([the Machine Room guide](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/guides/machine-room.md)).
- The emulators are TypeScript that runs the same in a browser and in Node, so no server
  holds the only copy of a running machine. The ARPANET we're building to connect them
  follows suit: pages talk peer to peer, and only a gateway touches the outside network
  ([ARPA-GATEWAY.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/ARPA-GATEWAY.md)).

One detail from that work makes your McIlroy point better than I can. In 1986 Mike Brescia
at BBN sent me a plain text table of every ARPANET line and IMP. I used it for visualizations
in NeWS, then ScriptX, then the web. This month, forty years on, a forty-line script turned it
into a network our emulators can run
([the 1986 map](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/reference/arpanet-1986/README.md)).
It still parsed because it was text that had been emailed around, not a record in somebody's
database. The 1986 government host table, HOSTS.TXT, survived the same way.

## Screen angels: applications that work for you

You asked for applications to become users of data rather than containers for it. I use
"screen angel" for the kind of application that's left when you do that. It's a generic term,
like Microsoft's "wizard", for the opposite kind of helper. A wizard appears, does its magic,
making changes you can't see into or undo, and disappears; MFC's AppWizard wrote your program's skeleton once
and was gone. An angel stays with you, shows what it's doing, can be undone, and serves your
needs, not the application's or its company's.

There isn't just one angel; there are many, each for something particular. In the Machine
Room, the Apple ][ angel reads the screen and types for you, and the SPARCstation's recipes and
the PDP-10's program table do the same kind of work in other forms. There
can be angels for input and output devices, operating systems, window systems, applications,
tasks that cross applications, and interfaces people make themselves. Following HyperCard and
HyperLook, angels are made and edited in the same world as what they help: build an
interface or inherit one, then make an angel for it as easily as you made the interface.

The same ecosystem runs on the desktop as a higher-level window manager: an Electron app
with a full-screen transparent overlay and extensions for screen snapshots and video
capture, as Simon Schneegans's [Kando](https://github.com/kando-menu/kando) does for pie
menus, but for any kind of help ([Screen Angel](https://github.com/SimHacker/MicropolisCore/blob/main/apps/screen-angel/README.md#not-one-angel)). It works from outside and above applications that give it
no API, reading their pixels and accessibility trees, so a program whose data is locked in
an unreadable format, the first kind of enclosure in your essay, can still be read and driven
from outside. But it comes back to the browser: one programmable
substrate of TypeScript modules and protocols, with direct access to memory, and modules
that decode, encode, import, export, operate on and show live data structures. Soul Angel,
which carries characters out of games into Soul City, is one of those angels.

An angel isn't only an interface for a person. It can export what it does as an importable
TypeScript module with a command-line wrapper, so programs and agents get the same screen
scraping, pattern recognition, input transformation, state machines, expect scripts,
testing and benchmarking, and snapshot setup and restore scripts. That's your "applications
as users of data" one level up: the application's abilities become data too, a module
anyone can use, not something you can only reach through its window.

Angels are also users of applications, the ones that were never designed to be used by
anything but a person at the screen: no API, no scripting, no accessibility support. An angel
reads their screens and works their controls the way a person would, and so gives them the
programming interface, and the accessibility, they never had.

Parts of this run in the Machine Room now, and the rest is the plan for making them one
system. There is one adapter interface for a machine: its clock in its own ticks, its screens
as pictures, its text ports, paced keyboard and pointer drivers, and its devices as event
sinks. The SPARCstation implements it today, and the other machines are to follow. One
program player, generic over that interface, runs YAML programs that wait for pictures or
console text, match output expect-style with regular expressions and captures, send input,
repeat steps, and take screenshots and snapshots. The Apple ][ has its own angel engine
already working in the page: it recognizes screens, answers prompts, and speeds up the
machine through the boring parts. Angels read emulated memory without side
effects, including a running ITS job's memory through its page tables. Input is recorded as
streams in each device's own dialect, with a patchbay to connect them, so a recording made on
one machine's device can be played into the same kind of device on another. The same code
runs from the command line: one command boots a SPARCstation into
SunOS, starts OpenWindows and Garnet, waits for the windows, and saves the snapshot the
website serves. Old software that was never meant to be scripted gets a high-level API by
running on an emulated machine with an angel wrapped around it.

The way to make an angel should be to show it what to do. Programming by demonstration
(Pygmalion, SmallStar, Cypher's Eager, and Richard Potter's Triggers at Maryland's HCIL,
which automated Mac applications by reading their pixels) always stalled on
generalization: turning one recorded run into a program that does the right thing next
time. A language model can now read a recording together with what was on the screen before
each action, and propose a readable program: which text is a parameter, what each step waited
for, which repetitions are loops. The person reads it, runs it against a snapshot, and
corrects it.

Screen angels come from that line of work. Morgan Dixon and James Fogarty's
[Prefab](https://doi.org/10.1145/1753326.1753554) (CHI 2010), at the University of
Washington, recovers an application's widgets from its pixels alone and adds behaviour to
programs without their source. Dixon also proposed a public exchange, run like Wikipedia,
where people would write, share and improve Prefab wrappers for each application. The
[collection of screen angels](https://github.com/SimHacker/MicropolisCore/tree/main/apps/screen-angel/skills/screen-angel/angels)
in git is meant to be that: one directory per machine, application or
task, anyone can fork it, and improvements come back as pull requests. Prefab and Triggers
inspired my aQuery proposal of 2013, a
jQuery-like selector and event library for the accessibility trees and pixels of desktop
applications
([the proposal and its history](https://github.com/SimHacker/MicropolisCore/tree/main/apps/screen-angel/sources)),
and aQuery became the design and implementation of Screen Angel: an Electron app whose native
extensions give it screen snapshots and video capture, and the platform's APIs for
accessibility, window management and desktop integration, all driven from TypeScript.

## Where the hobby model ended up

The "hobby model" Will described in 1996 had two parts. One was add-ons: like pieces for a
train set, each new thing you buy works with what you already have. The other was the data you
make moving from one game to the next. A documentary released this month,
["What The Hell Happened to The Sims"](https://www.youtube.com/watch?v=1ih_6OMNGgQ) by Nelvox
(17 December 2026), follows what EA did with each. (It also cites my recording of the 1998
build that got The Sims approved for release.) EA kept the first part and made it bigger:
expansions, then stuff packs, a store inside the game, kits and creator kits. On 30 November
2026 The Sims 4 had 116 add-ons on Steam, $1,600.84 at full price. The second part never
came. This year turned your essay into a case study:

- **The marketplace, March 2026.** Approved "makers" sell packs inside the game for Moola, a
  currency sold only in bundles, which can't be earned by playing, refunded or transferred.
  Makers get about 30%. A maker pack must be exclusive: it can't be offered anywhere else,
  free or paid. In 2000 any object file worked in anyone's game and anyone could share it.
  The documentary: "The only question was who would be adding them and whether you would
  have to pay. 26 years later, the answer was anyone Electronic Arts approved." The object is
  still a file on your disk, but only EA may hand it to you.
- **The Sims Mobile, January 2026.** EA shut it down after seven years. Purchases worked
  until the last day and leftover currency wasn't refunded. "When the servers went, the house
  went, and so did everything bought for it." That's your cloud stage, finished.
- **No Sims 5.** EA's Laura Miele explained that players shouldn't have to start from
  scratch and give up what they'd created and the content they'd bought, 85 packs over ten
  years. Accumulated purchases are why the old game can't be allowed to end. When the indie
  life sim Paralives launched in May, players liked it and stayed anyway: "Their hundreds of
  dollars of packs were in The Sims 4, and so were their families." Leaving would have
  meant leaving their characters behind, and that is the cost that matters most.
- **"A unified ecosystem across games, marketplaces, and social spaces."** That was EA's CEO
  Andrew Wilson in 2025 on the plan for The Sims. It's the EAML I described above, announced
  as strategy: characters that move only among EA's own games and stores.

The documentary ends by noting that the hobby model was Maxis's plan before EA owned it, and
that "what Electronic Arts did was make it bigger." It made the add-ons bigger and left out
the part that would let what you made leave.

"And so were their families" is the problem Soul City exists to solve. Expansion packs and the
other add-ons are material possessions, things you bought, and they can stay where you bought
them. Will learned that the hard way: the 1991 Oakland Hills firestorm burned his house down,
his family got out safe, and rebuilding a life out of replaced things is part of where The Sims
came from. A family is something you made: people with names, histories, relationships and
stories, often played over years. Today they can only live in the save files of the game they
were made in, so leaving the game means leaving them. Soul City is the place between games they
can go instead: a family read out of a save, kept as plain files in git with its history, and
carried across into Tiny Life, an indie life sim already in the family, or whatever comes next,
without asking the publisher.

## Why these are one thing

Will's Dollhouse read a SimCity file. Screen angels work on your data, in the browser and on
the desktop, without owning it. Soul City holds characters as files that outlive their
games. moollm holds the programs and the history as files in the same repository as the
work. The Machine Room holds whole computers as files, with their source beside them. Each
one keeps the files, and control of them, with the people who made them, and each one uses git so that
versions, authorship and context travel with the work instead of staying on a server.

## An invitation

Your work at Ink & Switch and on folkjs and libcomp comes at the same problem from the
local-first and malleable-software side. Ours comes from games and old machines. A skill in
moollm is meant to be the opposite of rigid software: a page of text anyone can read and
change, and the model runs the changed version. I'd like to see where the two approaches
meet.

You'd find this easiest to judge by trying it. Clone
[moollm](https://github.com/SimHacker/moollm), open it in Claude Code or Cursor, and play an
adventure; then look at what it wrote to disk. Or open a machine at
[hyperties.org/machine](https://hyperties.org/machine/) and download its snapshot. I'd
welcome your criticism, especially about the two weak points above. If you want to
contribute, a pull request is how everything here grows, and you'd be welcome to write your
argument into the world as a room or a character of its own.

-Don

## Postscript: the time lost to menus

On 16 February 2026 Soren posted a video of a web dropdown menu with a "prediction
cone/safe triangle", which keeps a submenu open while the pointer cuts diagonally across the
parent menu's other items:

> "prediction cone/safe triangle — this is something we take so much for granted in modern
> day native UIs. but it's not the same for most web-based dropdown menus. it took me a while
> to implement this here. Amazon, macOS, Windows all implement some version of this."
> ([Soren, @sorenblank](https://x.com/sorenblank/status/2023214633298039149))

You quoted it the same day ([your post](https://x.com/OrionReedOne/status/2023447781315362936)):

> "I wonder the cumulative time humanity has spent clicking on the wrong items in menus when
> this would have saved them"

Three people answered you. Soren: "i wonder that too 🤔". Judah: "most places with menus have
this implemented i believe". Dustin Freeman: "The worst part is this method was invented like
10-15 years ago." It was invented forty years ago, as the rest of this postscript shows.

Soren's post got about 12,400 likes, 650 reposts, 169 replies and 77 quotes. The conversation
around it went three ways:

- **Before and after.** Soren followed up the next day with a side-by-side,
  ["w/o prediction cone" VS "w/ prediction cone"](https://x.com/sorenblank/status/2023607579369500890),
  and pointed to Linear's write-up of the same technique,
  ["Invisible details"](https://linear.app/now/invisible-details), as where he started.
- **Make it native.** Una Kravets quoted it to say that Open UI is
  [defining a native menu element for the web, with a safe triangle for submenus built in](https://x.com/Una/status/2023802345231155513):
  "Fingers crossed you'd never have to implement something like this ever again."
- **Package it.** In the weeks around it, others shipped it as libraries, such as a
  [zero-dependency TypeScript menu library](https://prediction-cone.pavlusha.me/) with
  velocity prediction, and a
  [CSS-only safe triangle](https://ics.media/en/entry/260803/) using `clip-path`.

All three accept the linear cascading menu and patch it, by hand, in a library, or in the
browser. The patch is forty years old.

### Tog's wedge, 1986

Bruce "Tog" Tognazzini specified it for the Macintosh in 1986. He
described it in his column
["A Quiz Designed to Give You Fitts"](https://www.asktog.com/columns/022DesignedToGiveFitts.html):

> "When I specified the Mac hierarchical menu algorithm in the mid-'80s, I called for a
> buffer zone shaped like a <, so that users could make an increasingly-greater error as they
> neared the hierarchical without fear of jumping to an unwanted menu."

His reason was anatomy. The menu demanded a straight horizontal move, but our forearms are
"mounted on a pivot we like to call our elbow", so the hand moves in an arc. The
first edition of Apple's *Human Interface Guidelines* (1987, page 87;
[Internet Archive](https://archive.org/details/applehumaninterf00appl)) documented it as the
"drag delay", which lets the user "drag diagonally from the submenu title into the submenu,
briefly crossing part of the main menu, without the submenu disappearing."

### Frank Leahy's Menu Manager

My friend Frank Leahy worked on it. He rewrote the Menu Manager for the Mac SE and Mac II.
We were working together at Current TV years later, complaining about how far Apple had
fallen from those guidelines, and I mentioned that the 1987 book illustrated and justified
that one subtle feature. Frank told me he had worked on it, and that he was
touched someone had noticed. (Tog remembers Jim Batson working out the math; a developer who
was at Apple then remembers Frank in his office tuning it for direction, time and velocity.
I transcribed the guidelines' passage and figures on Hacker News in
[2018](https://news.ycombinator.com/item?id=17404345), and told the story of meeting Frank
[then](https://news.ycombinator.com/item?id=17404778) and
[in 2022](https://news.ycombinator.com/item?id=32961306).)

### Lost, and found again

Then it was lost. Tog: "Sadly, the NeXT folks, when coming to Apple, copied Windows, rather
than the Mac, in designing the hierarchical menu interface for OSX." Windows used a timer
instead, holding the submenu open for about half a second, which rewards moving fast just
when people slow down to be careful. Ben Kamens's 2013
[write-up of Amazon's mega-dropdown](https://bjk5.com/post/44698559168/breaking-down-amazons-mega-dropdown)
brought Tog's wedge back to the web, and Tog, in its comments, said he was glad to see it
resurrected and that it is "firmly in the public domain." Amazon had meanwhile filed a patent
on its own version, [US9733783B1](https://patents.google.com/patent/US9733783B1/en),
"Controlling a user interface", on 1 November 2012 (Gareth Farrington, Michael Brundage and Drew
Stamps; granted 2017), which claims an "enlarged region" built from the pointer and the item
it left. When that thread turned up the patent, people took it for the origin. The idea is
twenty-five years older, in Apple's printed guidelines. Soren's post is the same
rediscovery thirteen years later, and Open UI's native menu element would be the first time
the web gets it without each site rebuilding it.

### Why it's still the wrong fix

I made this argument on Hacker News in 2024, in the thread
about Simon Schneegans's Kando pie menus
([comment](https://news.ycombinator.com/item?id=39228342)). The safe triangle is a hidden,
non-standard behaviour. Users can't see where the triangle is, why the submenu stayed open,
or when it will close. It's hard to implement, there's no definition of correct, and getting
it right takes the kind of user testing Apple did under Tog and nobody does now. So users
can't count on it, and they're lucky when it works. It violates the
[Principle of Least Astonishment](https://en.wikipedia.org/wiki/Principle_of_least_astonishment):
the computer should interpret your gesture in a way you can predict, and show you
immediately and unambiguously how it's interpreting it. Ben Shneiderman's definition of
direct manipulation asks for the same thing: "continuous representation of objects of
interest together with rapid, reversible, and incremental actions and feedback."

### One slice of a pie

Look at the shape of Tog's fix. A wedge with its point at the pointer, opening in the
direction you're moving, is one slice of a four-item pie menu. The cascading menu uses that slice in
only one direction, toward the submenu, and doesn't show it. Moving up, down or back does
nothing, so it uses one of the four directions and wastes the other three. A pie menu gives
every direction its own wedge and shows them all.

The safe triangle also guesses what you meant from a region of the screen you can't see. Pie
menus, which I've worked on since 1986, remove the need to guess:

- Choice depends on direction, not distance. Every item is the same short distance from the
  pointer, and each item's target is a wedge reaching to the edge of the screen, so a small
  movement in the right direction is enough and overshooting costs nothing.
- A submenu opens centred where the pointer already is. There's no path through other items
  to protect, because there's nothing to travel to.
- The boundaries are visible. Every slice is drawn, so you can see the line between one
  choice and the next, and the current slice is lit as you move. Nothing is decided by an
  invisible zone or a timer.
- It's reversible. Move back to the centre and nothing is chosen; move into another slice
  and that one is current instead.
- Experienced users move before the menu appears (mouse-ahead), and the movement is the same
  one they made while the menu was showing, so using the menu is practice for the gesture.
- In the controlled study Jack Callahan, Mark Weiser, Ben Shneiderman and I ran in 1988, pie
  menus were about 15% faster than linear menus, with a significantly lower error rate.

### Nothing to tune

With respect to Tog and Frank, the developer's memory of Frank tuning his code for direction,
time and velocity says the most. The safe triangle has to be tuned because it's a guess: the
computer infers from how you're moving which item you mean, and the inference has
thresholds. A pie menu's essential mechanism has nothing to tune. Which slice the pointer's
direction falls in is the choice, and that rule is simple enough to live in the user's head,
so the user knows exactly how the menu will read a movement and the computer never guesses.

Pie menus do have parameters, but they're polish around that rule, not the rule: how a pie
near the screen's edge is moved inward and the pointer tracked as if warped, how long the
pointer must be still before the menu is drawn during mouse-ahead, and when drawing gives
way to a gesture already under way. Those should be tuned for each application and device.
None of them changes what a movement means.

One refinement to the rule itself comes from how people actually point. Labels and icons are
targets too, and they sit in front of the slices. A long label or a large icon can spill
across its slice's boundary into the neighbouring wedge; pointing at it chooses its item,
not the neighbour whose wedge it happens to overlap. People aim at what they can see, and
expect to get it. So the full rule is still one a user can hold in their head: what you're
pointing at, if it's a label; otherwise, the slice your direction falls in. The library
implements it that way: items as drawn are hit first, then the slices.

The same argument separates pie menus from gesture recognition. A recognizer is a black box:
where is the line between a "u" and a "v"? A pie menu shows its lines on the screen. That
makes it more than self-revealing. Its model is one the user can see, understand, predict
and trust, and every gesture is a choice the user could have made with the menu showing.

### The new pies, and an invitation to break them

I'm at the start of a new implementation, `@micropolis/pie`, as SvelteKit components (Svelte 5), and I'm
putting it into the Machine Room, where pies are on the outline's rows, the places menu and
the machines' toolbars. It's built in layers that work on their own: exact slice geometry,
layouts, contents, tracking with no DOM at all, and a drawing component. The design rules,
gathered from my own work since 1986 and from Kando, Blender and Krystian Samp, are written
as a skill that people and coding agents can both follow.

- The library: [MicropolisCore/packages/pie](https://github.com/SimHacker/MicropolisCore/tree/main/packages/pie)
  ([PieMenu.svelte](https://github.com/SimHacker/MicropolisCore/blob/main/packages/pie/src/PieMenu.svelte))
- The design rules: [skills/pie-menu-design](https://github.com/SimHacker/MicropolisCore/blob/main/skills/pie-menu-design/SKILL.md)
- In use: [hyperties.org/machine](https://hyperties.org/machine/) (right-click a row of the
  outline), and the Machine Room's
  [places pie](https://github.com/SimHacker/WillWrightShowForFood/blob/main/apps/ties/src/lib/PlacesPie.svelte)

If React is your thing, you're welcome to clone them in React! Only the drawing component,
`PieMenu.svelte`, knows about Svelte. The shapes, layouts, contents and tracking under it are plain
TypeScript with no dependencies, so you can use those as they are and write just the drawing.

There's also a lot of background, which I used as context for the design and the code. It's all there
for you, or for your coding agent, to read:

- Source code for the pie menus I've made and collected since 1986, for NeWS, X10, X11, SunView,
  Emacs, Tcl/Tk, GTK, ActiveX, OpenLaszlo, Palm, Unity and more, with the papers, talks and the data
  from the 1988 experiment: [SimHacker/PieMenus](https://github.com/SimHacker/PieMenus)
- Design documents on
  [Fitts' Law](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/pie-menus-fitts-law.md),
  [gesture space](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/gesture-space-and-pie-menus.md),
  [Kando](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/kando-cross-platform-pie-menu.md),
  [virtual pointers and cursors](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/virtual-pointer-and-pie-cursors.md),
  and [color and font pies](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/color-and-font-pies.md)
- Notes on where they could go next, such as memory palaces, reselection and pumping them up:
  [pie-stack-views](pie-stack-views/README.md)

A warning before you look. This is a sketchy prototype that needs a lot more iteration, and
testing against many more kinds of use. What's published now is a touchstone, not a
finished design, and it looks brutalist: plain lines and text. That's deliberate as far as
it goes, because the drawing is meant to be skinned and restyled completely by people who
are better graphic designers than I am. The components are meant to be reused outside the
Machine Room. They're MIT licensed, so you're welcome to use them, take them apart and tell me
what's wrong with them.

## Postscript: where we left off in May 2024

You and I talked about this on Twitter in May 2024. I sent you a lot at once, and my network
scrambled the order. Here it is again for both of us, with what I've done since.

### ECG is live

I told you about Tom Ngo's Embedded Constraint Graphics, from Interval Research in 1996. You draw
examples instead of writing constraints. Then you grab any part of the picture and pull, and it
works out how much of each example to mix so that part follows your hand.

Now you can try it: [Toward a blend you can push](https://hyperties.org/read/ecg/toward-a-blend-you-can-push/).
Grab the face by the lip. Type a line and it talks, or press Listen and it moves its mouth along with
you. Further down you turn a head by its nose, and drag the corner of one window while the rest of the
screen rearranges itself. The data and code are under each demo.

The patent expired in 2016, so I wrote a free version in TypeScript, laid out as
[a course](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/ecg/COURSE.md) you
can read and play with
([source](https://github.com/SimHacker/WillWrightShowForFood/tree/main/packages/ecg)). The face is
after Golan Levin's Mouther, which he made with Tom's ECG editor at Interval.

I'd love to introduce you to Tom. Just say so.

### Feedback in the world

I sent you two videos: my [Unity3D pie menus](https://www.youtube.com/watch?v=sMN1LQ7qx9g), and
[MediaGraph](https://www.youtube.com/watch?v=2KfeHNIXYUc), a music navigator that uses them, which I
made for Will Wright's Stupid Fun Club. In those the menu isn't a layer on top of the world. While
you're choosing, the world shows what each choice would do, and undoes and redoes it as you change
item, direction and distance. You can browse the menu without breaking anything. In MediaGraph the
roads and icons you're editing are a kind of pie menu too: you steer by stroking, and the items come
to you.

Since then I've built that into `@micropolis/pie`. Any item can preview its result on the thing
itself, and put it back if you move away. Items can also pull out, so distance sets how much, in
notches or smoothly. You can try both in
[Alex Warth's Sketchpad](https://hyperties.org/machine/applications/sketchpad/), his rebuild of Ivan
Sutherland's, which I gave pie menus. Put an instance of one drawing in another, press the right
button on it, and pull on Turn or Resize.

### Language models as menu designers

Laying out a pie menu well is hard. Most people haven't studied Fitts' Law, or measured which
directions are fastest. I'd been asking ChatGPT to do it from rules of thumb. It's good at seeing
that smile and frown, left and right, or on and off are opposites and belong in opposite directions.
It can tell that some pairs want to be vertical and others horizontal, and that the most important
items deserve up, down, left and right, which are easier to hit than the diagonals. Those wishes
conflict, so it can weigh them, offer you several layouts, and let you say what matters most to you.

Since then I've written the rules down as
[a skill](https://github.com/SimHacker/MicropolisCore/blob/main/skills/pie-menu-design/SKILL.md) for
people and models, including which rule wins when two disagree. What you've arranged by hand always
comes first, and the model has to explain its choices so you can argue with them. Claude lays out the
Machine Room's menus with it.

Here's one from Sketchpad. Alex's program has Dismember, which takes an instance apart, and
it was asking for an opposite. So now there's Remember, which puts the members back together. Across
from each other the other way are Misremember, which knocks things a little out of place, and
Recollect, which solves the constraints until they're right again.

Still to do: an agent that offers several layouts side by side, and menus that measure how they're
used so the next layout can learn from it.

### Edit the menu itself

What I liked about where you were taking tldraw was editing the elements of the interface directly,
with no escape hatch to a dialog box. My Unity menus showed why that matters. You could define them
in JSON, in Unity's property editor, or in the 3D world. The property editor unwinds a circle into a
scrolling list, so you can't see where anything is.

In the new library a menu is plain data that people, programs and models can all read and write. When
a pie is pinned up, its empty slices are already places to drop things. The editor that uses them,
where the menu you're editing is the menu you're using, is designed and not built.

I also wanted "Make It Real" to have a partner, "Keep It Real", that draws the interface and its code
back onto the canvas, where you can go on editing them. I haven't built that either. I want to build
it into a desktop of my own, made from pie menus, moollm and
[Korz](korz/README.md), the language by David Ungar, Harold Ossher and Doug Kimelman where what an
object does depends on its context. The design so far is
[A Korz desktop](korz/korz-desktop.md). Tell me what you'd do differently!

## Sources

- Orion Reed, ["Digital Topology & Economic Power"](https://www.orionreed.com/posts/app-file-topology/), 26 February 2026, and his posts of 4 and 5 March 2026 ([@OrionReedOne](https://x.com/OrionReedOne)).
- Will Wright, talk to Stanford CS547, 26 April 1996:
  [source bundle](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/will-wright/sources/1996-04-26-winograd-interfacing-to-microworlds/README.md),
  [video](https://www.youtube.com/watch?v=nsxoZXaYJSk).
- SimCopter and Streets of SimCity loading SimCity 2000 cities:
  [SimCopter](https://en.wikipedia.org/wiki/SimCopter),
  [Streets of SimCity](https://en.wikipedia.org/wiki/Streets_of_SimCity).
- Office Open XML standardization and compatibility settings:
  [Standardization of Office Open XML](https://en.wikipedia.org/wiki/Standardization_of_Office_Open_XML);
  Brian Jones (Microsoft), [on moving compatibility settings to an annex](https://learn.microsoft.com/en-us/archive/blogs/brian_jones/500-national-body-comments-posting-today).
- EA sale closing, 4 August 2026:
  [EA announcement](https://www.ea.com/id/news/ea-announces-completion-of-acquisition),
  [AP via ABC7](https://abc7.com/post/video-game-giant-electronic-arts-closes-55-billion-go-private-sale-business/19631707/).
- Jack Callahan, Don Hopkins, Mark Weiser and Ben Shneiderman, "An Empirical Comparison of Pie vs. Linear Menus", CHI 1988; quoted in [skills/pie-menu-design](https://github.com/SimHacker/MicropolisCore/blob/main/skills/pie-menu-design/SKILL.md).
- nelvox, ["What The Hell Happened to The Sims"](https://www.youtube.com/watch?v=1ih_6OMNGgQ), YouTube, 17 December 2026.
- [ODNI assessment of the Saudi government's role in Jamal Khashoggi's death](https://www.dni.gov/files/ODNI/documents/assessments/Assessment-Saudi-Gov-Role-in-JK-Death-20210226v2.pdf), 26 February 2021.
