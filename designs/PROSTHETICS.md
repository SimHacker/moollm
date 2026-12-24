# Prosthetics

The projects in these repositories have one thing in common. Each is a tool for a kind of
thinking people do badly on their own: arguing with themselves, remembering who did what,
keeping track of what they have read, doubting a model, and keeping a group of peers together.
This page says what each tool is for, what it competes with, and how to tell whether it is
working.

The framing comes from an
[Alan Kay answer on Quora](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/alan-kay/media/quora-recaps/agi-paradigm-shifts-and-no-moores-law-for-software.md)
(September 2026). Kay describes science as a prosthetic: people had to invent it because
ordinary common sense gets things wrong, and gets them wrong confidently.

## The main point

If a tool had to be invented because people are bad at something, then feeling confident that
you're doing fine without it proves nothing. That confidence is part of the problem the tool
was built for. Glasses don't make you observant, but they make it possible to be observant if
you look.

## The five

| Project | Helps with | What goes wrong without it |
|---|---|---|
| [moollm](https://github.com/SimHacker/moollm) | arguing with yourself | Thinking alone settles on one view. The objections you half-noticed never get stated. |
| [WillWrightShowForFood](https://github.com/SimHacker/WillWrightShowForFood) | remembering other people's contributions | Memory gives credit to whoever you talked to most recently and forgets who asked the good question. |
| [webtop](webtop/README.md) | keeping track of reading | You can hold a page in mind but not a whole collection. Within a day you forget which parts you read carefully and which you skimmed. |
| [MicropolisCore](https://github.com/SimHacker/MicropolisCore) | doubting a simulation | A game teaches its rules as if they were facts, and players fill in the gaps with their imagination. Will Wright calls this the [simulator effect](../skills/simulator-effect/README.md). |
| GitHub, used as a game ([GITHUB-AS-MMORPG.md](GITHUB-AS-MMORPG.md)) | keeping a group of peers | Over the years the people who would argue with you leave. From inside, nothing seems different. |

### moollm: objections you can't ignore

moollm keeps a set of character files for people whose views are worth consulting, and lets
them vote on and veto a proposal. Some skills load on every task and argue against the plan
([adversarial-committee](../skills/adversarial-committee/README.md)). A claim ledger requires
each assertion that comes in to be confirmed, disputed or given a source before a reply is
written.

Each objection is a file. You can't lose an argument without noticing when the objection is
written down where you can find it. These skills load whether or not anyone asks for them. If you
could turn one off whenever it disagreed with you, it wouldn't be doing its job.

### WillWrightShowForFood: credit that stays where it belongs

New claims are added beside old ones instead of replacing them. When two dated sources disagree,
both are kept and the disagreement is noted. The archive also keeps consent records and lets the
people in it correct what it says about them.

One example of it working: an entry once credited a friend with prompting the release of
SimCity as open source. The archive's own sources showed that the question was asked by audience
members at the 2006 Long Now seminar
[*Playing with Time*](https://longnow.org/talks/02006-eno-wright/)
([Dan Ancona's question, on video](https://youtu.be/Dfc-DQorohc?t=3929)), and the credit was
moved to them. Unaided memory rarely makes that kind of correction, because it means giving a
friend's credit to strangers.

### webtop: a record of what you have read

webtop shows the same material at several levels of detail, from a one-line summary to the full
text. It marks what you have already seen, and lets readers leave notes on a passage that show
who left them and fade with age ([webtop/READ-UNREAD.md](webtop/READ-UNREAD.md)). The goal is
that "I read this carefully" and "I only skimmed this" become something written down, not
something you try to remember.

### MicropolisCore: rules you can read

At the 2006 seminar, Dan Ancona asked Will Wright whether he would open-source SimCity so players
could examine the political assumptions built into its rules. Kay had criticized SimCity for the
same thing: a player who can't see the rules absorbs them without noticing. Micropolis, the
open-source release of SimCity, makes the rules readable and changeable.

### GitHub: a group that holds together

[GITHUB-AS-MMORPG.md](GITHUB-AS-MMORPG.md) describes GitHub's features as game mechanics: issues
as quests, branches as parallel versions, forks as copies anyone can own. Several of those
features help keep a group of peers intact:

- Discussions are asynchronous, so people can join late and the group isn't limited to whoever
  was free on one evening.
- Disagreements are written down in public with dates, so they can be settled without anyone
  losing face, and the outcome is on record.
- The repository holds the work, so nothing is lost when someone leaves.
- Anyone with a fork can propose a change on the same terms as the founder.

## Three come from Minsky

The first three match mechanisms in Marvin Minsky's
[*The Society of Mind*](https://en.wikipedia.org/wiki/Society_of_Mind), moved out of the head
and into files, where they can be checked.

| Minsky's idea | In the head | Here |
|---|---|---|
| The mind as many small agents, some of which veto others | a committee you can't poll | character files that vote and veto |
| [K-lines](https://en.wikipedia.org/wiki/K-line_(artificial_intelligence)): a cue that brings back a whole state of mind | a name that reminds you of something | filenames, citations and dated correspondence |
| Attention | where your focus went, which you can't check later | the record of what you read, and how closely |

Doubting a model and keeping a group of peers don't fit this pattern. They aren't mental
abilities. They are about your situation: which model you learned from, and who is around you.

## The question to ask of any tool

Whose goal does the tool serve?

A good tool has no goals of its own. The person using it decides what it is for, the way glasses
have no opinion about what you look at. In these projects, the instructions that steer the
tools are text files in git, with an author and a date, so anyone can read and change them.
Relying on a tool for checks is fine. Hiding that you rely on it is not.

## Tools that serve someone else

For each of these tools there is a commercial product that takes over the same task and serves
the seller's goal instead of yours. Those products usually have more money behind them.

| Task | Tool that serves you | Product that serves someone else | What it is built to increase |
|---|---|---|---|
| Keeping track of reading | your own notes and reading history, which you can save and compare | a comment thread that collapses and loses your place when you come back | engagement |
| Finding what to read | marks you placed yourself | a recommendation feed | time on site |
| Remembering contributions | dated claims kept side by side | a timeline sorted by what you last clicked | engagement |
| Doubting a model | published source code | "explainable AI", which Jens Mönig [calls a lie](https://www.youtube.com/watch?v=U9W04TEMBUk&t=2272s) once a network has a hidden layer ([transcript](snap/snapcon-2025/closing-keynote-jens-neural-networks.md)) | sales |
| Arguing with yourself | objections that appear without being asked | one assistant that agrees with you | retention |
| Keeping peers | a fork anyone can make | a follower count | the platform |
| Doing a task yourself | an agent that uses the same commands you can use | a chat box that replaced the controls | whoever owns the model |

The last row is the newest. Replacing a program's controls with an agent takes away two things:
your ability to do the task yourself, and anyone's ability to see how it was done. The fix is
not fewer agents. Anything an agent can do in a program, you should be able to do directly with
the same commands. [interfaces-to-agency](../skills/design-sense/lenses/interfaces-to-agency.md)
states this as a design rule.

## Four tests

1. Does it tell you when you're wrong, especially when you're sure you're right?
2. Can you turn it off when it disagrees with you? If you can, it won't help when you most need it.
3. Is its record kept where you can't lose it without noticing, in git, dated and signed?
4. Can you find out whose goal it serves by reading a file, instead of taking someone's word?

## Limits

- None of these tools prevents the mistake it is aimed at. Each makes the mistake visible and
  lets someone else point to it, so a correction doesn't depend on winning an argument first.
- None of them reasons about causes. They organize what a language model produces and make that
  organization readable. Kay asked for causal reasoning, and that remains undone.
- A tool like this can be shown off as a credential ("I check my thinking with tools"). Doing so
  is exactly the overconfidence the tools are meant to catch.

See also: [GITHUB-AS-MMORPG.md](GITHUB-AS-MMORPG.md) ·
[GIT-AS-FOUNDATION.md](GIT-AS-FOUNDATION.md) · [TELEOLOGY.md](TELEOLOGY.md) ·
[webtop/README.md](webtop/README.md) ·
[reasoning-is-not-science](../skills/design-sense/lenses/reasoning-is-not-science.md), on why
the check has to come from outside the person reasoning
