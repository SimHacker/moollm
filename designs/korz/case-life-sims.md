# Case study: life sims (The Sims, Tiny Life, Goodies)

*Part of the [Korz cauldron](README.md). Sibling of [case-zork.md](case-zork.md): the same move,
applied to the genre The Sims started.*

## The big picture

**Korz is a good way to build a Sims-like open plug-in object system.** The Sims let anyone add an
object that advertised what it offered, without touching the objects already there. That is why
custom content worked. A Korz sea makes the same promise for every behavior: new behavior is new
slots, nobody edits anyone else's code, and the most specific slot answers. Advertisements are slots
([sims-advertisements.md](korz-prime/examples/sims-advertisements.md)), so a microworld simulation
engine is a sea, a clock, and the domain kits for its world.

**The adventure compiler is Korz′, and it sits on top of any runtime engine.** Korz′ is one
semantics with two dispatchers ([korz-prime/README.md](korz-prime/README.md)): compiled slots where
the guards are decidable, and an LLM where they aren't. The runtime underneath supplies the world's
objects and actions. Two runtimes for the same compiler:

- **The browser text adventure,** the adventure skill's current prototype
  ([adventure.js](../../skills/adventure/adventure.js)), where rooms, objects and characters are
  MOOLLM files.
- **A game engine's own API and schemas,** such as Goodies' in Unity, exposed to JavaScript through
  Don's [bridge](https://github.com/SimHacker/bridge) ([below](#running-inside-a-unity-game)).

**Plug-in objects carry code too.** Plain-language keys compile to small expressions, but some
behavior needs real programs: pathfinding, a cooking minigame, a procedural recipe generator. An
object can include JavaScript scripts and modules that do the heavy lifting, the way HyperCard
stacks and [HyperLook](https://github.com/SimHacker/moollm/blob/main/designs/eval/EVAL-INCARNATE-FRAMEWORK.md#12-hyperlook-arthur-van-hoff-turing-institute-1989-1992)
cards carried their own scripts. So an object has three layers, all installed in the same sea:

| Layer | Written by | Runs |
|---|---|---|
| Prose keys: guards, scores, effects, descriptions | The author, in plain language | By an LLM when one is present; otherwise documentation |
| Compiled expressions: `guard_js`, `score_if_js`, `effect_js` | The adventure compiler | As Korz slots, compiled to JavaScript |
| Scripts and modules | The author or a modder, in JavaScript | Called from slots, with the host engine's objects in reach |

## HAUNT's tradition

Don played [HAUNT](https://laird.engin.umich.edu/haunt/) on CMU's PDP-10. John Laird wrote it
around 1978–81, as a graduate student working with Allen Newell, in OPS4, the rule language before
OPS5. It greeted players with "You are playing on one of the world's largest production systems"
([TOPS-20 wiki](https://wiki.twenex.org/tutorials:haunt)), and it was: about 1,500 rules, the first
rule-based system over a thousand, and a data point in early research on large rule systems. Laird
went on to build Soar with Newell and Paul Rosenbloom. The cabinet's PDP-10 runs HAUNT (`:haunt`,
[PDP10.md](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/PDP10.md)).

A production system has the parts of a sea. A rule's conditions are a guard, its actions are a
body, and working memory is the context. When several rules match, OPS5 picks one by conflict
resolution, and one of its tests is specificity: the rule whose conditions test more wins. That is
Korz's most specific slot. Korz measures specificity dimension by dimension (`me`, `target`,
`knows`, the clock) instead of by counting tests, and every slot carries `by` and `why`.

A Sims tick is a recognize-act cycle: gather the advertisements whose conditions hold, score them,
pick one, run it. So a life sim on a Korz engine is HAUNT's idea again: the game is the rules,
anyone can add one, and the engine decides which applies.

## Every feature is a new dimension

Zork froze five dispatch dimensions in 1979: verb, direct object, indirect object, character and
location ([case-zork.md](case-zork.md)). The Sims froze two in 2000: `me` and the stack object
([sims-advertisements.md](korz-prime/examples/sims-advertisements.md)). Every life sim since has
added more, one engine feature at a time, each written by hand into the code that decides what
happens next.

[Goodies](https://goodiesgame.com/), Alexander Benz's open-world life sim in Unity, is a good
specimen because he documents each addition as he makes it
([summaries](https://github.com/SimHacker/WillWrightShowForFood/tree/main/characters/alexander-benz/sources)).
Read as Korz, his devlog is a list of dimensions being added to a context:

| Goodies system | What it decides | Korz reading |
|---|---|---|
| Flirting and jealousy | Who started the flirt, who received it, whether it was rejected | `initiator`, `target` and `outcome` dimensions. A spouse's reaction is a slot guarded on all three. |
| Witnesses and gossip | Nobody reacts to a kiss they didn't see or hear about | A `knows` dimension per event, graded: the `isKnown` float of [epistemics.md](korz-prime/epistemics.md). Gossip raises it person to person. |
| Gossip trait | A gossip is more likely to pass it on | A slot guarded on the trait, more specific than the default, so it wins without an `if`. |
| Promises | Who asked, about whom, for seven sim days; broken only if found out | A slot on the clock dimension, like Zork's fuses, guarded on `knows`. |
| Five traits and a star sign | Who does what, how | Personality dimensions. Star signs weigh less: a lower layer, not a smaller number. |
| Conditions such as "Worn out" | Kept separate from traits, so a condition doesn't use up a trait | A dimension added after the fact without touching the traits. Korz's point exactly. |
| The drama setting: Off, Mild, Full | How much drama Goodies start on their own | A scene-level dimension, the same move as making temperature a dimension ([moody-temperature.md](korz-prime/examples/moody-temperature.md)). |
| Action scoring | Needs, distance and a trait add up; highest score wins | Argmax. The Sims shipped find-best-N dither instead ([sims-advertisements.md](korz-prime/examples/sims-advertisements.md#find-best-n-ambiguity-as-a-feature)). |
| Thought bubbles (Build 81) | Show the player why a Goodie is doing something | `why`: the dispatcher naming the slot that answered, drawn over the character's head. |

None of these is exotic. Each one is a context dimension that some reaction has to consult, and
in a hand-written engine each one is another `if` threaded through code written before it existed.
In Korz each is a dimension, and new behavior is new slots.

## The starving household

In [Game Log #1](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/alexander-benz/sources/game-log-1.md),
a Goodies household starved beside six cooked meals, because the code looked for one particular
stove and one particular counter. That is the privileged receiver failing: the eating behavior
belonged to a specific object, and a new counter wasn't it. The Sims fixed this with
advertisements, so the object offering food says so, whatever kitchen it's in. Korz removes the
receiver altogether: "eat" is a slot in the sea, guarded on whatever makes eating possible, and any
object that satisfies the guard can answer.

## The rule nobody wrote down

The 1998 Sims prototype slapped a woman who tried to kiss another woman. No design document said
so; the rule existed only in a behavior tree
([the record](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/patrick-j-barrett-iii/same-sex-relationships-the-record.md)).
In a sea every slot carries `by`, who installed it, and `why` can name the slot that answered any
interaction. An unwritten rule still runs, but it can't hide: ask why the slap happened and the
dispatcher names the slot and its author. Procedural rhetoric made inspectable.

## Plug-in objects, written in plain language

The life sim version of [the toolchain circle](case-zork.md#the-toolchain-circle):

1. **An object is YAML with plain-language keys.** A meal advertises "eat me", guarded by "only if
   hungry and it's still warm", scored "more for a foodie", with an effect "fills hunger, leaves
   a memory if someone cooked it for you". The format is MOOLLM's
   [GAME-PIECES](https://github.com/SimHacker/moollm/blob/main/designs/GAME-PIECES.md).
2. **The adventure compiler** ([ADVENTURE-COMPILER.md](../../skills/adventure/ADVENTURE-COMPILER.md))
   has the LLM write a `_js` sibling for each key: `guard_js`, `score_if_js`, `effect_js`. Patterns
   that keep recurring graduate into standard keys with parameters and need no generated code.
3. **The Korz module assembles the slots into a sea.** Each advertisement is a slot: the action is
   the selector, the guard is the guard, the effect is the body
   ([the mapping](korz-prime/examples/sims-advertisements.md#the-auction)).
4. **The Korz compiler turns the sea into JavaScript functions,** one call site per handler, built
   with `new Function` and named for the profiler, as the cabinet emulators already do for the PDP-7
   and the 6502
   ([KORZ-DISPATCH.md, step 3](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-DISPATCH.md#step-3-the-compiler)).
   The JavaScript engine's JIT does the rest. Plugging in a new object invalidates the blocks that
   depend on it, and they recompile.

The LLM runs while the object is authored, not while the game is played. Anything the compiler
can't make procedural stays as prose for an LLM to read if one is present, and is ignored if not.

## Running inside a Unity game

The compiled code has to see the game: a guard reads a Goodie's needs, an effect starts an
animation. That takes two layers, one that exposes the Unity app's objects, components and data
structures to JavaScript, and a JavaScript engine to run the Korz-compiled code. The exposed host
objects enter the sea under their own dimensions, the plug-in-object trick from
[case-zork.md](case-zork.md#the-toolchain-circle).

**Exposure: [bridge](https://github.com/SimHacker/bridge).** Don's JSON Unity bridge, the current
form of [UnityJS](https://github.com/SimHacker/UnityJS) (Pantomime, Jaunt VR), is completely data
driven by C# reflection and JSON.Net converters. Its path expressions reach almost anything in a
running app: C# properties and private fields, the transform tree, the components on a transform,
arrays, lists and dictionaries, global names, and methods with parameters. A `Query` reads many
values in one message, an `Update` writes them or calls methods, and an interest subscribes to an
event with a query template saying which values to send back with it. The protocol batches events to
keep round trips and messages small. Transports plug in: HTTP, Socket.IO, the browser's JavaScript
in WebGL builds, or a web view's engine elsewhere.

**Engine: in-process.** Dispatching every advertisement every tick is too chatty for a web view or
a socket. What's missing is one more transport, an engine embedded in the game, with the bridge's
path expressions as the way in:

- **[PuerTS](https://github.com/Tencent/puerts)** (Tencent) embeds V8, QuickJS or Node.js in Unity
  and reaches C# types by reflection, with generated wrappers for hot paths. V8 runs on Windows,
  Mac, Linux, Android and iOS. Goodies targets Mac and Windows, where V8's JIT gets the full
  benefit of the Korz compiler's monomorphic call sites.
- **[Jint](https://github.com/sebastienros/jint)** is a JavaScript interpreter written in C#. It
  exposes .NET objects directly and runs anywhere .NET does, with no JIT for the generated code.

A bridge path such as `targetTransform/component:Household/members` could compile once into a
direct accessor, so the Korz compiler's generated code reads the game's objects without
serialization, while the same paths still work over HTTP for tools, tests and the simulation lab.

**What `korz.ts` lacks.** The cabinet's sea is integer-only: `Dim` is a width. A life sim's
coordinates are people, objects and graded beliefs. Object dimensions (ordered by delegation) and
float dimensions (thresholds such as `isKnown ≥ 0.8`) are designed but not built
([objects, floats, and other orders](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-DISPATCH.md#objects-floats-and-other-orders)).
Life sims are the case that needs them.

## Crossing between games

A [Soul City](https://github.com/SimHacker/WillWrightShowForFood/tree/main/catalogs/soul-city)
bridge carries a character from one game to another. In Korz terms each game is a sea with its own
dimension set, and a soul is that character's coordinates plus the slots specific to them. Crossing
maps one dimension set onto the other. The Sims 1 has five personality traits and a zodiac sign;
Goodies has five traits from a longer list and a star sign; Tiny Life has its own. Dimensions that
map cleanly cross strictly. A dimension the far game lacks, such as a Goodies promise arriving in
The Sims 1, degrades to the soft tier: kept as prose and memory for whoever can read it, as Zork's
off-map moves degrade to improvisation.

The three games make a useful spread. The Sims 1 is SimAntics, read through
[VitaMoo](https://github.com/SimHacker/MicropolisCore/tree/main/packages/vitamoo). Tiny Life is C# on
MonoGame with a C# modding API. Goodies is C# in Unity. Their dimension sets differ, which is what a
bridge has to handle.

## Instance first

As with [Korzork](case-zork.md#instance-first-korzork), don't design the life-sim dimension set
from theory. Mine the corpora:

- **The Sims 1's objects.** Each carries its behavior trees and advertisements in its own file:
  twenty-six years of shipped behavior, and a modding community that has read them for as long.
- **[OpenTS2](https://github.com/LazyDuchess/OpenTS2),** LazyDuchess's open-source reimplementation
  of The Sims 2 in Unity, which reads The Sims 2's data. LazyDuchess also volunteers on Goodies.
- **Goodies and Tiny Life,** with their developers, if they want to. Goodies' simulation lab runs a
  household for weeks of game time with no graphics and logs every choice: a test oracle, the way
  forty-five years of Zork players are an oracle for Korzork.

Translate one system at a time and test it against the original. Start with jealousy: the
[Slap Conga](https://github.com/SimHacker/WillWrightShowForFood/blob/main/bits/gag-slap-conga/gag-slap-conga.yml)
is a reproducible behavior with a known shape in The Sims 1, and Goodies' witness rules predict how
it should change.

---

*Siblings: [case-zork.md](case-zork.md) (five frozen dimensions),
[case-cellular-automata.md](case-cellular-automata.md) (every guard decidable),
[case-mystery-and-art/](case-mystery-and-art/) (a genre is a dispatch configuration).*
