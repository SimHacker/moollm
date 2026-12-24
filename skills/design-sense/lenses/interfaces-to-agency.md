# Interfaces to Agency

**Class:** lens · **Attribution:** Don Hopkins. Related: the 1997 Shneiderman–Maes debate on
direct manipulation versus software agents; Ken Kahn on growing behavior versus building it;
Doug Engelbart's work on augmenting human ability; the game Factorio as a worked example.

Give people interfaces to the things agents can do; don't replace the interfaces with agents.
Anything an agent can do in a program, a person should be able to do through the same named
command, and the other way round.

Many programs are replacing their controls with a chat box. That takes away two things. The
person loses the ability to do the task themselves, and everyone loses the ability to see how
it was done. A capability you can only reach by asking can't be inspected, scripted, taught or
audited.

The fix is not fewer agents. It is to separate the capability from the surface that shows it,
so that an agent is one more way to call a command, alongside the keyboard, menus and the mouse.

## One more row in an existing rule

[TREE-NAVIGATION.md](../../../designs/webtop/TREE-NAVIGATION.md) already has this rule for the
webtop outliner: every structural operation must be reachable by keyboard, pie menu and drag,
and all three must call the same named command, not three pieces of code that happen to agree.
It is written as a check a linter can run, not a matter of taste, so it still holds when a
deadline is near.

This lens adds "agent" as a fourth way in. The reasoning is the same: one command with four
callers can't drift apart, but four separate implementations of the same operation always do.

## How to check it

Treat each capability as a command that declares what kind of object it acts on (a tree node,
a file, a message) and says nothing about who is calling it:

```yaml
delete_subtree:
  guard: { rcvr: node }        # acts on a node; doesn't care who asks
```

If a command does check who is calling (`via: agent`, `via: keyboard`), that check is written
down where you can see it. The audit is then a search: find every command whose guard mentions
the caller, and give a reason for each one. An agent-only capability shows up as `via: agent`,
and a person-only one shows up the same way. Neither can hide in the gap between two separate
code paths, which is where such differences usually sit.

## Same capabilities, different speeds

The simple version of this rule fails as soon as someone sends spam, so it needs a second half.

| Must be the same for people and agents | May differ, but the difference must be visible |
| --- | --- |
| What can be done at all | Rate, batch size, cost, how much damage a mistake can do |
| The name of the command | Whether a step waits for confirmation |
| Whether the result can be inspected | Quota, priority, scheduling |

A person can't send ten thousand messages a second and an agent can. CAPTCHAs, rate limits and
[robots.txt](https://en.wikipedia.org/wiki/Robots.txt) are limits aimed at machines, and some of
them are necessary. None of them requires taking the capability away. They only require
limiting how fast and how much.

So when a service withholds a capability instead of rate-limiting it, that is a policy choice,
not an engineering need. The lens asks you to be clear about which one you are making.

### Factorio as a worked example

[Factorio](https://en.wikipedia.org/wiki/Factorio) is a game about building factories. In it,
crafting by hand and crafting by machine use the same list of recipes. You start by mining,
crafting and building by hand, and then build machines that run the same recipes faster. A
machine never gets a recipe you don't have, and you never lose a recipe because a machine now
makes it.

Speed is what the game is about, and it is shown on screen. Conveyor belts come in tiers that
move 15, 30 and 45 items per second, and the robot arms that load machines have fixed swing
rates. When something is too slow you see it as a belt backed up with items, at the place where
the problem is. Compare that with an HTTP 429 "too many requests" error that doesn't tell you
what your limit is.

| | Factorio | A chat box in place of controls |
| --- | --- | --- |
| Capability | Same recipes by hand and by machine | Agent only; no manual way |
| Speed | Differs a lot, and is shown | Differs, and is hidden |
| Finding a limit | Look at the belt | Read a status code |
| Order of learning | By hand first, then automate what was slow | Automated first, never by hand |

Factorio does withhold a few things from the player. You can't smelt ore into plates by hand,
and recipes that involve fluids can't be made by hand. Each of these has an obvious physical
reason (you can't carry molten iron), so players accept them immediately. That is what the audit
above looks like when the reasons are good.

[FACTORIO-MOOLLM-DESIGN.md](../../../designs/FACTORIO-MOOLLM-DESIGN.md) describes the stages
Factorio players go through (crafting by hand, a tangled first factory, finding the bottlenecks,
seeing patterns, building in reusable modules, weighing trade-offs) and compares them to cloud
engineering and to writing moollm skills. Its point is that you can't skip to the later stages.

### Why the manual path should stay open

This lens adds a reason to keep the manual way available after you have automated it: doing a
task by hand is how you find out where it is slow or error-prone, and that knowledge is the
specification for the automation. There is no other way to get it.

This is the order in [play-learn-lift](../methods/play-learn-lift.md): try it by hand, learn
where it hurts, then automate. An agent that does the task from the start skips the first step,
so nobody learns enough to write a good specification, and you end up automating a process
nobody has performed. A system that withholds the capability never lets you take that first step.

Jens Mönig, who leads development of the Snap! programming language, showed a small example of
this in his
[Snap!Con 2025 closing keynote](../../../designs/snap/snapcon-2025/closing-keynote-jens-neural-networks.md).
His neural networks are built in Snap! itself, and you add a hidden layer by duplicating a
sprite instead of typing a larger number into a field. The result is the same, but you learn
something different, because duplicating an object is something you can see and handle. In his
words: "To us it was more like a sensory experience. I duplicate the sprite to make another
layer, rather than I increment an integer in an input field"
([video, 1:24:23](https://www.youtube.com/watch?v=U9W04TEMBUk&t=5063s)).

### Engelbart on people who just want the job done

The usual objection is that most people just want the task done for them. Frode Hegland put that
question to [Doug Engelbart](../masters/doug-engelbart.md) in an interview at Engelbart's home in
Atherton, California, on 25 July 2000
([recording and transcript](https://www.invisiblerevolution.net/engelbart/glossary/people_who_just_want.html)):

> **Q:** "You know all these things, you are into computers, you like it. What about all those
> people who just want to get their job done?"
>
> **A:** "So they'd be willing to run their car at 8 miles an hour..."

His point is not that users should struggle. How much a tool lets you do and how easy it is to
start with are separate settings, and software keeps lowering the first in the name of the
second. A car with an accelerator is no harder to drive than a car limited to 8 mph.

### Engelbart's question to Minsky

[Jaron Lanier](https://web.archive.org/web/20110312232514/https://www.americanscientist.org/bookshelf/pub/early-computings-long-strange-trip),
reviewing John Markoff's
[*What the Dormouse Said*](https://en.wikipedia.org/wiki/What_the_Dormouse_Said) in *American
Scientist* (July–August 2005), wrote:

> Engelbart once told me a story that illustrates the conflict succinctly. He met Marvin Minsky —
> one of the founders of the field of AI — and Minsky told him how the AI lab would create
> intelligent machines. Engelbart replied, "You're going to do all that for the machines? What
> are you going to do for the people?" This conflict between machine- and human-centered design
> continues to this day.

That is the question this lens asks: where effort goes, not whether AI is worth doing. The other
side has stated its case too. Kevin Kelly, telling the same story in
[*Out of Control*](https://en.wikipedia.org/wiki/Out_of_Control_(book)) (1994), wrote: "I'm
squarely on Minsky's side — on the side of the made… But what are we going to do for the
machines?" This lens answers: both, through the same interfaces.

Two cautions if you quote the story:

- Quote Engelbart's line and paraphrase Minsky's. Lanier heard the story from Engelbart and
  gives Minsky's side only as reported speech. Kelly's earlier version is laid out like a script
  with speaker names, but Kelly himself says it is what the two "are reputed to have had", and
  nobody recorded it. Markoff's later *Harper's* article reproduces Kelly's text, so it is not a
  second witness.
- Don't say where the meeting happened. Lanier describes the AI side as centered on the Stanford
  AI lab and then uses Minsky as the example, but Minsky ran MIT's.

The sources and both cautions are written up in
[2005-american-scientist-dormouse.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/jaron-lanier/sources/2005-american-scientist-dormouse.md).

David Temkin's tagline for his *In Formation* project says the same thing briefly: "Every day,
computers are making people easier to use." Ted Nelson
[posted it in 2018](https://x.com/TheTedNelson/status/1027975562671734784), crediting Temkin
([sources](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/david-temkin/sources/mesa-and-in-formation.md)).
In 1997 [Ben Shneiderman](../masters/ben-shneiderman.md) and Pattie Maes debated direct
manipulation versus software agents on stage
([AGENTS-DEBATE-1997.md](../../../designs/AGENTS-DEBATE-1997.md)), so this is an old argument.

## Example: quora-harvest

The [quora-harvest](../../quora-harvest/) skill exists because of this kind of gap. To read a
whole Quora thread, a person has to open three separate kinds of folded content by hand, and one
wrong click collapses everything they opened. A script does it in one pass and saves the thread
as a flat page. [view-state-is-the-users](view-state-is-the-users.md) describes that problem in
detail.

The capability existed, but not through the interface meant for people. The only fix available
was to use a machine instead of the interface, and that is the situation this lens is meant to
catch.

## Direct manipulation versus agents is a false choice

[AXES-NOT-CAMPS.md](../../../designs/AXES-NOT-CAMPS.md) treats direct manipulation versus
interface agents as a real design question, but not one that splits people into two camps. It
also shows that Will Wright described a design combining both in a public lecture in 1996, a year
before the debate. This lens explains why that combination was possible: once the capability is
separate from the surface, neither side owns it. Shneiderman gets a set of named commands people
can understand and inspect, Maes gets something proactive that uses them, and both use the same
commands.

[Ken Kahn](../masters/ken-kahn.md) has said where his thinking
[differs from Alan Kay's](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/alan-kay/media/quora-recaps/agi-paradigm-shifts-and-no-moores-law-for-software.md):
"growing that architecture of societies of interacting elements is more promising than building
it 'by hand'." His own work has the same structure as this lens. He built Pictorial Janus,
[ToonTalk](https://en.wikipedia.org/wiki/ToonTalk) and the eCraft2Learn blocks by hand so that
children could grow behavior with them. The tool is built by hand, the behavior is grown, and the
interface is where the two meet.

## Tests

1. Pick any capability. Count the surfaces that reach it and the implementations behind them.
   Four surfaces calling one named command passes. Four surfaces with four implementations is a
   bug waiting to happen. Only one surface, whether a chat box or a GUI, means someone is being
   denied the capability.
2. Name something the agent can do that a person can't, and something a person can do that the
   agent can't. If either list is long, the surfaces have drifted from the capabilities. If the
   answer is "I don't know", the caller checks were never written down and there is nothing to
   audit.
3. Do a task yourself, then look at what the system recorded. If it recorded a named command with
   arguments, you have an example you can reuse (see the last section). If it recorded pixel
   changes, a screenshot or nothing, the capability exists only as something drawn on the screen.

## What to build instead of a chat box

Keep the controls and add the agent as another way to use them. An agent that calls the same
named commands a person calls leaves a record that can be replayed, compared, taught from and
refused. That is what [thoughtful-commitment](../../thoughtful-commitment/) (git commits that
link to the reasoning behind them) needs in order to hold back a step for review, and what
[cursor-mirror](../../cursor-mirror/) (a reader for Cursor's session logs) needs to show what
actually happened rather than what was reported.

## The record works both ways: programming by demonstration

The section above runs in one direction: an agent calls named commands, so a person can read
what it did. It also runs the other way. If a person can do a task with the same commands, then
doing it is a demonstration the system can learn from.

Because a person's command and an agent's command are recorded in the same form, a person who
is simply working is already producing a program. Nothing extra has to be built to capture what
they meant to do. The same design that makes the agent auditable makes the person's work
something the agent can learn from.

| Direction | What the record is | What it gives you |
| --- | --- | --- |
| Agent acts, person reads | A log of named commands | Replay, comparison, refusal, [thoughtful-commitment](../../thoughtful-commitment/) |
| Person acts, agent reads | An example, with a before and an after | Generalizing from a few examples: [programming by demonstration](https://en.wikipedia.org/wiki/Programming_by_demonstration) |

This is why [Allen Cypher](../masters/allen-cypher.md) and
[Henry Lieberman](../masters/henry-lieberman.md), who led research on programming by
demonstration, are on this shelf. That research was never held back by recording what the user
did. It was held back by generalizing from it. Systems such as Pygmalion and Cypher's Eager had
the record and had to guess the user's intent with hand-written rules, which is also the hard
part of [Warren Teitelman's](../masters/warren-teitelman.md)
[DWIM](https://en.wikipedia.org/wiki/DWIM) ("do what I mean"). Inferring intent from a couple of
examples is something current language models do well, so that research can now go further, and
a system built to this lens already produces the examples it needs.

Corrections work the same way. When an agent's suggestion arrives as an object you can change
instead of a message, accepting, adjusting or rejecting it is another demonstration. No separate
feedback button or labelling step is needed: fixing this answer teaches the next one.

This is the second thing a chat box takes away. A description is not a demonstration. It has no
before and after, can't be replayed or compared, and has to be given again next time.

**More:** [AXES-NOT-CAMPS.md](../../../designs/AXES-NOT-CAMPS.md), with the Shneiderman–Maes
transcript · [PROSTHETICS.md](../../../designs/PROSTHETICS.md), on tools that serve someone
else's goal instead of yours

**See:** [direct-manipulation](direct-manipulation.md) ·
[self-revealing-gestures](self-revealing-gestures.md), since a capability nobody can discover is
withheld in practice · [cli-not-tui](cli-not-tui.md) and
[keyboard-is-not-tui](keyboard-is-not-tui.md), the same argument about which surface matters ·
[view-state-is-the-users](view-state-is-the-users.md) ·
[don-hopkins](../masters/don-hopkins.md) · [doug-engelbart](../masters/doug-engelbart.md) ·
[marvin-minsky](../masters/marvin-minsky.md) · [ben-shneiderman](../masters/ben-shneiderman.md) ·
[jens-monig](../masters/jens-monig.md)
