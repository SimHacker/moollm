# Adversarial Committee

A language model asked one question gives one answer: the most likely one. This skill has the
model answer as a committee of fixed characters who are built to disagree, so that objections
a single answer would leave out get stated and argued.

The method comes from Mike Gallaher. His starting point is that a hard question has no single
correct story, but several competing stories, each argued from a different point of view,
together give a picture you can act on. See [mike-gallaher-ideas.md](../../designs/mike-gallaher-ideas.md).

- [SKILL.md](SKILL.md): the full protocol
- [SELECTION.md](SELECTION.md): how to pick committee members so their views differ

## The committee

Each member has a fixed bias, and each bias catches a different kind of problem.

| Member | Bias | What they catch |
|--------|------|-----------------|
| Maya | Suspicious realist | Politics, hidden agendas |
| Frankie | Idealist | Conflicts of values, missed opportunities |
| Joe | Keeper of continuity | Precedent, what the organization already knows |
| Vic | Prosecutor of evidence | Claims without proof, missing data |
| Tammy | Systems thinker | Feedback loops, side effects |

## Why it helps

A model's most likely answer carries the biases of what it was trained on: it favors the
stories that got written down (survivorship bias), follows the conventions of whatever genre
the question resembles, and leaves its assumptions unstated. When the members argue, each one
attacks the others' assumptions. A conclusion that holds up under that questioning is more
reliable than the first answer the model would have given.

## Related skills

| Skill | Relation |
|-------|----------|
| [society-of-mind](../society-of-mind/) | Minsky's model of the mind as many agents; a committee is a small one |
| [debate](../debate/) | Structured debate |
| [roberts-rules](../roberts-rules/) | Parliamentary procedure for running the meeting |
| [rubric](../rubric/) | Scoring criteria |
| [evaluator](../evaluator/) | Independent assessment |
| [soul-chat](../soul-chat/) | Conversation among several characters |
| [persona](../persona/) | How each member's character is defined |
| [speed-of-light](../speed-of-light/) | Running the whole debate in one model call |
| [moollm](../moollm/) | The project this skill belongs to |
