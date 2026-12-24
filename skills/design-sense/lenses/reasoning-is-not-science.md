# Reasoning Is Not Science

**Class:** lens · **Attribution:** Don Hopkins; Alan Kay on "reasoning as opposed to science",
drawing on the psychologist [Jerome Bruner](https://en.wikipedia.org/wiki/Jerome_Bruner); Richard
Feynman on cargo cult science

Reasoning is checked by asking whether each step follows from the one before. Science is checked
by asking whether the world agrees. Being good at the first does nothing for the second.

In a [September 2026 answer on Quora](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/alan-kay/media/quora-recaps/agi-paradigm-shifts-and-no-moores-law-for-software.md),
Alan Kay said the current push in AI shows "more concern about 'reasoning' as opposed to
'science'". His point, following Bruner, is that science had to be invented. People built it as
a set of methods to make up for unreliable common sense. If the methods exist because unaided
reasoning goes wrong, then feeling confident in your own reasoning is no reason to skip them.
Confidence is what unaided reasoning produces whether it is right or wrong.

## Being a good reasoner makes it worse

A chain of reasoning is checked by the same mind that produced it: each step is compared with
the last. A fluent, quick thinker does that check faster and finds it more convincing, but
learns nothing from outside. So a skilled reasoner can go further down a wrong path before
anything stops them, and is harder to turn back, because each objection becomes one more
argument to win instead of evidence to weigh.

Intelligence doesn't protect against this. It speeds it up. That is why the fix has to be a
change in how the work is arranged, not advice to be humble.

## The look of science without the check

Feynman's ["Cargo Cult Science"](https://calteches.library.caltech.edu/51/2/CargoCult.htm)
describes work that has the outward form of science without its substance. The modern version
has citations, probabilities and the vocabulary of calibration. Putting a number on a belief
feels like measuring it, but it isn't. Arguing about a design feels like testing it, but it
isn't.

You can tell which one you did by what you have at the end. If it is a conclusion, you
reasoned. If it is something that could prove you wrong, you did science: a prototype other
people can use, a prediction written down with a date, or an experiment whose result you didn't
choose.

## Example: a community built on debiasing

The rationalist community around [LessWrong](https://en.wikipedia.org/wiki/LessWrong) is built
on an assumption: that once you know the list of cognitive biases, you can correct for them in
yourself. The research doesn't support that well. Debiasing training has small effects that
mostly stay within the area trained, and Emily Pronin's work on the
[bias blind spot](https://en.wikipedia.org/wiki/Bias_blind_spot) found that people are worst at
spotting bias in themselves.

Then the [replication crisis](https://en.wikipedia.org/wiki/Replication_crisis) hit the
psychology research the community relied on, including priming and
[ego depletion](https://en.wikipedia.org/wiki/Ego_depletion). The community was slow to update,
because knowing the material had become a mark of membership.

Kay makes a related complaint about education: a curriculum that only teaches how things are
done now can't produce the people who will replace those ways
([../masters/alan-kay.md](../masters/alan-kay.md)).

## Example: a law from one project

[Linus's law](https://en.wikipedia.org/wiki/Linus%27s_law), "given enough eyeballs, all bugs are
shallow", was stated by Eric Raymond in
[*The Cathedral and the Bazaar*](https://en.wikipedia.org/wiki/The_Cathedral_and_the_Bazaar)
from the experience of one project, and the software industry treated it as a finding.
[Heartbleed](https://en.wikipedia.org/wiki/Heartbleed) and
[Shellshock](https://en.wikipedia.org/wiki/Shellshock_(software_bug)) were serious bugs that sat
for years in some of the most widely read code in the world. The reasoning was fine. Nobody ran
the study.

## Counter-example: gwern

[Gwern Branwen](https://en.wikipedia.org/wiki/Gwern) belongs to the same online subculture and
works the opposite way. Their
[meta-analysis of dual n-back training](https://gwern.net/dnb-meta-analysis) concluded that the
reported IQ gains were mostly publication bias, against the enthusiasm of their own community.
They also run blinded experiments on themselves, publish negative results, and mark their own
pages as wrong years after writing them. The difference isn't intelligence. Being wrong was set
up to cost something, and the record of it was left where anyone could find it.

## The test

Apply it to a practice: a person's way of working, a field's, a community's, or your own on one
question. Don't apply it to a person as a whole, or to a group.

**Does the practice produce claims that could prove its holder wrong, and is the result recorded
where they can't quietly lose it?**

| Practice | Answer | Why |
|---|---|---|
| gwern's self-experiments and meta-analyses | yes | Blinded trials, published negative results, pages marked wrong years later |
| [Tetlock's forecasting tournaments](https://en.wikipedia.org/wiki/Superforecasting); prediction markets | yes | A date, a number, and a score kept by someone else |
| [MIRI](https://en.wikipedia.org/wiki/Machine_Intelligence_Research_Institute)'s work on decision theory | mostly no | A great deal of argument, very little that could be shown false within a year |
| [Scott Adams](https://en.wikipedia.org/wiki/Scott_Adams)'s writing on persuasion | no | Framed so that being contradicted counts as confirmation, so no outcome can count against it |

The same person can get different answers for different practices. The test grades the method,
not the person.

Two more questions:

- For a person or a field: **what did the last change of mind cost?** If no position has been
  given up in years, nothing is checking it, and a large volume of argument is a sign of the
  problem, not a cure.
- For a design review: **what leaves the room?** A decision is reasoning. Something people
  outside the room can try for themselves is a test.

## Paying a price is not evidence

A strong-sounding defence is the price paid: "I'm no armchair theorist, this position has cost
me for years." That is real, but it measures the wrong thing.

A cost you chose, and can keep choosing, is still your own decision. The world only gets a say
if it can change your mind. A price you are willing to pay forever means the world never gets
that say. Suffering for a belief shows you are sincere, which nobody doubted.

So the question isn't what a position has cost you. It is what your last change of mind cost.
A practice with a large bill and no changes of mind is the same failure in a more convincing
form.

### What lets you keep paying

Correction from outside arrives as consequences. Anything that lets you absorb consequences
indefinitely cuts you off from it:

- **Money** lets you run your own platform, answer to no editor, and outlast everyone's
  patience.
- **Status** drives off the people who would have told you no, and leaves an audience instead
  of peers.
- **Fluency** turns every objection into one more argument to win.

Each of these is usually seen as a qualification. That is the same reversal as at the top of
this page: the things that make you feel entitled to skip the check are the things that make
skipping it most dangerous. Thorstein Veblen's idea of
[conspicuous consumption](https://en.wikipedia.org/wiki/Conspicuous_consumption), spending to
show that you can, applies here: the ability to absorb a cost is put on display, and that
ability is what keeps a mind from ever being corrected.

## Example: a premise that won and still failed

The [cypherpunks](https://en.wikipedia.org/wiki/Cypherpunk) of the 1990s argued that strong
encryption, used widely enough, would make government surveillance and censorship unworkable.
The argument was careful and internally consistent.

Twenty-five years later, the adoption side was won. TLS encrypts most web traffic, Signal
exists, and disk encryption is on by default. Edward Snowden's documents showed that the math
held up. Mass surveillance arrived anyway.

What turned out to be false was that encryption would be enough. Content was never where the
power lay:

- Metadata, who talks to whom and when, isn't encrypted.
- The devices at each end get hacked.
- Most data ended up with a handful of companies, who answer subpoenas and sell what they
  collect.
- Laws can force disclosure that encryption can't prevent.
- The surveillance that actually arrived was a business model people signed up for.

The cypherpunks checked their reasoning for twenty years and were wrong about the world, not
about the math. More reasoning about ciphers could never have shown that. And because they won
on adoption, the failure can't be blamed on too few people using encryption.

## What to do instead

Put the check outside the person reasoning.

- **Build the thing instead of making the argument**
  ([everything-is-concrete](../methods/everything-is-concrete.md)). Kay's "the best way to
  predict the future is to invent it" is this advice.
- **Keep state and history where others can inspect them:** files, recorded predictions, diffs.
  A conclusion held only in someone's head can't be checked by anyone else.
- **Give the system parts that disagree.** A single confident reasoner is the failure, so the fix
  is in the structure: Marvin Minsky's
  [*The Society of Mind*](https://en.wikipedia.org/wiki/Society_of_Mind) describes a mind made of
  many agents, and [adversarial-committee](https://github.com/SimHacker/moollm/tree/main/skills/adversarial-committee)
  is a working version. Asking a mind to be humble doesn't make it accurate. Building in
  disagreement can.
- **Remember the limits of correlation.** Kay credits Judea Pearl
  ([*The Book of Why*](https://en.wikipedia.org/wiki/The_Book_of_Why)), who showed that no amount
  of correlation answers a "what if" question without a model of causes. A system that only
  learns what tends to occur together has the same problem, and current AI models are built that
  way.
- **Commit in advance, in terms other people can see.** Like a
  [Ulysses pact](https://en.wikipedia.org/wiki/Ulysses_pact), write down what would show you are
  wrong, who may point it out, and what you owe them when they do. What you owe is never a
  rebuttal. Your future self will have good arguments, so the commitment can't depend on that
  self's judgment. Record the times you turned out right too, or you will stop recording.

Human brains don't get upgraded. Announcing that you have removed your own biases is the
clearest sign that you haven't.

**Further reading:**
Richard Feynman, ["Cargo Cult Science"](https://calteches.library.caltech.edu/51/2/CargoCult.htm):
"The first principle is that you must not fool yourself, and you are the easiest person to
fool." ·
[Bias blind spot](https://en.wikipedia.org/wiki/Bias_blind_spot) ·
[Replication crisis](https://en.wikipedia.org/wiki/Replication_crisis) ·
[Philip Tetlock, *Superforecasting*](https://en.wikipedia.org/wiki/Superforecasting) ·
[Ulysses pact](https://en.wikipedia.org/wiki/Ulysses_pact) ·
[Judea Pearl, *The Book of Why*](https://en.wikipedia.org/wiki/The_Book_of_Why) ·
[Kay's Quora answer](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/alan-kay/media/quora-recaps/agi-paradigm-shifts-and-no-moores-law-for-software.md)

**See also:** [../methods/everything-is-concrete.md](../methods/everything-is-concrete.md), on
building instead of arguing · [simulator-effect](simulator-effect.md), on audiences filling in
what a system doesn't show, which is what you do with your own arguments ·
[stage-magic](stage-magic.md), on demos that hide how they work ·
[../masters/alan-kay.md](../masters/alan-kay.md) ·
[../masters/marvin-minsky.md](../masters/marvin-minsky.md) ·
[no-ai-slop](../../no-ai-slop/), which applies this lens to a language model's own output
