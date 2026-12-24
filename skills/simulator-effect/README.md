# Simulator Effect

Will Wright, the designer of SimCity and The Sims, named the simulator effect: players imagine
that a simulation is far more detailed, deep and complex than it really is. Don Hopkins, who
worked with Wright on The Sims,
[described it on Hacker News](https://news.ycombinator.com/item?id=22062590) as "a magical
misunderstanding that you shouldn't talk them out of", and Wright's games as running on two
computers at once: "the electronic one on the player's desk, running his shallow tame
simulation, and the biological one in the player's head, running their deep wild imagination."

This skill applies the same idea to writing prompts and data for language models: give a few
well-chosen cues and let the reader, human or model, fill in the rest.

- [SKILL.md](SKILL.md): the full specification
- [sims-astrology.md](../../designs/sims/sims-astrology.md): the zodiac example in detail

## An example

Players of The Sims would explain a character's mood with a whole story. The code behind it was
much simpler:

```
WHAT PLAYERS IMAGINED              WHAT CODE ACTUALLY DID
----------------------              ----------------------
"She's sad because her             if (social < 30 &&
 husband ignored her at             time_since_talk > 4h)
 breakfast, and she's still          mood -= 5;
 processing yesterday's fight"
```

(The code is an illustration, not The Sims' source.) The game supplied a few facts, and the
player's imagination supplied the rest.

## The principle

Don Hopkins put it this way in a
[2017 Hacker News comment](https://news.ycombinator.com/item?id=15002840): "The trick of
optimizing games is to off-load as much as the simulation from the computer into the user's
brain, which is MUCH more powerful and creative. Implication is more efficient (and richer) than
simulation."

The designer's job is to give the imagination something to start from, not to compute every
result.

## The zodiac signs in The Sims

The same comment tells this story. While The Sims was in development, the team discussed
whether to invent their own zodiac signs or use the traditional ones. Wright argued for the
traditional signs because people already associate so much with them. Each sign was given a
typical set of personality traits, and the game showed whichever sign was nearest to the
traits the player had chosen. The sign had no effect on behavior at all.

As soon as the sign appeared on the character creation screen, testers started reporting bugs
that the sign had too much effect on their characters' personalities and needed to be toned
down. There was no such effect to tone down. More detail in
[sims-astrology.md](../../designs/sims/sims-astrology.md).

## Why names work: K-lines

Marvin Minsky's [K-lines](https://en.wikipedia.org/wiki/K-line_(artificial_intelligence)) are a
theory that a single cue can bring back a whole set of related ideas
(see also the [k-lines](../k-lines/) skill). Showing the word "Sagittarius" brings to mind
something like:

```
{adventure, optimism, freedom, risk-taking,
 philosophy, bluntness, wanderlust, fire, archer...}
```

The game wrote no personality code for Sagittarius. It relied on associations the player
already had.

Language models behave similarly. The word "Sagittarius" in a prompt brings up the patterns that
went with it in the training data.

## Using it in moollm

### 1. Describe state in words instead of numbers

```yaml
# Instead of a number for every need:
character:
  hunger: 67
  energy: 45
  bladder: 82
  hygiene: 91
  fun: 34
  social: 56

# describe it:
character:
  mood: "peckish but content, a bit restless from working all morning"
```

A reader, or a model, gets as much from the sentence as from the numbers. For a real example see
[Palm's CHARACTER.yml](../../examples/adventure-4/characters/animals/monkey-palm/CHARACTER.yml),
where personality traits are written as annotated text.

### 2. Use familiar types instead of inventing systems

| Instead of... | Use... | Why |
|---------------|--------|-----|
| A custom personality system | [Big Five](https://en.wikipedia.org/wiki/Big_Five_personality_traits), zodiac, Myers-Briggs | Readers already know them |
| Invented creatures | Dogs, cats, monkeys | Real animals come with associations |
| New social roles | Bartender, librarian, judge | Each role suggests a whole character |

See [the bartender](../../examples/adventure-4/pub/bar/bartender.yml): one familiar role that
works in many settings.

### 3. Use YAML comments as hints

```yaml
playful: 9
# not born playful -- BECAME playful by choice
# 122 years of grim taught me joy is rebellion
```

In moollm, comments in YAML files are read by the model, not ignored (the
[yaml-jazz](../yaml-jazz/) skill). These two lines tell the model about a character who learned to
be playful after a long, hard history, and it will write behavior to match.

### 4. Describe rooms briefly

```yaml
room:
  name: The Gezelligheid Grotto
  atmosphere: warm despite the draft
  smell: woodsmoke and old ale
```

From three fields a reader pictures creaking floorboards, a fire, regulars at the bar and worn
tables, none of which is written down.

## Two directions

In a game, the computer runs a simple model and the player imagines a richer one. With a
language model the roles reverse: you write a few words and the model fills in the detail.

```yaml
# What you write
character: grizzled bartender

# What the model produces
bartender:
  name: Grim
  appearance: salt-and-pepper beard, knowing eyes
  manner: laconic, wise beneath the gruff
  secrets: has seen every adventurer fail
  backstory: (generated on demand)
```

Wright gives words for both directions. At the 2006 Long Now seminar with Brian Eno he said that
games "decompress" simple rules into worlds
([t=398](https://youtu.be/Dfc-DQorohc?t=398)), and that "the computer game is just a compiler for
that mental model" ([t=5665](https://youtu.be/Dfc-DQorohc?t=5665)). So:

- **Compile:** a few rules go in, and a person builds a richer model in their head.
- **Decompile:** a few words go in, and a model produces a richer world, including names for
  everything you didn't name.

"Decompile" fits the second direction because a decompiler turns a compiled program back into
plausible source code and makes up a name for everything the original names were stripped from.
The result works but is not what was originally written, and nobody uses it without reading it.

### Comparing the output with what you meant

At the same seminar, audience members asked Wright whether he would open-source SimCity so
people could examine the political assumptions in its rules
([t=3929](https://youtu.be/Dfc-DQorohc?t=3929)). Wright answered that players arguing with a
simulation's assumptions is a success, because comparing their own view with the game's model
makes them aware of assumptions they hadn't noticed they held.

The same works with a model. Write a short specification, read what the model makes of it, and
compare that with what you meant. Every detail it invented marks something you left unsaid, and
the details that feel wrong show where you did have an opinion you hadn't written down. See
[DIFF in SKILL.md](SKILL.md#diff).

The risk in this direction is the reverse of the player's: instead of imagining machinery that
isn't there, you get credited with instructions you never gave.

## The opposite problem: bland answers

Asked a question with few constraints, a single model tends to give the most common, safest
answer: clichés when you asked for something original, vague answers when you asked for an
opinion.

One remedy is the [adversarial-committee](../adversarial-committee/) skill: several characters
with opposed views argue the question, and conclusions that hold up under their questioning are
more useful than the average answer. The
[adventure-uplift session](../../examples/adventure-4/characters/real-people/don-hopkins/sessions/adventure-uplift.md)
is an example: 25 rounds of brainstorming with characters based on Barbara Liskov, James Gosling,
Marvin Minsky and Ben Shneiderman.

## Background

- **SimCity (1989).** Players believe the game models traffic, pollution and crime in detail. It
  actually applies simple rules to a grid of map tiles.
- **The Julie doll (told in 1996).** In a
  [1996 Stanford lecture](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/will-wright/sources/1996-04-26-winograd-interfacing-to-microworlds/transcript.md)
  ([write-up](https://donhopkins.medium.com/will-wright-on-designing-user-interfaces-to-simulation-games-1996-video-update-2023-da098a51ef91)),
  Wright described Worlds of Wonder's Julie, an expensive talking doll. In focus groups, girls
  played with it for a while, then took the batteries out and kept playing. The doll kept
  telling them what the story was, which got in the way of the story they were making up. He
  concluded that characters should be simple enough to leave room for imagination, with
  "structural ambiguity" like the adults' voices in Peanuts.
- **The Sims (2000).** Players believe the characters have rich inner lives. Each character has
  eight needs (hunger, energy, social and so on), and the objects around them advertise which
  needs they satisfy. The zodiac signs had no code behind them at all.
- **moollm (2025).** A language model fills in what the YAML files suggest, guided by comments
  and familiar types.

## Guidelines

Characters:

1. Choose names carefully; a name brings associations with it.
2. Use familiar types: "grizzled bartender" says more than a custom personality matrix.
3. Add YAML comments that hint at character.
4. Leave gaps; readers imagine unstated details more richly than you would write them.

Rooms:

1. Give three sensory details: sight, sound, smell.
2. Leave one thing unexplained.
3. Don't list everything in the room.

Interactions:

1. Imply the cause: "She frowned when he entered."
2. Don't name the emotion; let the reader or model infer it.
3. Trust the reader, human or model, to fill the gaps.

## Related skills

| Skill | Relation |
|-------|----------|
| [k-lines](../k-lines/) | Names that bring back clusters of ideas; why this works |
| [yaml-jazz](../yaml-jazz/) | YAML comments as meaningful hints |
| [empathic-templates](../empathic-templates/) | Templates the model fills in from minimal cues |
| [mind-mirror](../mind-mirror/) | Personality traits from Timothy Leary's model and The Sims |
| [needs](../needs/) | Sims-style needs as numbers the model interprets |
| [adversarial-committee](../adversarial-committee/) | Several opposed characters, against bland answers |
| [constructionism](../constructionism/) | Learning by building your own model |
| [procedural-rhetoric](../procedural-rhetoric/) | How a game's rules imply values |
| [society-of-mind](../society-of-mind/) | Minsky's model of the mind as many agents |
| [speed-of-light](../speed-of-light/) | Running many turns of a conversation in one model call |
| [manufacturing-intelligence](../manufacturing-intelligence/) | A short phrase with many readings |
| [moollm](../moollm/) | The project this skill belongs to |

See also [EVAL-INCARNATE-FRAMEWORK.md](../../designs/eval/EVAL-INCARNATE-FRAMEWORK.md#the-simulator-effect),
which covers the same idea at greater length.

## References

- Will Wright, lecture in Terry Winograd's class at Stanford, 1996:
  [transcript](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/will-wright/sources/1996-04-26-winograd-interfacing-to-microworlds/transcript.md),
  [write-up with video](https://donhopkins.medium.com/will-wright-on-designing-user-interfaces-to-simulation-games-1996-video-update-2023-da098a51ef91)
- Brian Eno and Will Wright, [*Playing with Time*](https://longnow.org/talks/02006-eno-wright/),
  Long Now seminar, 2006 ([video](https://youtu.be/Dfc-DQorohc))
- Marvin Minsky, [*The Society of Mind*](https://en.wikipedia.org/wiki/Society_of_Mind) (1986),
  which introduces K-lines
- Scott McCloud, [*Understanding Comics*](https://en.wikipedia.org/wiki/Understanding_Comics)
  (1993): simply drawn faces let readers see themselves in a character
- [The Sims design documents](https://donhopkins.com/home/TheSimsDesignDocuments)
