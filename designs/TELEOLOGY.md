# Teleology

[Teleology](https://en.wikipedia.org/wiki/Teleology) is explanation by purpose: saying a thing
happens *for* something. This page sorts out the different things people mean by purpose when
they talk about minds and machines, which of those meanings apply to language models, and which
apply to this project.

It responds to a comment by Haig Shahinian on
[Alan Kay's September 2026 Quora answer about AGI](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/alan-kay/media/quora-recaps/agi-paradigm-shifts-and-no-moores-law-for-software.md#haig-shahinian--the-teleology-objection-no-reply-from-kay-at-capture).
It was the only comment in the thread that attacked Kay's own position rather than the state of
the field, and Kay did not reply to it.

Related: [reasoning-is-not-science](../skills/design-sense/lenses/reasoning-is-not-science.md) ·
[advertisement-economy](../skills/design-sense/methods/advertisement-economy.md)

## The objection

Shahinian argues that cybernetics, the 1940s study of control and feedback, kept the idea of
purpose, and that modern complexity science and AI dropped it. In his words, living things are
"subjective unities, not just objective systems", and Minsky's
[*Society of Mind*](https://en.wikipedia.org/wiki/Society_of_Mind) is "still locked in the old
computational paradigm". AGI, he says, will produce "high-performing zombies, capitalism's wet
dream". What is needed instead is what he calls AUM, an "authentic unified mind".

Part of this is a precise claim about mechanisms, and part is a demand that a mind have an inner
life. This page tries to separate the two.

## Three kinds of question

| Question | Fields that ask it | Where purpose is |
|---|---|---|
| Who is the one that wants? | phenomenology, the [hard problem of consciousness](https://en.wikipedia.org/wiki/Hard_problem_of_consciousness), Shahinian's AUM | inside, in a subject |
| How does a system pursue a goal it has been given? | [cybernetics](https://en.wikipedia.org/wiki/Cybernetics), control theory, *Society of Mind* | in a feedback loop |
| Where is the goal: in the creature, or in its surroundings? | ecological psychology, situated action, The Sims' object advertisements | spread between the creature and the world |

Cybernetics answers the second question. Its founding paper, Rosenblueth, Wiener and Bigelow's
["Behavior, Purpose and Teleology"](https://doi.org/10.1086/286788) (*Philosophy of Science*,
1943), did not treat purpose as a mystery. It described it as a mechanism: a target value, a
measurement of how far the system is from it, and feedback that shrinks the difference. A
thermostat is the standard example; its target temperature is called the setpoint. Once the
target is given, the science is all in how the system pursues it.

Shahinian is asking the first question, and a method built for the second can't answer it.
Minsky's position is that the "who" breaks down into many smaller agents, and that the self is a
story some of those agents tell. So *Society of Mind* doesn't refute the objection. It declines
to take up the question, on purpose. Shahinian is right that it is locked into one approach, but
that is a deliberate choice of method.

The third question is the one this project builds on. It puts purpose in the relation between a
creature and its surroundings: James Gibson's
[affordances](https://en.wikipedia.org/wiki/Affordance) (what an environment offers an animal),
and [W. Ross Ashby](https://en.wikipedia.org/wiki/W._Ross_Ashby)'s treatment of an organism and
its environment as one system. In The Sims, objects broadcast what they offer ("eat me if you're
hungry"), each Sim scores those offers against its own needs, and no one scripts the outcome
([advertisement-economy](../skills/design-sense/methods/advertisement-economy.md)). That is a
working, inspectable answer to a question neither side of the Quora argument was asking.

## Who means what by purpose

| Who | What purpose means | Usable in science? |
|---|---|---|
| Aristotle and the medieval scholastics | real final causes: a future state pulls the present toward it | no |
| [Kant](https://en.wikipedia.org/wiki/Critique_of_Judgment) (*Critique of the Power of Judgment*, 1790, §65) | we have to judge organisms *as if* they had purposes, as a guide to study, without claiming they really do | yes, as a way of looking |
| [Colin Pittendrigh](https://en.wikipedia.org/wiki/Colin_Pittendrigh) (1958), [Ernst Mayr](https://en.wikipedia.org/wiki/Ernst_Mayr) | [teleonomy](https://en.wikipedia.org/wiki/Teleonomy): goal-directed behavior produced by history, such as evolution, with no cause running backward from the future | yes |
| Wiener, Ashby, William Powers ([perceptual control theory](https://en.wikipedia.org/wiki/Perceptual_control_theory)) | a target, an error and feedback; cause and effect running in a loop | yes, and it raises the question of who sets the target |
| Humberto Maturana, Francisco Varela, Evan Thompson | [autopoiesis](https://en.wikipedia.org/wiki/Autopoiesis): a living system continually rebuilds the parts that make it up, so its purpose is to keep itself going | yes, and the strongest position available to Shahinian |
| Karl Friston, Jakob Hohwy | the [free energy principle](https://en.wikipedia.org/wiki/Free_energy_principle): a system acts to keep its own model of itself and the world accurate | yes; a modern descendant of autopoiesis |
| Vitalism, and AUM as stated | an inner life that can't be reduced to anything else | not a scientific claim |

The difference between teleology and teleonomy settles most of the argument. Pittendrigh coined
the word teleonomy to keep the useful part of purpose and drop the metaphysics. If you can say
what a system's target is and what history gave it that target, you are describing teleonomy, and
nobody in science will object.

## Two common mistakes

Purpose that comes from the past. Teleology explains things by a future state. Darwin's theory
explains them by the past, in a way that only looks as if the future were in control. Everything a
trained model appears to want is left over from training that has already finished. That is why
looking inside a model for intentions finds nothing that is doing the wanting now.

Design without a designer. Daniel Dennett called natural selection a
["strange inversion of reasoning"](https://doi.org/10.1073/pnas.0904433106) (PNAS, 2009): it
produces competent design without anyone understanding it. A
[philosophical zombie](https://en.wikipedia.org/wiki/Philosophical_zombie), David Chalmers' term,
behaves like a person with no inner experience. Dennett's account explains why such a thing would
be unsurprising. Calling AGI "high-performing zombies" restates Dennett's explanation as a
complaint.

## What the objection gets right

Modern AI didn't drop purpose. It moved where purpose comes from.

Cybernetics put the target inside the organism. A neural network is trained to reduce a loss
function, a number chosen by whoever trains it, at training time. When the model runs, it has no
goal of its own, only one installed from outside that belongs to someone else. So "capitalism's
wet dream" is more than an insult. It accurately describes a goal-directed system whose goals are
someone's property.

Jens Mönig, who leads development of the Snap! programming language, makes a related point from
teaching neural networks. In his
[Snap!Con 2025 closing keynote](https://www.youtube.com/watch?v=U9W04TEMBUk&t=2272s) he says any
company claiming to work on explainable AI is lying, because
([transcript](snap/snapcon-2025/closing-keynote-jens-neural-networks.md)):

> There is no way to explain what's going on as soon as you have one hidden layer.

## The argument Shahinian could have used

Autopoiesis gives a mechanical account of a system that has a goal of its own: keeping itself
going. The free energy principle is the current version. A language model has nothing like this.
It has no metabolism, no boundary it maintains, and nothing that would be worse off if it stopped
running. That is a structural difference anyone can check, and it makes Shahinian's point without
asking anyone to grant that a mind has an inner life.

Instead he asked for AUM, which has no mechanism, makes no prediction, and costs nothing if it is
wrong. By the test in
[reasoning-is-not-science](../skills/design-sense/lenses/reasoning-is-not-science.md), that leaves
Kay nothing to respond to. That may or may not be why Kay didn't reply. The comment also calls the
book of Kay's late friend Marvin Minsky outdated.

## Circular causality is not circular reasoning

Circular reasoning is a fallacy: the conclusion is assumed in the premises. Circular causality is
what Wiener contributed: a loop in which the output feeds back into the input is how a system
holds a course. Suspecting your own argument of going in circles is good practice. Noticing that a
system runs in a loop usually just means it works.

## What this means for MOOLLM

| Question | Answer here |
|---|---|
| Where are the goals? | In the objects. Things in the world broadcast what they offer, and the receiver scores the offers. |
| Who sets them? | Whoever wrote the YAML file, which is in git where anyone can read and change it. Goals set from outside are fine; hiding who set them is the problem. |
| Does anything here have goals of its own? | No. Nothing maintains itself or would be worse off if it stopped. The Sims had the same limit: a fixed list of needs. |
| Does it claim to have an inner life? | No. Like *Society of Mind*, it declines the "who" question and says so, and it doesn't present a mechanism as a mind. |

The last row matters most. A system that portrays characters can easily let a mechanism be
described as a mind. That is why the [real-being](../skills/real-being/) and
[representation-ethics](../skills/representation-ethics/) skills exist, and why characters
based on real people refer to their ideas, through [k-lines](../skills/k-lines/), without
claiming to be them.

The lack of goals of its own is a design choice, not a gap. Each part of the project is meant as a
tool for something people do badly on their own ([PROSTHETICS.md](PROSTHETICS.md)). A tool
shouldn't have goals of its own; glasses have no opinion about what you look at, and the goal
stays with the person. That turns "is there someone inside?" into a question with a practical
answer: whose goal does the tool serve? Here it can be answered, because the goals are in YAML
files in git, with an author and a date. In [Korz](korz/README.md), a language by David Ungar,
Harold Ossher and Doug Kimelman in which the context of a call decides which code runs, the
purpose of a call can be an explicit, printable value rather than something buried in model
weights ([purpose-dimension](korz/korz-prime/examples/purpose-dimension.md)).

## Open questions

- Undoing a change requires knowing what it was for. In an
  [email about MVC](https://news.ycombinator.com/item?id=7755759), Kay wrote that no one has
  built "a really satisfactory automatic inverter" for recovering what a view of data leaves out.
  Is that the same missing piece as the missing target?
- Could a society of interacting parts develop new needs without a designer adding them? The Sims
  couldn't. Ken Kahn, in the
  [same Quora thread](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/alan-kay/media/quora-recaps/agi-paradigm-shifts-and-no-moores-law-for-software.md#ken-kahn--grow-the-society-dont-hand-build-it),
  argues that growing such a society is more promising than building it by hand. Autopoiesis
  requires it. All three point at the same gap.
- If purpose lives in the relation between a creature and its world, what is the smallest system
  that sets its own target? Autopoiesis says a living cell, which is a long way from a sprite.

## Sources

- Rosenblueth, Wiener and Bigelow, ["Behavior, Purpose and Teleology"](https://doi.org/10.1086/286788) (1943)
- Kant, [*Critique of the Power of Judgment*](https://en.wikipedia.org/wiki/Critique_of_Judgment) (1790), §65
- Pittendrigh (1958) and Mayr on [teleonomy](https://en.wikipedia.org/wiki/Teleonomy)
- Ashby, *Design for a Brain* (1952)
- Powers, *Behavior: The Control of Perception* (1973)
- Maturana and Varela on [autopoiesis](https://en.wikipedia.org/wiki/Autopoiesis)
- Dennett, ["Darwin's 'strange inversion of reasoning'"](https://doi.org/10.1073/pnas.0904433106) (PNAS, 2009)
- Minsky, [*The Society of Mind*](https://en.wikipedia.org/wiki/Society_of_Mind) (1986)
- [Kay's Quora answer and its comments](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/alan-kay/media/quora-recaps/agi-paradigm-shifts-and-no-moores-law-for-software.md)
