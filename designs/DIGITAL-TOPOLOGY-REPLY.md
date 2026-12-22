# Files, souls and machines: a letter to Orion Reed

**From:** Don Hopkins
**Date:** 22 December 2026
**Answering:** Orion Reed, ["Digital Topology & Economic Power"](https://www.orionreed.com/posts/app-file-topology/), 26 February 2026
**The long version:** [DIGITAL-TOPOLOGY-NOTES.md](DIGITAL-TOPOLOGY-NOTES.md), with the sources

Hi Orion,

When we talked in May 2024, you were fascinated by Tom Ngo's Embedded Constraint Graphics. So let me
start there, because now you can play with it.

## Grab the face by the lip

[Toward a blend you can push](https://hyperties.org/read/ecg/toward-a-blend-you-can-push/)

You draw a few examples instead of writing constraints. Then you grab any part of the picture and
pull, and it works out how much of each example to mix so that part follows your hand. Type a line and
the face talks. Further down the page you turn a head by its nose, and drag the corner of one window
while the rest of the screen rearranges itself.

Tom invented it at Interval Research in 1996. I worked there too, and never got over it. The patent
expired in 2016, so I wrote a free version in TypeScript, laid out as
[a course](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/ecg/COURSE.md) you can
read and play with. I also wrote
[an essay about it](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/don-hopkins/tom-ngo-embedded-constraint-graphics-at-interval.md):
how it works, and Mouther, the talking faces Golan Levin made with Tom's editor.

**Next I'm applying it to character animation from The Sims.** I worked on the original at Maxis, and
I've rewritten it in TypeScript and WebGPU as VitaMoo. You can make the Sims dance in your browser:

[vitamoo.space](https://vitamoo.space/)

Today you pick an animation from a menu and it plays. I want you to take a Sim by the hand and pull,
and have the rest of the body follow, mixing poses an animator made. ECG has always
been about that: Tom's patent is full of figures moving from pose to pose. The examples would be the
poses, and the wiggle room, whatever your hand isn't holding down, is where the personality goes. A Sim
could breathe, or sulk, while you hold its hand.

I haven't built that yet. The two halves both run, and I'd love your ideas on how to join them.

I'd also love to introduce you to Tom. Just say so.

## Your essay

You say power follows the boundary: whoever controls where your data lives, and what can read it, has
power over you. I agree with all of it. You end on the hard part, that even a good export leaves
behind the versions, the permissions and the people, because nothing shaped like a file can hold them.

I've been working on that from the direction of games and old machines, so here's what I have.

**Will Wright asked for this in 1996.** He told a Stanford class that he wanted "persistent data that
can move from one game to another". Then he loaded a SimCity file into the prototype of The Sims, live,
and zoomed in to the people on the street
([the video](https://www.youtube.com/watch?v=nsxoZXaYJSk)). I was in the audience, and it's why I went to
Maxis. The Sims shipped without it.

**Now it matters who holds the file.** In August, EA was sold to investors led by Saudi Arabia's Public
Investment Fund. In a 2022 survey, 43% of Sims players identified as LGBTQIA+, and Saudi Arabia makes
same-sex relations a crime. Players stay because their families live in the game's save files. The
expansion packs are things they bought, and can stay behind. The families are people they made, and
should be able to leave.

**[Soul City](../skills/soul-city/README.md) is where they can go.** It's a place between games where a
character is a folder of plain text in git. A person can read it, a program can parse it, and a language
model can play it. There's no one copy for anybody to own or switch off.

**In [moollm](https://github.com/SimHacker/moollm), the application is a file too.** Programs, data and
history sit in one repository, as text. Links between files are the relations, the git log is the
versions, and the conversations are kept beside the work. Clone it and you have all of it.

You wrote that applications should be users of data instead of containers for it. That's what I'm
after with screen angels. A wizard does its magic once and leaves. An angel stays, shows you what it's
doing, can be undone, and works for you, even on a program that never had an API.

You also said files aren't sufficient, and you're right. A fork gives everybody the right to leave, but
it doesn't say who gets to merge. That's the part I'd most like you to criticize.

## Whole computers, kept as files

The [Machine Room](https://hyperties.org/machine/) follows the same rule for old software: a PDP-10
running Zork, a SPARCstation running NeWS, an Apple \]\[ with a little person living in it, all in web
pages. Their disks and snapshots are files you can download, with the source linked beside them. You can look
inside while they run.

I made it with a lot of help from Claude, and people I respect hate that. So I wrote down where I agree
with them, where I don't, and what would change my mind:

[AI and Old Machines](AI-AND-OLD-MACHINES.md)

It's your question again from another side. Who ends up holding the knowledge: the people, or the tool?

## The menus we talked about

In 2024 I told you about pie menus that show you the result while you're still choosing, and about
asking language models to lay them out. Both work now. Try them in
[Alex Warth's rebuild of Sketchpad](https://hyperties.org/machine/applications/sketchpad/): put an
instance of one drawing in another, press the right button on it, and pull on Turn or Resize.

Alex's program has Dismember, which takes an instance apart, and it was asking for an opposite. So now
there's Remember. Across from each other the other way are Misremember, which knocks things a little out
of place, and Recollect, which solves the constraints until they're right again.

In February you wondered how much time people have lost clicking the wrong menu items. That safe triangle
that keeps a submenu open is forty years old: Tog specified it for the Mac in 1986. It's also one slice
of a four-item pie menu, with the other three wasted.
[The whole story is in the notes](DIGITAL-TOPOLOGY-NOTES.md#postscript-the-time-lost-to-menus).

[The pie menu code](https://github.com/SimHacker/MicropolisCore/tree/main/packages/pie) is free. Only
the drawing knows about Svelte, so if React is your thing, clone them in React!

What I haven't built is the part you got me excited about: editing the menu itself, in place, with no
dialog box. My sketch is [a Korz desktop](korz/korz-desktop.md). Tell me what you'd do differently.

Your folkjs work comes at all this from the other side, and I'd love to see where the two meet. Want to
talk?

-Don

https://donhopkins.com
