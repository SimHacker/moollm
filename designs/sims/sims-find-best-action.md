# Find Best Action Primitive → MOOLLM

Source: Jamie Doornbos's design document for the Find Best Action primitive, October 1997. This
is the algorithm that lets a Sim choose what to do on its own (autonomy) when the player isn't
directing it.

## The Core Problem

A Sim has to decide what to do next. The decision isn't scripted and isn't random; it follows
from the Sim's motives (its needs, such as hunger and energy).

The Find Best Action primitive makes the decision in three steps:
1. Look at every available interaction in the world
2. Score each one by how much it would improve the Sim's happiness
3. Pick the best one

It is the center of Sims autonomy, and it corresponds directly to MOOLLM's
[action-queue](../../skills/action-queue/) skill.

---

## Advertisements

> "Each interaction has a set of advertisement values, one value for each motive. The advertisements are supposed to roughly indicate how much the motive can increase if that interaction is run."

Every object advertises what it offers:

| Object | Interaction | Hunger | Energy | Fun | Social |
|--------|-------------|--------|--------|-----|--------|
| Fridge | Eat | +50 | 0 | 0 | 0 |
| Bed | Sleep | 0 | +80 | 0 | 0 |
| TV | Watch | 0 | -5 | +30 | 0 |
| Phone | Call Friend | 0 | 0 | +10 | +40 |

MOOLLM equivalent: the advertised methods in a skill's [CARD.yml](../../skills/card/) file.

```yaml
# skills/bartender/CARD.yml
advertised_methods:
  SERVE-DRINK:
    satisfies: [thirst, social]
    description: "Pour a drink and chat"
  
  RECOMMEND-STRAIN:
    satisfies: [comfort, curiosity]
    description: "Suggest something good"
```

Objects and skills announce what they can do for a character. The action queue collects these
announcements and sets priorities among them.

---

## Check Trees

> "The purpose of the check tree is two-fold. One purpose is to determine if the interaction is available for that particular person. The other purpose is to modify the motive advertisements to reflect how much the interaction can affect the particular person considering it."

Not everyone can use every interaction:
- You can't "place on table" if you're not holding anything
- You can't "eat" if there's no food
- You can't "call friend" if you have no friends

In addition, the same interaction is worth different amounts to different Sims, depending on
personality and relationships.

MOOLLM equivalent: preconditions in skill methods, evaluated by the LLM.

```yaml
# skills/budtender/CARD.yml
advertised_methods:
  SERVE-BUD:
    preconditions:
      - customer.age >= 21
      - customer.location == "pub/bar"
      - inventory.has_strain(requested)
    modifiers:
      - if customer.is_regular: satisfaction += 20
      - if customer.knows_marieke: satisfaction += 10
```

The LLM evaluates the preconditions and adjusts the scores according to relationships and
context. This does what a check tree does, using the meaning of the conditions instead of code.

---

## Contribution Functions

> "A simple measure of happiness might be the average of all a person's motives. 'Find Best Action' takes this basic approach, but also uses a 'cutoff point' for each motive above which additional motive value contributes nothing."

The main idea is diminishing returns. If your Hunger is already at 90%, eating adds almost
nothing. The algorithm counts motive improvement only up to the cutoff.

```
Contribution = min(motive_value, cutoff) 
```

Different motives have different cutoffs:
- Stress has its cutoff at 0, because the simulation pushes stress toward zero
- Fun has a higher cutoff, since more fun almost always helps

MOOLLM equivalent: the [needs](../../skills/needs/) skill models this:

```yaml
# characters/palm/NEEDS.yml (conceptual)
needs:
  hunger:
    current: 75
    decay_rate: 2/hour
    satisfaction_curve: logarithmic  # diminishing returns
    
  social:
    current: 40
    decay_rate: 1/hour
    cutoff: 80  # above this, social actions worth less
```

The LLM can reason the same way, for example: "Palm is already well fed, so he'd rather play than
eat." (Palm is a capuchin monkey character in MOOLLM's example adventure.)

---

## Scoring: The Delta

> "The overall score of a given interaction is obtained by scoring the person twice: once with their current motive values as they are, and again with their current motive values augmented by the motive advertisements. The former is subtracted from the latter."

Score = Happiness(after) - Happiness(before)

An interaction that could give +50 Hunger is worth nothing if Hunger is already full. Only the
difference counts.

MOOLLM equivalent: the LLM makes this comparison without being told to. When it decides what Palm
should do next, it considers:
- What does Palm need most right now?
- What's available?
- What would improve his state the most?

This isn't written as code; the LLM reasons it out from the description of the situation.

---

## Attenuation: Distance Matters

> "Once the overall score of an interaction is known, the distance from the person to the object is used to dampen the score."

```
attenuated_score = score / (attenuation * distance + 1)
```

A bed across the house is worth less than a bed nearby, because the Sim has to walk there first.

MOOLLM equivalent: the room structure and location paths.

```yaml
# Palm in pub/stage/palm-nook/study/
# Considering:
#   - Sleep in rest/ (1 room away) → high score
#   - Sleep in maze/deep-room/ (10 rooms away) → low score
```

The LLM weighs how far the character has to go against how much the action is worth on arrival.

---

## Object Culling

Before scoring, objects are filtered out:

| Condition | Meaning |
|-----------|---------|
| Occupied flag | Someone else is using it |
| Non-zero use count | Recently used, cooling down |
| No tree table | Not interactive |
| Not the self | Can't interact with yourself (TBD: reflexive) |

MOOLLM equivalent: the LLM applies the same filters from context:
- "The bartender is busy with another customer"
- "The gong was just rung, let it resonate"
- "That's just a decoration, not interactable"

The filtering comes from context, with no explicit flags.

---

## The Sorted List

After everything is scored:

```cpp
// 1997 C++ implementation
qsort(vector.begin(), vector.end(), compare_scores);
return vector[0];  // best action
```

The highest-scoring action is at the top of the list, and the Sim does it.

MOOLLM equivalent: the action-queue skill keeps a priority queue of pending actions. The LLM
evaluates and reorders it based on:
- Urgency (needs decay)
- Opportunity (what's nearby)
- Personality (what this character prefers)
- Interrupts (crises override routine)

---

## Why the Algorithm Works

The algorithm solves a hard problem simply:

1. Emergent behavior: Sims appear alive because their actions follow from their motives
2. Tunable: adjusting advertisements, cutoffs and attenuation changes the behavior
3. Scalable: it works with any number of objects and interactions
4. Personality-aware: check trees adjust the scores for each Sim

Sims don't follow scripts. They act on what they want.

---

## MOOLLM's Evolution

MOOLLM extends the design:

| Sims 1997 | MOOLLM 2026 |
|-----------|-------------|
| Numeric motive values | Semantic need descriptions |
| Hardcoded contribution curves | LLM understands diminishing returns |
| Check trees (SimAntics code) | Natural language preconditions |
| Static advertisements | Dynamic CARD.yml methods |
| qsort on scores | LLM reasoning about priorities |
| Distance attenuation | Room structure + location paths |

The architecture is the same. The implementation is written in natural language instead of code.

---

## TBDs That Became Features

The document lists several items as "TBD" (to be decided):

> "TBD: interactions may also need to be culled by previous failure"

This became the frustration system: Sims remember failed attempts.

> "TBD: reflexive interactions will probably be a part of game play"

This became self-care actions: meditation, pep talks in the mirror, self-soothing.

> "TBD: cutoff values are probably part of a person's personality"

This became personality traits that change need curves: a Lazy Sim has a higher energy cutoff,
and a Social Sim has a lower social cutoff.

---

## See Also

- [sims-happy-friends-home.md](./sims-happy-friends-home.md): the 1996 design that needed this algorithm
- [sims-maxis-requirements.md](./sims-maxis-requirements.md): the seven requirements this algorithm supports
- [skills/action-queue/](../../skills/action-queue/): MOOLLM's equivalent
- [skills/needs/](../../skills/needs/): motive simulation
- [skills/card/](../../skills/card/): advertisement interface
- [MOOLLM-EVAL-INCARNATE-FRAMEWORK.md](../MOOLLM-EVAL-INCARNATE-FRAMEWORK.md#simcity-the-sims-and-the-simulator-effect): the Sims influence on MOOLLM in full

---

From the 1997 document:

> "An interaction that provides for only one motive will have an overall score of zero if that motive is already over the cutoff point."
