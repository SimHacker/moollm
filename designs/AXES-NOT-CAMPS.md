# Axes, not camps

Five dichotomies come up again and again in arguments about system design:
right-thing versus worse-is-better, neat versus scruffy, augmentation versus
automation, direct manipulation versus interface agents, and
language-carries-the-meaning versus environment-carries-the-meaning. Each names
a real choice that designers face.

The trouble starts when a choice is treated as an identity. Used as an axis, the
distinction says what a decision costs and what it buys. Used as a camp, it says
who to dismiss. The same words can do either job, which is how "that's just
worse-is-better" can sound like analysis without saying what the choice costs.

This page separates the axes from the supposed camps. It also argues that
several of these dichotomies have been settled in practice by using both poles
in one system at different layers: neat and scruffy methods in hybrid systems,
symbolic and neural methods in neuro-symbolic work, and direct manipulation and
interface agents in a shipped game. The arguments are still often quoted as
though they were open.

## The axes, stated as choices

| Axis | One pole | The other pole |
|---|---|---|
| [Right thing / worse-is-better](https://en.wikipedia.org/wiki/Worse_is_better) | Correctness, consistency and completeness come first; a simple *interface* matters more than a simple implementation | A simple *implementation* matters most; ship, spread, then fix it to 90% |
| [Neat / scruffy](https://en.wikipedia.org/wiki/Neats_and_scruffies) | Formal methods, provable properties, one clean mechanism | Many mechanisms, often modeled on biology or psychology, judged by whether they work |
| Augmentation / automation | Build the thing that makes a person more capable | Build the thing that does the task without the person |
| Direct manipulation / interface agents | Show the user the state and let them act on it; predictability and user responsibility above all | Let a proactive, personalized agent act for the user; the interface shouldn't need more sliders |
| Language / environment | Meaning lives in the notation; keep the syntax simple enough that simple tools work | Meaning lives in the running system; the environment is the artifact |

Worse-is-better as a working method is covered in
[`../skills/design-sense/methods/worse-is-better.md`](../skills/design-sense/methods/worse-is-better.md),
including Richard Gabriel's decade of arguing against himself. This page is not
about how to use the axis. It is about why the axis is not a place.

## The East Coast / West Coast story

The idea of an east coast style and a west coast style is folklore, not a
research program, and it doesn't match the sources.

Gabriel's own poles are not coasts. His essay
["The Rise of Worse Is Better"](https://dreamsongs.com/RiseOfWorseIsBetter.html),
part of a talk he wrote in 1989 and gave in 1990
([his account](https://dreamsongs.com/WorseIsBetter.html)), calls them "the
MIT/Stanford style of design" and "the New Jersey approach". That puts MIT in
Massachusetts and Stanford in California on the same side, against Bell Labs in
New Jersey: two research cultures with a shared taste, and a phone company with
a different one.

In AI the alignment reverses. The neats were the logicians around John McCarthy
at Stanford; the scruffies were Marvin Minsky and Seymour Papert at MIT and
Roger Schank at Yale. If the folk story says east means formal rigor, AI in the
same decades says the opposite.

People also moved. McCarthy went from MIT to Stanford in the early 1960s and
took the logic-based program with him, so the person most often cited for "east
coast rigor" founded the west coast lab. The X Window System came out of MIT's
Project Athena, and was named as the successor to W, a window system from
Stanford. NeWS was built at Sun by people who came from CMU. Smalltalk came from
Xerox PARC and descends from Simula, which is Norwegian. By the late 1980s the
coasts shared mailing lists: the EDUCOM account in
[`../skills/no-ai-parrot/examples/educom-jobs.md`](../skills/no-ai-parrot/examples/educom-jobs.md),
a Maryland graduate student's report on a Washington trade show, was posted to
`lectroids@ucbvax.Berkeley.EDU` within hours.

The folk map survived as a style label that could be used as a put-down. The
more useful question is what each choice costs.

## Two proverbs from the OLPC Sugar list

A short example of right-thing versus worse-is-better is two messages on a
mailing list, from two people who wanted the same outcome.

In March 2007, on the mailing list for Sugar, the user interface of the One
Laptop Per Child XO, Guido van Rossum
[asked](https://lists.laptop.org/pipermail/sugar/2007-March/001696.html)
whether the presence of Etoys on the XO was "a complete anathema to the sugar
philosophy". The XO had standardized on Python, and the thread ran for two weeks.
Don Hopkins
[wrote](https://lists.laptop.org/pipermail/sugar/2007-March/001729.html):

> "Just because something sucks isn't a reason not to use it if there is
> currently no better alternative. Can you suggest or implement better
> alternatives to any of those modules? If not, then let's keep using them until
> we have enough time and experience to replace them, so we can learn from their
> strengths and weaknesses. It would be unwise to attempt to reinvent the wheel
> without ever using one."

Vanessa Freudenberg, who maintained Etoys on the XO,
[answered](https://lists.laptop.org/pipermail/sugar/2007-March/001731.html) in
one sentence:

> "Indeed. However, as Alan likes to point out, a lot of effort nowadays goes
> into attempting to reinvent flat tires."

"Don't reinvent the wheel" and "don't reinvent flat tires" are both reasonable,
and they give opposite instructions. That is what an axis looks like. The
worse-is-better reading is that the installed system contains information your
redesign lacks, so build on it. The right-thing reading is that the installed
system has a defect built into its shape, so building on it carries the defect
forward however good the work above it is.

Neither of them was defending a side. Freudenberg put Squeak on her own list of
things that keep people from opening the hood, alongside X11 and gtk. Hopkins
was arguing for Python while citing Etoys, HyperCard, HyperLook, Robot Odyssey
and Body Electric as systems to learn from. The disagreement was about what to
build on, not whose side to be on, and the camp framing can't express that.

## The augmentation axis cuts across the others

Jaron Lanier describes an independent axis in a
[2005 book review](https://web.archive.org/web/20110312232514/https://www.americanscientist.org/bookshelf/pub/early-computings-long-strange-trip)
(quoted in [`../skills/no-ai-parrot/corpus/CANON.md`](../skills/no-ai-parrot/corpus/CANON.md)):
human-centered design, as in Douglas Engelbart's lab at SRI, against the AI
lab's program of building intelligent machines. When Minsky told Engelbart what
the AI lab would do for machines, Engelbart asked, "What are you going to do for
the people?"

This axis doesn't line up with the others. Engelbart and Alan Kay were on the
augmentation side and McCarthy on the automation side, and none of that can be
predicted from their neat or scruffy positions. An axis that varies
independently of the others is a real axis.

## Direct manipulation versus interface agents

This axis was argued in public. Ben Shneiderman and Pattie Maes debated it at
the IUI 97 conference in Orlando, moderated by Jim Alty, and again at CHI 97.
The debate was published as a transcript: Shneiderman and Maes,
["Direct Manipulation vs. Interface Agents"](https://doi.org/10.1145/267505.267514),
*interactions* 4(6), 1997. [`AGENTS-DEBATE-1997.md`](AGENTS-DEBATE-1997.md) reads
it more closely.

> "Our goal is to create environments where users comprehend the display, where
> they feel in control, where the system is predictable, and where they are
> willing to take responsibility for their actions. To me, responsibility will
> be the central issue in this debate."
> — Shneiderman

> "A software agent knows the individual user's habits, preferences, and
> interests. Second, a software agent is proactive. […] There are real limits to
> what we can do with visualization and direct manipulation because our computer
> environments are becoming more and more complex. We cannot just add more and
> more sliders and buttons."
> — Maes

Ted Selker is sometimes described as holding the middle ground. The evidence
for that is not the debate, which had two speakers and a moderator, and whose
transcript doesn't record him. It is Henry Lieberman and Selker's chapter
"Agents for the User Interface" in the *Handbook of Agent Technology* (2003),
and Selker's work at IBM on software that coaches users as they work. Lieberman
also co-edited [*Watch What I Do: Programming by Demonstration*](http://acypher.com/wwid/)
(MIT Press, 1993).

### The Sims design, described in 1996

The debate was framed as a choice between the two. A design that combined them
had been described in public in April 1996, before either 1997 session, in a
Will Wright lecture archived in this repository,
[`sims/sims-will-wright-microworlds-1996.md`](sims/sims-will-wright-microworlds-1996.md).
Describing the game that became The Sims, he said:

> "So a person's in a room, they have certain motivations, needs, they might be
> hungry, sleepy, lonely, angry. They scan the room for people and objects, and
> the objects are all kind of advertising: 'If you're angry, pick up me and
> throw me!', 'If you're hungry, eat me!'"

> "In the person's data structure, there's no knowledge of any objects in this
> environment whatsoever. The object itself contains the descriptions of how a
> person interacts with it, and why."

> "All we have to do is deal with them at a very local kind of a state machine,
> [Braitenberg Machine](https://en.wikipedia.org/wiki/Braitenberg_vehicle)
> kind of level."

Braitenberg vehicles, from Valentino Braitenberg's book *Vehicles: Experiments in
Synthetic Psychology* (MIT Press, 1984), are thought experiments in which very
simple wiring between sensors and motors produces behavior that looks purposeful.

"Braitenberg Machine" appears in the transcript only because someone checked it
by hand. YouTube's speech recognizer garbled it, and recovering it meant looking
it up and then asking Wright what he had said. The phrase names the mechanism
and where it comes from, and an automatic transcript would have dropped it with
no sign that anything was missing. [`NOISY-CHANNEL.md`](NOISY-CHANNEL.md) covers
why a fluent mistranscription is worse than a gap, and what repair costs.

The design sits at neither pole and meets requirements from both. The player
doesn't command the Sim, and the Sim isn't a conversation partner. The player
directly manipulates the objects, and the objects advertise to the Sim's own
decision loop, which chooses among them much like an auction.

| Shneiderman wanted | The advertisement design gives him |
|---|---|
| A display the user can understand | The advertisements are data you can inspect and write |
| User in control | You control where things go; that is the input |
| A predictable system | The highest bid wins; the rule is one sentence long |
| No misleading human-like characters | They are dolls, and are presented as dolls |
| User responsibility | You furnished the room; the outcome is yours |

| Maes wanted | The same design gives her |
|---|---|
| Proactive behavior | The Sim acts without being told |
| Personalization | Each Sim has its own needs |
| Not more sliders and buttons | No sliders; you put down a toilet |

Shneiderman objected that human-like characters in an interface mislead
users, increase their anxiety, make the system less predictable, reduce user
control and undermine users' responsibility. Wright had reached a similar conclusion
from focus testing with toys. In the same lecture he describes the Julie doll, a
talking doll given to girls in focus groups. After half an hour they took the
batteries out, because "the doll was telling them what the fantasy was, and it
was conflicting with what the girls were saying." Wright concluded that "if this
is a doll house, we don't want the dolls to be sentient things."

That is close to Shneiderman's argument, reached from a different kind of
evidence and stated in public before the 1997 sessions.

### What has changed since 1997

In 1997 neither side could fully show its approach working at scale. Since then,
the parts a combined design needs have become available together:

- [DWIM](https://en.wikipedia.org/wiki/DWIM) ("Do What I Mean"), Warren
  Teitelman's Interlisp feature that corrected your typing without asking. It was
  an early example of a system editing your work on its own, and of why that can
  be alarming.
- [Programming by demonstration](https://en.wikipedia.org/wiki/Programming_by_demonstration),
  from Lieberman, Allen Cypher and others. The user gives examples and the system
  generalizes from them, which is delegation with a record you can inspect.
- Gary Drescher's schema mechanism, a model of how a learner builds up rules
  about cause and effect from experience, covered in
  [`ongoingness/CURIOSITY-SCHEMA-LINEAGE.md`](ongoingness/CURIOSITY-SCHEMA-LINEAGE.md).
- [Korz](korz/README.md), a language by David Ungar, Harold Ossher and Doug
  Kimelman at IBM, in which the conditions under which a piece of code applies
  are written down as data and can be inspected; see
  [`korz/korz-prime/llm-evals.md`](korz/korz-prime/llm-evals.md).
- Objects that advertise and an auction that picks among them: Wright's
  mechanism as this repository uses it, in
  [`ADVERTISEMENT-AUCTION.md`](ADVERTISEMENT-AUCTION.md) and
  [`SELFISH-CONFIG-IN-PRODUCTION.md`](SELFISH-CONFIG-IN-PRODUCTION.md).

The new capability is that an advertisement no longer has to be a number. In
1996 an object advertised `hunger: 40` because the code that chose among
advertisements could only do arithmetic. Code that reads language can accept an
advertisement that states its conditions, its cost and its reasons. The simple
decision loop can then choose from offers written in readable text, and the
offers can still be inspected, written by hand and compared in a diff, as
Shneiderman required.

### Equal access, as a rule you can check

The Sims shows that both sets of requirements can be met at once, but it is an
example, not a rule. The rule behind it is equal access for people and agents,
and this repository already has a version of it for three kinds of input.

[`webtop/TREE-NAVIGATION.md`](webtop/TREE-NAVIGATION.md) requires that every
structural operation be reachable by keyboard, pie menu and drag, with all three
calling the same named command rather than three pieces of code that happen to
agree. It is written as a check a linter can run, not a preference. Adding the
agent as a fourth kind of input turns the 1997 argument into something you can
check: every capability an agent can reach, a person can reach through the same
named command, and the other way round.

Korz makes this mechanical. Each capability is a method. Keyboard, pie menu,
drag and agent are values of a context variable called `via`, which records how
the call arrived. A capability that treats everyone equally doesn't mention
`via` in the conditions that decide when it runs. Any exception is then visible,
and the audit is a search: find every method whose conditions mention `via`, and
justify each one. Agent-only and human-only powers show up in the same place,
instead of hiding in the difference between two implementations.

On this view the tradeoff the axis assumes doesn't have to be made. Shneiderman
wanted a predictable command set that people can understand, in which
responsibility can be traced. Maes wanted something proactive that didn't need
more sliders. If the capability is separated from the screen that shows it, the
agent drives the same commands a person does, and leaves a record that can be
replayed, compared, learned from and refused.

One refinement: equal capability doesn't mean equal speed. A person can't send
ten thousand messages a second and an agent can, so rate limits and
`robots.txt` are legitimate. Withholding a capability is different from
limiting how fast it can be used, and when a service withholds instead of
limiting, that is a policy choice, not an engineering constraint.

An example in this repository goes the other way.
[`skills/quora-harvest`](../skills/quora-harvest/) exists because a person
reading a Quora thread has to undo three separate kinds of collapsed content by
hand, while a script does it in one pass. The capability existed but wasn't
offered in the interface people use, so the only fix was to automate it. The
full treatment, with tests, is
[`../skills/design-sense/lenses/interfaces-to-agency.md`](../skills/design-sense/lenses/interfaces-to-agency.md).

Ken Kahn's position has the same shape. In
[a comment on Alan Kay's Quora answer about AGI](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/alan-kay/media/quora-recaps/agi-paradigm-shifts-and-no-moores-law-for-software.md#ken-kahn--grow-the-society-dont-hand-build-it),
he argues that *growing* an architecture of interacting elements is more
promising than building it by hand. Yet he built Pictorial Janus, the robots and
birds of [ToonTalk](https://en.wikipedia.org/wiki/ToonTalk), and the eCraft2Learn
blocks by hand, so that children could grow behavior with them. The parts are
built by hand, the behavior is grown, and the interface is where the two meet.
The [Korz′ design](korz/korz-prime/) works the same way: behavior first runs
loosely through a language model, and the parts that settle down are then
written as ordinary code; when that code meets a case it can't handle, it
falls back to the model. Kahn's "grow it" is the first step and Kay's "design
the organization of the parts" is the second. The architecture is the movement
between them, not a choice of side.

### Responsibility

"To me, responsibility will be the central issue in this debate," Shneiderman
said in 1997. He meant it as a challenge, not a prediction. This repository
tries to meet it and should be judged on that.

Combining the two poles doesn't answer him on its own. An advertisement market
can be audited and an auction result can be explained, but neither tells you who
is accountable when the agent acts. The design has to deal with that, which is
what these are for:

- Advertisements are written by people, not emergent. Each one has an author,
  is in version control, and can be read before it runs. See
  [`ADVERTISEMENT-AUCTION.md`](ADVERTISEMENT-AUCTION.md).
- A record is kept and can be inspected afterwards.
  [`cursor-mirror`](../skills/cursor-mirror/) and
  [`skill-snitch`](../skills/skill-snitch/) show what the system actually did,
  not what it reported.
- Content carries its source with it. This is argued in
  [`readings/`](readings/README.md) and enforced by
  [`../skills/no-ai-parrot/`](../skills/no-ai-parrot/).
- Steps with consequences wait for a person, per
  [`../skills/thoughtful-commitment/`](../skills/thoughtful-commitment/) and
  [`RULES-INJECTION-CONUNDRUM.md`](RULES-INJECTION-CONUNDRUM.md).
- Deterministic checks sit at the boundary, so the parts that must be right are
  verified rather than trusted (see [Composition](#composition) below).

None of this settles the obligation. It makes it possible to find who holds it.
Responsibility can't be handed to a mechanism, but a mechanism can avoid hiding
where it went. Shneiderman asked who is answerable. This repository's answer is
a named person, with a record kept so the question can be asked.

## The axis under the language/environment split

This axis comes up most in daily practice, and the cases that cross it teach
the most.

The notation side keeps the syntax simple enough that simple tools work. Lisp
code is written as s-expressions, the same structure as Lisp data
([homoiconicity](https://en.wikipedia.org/wiki/Homoiconicity)), so a text editor
can edit it structurally, and `grep`, `diff`, patch and version control all work
on the real artifact. Emacs edits Lisp well because the syntax is trivial to
parse. The artifact is an inert file, and that is useful: it can be mailed,
archived, reviewed and diffed by tools that know nothing about the language.

The environment side treats the running system as the truth. Smalltalk's syntax
is harder to parse mechanically, and its answer is a better place to work rather
than better parsers: the class browser, the inspector, the debugger and the
image, a saved snapshot of the whole running system. You edit a method in a
browser and it takes effect immediately; the snapshot is what you deliver.

Both sides have costs. Text files give you version control, review and history,
and cost you liveness. Images give you liveness and cost you everything that
depends on the artifact being a file: the diff, the merge, the code review, the
thirty-year-old tape you can still read.

The cases that combine them show it is an axis, not a camp.
[Lisp machines](https://en.wikipedia.org/wiki/Lisp_machine) had a whole live
environment (window system, inspectors, debuggers, incremental compilation)
while keeping s-expressions in files. That isn't a compromise between two
groups. It is a point the two-camp story has no place for.

A second case comes from a commercial game. Edith, the internal editor for
SimAntics, the visual programming language The Sims is written in, was compiled
into the game instead of running as a separate program. Don Hopkins gave the
environment-side reason:

> "Edith has grown a lot and is much wiser, now that she's integrated into The
> Sims instead of running as a separate program, so she is actually able to debug
> and edit code and data while it's running live in the game."

(Don Hopkins to SimWatch@egroups.com, 26 August 2000; text and source in
[`sims/MEDIUM-RESCUE.md`](sims/MEDIUM-RESCUE.md).)

That is the Smalltalk position, reached by a game studio for production reasons,
in a codebase that still shipped as files. It also had the cost the axis
predicts: Edith was never released to the public, and the obstacle was
documentation. A live environment doesn't explain itself to people outside the
team.

### Who Edith was for

Calling that a failure assumes the goal was to reach people outside the team. It
wasn't. The people SimAntics was built for were all in the building:

| Person | Role |
|---|---|
| Jamie Doornbos | wrote the language ("Soul of the Sims") |
| Don Hopkins | ported it to Windows and made it easier to use |
| Patrick J Barrett III | its heaviest user and resident expert, who adopted it fully and "made it much more colorful" |
| Will Wright | a user, and the one whose time between design changes mattered most |

Others wrote SimAntics too. Barrett wrote the most and became the person you
asked. (Doornbos and Barrett are credited with SimAntics in
[sims/sims-team-history.md](sims/sims-team-history.md); see also
[`VISUAL-PROGRAMMING-LINEAGE.md`](VISUAL-PROGRAMMING-LINEAGE.md).)

A tool can be worth a lot of effort for a small group of users if making them
faster changes what gets designed. That was the case here. The work went into a
handful of people's output, most of all Barrett's and Wright's, rather than
being spread over a large user base.

The magician Teller has a general answer to arguments from user count, which
Gwern Branwen quoted in an
[interview with Dwarkesh Patel](https://www.dwarkeshpatel.com/p/gwern) (13
November 2024; see [LATENT-SPACE-REPUTATION](LATENT-SPACE-REPUTATION.md)):
"magic is putting in more effort than any reasonable person would expect you
to." His example is a trick with cockroaches appearing from an empty top hat,
for which Penn & Teller researched and sourced special cockroaches and found a
special styrofoam to hold them. On that view, effort beyond what a cost-benefit
case would justify can be part of the method, even when nobody sees it in the
result.

A resident expert is what made skipping documentation workable. Questions went
to Barrett, which works as long as everyone who needs an answer can reach him.

The environment side works well when the users are in the room: few, known,
reachable and able to ask. Documentation is the cost of leaving the room, and a
tool that isn't leaving doesn't owe it. The axis doesn't say liveness is worse.
It says liveness doesn't travel, and Edith wasn't meant to travel.

The cost came later. When Wright did want Edith released, the missing
documentation was the obstacle, and the release didn't happen. The cost comes
due when the audience changes, and by then it is larger.

### Replacing the notation

There was a third option, and the franchise took it. The Sims could probably
have paid for documentation, but it never shipped Edith. Over four versions, the
notation was instead replaced by languages that already had documentation:

- The Sims 1 and 2: SimAntics, a visual language undocumented outside the studio
- The Sims 3: C# on .NET
- The Sims 4: Python

The third option is to stop maintaining your own notation and adopt one whose
manual, tools, community and hiring pool already exist. A custom visual language
needs its own documentation, debuggers and hiring. Python comes with all of
these, and a modding community can be productive without EA writing any
documentation.

The details are in
[`VISUAL-PROGRAMMING-LINEAGE.md`](VISUAL-PROGRAMMING-LINEAGE.md). The advertisement
and auction model survived both changes of language, and by The Sims 3 it had
become declarative tuning data. The mechanism belonged to how the game ran, not
to the visual notation. The notation was the part that could be replaced, which
is the opposite of what the usual framing of the axis predicts. It is why this
repository borrows the mechanism from The Sims 1 while writing ordinary files,
and why it keeps skills as files even though the running session is more
convenient; see
[`RULES-INJECTION-CONUNDRUM.md`](RULES-INJECTION-CONUNDRUM.md) on turning a
prompt into a checked-in file.

The question is still open for everyone: is the running system the truth, or is
the checked-in file? Notebooks, containers, live reload, infrastructure as code,
and prompts versus files are all versions of it.
[`RULES-INJECTION-CONUNDRUM.md`](RULES-INJECTION-CONUNDRUM.md) answers it on the
notation side, deliberately: an instruction given in a prompt should end up as a
checked-in file.

## Composition

For neats and scruffies, a reasonable reading of the history is that both
approaches are in use at different layers, and many working systems use both at
once.

As a rule: be loose where you are exploring, formal where it counts, and put
deterministic checks at the boundary between them.

This is an architecture, not a compromise, and this repository has arrived at it
several times. A Hacker News commenter's joke name for it is "Determinishtic":
deterministic where that buys something, and loose elsewhere. See
[`../skills/no-ai-parrot/corpus/CORRECTIONS.md`](../skills/no-ai-parrot/corpus/CORRECTIONS.md)
for the comment and its author.

The neuro-symbolic version has its own page:
[`NEURO-SYMBOLIC.md`](NEURO-SYMBOLIC.md).

## Labels used as verdicts

An axis used to describe a choice is a design tool. The same axis used to put
someone in a camp ends the discussion without adding information.

"That's just worse-is-better" used as a verdict works like "just a next-token
predictor": it names a real property and then stops, as if naming it were the
argument. Gabriel's essay is an analysis with a reluctant conclusion, and he
spent a decade rebutting himself in public, so quoting the title as a dismissal
reverses its meaning.

The test is the one in [`../skills/no-ai-parrot/`](../skills/no-ai-parrot/):
does a claim follow the label? "This is the New Jersey choice, and here is what
it costs us in correctness and buys us in adoption" is a design argument.
"That's New Jersey" on its own is not.

## See also

- [`../skills/design-sense/methods/worse-is-better.md`](../skills/design-sense/methods/worse-is-better.md):
  the axis as a working method, with Gabriel's rebuttals of himself
- [`../skills/design-sense/methods/power-of-simplicity.md`](../skills/design-sense/methods/power-of-simplicity.md):
  David Ungar on keeping a language's core small, which parallels Gabriel and
  argues with him
- [`NEURO-SYMBOLIC.md`](NEURO-SYMBOLIC.md): neats and scruffies today
- [`RULES-INJECTION-CONUNDRUM.md`](RULES-INJECTION-CONUNDRUM.md): the notation
  side, chosen deliberately
- [`../skills/no-ai-parrot/`](../skills/no-ai-parrot/): what happens when a
  label stops describing and starts dismissing
- [`../skills/cursor-mirror/characters/i-beam/CONSTITUTION.md`](../skills/cursor-mirror/characters/i-beam/CONSTITUTION.md):
  the direct-manipulation-versus-agents axis applied to one agent's rules, with
  Shneiderman's requirements as an acceptance test and Selker's coaching work as
  the pattern
