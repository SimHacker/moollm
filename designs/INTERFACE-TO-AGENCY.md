# An interface to agency

At the 1997 Intelligent User Interfaces conference ([IUI 97](https://en.wikipedia.org/wiki/Intelligent_user_interface)),
[Ben Shneiderman](https://en.wikipedia.org/wiki/Ben_Shneiderman) and
[Pattie Maes](https://en.wikipedia.org/wiki/Pattie_Maes) debated
[direct manipulation](https://en.wikipedia.org/wiki/Direct_manipulation_interface) against
interface agents ([the debate, from the published record](AGENTS-DEBATE-1997.md)). Many products
since have followed the agent model: assistants, recommenders and chat windows that stand between
you and the thing you are working on. Shneiderman did not argue against capable software. He
argued that automation must be comprehensible, predictable and controllable, with the object you
are working on always visible and every action quick, small and reversible.

[Brad Myers](https://en.wikipedia.org/wiki/Brad_A._Myers) makes the same objection from the side of
interaction techniques in his 2026 proposal for intelligent interaction techniques
([arXiv:2609.16295](https://arxiv.org/abs/2609.16295)). He argues that graphical interfaces stay
useful after language and speech interfaces get good, because some tasks are easier to say and
others are easier to do. Shneiderman's list tells you which: direct manipulation fits when it is
feasible to have "continuous representation of the object of interest" with "rapid, incremental,
reversible operations whose impact on the object of interest is immediately visible." Myers
proposes making the interaction techniques themselves smarter while keeping those properties.

This page takes the same position from the side of programming by demonstration, where a person
shows a program how to do a task and the program generalizes it.

"An interface to agency" is Don Hopkins's phrase, not Shneiderman's. His terms are direct
manipulation, universal usability, supertools and human-centered AI.

## Contents

This page gives the argument in brief. The six parts make it with worked examples, and each can
be read on its own.

- [The claim](#the-claim), on this page: an agent should have no ability a person can't also reach
  through the interface.
1. [The Sims](interface-to-agency/the-sims.md). In The Sims, objects list the actions they offer.
   The pie menu the player picks from and the list a Sim's autonomy scores are the same list, and
   both feed one visible action queue that the player can cancel. MOOLLM borrows this design.
2. [DreamScape, 1995](interface-to-agency/dreamscape.md). A demo built in Kaleida Labs' ScriptX
   in which the user (shown as a head) and an autonomous butterfly share one world and the same
   tools. The butterfly could not edit the map of rooms; MOOLLM's agents can edit the same files
   people do.
3. [A Sim goes to work in another game](interface-to-agency/the-errand.md). An agent works across
   programs that were never built to cooperate, using only the screen, mouse and keyboard. A Sim in
   an unmodified copy of The Sims 1 takes a job as mayor in Micropolis, and comes home when someone
   picks from the pie menu of a painted Easter egg, a custom Sims object that shows the job's
   state.
4. [Screen Angel](interface-to-agency/screen-angel.md). The program that does the clicking in
   part 3: what it may do, how it sees a game with no API, why it gets no commands a person lacks,
   what is built and what is not.
5. [Ebike Safari](interface-to-agency/ebike-safari.md). An e-bike app where no agent can pedal, so
   everything the system does starts from what the rider already did. A ride can't be undone, but
   the system's reading of it can be.
6. [The state is a file](interface-to-agency/the-state-is-a-file.md). Agents defined in files you
   can read and revert in git, compared with training, vendor memory and hidden prompts.

Also on this page: [Chat as a second manipulator](#chat-as-a-second-manipulator),
[What *Watch What I Do* already found](#what-watch-what-i-do-already-found) and
[Where this sits](#where-this-sits).

## The claim

Anything an agent can do, a person should be able to do through an interface, and no ability
should be reachable only by asking the agent. The agent may bring more attention, memory and
speed to a task. It may not have a different set of commands.

What people want is to get things done themselves. An agent is one way to help, and it still
needs a good interface.

People are agents too, and the interface should work the same whichever kind is using it. In
[The Sims](interface-to-agency/the-sims.md), Sims offer interactions to each other the way objects
do, and the player is one more chooser in the same loop. In
[DreamScape](interface-to-agency/dreamscape.md) the user's head and the butterfly are both things
in the room. In MOOLLM a character is a file whether a person, a language model, or both at
different times are playing it.

Programming by demonstration can run in two directions, and so can programming by dictation
(saying in words what you want done). Most of the systems collected in
[*Watch What I Do*](http://acypher.com/wwid/) (Allen Cypher, ed., 1993, with chapters by Henry
Lieberman, Brad Myers and others) ran one way: the person demonstrates, and the system watches and
generalizes. With a shared interface it runs both ways.

|               | Person to agent                                      | Agent to person                                                              |
| ------------- | ---------------------------------------------------- | ---------------------------------------------------------------------------- |
| Demonstration | you do it by hand; the agent watches and generalizes | the agent does it through the same visible controls; you watch and learn how |
| Dictation     | you say what you want; the agent proposes the edit   | the agent says what it did or wants to do, pointing at what changed          |

All four need one interface that both parties can see and operate. If the controls are hidden,
demonstration stops in both directions, and dictation is reduced to requests going in and reports
coming out, with nothing on screen to check either against.

There is a working example of the agent-to-person direction that you can try. PIXIE, a 1969
graphics system by [Heinz Lemke](https://github.com/SimHacker/WillWrightShowForFood/tree/main/characters/heinz-lemke)
and colleagues at Cambridge with the earliest known radial menus, runs in a PDP-7 emulator in the
browser ([pixie-live](https://hyperties.org/databases/pixie/pixie-live/)). Its Demo button plays
recorded light-pen input into the emulator, through the same channel a person's pen uses, driving
the same program on the same display. You watch the menus being used, then pick up the pen and
use them yourself.

## Chat as a second manipulator

Myers's split applies to language too. Chat is one of two ways in, and it is strongest where
direct manipulation is weakest: many objects at once, vague intent, and work that needs judgment
about wording. Placing two hundred windows by hand is tedious; asking for a window on every south
wall is easy. Nudging one window one tile left is quicker by hand.

The rule is that chat may only do things that show up in the object: on screen as the controls
moving, or on disk as a diff. The assistant keeps no hidden memory, learned preferences or other
state of its own.

## What *Watch What I Do* already found

Many of the problems agent designers face now were described in 1993. Brad Myers's chapter,
["Demonstrational Interfaces: A Step Beyond Direct Manipulation"](http://acypher.com/wwid/Chapters/26Demonstrational.html),
separates systems that infer from systems that don't: "a system that guesses can propose an
incorrect action even when the user makes no mistakes." By that test, LLM agents are inferencing
systems, and the problems he lists for them still apply: feedback, undo, predictability, and
procedures that are wrong without the user noticing.

He also records the same argument six years before IUI 97. On a CHI '91 panel Shneiderman said,
"If the computer performs complex inferences then the users lose control, predictability can
vanish, and the risk of uncertainty increases." Myers answers in the chapter that enough attention
to feedback can overcome those problems. This page agrees with both: inference is allowed, and the
feedback is the shared interface itself. The agent's guess appears as an action in the same
controls, queued where it can be seen and cancelled.

His chapter reports evidence that bears on this:

- [Eager](http://acypher.com/Eager/), Cypher's HyperCard system, usually guessed the loop
  correctly, but "users were nervous to let the system go ahead and do the rest of the
  iterations," because they couldn't see when it would stop. The Sims queue shows what an agent
  will do next and lets you cancel it ([part 1](interface-to-agency/the-sims.md)).
- Question-and-answer feedback fails in a known way: "Users tend to answer every question with
  'yes' (perhaps assuming that the computer knows best)." A setting that asks you to confirm each
  step isn't enough by itself; the pending work has to be something you can inspect
  ([part 4](interface-to-agency/screen-angel.md)).
- Replaying a procedure that has "potentially damaging side effects (such as deleting files)"
  can't be done blindly: "some of the operations will have to be simulated or not carried out."
  That is the case for running agents on copies of state
  ([part 6](interface-to-agency/the-state-is-a-file.md)) and for leaving acts that can't be undone
  to the person ([part 5](interface-to-agency/ebike-safari.md)).
- Among future applications he proposed a "character video game construction kit," with
  behaviours defined by demonstration. The Sims shipped seven years later with behaviours attached
  to objects instead, the design [part 1](interface-to-agency/the-sims.md) describes.

Two other chapters bear on [Screen Angel](interface-to-agency/screen-angel.md). Richard Potter's
["Just-in-time Programming"](http://acypher.com/wwid/Chapters/27JITP.html) names five obstacles to
automating a task while doing it, from data and operations the user can't get at, to risk. His
Triggers system dealt with the first by reading pixels off the screen. David Kosbie and Myers's
["A System-Wide Macro Facility Based on Aggregate Events"](http://acypher.com/wwid/Chapters/22Aggregate.html)
argues that a macro recorder working across applications has to keep track of how the user's
tasks nest inside each other, or undo and replay act at the wrong level.

## Where this sits

- [DIRECTORY-AS-IUNKNOWN.md](./DIRECTORY-AS-IUNKNOWN.md): how a directory works as an object with
  an interface
- [skills/design-sense/masters/ben-shneiderman.md](../skills/design-sense/masters/ben-shneiderman.md):
  Shneiderman's design principles, written so a model can apply them in a review
- Brad Myers, intelligent interaction techniques proposal,
  [arXiv:2609.16295](https://arxiv.org/abs/2609.16295) (2026), and *Pick, Click, Flick! The Story
  of Interaction Techniques* ([ixtbook.com](https://www.ixtbook.com)): a related argument made
  from inside interaction techniques
- Allen Cypher (ed.), *Watch What I Do: Programming by Demonstration*, MIT Press, 1993, full text
  at [acypher.com/wwid](http://acypher.com/wwid/): the book whose one-direction systems this page
  extends to two
- [skills/design-sense/lenses/direct-manipulation.md](../skills/design-sense/lenses/direct-manipulation.md):
  direct manipulation as a design review lens
- [skills/cursor-mirror/characters/i-beam/CONSTITUTION.md](../skills/cursor-mirror/characters/i-beam/CONSTITUTION.md):
  the rules for I Beam, an editor assistant designed to avoid Clippy's mistakes, which applies this
  argument to one character
- [skills/representation-ethics/](../skills/representation-ethics/): consent records kept as files
- [AGENTS-DEBATE-1997.md](./AGENTS-DEBATE-1997.md): the 1997 debate from the published record
