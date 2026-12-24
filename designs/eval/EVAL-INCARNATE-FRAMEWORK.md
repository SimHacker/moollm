# How skills work as programs

In moollm a skill is a directory of Markdown and YAML files. A language model reads the files and
does what they say. That makes the model act like an interpreter and the files act like the
program it runs. This page explains that idea and how the parts of a skill line up with the parts
of an ordinary program: interfaces, instances, state, inheritance and calls.

The page's filename comes from [`eval`](https://en.wikipedia.org/wiki/Eval), the function in
JavaScript, Python and Lisp that takes a string and runs it as code. Here the model plays the part
of `eval`. "Eval incarnate" is a pun on "evil incarnate". In this project a skill is called
*incarnate* when it exists as files on disk with its own state, rather than only as instructions
pasted into a prompt.

## Contents

- [What a skill is](#what-a-skill-is)
- [The parts of a program and the parts of a skill](#the-parts-of-a-program-and-the-parts-of-a-skill)
- [CARD.yml: the skill interface](#cardyml-the-skill-interface)
- [Instances and prototypes](#instances-and-prototypes)
- [Where state is kept](#where-state-is-kept)
- [Names that load context (K-lines)](#names-that-load-context-k-lines)
- [The same text as data, code and graphics](#the-same-text-as-data-code-and-graphics)
- [The Empathic Suite](#the-empathic-suite)
- [Many turns in one call](#many-turns-in-one-call)
- [The simulator effect](#the-simulator-effect)
- [Rooms and objects](#rooms-and-objects)
- [Simulating real people](#simulating-real-people)
- [Example: Palm](#example-palm)
- [Eight extensions over Anthropic skills](#eight-extensions-over-anthropic-skills)
- [Appendix A: Intellectual lineage](#appendix-a-intellectual-lineage)
- [Appendix B: References](#appendix-b-references)

## What a skill is

moollm skills build on Anthropic's [Agent Skills](https://docs.anthropic.com/en/docs/agents-and-tools/agent-skills/overview)
format, also published as an open standard at [agentskills.io](https://agentskills.io/): a directory with a
`SKILL.md` file whose YAML front matter names and describes the skill, and whose body tells the
model what to do. Any Anthropic skill works in moollm unchanged. moollm adds a few files:

```
skills/my-skill/
├── GLANCE.yml   # a few lines: what the skill is, when to use it
├── CARD.yml     # the interface: methods, tools needed, advertisements
├── SKILL.md     # the full instructions, with YAML front matter
└── README.md    # the page a person reads on GitHub
```

The files are ordered by size so the model can stop reading as soon as it knows enough. It reads
`GLANCE.yml` to decide whether the skill is relevant, `CARD.yml` to see what it can call, and
`SKILL.md` only when it is actually going to run the skill. [`skills/postel/`](../../skills/postel/)
is a small, complete example.

## The parts of a program and the parts of a skill

| In a program | In a moollm skill |
|---|---|
| Source code | `SKILL.md`, read and followed by the model |
| Function signatures | `methods:` in `CARD.yml` |
| Interpreter | The model |
| Creating an object | Copying a prototype directory ([below](#instances-and-prototypes)) |
| Variables and object state | YAML files such as `CHARACTER.yml` or `ROOM.yml` |
| Inheritance | Looking up a file in the parent directories |
| Calling a function by name | Mentioning the skill's name ([K-lines](#names-that-load-context-k-lines)) |
| Comments | Comments the model also reads and acts on ([YAML Jazz](#comment-intelligence)) |
| A loop that runs many steps | Many turns simulated in one response ([speed of light](#many-turns-in-one-call)) |

Not every skill uses every row. A skill that only sets a rule for the model's behavior, such as
[`no-ai-slop`](../../skills/no-ai-slop/), has an interface and nothing else. A character such as
[Palm](#example-palm) uses all of them.

## CARD.yml: the skill interface

`CARD.yml` is the machine-readable part of a skill: what methods it offers, what tools it needs,
what files an instance of it creates, and when it should be offered. A trimmed example:

```yaml
id: postel
name: "Postel's Law"
type: skill
tier: 0

tools:
  required: []

methods:
  INTERPRET:
    description: "Apply Postel's Law to input"
    parameters:
      input: "Messy/ambiguous input"
  CLEAN:
    description: "Apply Postel's Law to output"
    parameters:
      content: "What to emit"

state: {}
```

The name "card" comes from a description of PostScript by John Warnock, its co-creator, quoted in
Brian Reid's history of PostScript ([BRIAN-REID-POSTSCRIPT-HISTORY.md](../postscript/BRIAN-REID-POSTSCRIPT-HISTORY.md)):
"PostScript is a linguistic 'mother board', which has 'slots' for several 'cards'." In moollm the
model is the motherboard and skills are the cards plugged into it.

### Advertisements

In [The Sims](https://en.wikipedia.org/wiki/The_Sims), objects announce the actions they offer: a
bed offers SLEEP, a fridge offers GET-SNACK, and a Sim picks among the offers according to its
needs. moollm skills do the same in an `advertisements:` section, so the model can see what is on
offer and choose. An advertisement named `AMBIENT` means the skill applies all the time, without
being called; the anti-slop skills use this. See [`advertisement`](../../skills/advertisement/).

```yaml
advertisements:
  AMBIENT:
    score: 95
    scope: session
  MAKING-CLAIMS:
    score: 100
    score_if: "About to assert something"
```

### Cards for real people

A card can stand for a real person. Its policy section says what the model may and may not do
with that person: use their ideas, but never invent quotes or claim the person is present.

```yaml
hero_card:
  subject: "Alan Kay"
  type: real_person
  policies:
    impersonation: false     # never claim to be them
    tradition: true          # may draw on their published ideas
    quotation: verified_only # only quote what they actually said
```

See [Simulating real people](#simulating-real-people).

### Cards as activation records

When a method on a card is used for a task that spans several steps, the model writes a small file
recording the call: which card, which method, and the state so far. This works like a frame on a
[call stack](https://en.wikipedia.org/wiki/Call_stack), except that it is a file anyone can read
and edit.

```yaml
# design-room/architect-task-001.activation
card: architect.card
method: GENERATE-PROPOSAL
state:
  iteration: 3
  current_draft: proposal-v3.yml
  status: awaiting_vote
```

## Instances and prototypes

moollm uses prototypes instead of classes, as the programming language
[Self](https://en.wikipedia.org/wiki/Self_(programming_language)) does. To make a new adventure,
copy an existing one (`adventure/` to `adventure-4/`) and change what differs. To make a new
character, copy a character directory.

When the model looks for a file or a setting, it checks the current directory first and then each
parent directory in turn, and the first match wins. A room inherits whatever its parent directory
defines, and the copied instance inherits from its prototype. The rules are in the
[Delegation Object Protocol](../../skills/skill/delegation-object-protocol.md).

## Where state is kept

| Kind | What it holds | How it changes | Example |
|---|---|---|---|
| Working memory | What the model is thinking during one response | Lost at the end of the session | — |
| Logs | Transcripts and journals | Appended to, never edited | `LOG.md`, session files |
| State files | The current truth about a thing | Edited in place | `ROOM.yml`, `CHARACTER.yml` |

Everything except working memory is a plain file in git, so you can read it, edit it, diff it and
roll it back.

## Names that load context (K-lines)

[Marvin Minsky](https://en.wikipedia.org/wiki/Society_of_Mind) proposed the
[K-line](https://en.wikipedia.org/wiki/K-line_(artificial_intelligence)): a memory structure that
records which parts of the mind were active when you solved a problem, so that later activating it
puts you back in a similar state of mind.

moollm borrows the idea for names. Saying a skill's name (for example "use POSTEL here") brings
that skill's instructions and related ideas into the model's working context. Skill names and
protocol names are written in `UPPER-KEBAB-CASE` so they are easy to spot. Each skill's README
lists the other skills its name should bring to mind. See [`k-lines`](../../skills/k-lines/).

## The same text as data, code and graphics

Don Hopkins calls this the "Axis of Eval", in his article
[*HyperLook (nee HyperNeWS (nee GoodNeWS))*](https://donhopkins.medium.com/hyperlook-nee-hypernews-nee-goodnews-99f411e58ce4).
In [NeWS](https://en.wikipedia.org/wiki/NeWS) and HyperLook, PostScript was used for all three:
procedures were code, dictionaries were data, and the same language drew the screen.

moollm does the same with YAML and Markdown. A character file such as Palm's `CHARACTER.yml` is:

- data: structured fields the model can look up and change;
- code: comments and fields that tell the model how the character behaves;
- graphics: descriptions the model can turn into image prompts, Mermaid diagrams or HTML.

YAML and Markdown are the formats for things the model will read and edit. HTML, SVG and JSON are
for output that is shown or passed on, because they are harder to edit by hand and (in JSON's case)
cannot hold comments.

## The Empathic Suite

"Empathic" is this project's word for reading what was meant instead of demanding exact syntax.
The Empathic Suite is a group of skills built on that:

| Skill | What it does |
|---|---|
| [`postel`](../../skills/postel/) | Accept messy input, produce clean output, ask when it is truly ambiguous |
| [`yaml-jazz`](../../skills/yaml-jazz/) | Treat YAML comments as meaningful, not as noise |
| [`empathic-expressions`](../../skills/empathic-expressions/) | Turn a plain description into code in SQL, Python, Bash and so on |
| [`empathic-templates`](../../skills/empathic-templates/) | Fill a template by writing text that fits, not by pasting values |
| [`speed-of-light`](../../skills/speed-of-light/) | Do many steps inside one response |

### Postel's law

[Postel's law](https://en.wikipedia.org/wiki/Robustness_principle), from Jon Postel's TCP
specification: "Be conservative in what you send, be liberal in what you accept." The model accepts
misspellings, pseudocode and loose formats, and writes correct, tidy output. When a request has two
reasonable readings, it asks instead of guessing.

### Empathic expressions

| Input | Output |
|---|---|
| "get users who signed up last week" | `SELECT * FROM users WHERE created_at > NOW() - INTERVAL 7 DAY` |
| "sort by date newest first" | `sorted(items, key=lambda x: x.date, reverse=True)` |
| "find big old files and compress" | `find . -size +100M -mtime +30 -exec gzip {} \;` |

### Empathic templates

An ordinary template replaces `{{name}}` with a value. An empathic template can hold an
instruction, and the model writes text to fit:

```yaml
# Template
description: |
  {{describe_appearance_based_on_species_and_personality}}

# Context
species: "Golden Retriever mix"
personality: ["enthusiastic", "loyal", "goofy"]

# Result
description: |
  Biscuit is a fluffy, perpetually happy Golden Retriever mix with
  eyes that sparkle with boundless enthusiasm.
```

### Comment intelligence

The model tells two kinds of comment apart. Comments addressed to it, such as `# TEMPLATE:` or
`# INSTRUCTION:`, are followed and then left out of the output. Comments that explain the result
are kept.

## Many turns in one call

A common way to build multi-agent systems is to give each agent its own model call and pass text
between them. Every hand-off costs time and money, and each agent has to re-read and re-interpret
what the last one wrote.

The [`speed-of-light`](../../skills/speed-of-light/) skill does the opposite: one response from the
model plays all the characters for many turns, then writes the results to files once. Two runs in
the session log
[`marathon-session.md`](../../examples/adventure-4/characters/real-people/don-hopkins/sessions/marathon-session.md):

- [33 turns of an evening at the pub](../../examples/adventure-4/characters/real-people/don-hopkins/sessions/marathon-session.md#33-turns-of-pure-gezelligheid),
  with eight or more characters and a game of [Fluxx](https://en.wikipedia.org/wiki/Fluxx), including
  a tribute visit by its designers Andy and Kristin Looney (see [Simulating real people](#simulating-real-people)).
- [The Midnight Prowl](../../examples/adventure-4/characters/real-people/don-hopkins/sessions/marathon-session.md#the-midnight-prowl):
  ten cats moving through 13 rooms over 21 turns, each updating the room files it passed through.

## The simulator effect

Will Wright, who designed [SimCity](https://en.wikipedia.org/wiki/SimCity_(1989_video_game)) and
The Sims, noticed that players believe a simulation is much more detailed than it really is. The
game runs a few simple rules, and the player's imagination supplies the reasons and the backstory.
He talks about designing for this in a 1996 talk, written up in
[*Will Wright on Designing User Interfaces to Simulation Games*](https://donhopkins.medium.com/will-wright-on-designing-user-interfaces-to-simulation-games-1996-video-update-2023-da098a51ef91).
The Sims also draws its characters more simply than their surroundings, which makes it easier for
players to project onto them, an idea Scott McCloud calls masking in
[*Understanding Comics*](https://en.wikipedia.org/wiki/Understanding_Comics).

In moollm the model plays the part of the player's imagination. State files stay short, and the
model fills in the rest:

```yaml
character:
  name: "Stroopwafel"
  species: cat
  personality: grumpy
  # secretly has a soft heart
  # grooms Biscuit's scarred ear when no one's watching
```

From these few lines the model will write a gruff cat who looks after the dog in private. See the
[`simulator-effect`](../../skills/simulator-effect/) skill.

## Rooms and objects

An adventure is a directory tree. Each directory is a room, described by a `ROOM.yml`, and each
character or object is a YAML file. This follows the text worlds
[TinyMUD](https://en.wikipedia.org/wiki/TinyMUD) and [LambdaMOO](https://en.wikipedia.org/wiki/LambdaMOO),
where players built rooms and objects with commands. See the [`room`](../../skills/room/) and
[`adventure`](../../skills/adventure/) skills.

### Home vs location

A character's file never moves. Moving files makes git history hard to follow, so a character has a
home (the directory its file lives in) and a location (a field saying where it is now). Moving a
character changes one field:

```yaml
# examples/adventure-4/characters/animals/monkey-palm/CHARACTER.yml
location:
  current: "pub/stage/palm-nook/"
  home: "characters/animals/monkey-palm/"
```

### Boundaries

A room's `boundary:` says who can enter and what can happen across it. A bar counter lets
customers order and talk across it while only staff and animals go behind it; the cat cave is
closed to everyone but the cats and one dog. See [`pub/bar/ROOM.yml`](../../examples/adventure-4/pub/bar/ROOM.yml)
and [`pub/bar/cat-cave/ROOM.yml`](../../examples/adventure-4/pub/bar/cat-cave/ROOM.yml).

Rooms can also be portable. A vehicle such as a magic carpet is a room that can hold objects and
characters, move through exits, and be picked up and carried with everything inside it.

## Simulating real people

Adventures sometimes include real people, as guests or as advisers. The
[`representation-ethics`](../../skills/representation-ethics/) skill sets the rules: the model may
draw on a person's published ideas, and may play them in a performance that is clearly marked as
imagined, but must never claim they took part, never present invented words as theirs, and never
pretend to be them.

### The tribute protocol

A scene with a real person has three parts:

1. Before: say that what follows is imagined ("Let's imagine the creators of Fluxx walked in...").
2. During: mark the scene as a tribute performance.
3. After: say again that it was a simulation.

Facts about the person that appear in the scene should be checked and linked. The pub's
[guest book](../../examples/adventure-4/pub/guestbook/) records each imagined visit this way.

### Ethical framing inheritance

Because settings are looked up through parent directories, ethical rules can be set once for a
whole part of the tree. The stage sets its framing in
[`pub/stage/ROOM.yml`](../../examples/adventure-4/pub/stage/ROOM.yml):

```yaml
framing:
  mode: [performance, theatrical, fictional]
```

Everything in the stage directory and below it inherits that framing, so each scene there does not
have to restate it.

## Example: Palm

Palm is a character in [`examples/adventure-4`](../../examples/adventure-4/) who began as a joke:
a wish, made on a [monkey's paw](https://en.wikipedia.org/wiki/The_Monkey%27s_Paw), for "the rest
of the monkey". The [`incarnation`](../../skills/incarnation/) skill was then used to create a full
character, with Palm choosing their own name, body, traits and relationships. Palm uses they/them
pronouns.

Palm shows most of the mechanisms on this page:

| Mechanism | In Palm's files |
|---|---|
| Prototype | Copied from the character prototype |
| Interface | [`CARD.yml`](../../examples/adventure-4/characters/animals/monkey-palm/CARD.yml) advertises PALM-OFFER, PHILOSOPHIZE, WRITE-STORY, WISH-READ and NAP |
| State | [`CHARACTER.yml`](../../examples/adventure-4/characters/animals/monkey-palm/CHARACTER.yml) |
| Log | [`JOURNAL.md`](../../examples/adventure-4/characters/animals/monkey-palm/JOURNAL.md) and the marathon session |
| Home vs location | Home `characters/animals/monkey-palm/`, current location `pub/stage/palm-nook/` |
| Inherited framing | Lives on the stage, so inherits its performance framing |
| Data, code, graphics | `CHARACTER.yml` holds traits, behavior notes and appearance; `IMAGE-PROMPTS.yml` turns them into pictures |

The skill came after the session: the steps that worked when Palm was created were written down
as the `incarnation` skill. The project calls this [play-learn-lift](../../skills/play-learn-lift/):
try something, notice what worked, and turn it into a reusable skill.

## Eight extensions over Anthropic skills

| Extension | What it adds | Anthropic skills without it |
|---|---|---|
| Instances | Skills as prototypes you copy | A skill is used as is |
| State | Logs and state files that last between sessions | No state of their own |
| K-lines | A skill's name brings related context with it | Chosen by description or by explicit call |
| Empathic templates | Templates the model fills by writing | — |
| Speed of light | Many turns in one response | Orchestration outside the model |
| `CARD.yml` | A machine-readable interface with advertisements | `SKILL.md` front matter only |
| Inherited framing | Rules set once for a directory and below | Set per skill |
| Ambient skills | Skills that apply all the time | Loaded when relevant |

A moollm skill can be turned back into a plain Anthropic skill by dropping the extra files.

---

# Appendix A: Intellectual lineage

Earlier systems that moollm borrows from, and what it takes from each.

### 1. Sketchpad (Ivan Sutherland, 1962)

[Sketchpad](https://en.wikipedia.org/wiki/Sketchpad), Sutherland's MIT thesis, let you draw and
edit shapes directly on a screen, with constraints between them. moollm takes the idea of several
views of one thing: the same character can be read as YAML, prose or a diagram.

### 2. NLS/Augment (Douglas Engelbart, SRI, 1968)

Engelbart's 1968 demonstration ([The Mother of All Demos](https://en.wikipedia.org/wiki/The_Mother_of_All_Demos))
showed the mouse, hypertext and shared editing, and his goal of using computers to augment human
intellect. moollm takes hypertext links between files, and the habit of using the system to improve
itself.

### 3. Smalltalk (Alan Kay, Xerox PARC, 1970s)

[Smalltalk](https://en.wikipedia.org/wiki/Smalltalk) is built from objects that send each other
messages and can be changed while the system runs. moollm treats directories as objects and lets you
edit the world while it is in use.

In an [answer on Quora](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/alan-kay/media/quora-recaps/browsers-documents-news-hypercard-hyperlook.md),
reformatted by Don Hopkins as
[*Alan Kay on "Should web browsers have stuck to being document viewers?"*](https://donhopkins.medium.com/alan-kay-on-should-web-browsers-have-stuck-to-being-document-viewers-and-a-discussion-of-news-5cb92c7b3445),
Kay tells how a laser printer at PARC was first sent a data structure, which broke as new needs came
up, and then a program, which worked: "'sending a program, not a data structure' is a very big
idea." moollm sends the model a skill to follow, not just data.

### 4. K-lines & Society of Mind (Marvin Minsky, MIT, 1980)

Minsky's [K-lines](https://en.wikipedia.org/wiki/K-line_(artificial_intelligence)) and his later book
[*The Society of Mind*](https://en.wikipedia.org/wiki/Society_of_Mind) describe the mind as many
small agents, with K-lines reactivating the agents that were useful before. moollm uses skill names
as K-lines ([above](#names-that-load-context-k-lines)) and uses several characters with different
views to argue a question out. See [`society-of-mind`](../../skills/society-of-mind/).

### 5. Constructionism (Seymour Papert, 1980)

Papert's [constructionism](https://en.wikipedia.org/wiki/Constructionism_(learning_theory)) holds
that people learn best by building things they can inspect, as children did with turtle graphics in
[Logo](https://en.wikipedia.org/wiki/Logo_(programming_language)). moollm's play-learn-lift method
comes from this. See [`constructionism`](../../skills/constructionism/).

### 6. PostScript & The Linguistic Motherboard (John Warnock, Owen Densmore, 1984)

[PostScript](https://en.wikipedia.org/wiki/PostScript) is a full programming language used to
describe pages. Warnock described it as a "linguistic 'mother board'" with slots for "cards"; the
quote reached Don Hopkins through Owen Densmore. It is the source of the name `CARD.yml`. See
[LINGUISTIC-MOTHERBOARD.md](../postscript/LINGUISTIC-MOTHERBOARD.md) and
[BRIAN-REID-POSTSCRIPT-HISTORY.md](../postscript/BRIAN-REID-POSTSCRIPT-HISTORY.md).

### 7. NeWS (James Gosling, Sun, 1986)

[NeWS](https://en.wikipedia.org/wiki/NeWS) was a window system in which client programs sent
PostScript code to the display server to run, instead of sending drawing commands. moollm does the
same with skills sent to the model.

### 8. Habitat (Chip Morningstar & Randy Farmer, Lucasfilm, 1986)

[Habitat](https://en.wikipedia.org/wiki/Habitat_(video_game)) was an early graphical online world
for the Commodore 64. Its designers' paper,
["The Lessons of Lucasfilm's Habitat"](https://web.stanford.edu/class/history34q/readings/Virtual_Worlds/LucasfilmHabitat.html),
argues that such a world is defined "more by the interactions among the actors within it than by the
technology with which it is implemented", and that its designers cannot control it from the top.
moollm takes its room and object model and its attention to what users do.

### 9. Self (David Ungar & Randy Smith, Sun/Stanford, 1987)

[Self](https://en.wikipedia.org/wiki/Self_(programming_language)) has no classes. You make a new
object by copying an existing one, and an object passes any message it does not handle to its
parent. moollm's prototypes and directory lookup work the same way
([above](#instances-and-prototypes)).

### 10. HyperCard (Bill Atkinson, Apple, 1987)

[HyperCard](https://en.wikipedia.org/wiki/HyperCard) let ordinary users build programs out of cards
and stacks, using the same tools they used to read them. In the Quora answer cited above, Alan Kay
says Dan Winkler and Bill Atkinson "achieved the first overall system in which end-users 'could see
their own faces'". moollm aims for the same: anyone who can read a skill can edit one.

### 11. TinyMUD & LambdaMOO (Jim Aspnes, Pavel Curtis, 1989-1990)

[TinyMUD](https://en.wikipedia.org/wiki/TinyMUD) and [LambdaMOO](https://en.wikipedia.org/wiki/LambdaMOO)
were text worlds that players extended from inside, with commands such as `@dig` to make a room and
`@describe` to describe it. LambdaMOO added a programming language for giving objects behavior.

| MUD/MOO | moollm |
|---|---|
| `@dig` a room | Create a directory with a `ROOM.yml` |
| `@open` an exit | Add an entry under `exits:` |
| `@describe` | Edit the `description:` field |
| `@create` an object | Create a YAML file |
| `@lock` | Add `access:` rules |
| Verbs on objects | Methods in `CARD.yml` |
| Objects inheriting from parents | Directory lookup |

### 12. HyperLook (Arthur van Hoff, Turing Institute, 1989-1992)

HyperLook was a HyperCard-like system for NeWS, written in PostScript, in which messages passed from
object to card to background to stack to the client program. Don Hopkins wrote SimCity's interface
for it. moollm's lookup chain (object, room, parent rooms, skill, prototype) follows the same
pattern. See
[*HyperLook (nee HyperNeWS (nee GoodNeWS))*](https://donhopkins.medium.com/hyperlook-nee-hypernews-nee-goodnews-99f411e58ce4).

### 13. SimCity & The Sims (Will Wright, Maxis, 1989-2000)

From [SimCity](https://en.wikipedia.org/wiki/SimCity_(1989_video_game)) and
[The Sims](https://en.wikipedia.org/wiki/The_Sims), moollm takes the
[simulator effect](#the-simulator-effect), needs that drive what characters do
([`needs`](../../skills/needs/)), and objects that advertise actions
([`action-queue`](../../skills/action-queue/)). See also [sims-design-index.md](../sims/sims-design-index.md).

### 14. Game Neverending & Glitch (Stewart Butterfield, 2002-2012)

[Game Neverending](https://en.wikipedia.org/wiki/Game_Neverending) and
[Glitch](https://en.wikipedia.org/wiki/Glitch_(video_game)) were online games about playing together
rather than fighting. Flickr grew out of the first and Slack out of the second. moollm takes the
view that shared worlds are mainly about the people in them.

# Appendix B: References

### In this repository

- [MOOLLM-MANIFESTO.md](../MOOLLM-MANIFESTO.md): the project's aims
- [GLOSSARY.md](../GLOSSARY.md): definitions of the project's terms
- [LINGUISTIC-MOTHERBOARD.md](../postscript/LINGUISTIC-MOTHERBOARD.md): the line from PostScript through NeWS and HyperLook to moollm
- [BRIAN-REID-POSTSCRIPT-HISTORY.md](../postscript/BRIAN-REID-POSTSCRIPT-HISTORY.md): Brian Reid's 1985 history of PostScript
- [sims-design-index.md](../sims/sims-design-index.md): index of design notes on The Sims
- [eval/README.md](./README.md): game designs built on these ideas

### Skills mentioned on this page

| Skill | What it does |
|---|---|
| [`skill`](../../skills/skill/) | How to write a skill |
| [`card`](../../skills/card/) | The `CARD.yml` format |
| [`advertisement`](../../skills/advertisement/) | Advertisements and ambient skills |
| [`prototype`](../../skills/prototype/) | Copying prototypes to make instances |
| [`k-lines`](../../skills/k-lines/) | Names that bring context with them |
| [`postel`](../../skills/postel/) | Loose input, clean output |
| [`yaml-jazz`](../../skills/yaml-jazz/) | Comments the model reads |
| [`empathic-expressions`](../../skills/empathic-expressions/) | Plain descriptions to code |
| [`empathic-templates`](../../skills/empathic-templates/) | Templates filled by writing |
| [`speed-of-light`](../../skills/speed-of-light/) | Many turns in one response |
| [`simulator-effect`](../../skills/simulator-effect/) | Short state, detail supplied by the model |
| [`room`](../../skills/room/), [`adventure`](../../skills/adventure/) | Directories as rooms |
| [`representation-ethics`](../../skills/representation-ethics/) | Rules for portraying real people |
| [`incarnation`](../../skills/incarnation/) | Creating a full character |
| [`play-learn-lift`](../../skills/play-learn-lift/) | Turning what worked into a skill |

### Examples

- [`marathon-session.md`](../../examples/adventure-4/characters/real-people/don-hopkins/sessions/marathon-session.md): a long session log in `adventure-4`
- [`characters/animals/monkey-palm/`](../../examples/adventure-4/characters/animals/monkey-palm/): Palm's files
- [`pub/guestbook/`](../../examples/adventure-4/pub/guestbook/): the guest book of imagined visits

### Articles by Don Hopkins

- [HyperLook (nee HyperNeWS (nee GoodNeWS))](https://donhopkins.medium.com/hyperlook-nee-hypernews-nee-goodnews-99f411e58ce4): HyperLook, NeWS and the Axis of Eval
- [Alan Kay on "Should web browsers have stuck to being document viewers?"](https://donhopkins.medium.com/alan-kay-on-should-web-browsers-have-stuck-to-being-document-viewers-and-a-discussion-of-news-5cb92c7b3445): Kay on NeWS, HyperCard and sending programs
- [Will Wright on Designing User Interfaces to Simulation Games](https://donhopkins.medium.com/will-wright-on-designing-user-interfaces-to-simulation-games-1996-video-update-2023-da098a51ef91): Wright's 1996 talk
- [Open Sourcing SimCity](https://donhopkins.medium.com/open-sourcing-simcity-58470a27063e)
- [Micropolis: Constructionist Educational Open Source SimCity](https://donhopkins.medium.com/micropolis-constructionist-educational-open-source-simcity-79dce12e9e98)
- [Constraints and Prototypes in Garnet and Laszlo](https://donhopkins.medium.com/constraints-and-prototypes-in-garnet-and-laszlo-84533c49c548)

### Books and papers

- Minsky, M. (1986). *The Society of Mind*. Simon & Schuster.
- Ungar, D. & Smith, R. (1987). "Self: The Power of Simplicity". OOPSLA.
- Morningstar, C. & Farmer, F. R. (1991). "The Lessons of Lucasfilm's Habitat". In *Cyberspace: First Steps*.
