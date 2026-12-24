# 🛠️ Skill: how skills work

This skill describes how all MOOLLM skills are built and used. A skill is a folder of
Markdown and YAML files that tells the model how to do something. The model reads the files and
follows them.

## MOOLLM K-Lines

Related skills (a K-line is a name that brings related knowledge to mind; see [k-lines](../k-lines/)):

| K-Line | Why related |
|--------|-------------|
| [moollm/](../moollm/) | Skills are the main building block of MOOLLM |
| [prototype/](../prototype/) | Skills are copied and extended like prototypes in the Self language |
| [incarnation/](../incarnation/) | The full procedure for making a character, the most complete example of making an instance of a skill |
| [play-learn-lift/](../play-learn-lift/) | The "lift" step turns work done by hand into a skill |
| [sister-script/](../sister-script/) | Turning a documented procedure into a script |
| [sniffable-python/](../sniffable-python/) | Writing code so the model can understand it from the first 50 lines |
| [plain-text/](../plain-text/) | All state is kept in text files |
| [speed-of-light/](../speed-of-light/) | Running many characters for many turns in one model call |
| [constructionism/](../constructionism/) | Learning by building, after Seymour Papert |
| [empathic-templates/](../empathic-templates/) | Templates whose slots describe what should go in them |

**Links:**
- [Full specification](SKILL.md)
- [Interface card](CARD.yml): the methods the skill offers, in machine-readable form
- [Delegation protocol](delegation-object-protocol.md): how a skill inherits from another, as objects do in Self
- [Instantiation protocol](skill-instantiation-protocol.md): how a skill is used to make an instance with its own state

---

## Overview

A skill is a documented capability that can be:
- **Instantiated**: used to make a copy with its own state, as the adventure skill is used to make the adventure-4 world
- **Composed**: combined with other skills
- **Inherited**: copied and changed in places, as in the Self language
- **Lifted**: written up from work first done by hand

---

## What MOOLLM adds to Anthropic's skill format

| # | Addition | What it means | Example |
|---|------------|---------------|-------|
| 1 | **Instantiation** | A skill can make instances that keep their own state | adventure-4 is an instance of the adventure skill |
| 2 | **Multi-tier persistence** | State is kept at several levels, from the editor session to YAML files (see below) | Session logs and world state files |
| 3 | **K-lines** | Mentioning a name brings in everything connected to it | "Palm" brings in Palm's character file and history |
| 4 | **Empathic templates** | Template slots describe what to write, and the model writes it | Character descriptions |
| 5 | **Speed of light** | Many characters, many turns, one model call | A 33-turn game of Fluxx; a 21-turn cat prowl |
| 6 | **CARD.yml** | A machine-readable list of what the skill offers | Every skill has one |
| 7 | **Ethical framing** | Rules about how to portray people are set on a room and apply to everything in it | The pub's rules apply to everything in the pub |

---

## Required files

```
skills/
  my-skill/
    README.md         # For people (GitHub shows it)
    SKILL.md          # The full specification, with YAML front matter
    CARD.yml          # The interface
    *.tmpl            # Templates (optional)
```

Every skill has:
- **README.md**: an introduction for people, like this one
- **SKILL.md**: the full specification, with YAML front matter
- **CARD.yml**: the interface: methods, tools, state, and advertisements (short descriptions of what the skill offers)

New skills can start from [README.md.tmpl](README.md.tmpl) and [SKILL.md.tmpl](SKILL.md.tmpl).

---

## How a skill develops

```
Documentation → Procedure → Script → Tool
     ↑              ↑         ↑        ↑
   PLAY           LEARN     LIFT  SISTER-SCRIPT
```

**Play-Learn-Lift**: do the job by hand, notice the pattern, then write it up as a skill.

---

## Multi-tier persistence

| Tier | Where | How long it lasts |
|------|-------|----------|
| **Platform** | The editor's chat session | Until the session ends |
| **Narrative** | YAML blocks inside `LOG.md` files | Kept; rarely changed |
| **State** | `*.yml` files | Kept; read and changed |

**Patterns:**
- **Data islands**: YAML blocks embedded in a log, each addressed as `#object-id`
- **Promotion**: when a block needs editing, it is moved out into its own `.yml` file
- **Log inheritance**: a file can inherit from a block in a log, for example `inherits: LOG.md#birth-state`

---

## Reading the top of a file

A model can tell what a skill is from about the first 50 lines of its `SKILL.md`:

1. **Lines 1-15**: YAML front matter (name, tier, tools)
2. **Lines 16-25**: what the skill is for
3. **Lines 26-40**: a list of the skill's files

So the model can find the right skill without reading every file.

---

## Examples

| Session | Turns | Characters | What it tested |
|---------------|-------|--------|----------------|
| **Stoner Fluxx** ([write-up](../../designs/pr/PR-PALM-INCARNATION-SPEED-OF-LIGHT.md)) | 33 | 8+ | Keeping game state and rules consistent over a long game |
| **Cat prowl** | 21 | 10 | Many characters acting at the same time |
| **Palm's incarnation** ([write-up](../../designs/pr/PR-PALM-INCARNATION-SPEED-OF-LIGHT.md)) | 1 | 6+ | A committee of characters debating, then a character creating itself |
