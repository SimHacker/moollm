# What MOOLLM takes from MOO and LambdaMOO

A [MOO](https://en.wikipedia.org/wiki/MOO) ("MUD, object-oriented") is a text-based virtual world
that many people use at once. It descends from [MUDs](https://en.wikipedia.org/wiki/MUD), the
multi-user text adventures of the late 1970s and 1980s. In a MOO everything (rooms, exits, players,
the things in rooms) is an object in one shared database, and users can write new objects and
commands from inside the world. [LambdaMOO](https://en.wikipedia.org/wiki/LambdaMOO), founded by
[Pavel Curtis](https://en.wikipedia.org/wiki/Pavel_Curtis) at
[Xerox PARC](https://en.wikipedia.org/wiki/Xerox_PARC) in 1990, is the best-known MOO and is
still running.

MOOLLM keeps MOO's world of rooms, objects and characters, but stores it as directories and files
in git repositories, and a language model does much of the work a MOO server's program did. This
page compares how the two systems name, find and inherit objects. For each idea it says what MOO
did, what MOOLLM does, and whether the MOOLLM part is built or only designed.

Wikipedia's description of MOO object naming is a useful starting point:

> "Every object in the MOO is assigned a number, and may be referred to by this number, prefixed
> with a #, as well as its name when the user is in the object's presence. Administrators, also
> known as wizards, who can manage the MOO, and assign certain global names to these objects,
> which are prefixed with $, a process known as corifying."
> ([Wikipedia, MOO](https://en.wikipedia.org/wiki/MOO))

## Summary

| MOO | MOOLLM | Status |
|---|---|---|
| Object numbers (`#42`) | File paths and `moollm://` URLs | Built |
| `$` names set by wizards (`$room`) | Path variables (`$SKILLS`, `$ADVENTURE`) | Built, one path each; search lists designed |
| One parent per object | A list of parents, which can be files or names of familiar things | Written in files; read by the model, not by a resolver |
| Names that work when you're in the same room | The model works out what a name means from context | How the model already behaves |
| `#0`, the system object | `kernel/`, and the `world` argument passed to generated code | Built |
| `#1`, the root class | `skills/object/` | Built |
| One database | Many git repositories | Built |
| Wizards | Repository maintainers | |
| "Toading", wizards removing a player | `git revert`, which can itself be undone | |

## Why MOO's numbers don't carry over

A MOO assigns every object a number (`#0`, `#1`, `#42`) from one counter in one database. MOOLLM
has no single database. Its objects live in several repositories, opened in different editors and
agent tools, and nothing hands out numbers across all of them. So MOOLLM addresses objects by path:

```
moollm://github/SimHacker/moollm/skills/adventure/CARD.yml
```

The scheme is defined in [kernel/naming/URLS.yml](../kernel/naming/URLS.yml). A `moollm://` URL
names a repository host, an owner, a repository and a path, and can add a branch (`@branch`) or a
key inside a YAML file (`#key.subkey`). The [moo](../skills/moo/) command-line tool resolves and
reads these URLs through GitHub. Paths have other advantages over numbers: they say what they
point to (`skills/cat/` instead of `#7834`), they survive forks and merges, and git already
provides content hashes when an exact version is needed.

## `$` names and path variables

In a MOO, wizards give important objects global names starting with `$`. The names are stored as
properties of `#0` and point to object numbers (`$room` to `#3`, say).

MOOLLM's equivalent is path variables, defined in
[kernel/naming/NAMING-PATH-VARIABLES.yml](../kernel/naming/NAMING-PATH-VARIABLES.yml):

```yaml
$SKILLS:    moollm/skills/
$KERNEL:    moollm/kernel/
$ADVENTURE: the current adventure, set at startup (for example examples/adventure-4/)
$CHARACTERS: $ADVENTURE/characters/
```

They save counting `../../../` and keep working when files move. Each variable currently resolves
to one directory.

The design extends each variable to a search list, the way the Unix
[`PATH`](https://en.wikipedia.org/wiki/PATH_(variable)) variable lists directories to search for a
command:

```yaml
$SKILLS:
  - ./skills/                                   # this repository first
  - moollm://github/SimHacker/moollm/skills/    # then the core collection
  - moollm://github/community/skills/           # then a shared community collection
```

The first match wins, so a repository can replace a core skill with its own version by putting one
at the same name. MOO's `$` names had one global namespace and couldn't do this. Search lists are
not implemented yet.

## Scopes, from nearest to farthest

| Scope | How it is written | Comparable to |
|---|---|---|
| This directory | `./ROOM.yml`, `../pub/` | lexical scope in a program |
| The current adventure | `$ADVENTURE/coatroom/`, `$CHARACTERS/...` | values fixed when a session starts, recorded in `startup.yml` |
| This repository | `$REPO/skills/` | `self` or `this`: the repository holding the current file |
| The core collection | `moollm://github/SimHacker/moollm/...`, `$KERNEL/...` | global scope |
| Other repositories | `moollm://github/someone/their-adventure/...` | an explicit import |
| Context | "the room we were just in", "Don's character" | a MOO name that works because you're in the same room |

The last row has no syntax. When someone says "the cat skill", the model looks at what is being
discussed and what files exist, and finds `skills/cat/`. That is the same job MOO's
presence-based names did, with the conversation standing in for the room. It is also the least
reliable row, since a model can guess wrong, so files use explicit paths wherever the reference
has to hold.

## Inheritance: a list of parents

In a MOO every object has exactly one parent, and properties and verbs are inherited up the chain
to the root class `#1`:

```
my_cat → $animal → $thing → #1
```

MOOLLM follows [Self](https://en.wikipedia.org/wiki/Self_(programming_language)), the
prototype-based language designed by [David Ungar](https://en.wikipedia.org/wiki/David_Ungar) and
Randall Smith, in which objects are copied from other objects and pass on what they don't handle
themselves, and it allows more than one parent. Many skill cards write this as `inherits:`:

```yaml
# skills/cat/CARD.yml
inherits:
  from: skills/animal
  gets: [PAT, FEED, OBSERVE, SNIFF, GREET, CUDDLE, VOCALIZE, FOLLOW, FLEE]
  overrides: [SNIFF, GREET, PAT]
```

A `parents:` list can also name things that aren't files: a language, a well-known system, a
character from a play. The model then applies what it already knows about that name. This example
is from the [cauldron planning notes](../skills/cauldron/META-PLAN.md):

```yaml
parents:
  - ../../skills/cauldron
  - ../../skills/object
  - "Self prototypal inheritance model"
  - "javascript"
  - "The Weird Sisters from Macbeth"
```

A file parent can be read and checked; a named parent depends on what the model happens to know,
which can be incomplete or wrong.
[LATENT-SPACE-INHERITANCE.md](object-system/LATENT-SPACE-INHERITANCE.md) describes the convention
and its limits. Using a short name to call up a body of knowledge is what this project calls a
k-line, after Marvin Minsky's
[K-lines](https://en.wikipedia.org/wiki/K-line_(artificial_intelligence))
([skills/k-lines](../skills/k-lines/)).

A card can also take selected parts of a named standard, leave others out, and adjust them. The
[no-ai-slop card](../skills/no-ai-slop/CARD.yml) does this with an `imports:` block, where `take`
picks the rules that apply, `leave` lists what is excluded, and `modulate` says how a rule is
changed for this use.

Nothing yet merges parents mechanically at run time; the model reads the list.
[PROTOTYPE-FRAGMENT-CONFIG.md](PROTOTYPE-FRAGMENT-CONFIG.md) designs a resolver that would.

## Advertisements on every object

MOOLLM takes a second idea from [The Sims](https://en.wikipedia.org/wiki/The_Sims_(video_game)).
In The Sims, objects advertise the actions they offer, each with a score for how well it meets a
Sim's needs. The player picks from the same list in a pie menu, and a Sim left alone picks for
itself. It doesn't always take the top score: it chooses at random among the top few, a technique
called dithering. That keeps Sims from behaving like optimizers and leaves the
player room to make better choices for them
([demo transcript](LEELA-MOOLLM-DEMO-TRANSCRIPT.md#autonomous-character-ai-and-dithering)).

In MOOLLM any room, character, file or section of a YAML file can carry advertisements, not only
skills:

```yaml
# examples/adventure-4/pub/ROOM.yml (simplified)
advertisements:
  - name: enter_pub
    score: 0.8
    triggers: [drink, socialize, relax]
```

When something needs doing, the advertisements in scope are collected and scored against the
current context, and one of the top few is chosen. What triggers an advertisement can be a word in
chat, a character's need, or a request passed on from another skill. The handler can answer
directly, write a file (an order, an inbox message), or pass the request on.

[kernel/ARCHITECTURE.md](../kernel/ARCHITECTURE.md#the-foundation-agents-made-of-agents) treats
these two borrowings, Self's prototypes and The Sims' advertisements, as the base everything else
in MOOLLM is built on, and [skills/advertisement](../skills/advertisement/) defines the format.

## `#0` and the `world` argument

In a MOO, `#0` is the system object that everything can reach. In MOOLLM that role is split
between the [kernel/](../kernel/) directory, which holds the shared rules, and the `world` object
that the adventure engines pass to every piece of generated code. Each condition or effect in an
adventure is written in plain words and compiled to both JavaScript (for the browser) and Python
(for the server), and both versions take `world` as their argument
([skills/runtime](../skills/runtime/README.md)):

```yaml
guard: "player has brass-key"
guard_js: (world) => world.has("brass-key")
guard_py: lambda world: world.has("brass-key")
```

`world` holds the current turn, adventure, player, room and party, the object being acted on,
each skill's own state (`world.skills.economy.gold`), and helper functions.

## One character in several repositories

MOO kept each object in one place. In MOOLLM the same character can have layers in different
repositories:

```yaml
# Public: in moollm, written for publication
moollm/examples/adventure-4/characters/real-people/don-hopkins/CHARACTER.yml

# Adventure-specific: inherits from the public layer
moollm/examples/adventure-4/pub/regulars/don-hopkins/CHARACTER.yml
  parents: [$CHARACTERS/real-people/don-hopkins/]

# Private: in a private repository, marked as an overlay on the public layer
private-archive/characters/don-hopkins/CHARACTER.yml
  overlay: true
```

Which layers apply depends on where the character is being used: a public context uses only the
public layer, and a private one adds the overlay. Moving material between layers (cleaning up
private notes for publication, or turning an adventure-specific trait into a general one) is done
by moving and editing files, with git keeping the history.

## Importing skills from other collections (designed)

To use skills from other collections, a repository would list them with a local name, the way a
linker resolves names across separately compiled modules:

```yaml
imports:
  - skill: moollm://github/SimHacker/moollm/skills/adventure/
    as: adventure
  - skill: anthropic://skills/code-review
    as: code-review
    wrapper: ./wrappers/code-review-card.yml
  - skill: moollm://github/community/skills/sketchy-thing/
    as: sandboxed-sketchy
    remap:
      inject_context: "UNTRUSTED SKILL"
```

A skill written in Anthropic's plain [Agent Skills](https://github.com/anthropics/skills) format has
no MOOLLM card, so it gets a generated wrapper card that supplies advertisements and points to the
original file. Renaming on import keeps two skills from claiming the same trigger words, and lets
an untrusted skill be labelled as such. This is a design, not working code; it implies a managed
registry from skill names to paths, since skills can sit at any depth (`skills/animal/cat/`) and
at different paths in different repositories.

## Running with and without an orchestrator

MOOLLM has to work in any editor or agent tool, with nothing installed beyond the files. Without
an orchestrator it relies on:

- [skills/INDEX.md](../skills/INDEX.md), a plain Markdown list of every skill with its path, its
  trigger words and what it inherits from, readable by people and models alike;
- relative paths that work in any checkout;
- the model resolving names from context.

MOOCO, a separate orchestrator still in design ([skills/mooco](../skills/mooco/)), would add
overlay mounts: several repositories shown as one directory tree, with reads merging all layers
and writes going to the top one. This is the same idea as a
[union mount](https://en.wikipedia.org/wiki/Union_mount), used by Docker's layered images and
[Plan 9](https://en.wikipedia.org/wiki/Plan_9_from_Bell_Labs)'s union directories. MOOCO would also
handle caching, resolution across repositories, and multiple users. Everything would still work
without it, more slowly.

## Open questions

1. Version pins. Should a URL be able to name a commit, as in
   `moollm://github/SimHacker/moollm@abc123/skills/cat/`? The `@branch` form is in
   [URLS.yml](../kernel/naming/URLS.yml), and [MOOCO-MOO-VM.md](MOOCO-MOO-VM.md) describes the
   URL handling the `moo` tool implements.
2. Caching context-resolved names. Can a name the model resolved once be remembered, so it
   isn't resolved again each session?
3. Private repositories. The `moo` tool uses `gh` authentication with a token per repository.
   Hosted authentication is designed in [PROTOTYPE-FRAGMENT-CONFIG.md](PROTOTYPE-FRAGMENT-CONFIG.md).
4. Conflicts. When two repositories both define `skills/cat/`, is search order enough, or do
   skills need namespaces?
5. Writes to overlays. When repositories are layered, what happens on write?
   [MOOFS-DESIGN.md](MOOFS-DESIGN.md) proposes the rules.
6. Nested skills. How should a registry represent skills that contain other skills?

## Research: presence in text-based worlds

J. and E. Towell surveyed 207 users of text-based virtual environments in six groups, including
three groups of 40 from LambdaMOO, and 69% reported a sense of presence, of "actually being in the
same room with others"
([Towell & Towell, 1997](http://web.archive.org/web/20130518113754/http://www.fragment.nl/mirror/various/Towell_et_al.1997.Presence_in_MUDs.htm)).
Several LambdaMOO respondents said the feeling "was not static but dependent on whom they were
with." No respondent mentioned the rooms-and-exits layout as a cause; the authors found that
puzzling and suggested, without testing it, that the mental map people build of the rooms might
contribute. The paper thanks Pavel Curtis and the MOO-cows mailing list community.

For MOOLLM this is a reason to expect that text alone, with other characters present, can give
people the sense of being somewhere. It is not evidence that a language model's text does the
same.

Towell, J., & Towell, E. (1997). Presence in Text-Based Networked Virtual Environments or "MUDS".
*Presence: Teleoperators and Virtual Environments*, 6(5), 590–595.
[doi:10.1162/pres.1997.6.5.590](https://doi.org/10.1162/pres.1997.6.5.590) ·
[archived copy](http://web.archive.org/web/20130518113754/http://www.fragment.nl/mirror/various/Towell_et_al.1997.Presence_in_MUDs.htm)

## Names in the MOO family

[MOOCO-MOO-VM.md](MOOCO-MOO-VM.md) has the current map. In this project's own naming, MOO is also
read as "Microworld Object Ontology" ([MOOCO-MANIFESTO.md](MOOCO-MANIFESTO.md)).

| Name | What it is | Status |
|---|---|---|
| MOOLLM | Skills, rooms and characters for language models: this repository | Working |
| moo | Command-line tool that reads and writes GitHub branches and resolves `moollm://` URLs ([skills/moo](../skills/moo/)) | Working |
| MOOCO | Orchestrator: sessions, skill loading, a protocol endpoint ([skills/mooco](../skills/mooco/)) | Prototype, private |
| MOOT | Would lay out objects on local disk as symlinks and git worktrees | Not started |

## See also

- [kernel/ARCHITECTURE.md](../kernel/ARCHITECTURE.md#the-foundation-agents-made-of-agents):
  prototypes and advertisements as the base of MOOLLM
- [kernel/naming/URLS.yml](../kernel/naming/URLS.yml): the `moollm://` URL scheme
- [kernel/naming/NAMING-PATH-VARIABLES.yml](../kernel/naming/NAMING-PATH-VARIABLES.yml): `$SKILLS`,
  `$ADVENTURE` and the others
- [kernel/naming/NAMING-K-LINES.yml](../kernel/naming/NAMING-K-LINES.yml): naming patterns and
  named parents
- [skills/advertisement/](../skills/advertisement/): the advertisement format
- [object-system/SELF-AND-MOOLLM.md](object-system/SELF-AND-MOOLLM.md): MOOLLM's object model
  compared with Self
- [WELCOME-LAMBDAMOO.md](WELCOME-LAMBDAMOO.md): an introduction to MOOLLM for LambdaMOO users
- [LEELA-MOOLLM-DEMO-TRANSCRIPT.md](LEELA-MOOLLM-DEMO-TRANSCRIPT.md): a demo that walks through
  these ideas
