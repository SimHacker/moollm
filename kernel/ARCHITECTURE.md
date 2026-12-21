# MOOLLM Kernel Architecture

MOOLLM treats the orchestrator (the program that runs the model and its tools) as the operating system, the LLM as the coherence engine (described [below](#the-coherence-engine)), and the repository as the microworld the characters and objects live in.

---

## Overview

This document explains the design of the MOOLLM kernel and the reasons for it. The kernel itself (`kernel/`) holds short operational files; this document explains why they work the way they do.

Current workflow: Don uses Copilot in VS Code. Start with the
[Copilot driver](drivers/copilot.yml). Cursor remains a supported host, but
its session database, rules files, and inspection tools are not Copilot
interfaces. Host capabilities must be checked in the current session.

See also:
- `README.md`: kernel quick reference (this directory)
- `drivers/README.md`: driver structure
- `../skills/skill/SKILL.md`: how skills relate to the kernel

---

## The Three Layers

| Layer | Responsibility |
|-------|----------------|
| Skills | Rooms, characters, advertisements, games, and application behavior |
| Kernel protocols | Tool use, context selection, persistent state, repair, and logging conventions |
| Model and host | Model inference, supplied context, tool execution, permissions, and session lifecycle |

The kernel provides infrastructure, not meaning. It doesn't know what "rooms" or "soul chat" mean; skills (the userland) define those.

---

## Orchestrator Types: Smart vs Generic

### The Core Distinction

Generic orchestrators (such as Copilot in VS Code, Cursor, and ChatGPT,
without a MOOLLM-specific integration):
- Cannot parse MOOLLM-specific files
- Don't understand CARD.yml advertisements
- Can't inject ambient skills automatically
- The LLM must manually manage context

Smart orchestrators (such as MOOCO, MOOLLM's own orchestrator, and other custom implementations):
- Parse CARD.yml advertisements directly
- Inject ambient skills invisibly into context
- Load and evict context according to the hot, cold and working-set records
- Keep administrative bookkeeping out of the LLM's context window

### The Magic Dictionary Analogy

Smart orchestrators work like the magic dictionaries of NeWS PostScript: ordinary-looking data that the system backs.

In NeWS (the Network extensible Window System, Sun's PostScript-based window system), PostScript dictionaries such as `processes`, `canvases` and `events` looked like normal data structures but were backed by the window system. Reading from them queried the system; writing to them made system calls. The code didn't need to know this; it only read and wrote dictionaries.

Similarly, a smart MOOLLM orchestrator:
- Reads `CARD.yml` advertisements and activates matching skills
- Watches `hot.yml` / `working-set.yml` for context hints
- Injects ambient skills without the LLM explicitly requesting them
- Changes its behavior when these files are edited

The same skill files work on both kinds of orchestrator; only the mechanism differs:
- On generic orchestrators, the LLM reads the files itself and manages its own context.
- On smart orchestrators, the orchestrator reads the files and injects them automatically.

### Advisory Mode vs Operational Mode

| Feature | Generic (Advisory) | Smart (Operational) |
|---------|-------------------|---------------------|
| `hot.yml` | Documentation of what SHOULD be prioritized | Actually loaded into context |
| `cold.yml` | Notes on what was dropped, for finding it again | Actually evicted from context |
| `working-set.yml` | Self-documentation | Active context manifest |
| Ambient skills | LLM must manually load | Injected invisibly |
| CARD advertisements | Read on demand | Parsed and activated |

### Reverse Generation Pattern

On generic orchestrators, these files can work in reverse:
- Instead of commanding what to load, they record files explicitly read or requested
- They are written to show what the session is working on
- These records are partial: they do not reveal the host's complete hidden context

---

## Driver Architecture

### What Drivers Do

Drivers adapt the MOOLLM constitution to specific orchestrators, in the way operating system drivers adapt to different hardware.

A driver specifies:
1. Detection: how to identify this orchestrator
2. Capabilities: what features are available
3. Tools: which concrete tool names carry out each abstract operation
4. Paths: where to store session files
5. Adaptations: fallbacks for unsupported features
6. Limits: token limits, file limits and similar

### Driver Tiers

| Tier | Description | Example |
|------|-------------|---------|
| 1 | Minimal: only the essentials | `generic.yml` |
| 2 | Basic: read, write, terminal | Basic CLI |
| 3 | Standard: search, some MCP | ChatGPT |
| 4 | Advanced: file operations, search, execution; integrations vary | Copilot in VS Code, Cursor |
| 5 | Premium: custom tools, full MCP | Claude Code, Antigravity |
| 6 | Custom: full kernel control | MOOCO |

### Capability Graceful Degradation

When a feature isn't available, drivers specify fallbacks:

| Feature | Full Support | Fallback |
|---------|-------------|----------|
| `why` parameter | Include in tool call | Document intent in response |
| Append-only | Enforced by orchestrator | Convention only |
| Event logging | Structured YAML | Markdown narrative |
| Vector search | `SemanticSearch` | Grep/manual scan |
| Sandboxed exec | Isolated container | Trust-based |

---

## Context Assembly

### The Problem

LLMs are stateless: they don't remember previous turns unless those turns are included in the prompt. The orchestrator has to assemble context from:
- Conversation history
- File contents
- Search results
- Tool outputs
- Session state

### MOOLLM's Approach

The kernel provides a context assembly protocol (`kernel/context-assembly-protocol.md`):

1. Working set: files currently relevant
2. Hot cache: high-priority items to keep loaded
3. Cold cache: items recently evicted, with notes for finding them again
4. Summaries: compressed versions of large content

On generic orchestrators these records are advisory: the LLM consults them to remind itself what to load. On smart orchestrators they are operational: the orchestrator reads them and assembles context automatically.

---

## Memory Management

### Hot/Cold Model

The model is based on CPU cache hierarchies:

| Record | Purpose | Copilot behavior |
|--------|---------|------------------|
| Context window | Inputs supplied to the current model call | Host-managed; complete contents and limits are not exposed |
| `.moollm/hot.yml` | Priorities for subsequent reads | Advisory; does not pin content in the model |
| `.moollm/working-set.yml` | Relevant file references | Advisory; not a complete context manifest |
| `.moollm/cold.yml` | References to revisit if needed | Does not evict content from Copilot |
| Repository files | Persistent definitions and state | Read explicitly when needed |

### Resolution Hints

Skills can declare resolution levels in their CARD.yml:
- `activation_only`: only check whether the skill applies
- `summary`: read the CARD.yml header
- `interface`: read all of CARD.yml
- `implementation`: read SKILL.md
- `full`: read everything, including README.md

This tells the LLM (or the orchestrator) how much of a skill to load.

---

## Ambient Skills

### What Are Ambient Skills?

Ambient skills are skills that should always be in context and apply to everything the model does. Examples:
- `no-ai-slop`: suppress filler language
- `yaml-jazz`: treat YAML comments as meaningful data
- `representation-ethics`: guidelines for simulating real people

### The Injection Problem

On generic orchestrators, the LLM must:
1. Know that ambient skills exist
2. Remember to load their CARD.yml
3. Keep them in hot.yml for persistence
4. Re-load them if context is cleared

On smart orchestrators:
1. Orchestrator parses CARD.yml advertisements
2. Finds skills with `type: AMBIENT`
3. Injects them into every context assembly
4. The LLM doesn't have to manage them

### Same Files, Different Mechanism

The same CARD.yml works both ways:

```yaml
# In any skill's CARD.yml
advertisements:
  - trigger: "*"           # Matches everything
    score: 0.3             # Low but always present
    type: AMBIENT          # Smart orchestrators auto-inject
    resolution: summary    # Just the header
```

- Generic orchestrator: the LLM reads this and knows to keep the skill loaded.
- Smart orchestrator: the orchestrator parses this and injects the skill automatically.

---

## Copilot in VS Code: startup and context

The current workflow uses the [Copilot driver](drivers/copilot.yml).
It describes file access, search, terminal tools, and advisory context records.
Actual tool names and permissions depend on the host and session; the driver
is not a guarantee that every integration is available.

```mermaid
flowchart LR
    Host["Host instructions and available tools"] --> Driver["Select Copilot driver"]
    Driver --> Read["Read relevant kernel and skill files"]
    Read --> Work["Perform task and validate results"]
    Work --> Record["Save useful state and file references"]
    Record --> Next["Read relevant records in a later session"]
```

### Startup

1. Identify the host from its supplied identity and available tools.
2. Read the matching driver and follow instructions actually supplied by the host.
3. Use the [bootstrap skill](../skills/bootstrap/SKILL.md) to find the relevant
   kernel protocols and skill descriptions.
4. Consult existing working-set and priority records where applicable.
   Do not replace unrelated session state.
5. Read the files needed for the task. Merely listing a skill does not load
   its contents.

Copilot manages its own context assembly. The model can request file reads
and maintain references, but cannot assume that a file remains in context
indefinitely or that it can inspect the complete hidden prompt.

### Persistent records and instructions

| Item | Purpose | Limit |
|------|---------|-------|
| Host-supplied instructions | Rules applicable to the current session | Use the supported host mechanism; Cursor configuration is not portable |
| Skill cards and protocols | Capability descriptions and detailed instructions | Read them when relevant; no automatic MOOLLM advertisement selection is assumed |
| `.moollm/hot.yml` | Priority references | Does not pin content in Copilot |
| `.moollm/working-set.yml` | Record of relevant files | Not a complete record of host context |
| `.moollm/cold.yml` | References that may be useful later | Does not control eviction |
| Saved summaries and examples | Continuity and reusable guidance | Follow host storage rules; review before sharing or committing |

Repository guidance intended for future sessions must be saved through an
instruction mechanism the host supports or explicitly read on startup.
Writing arbitrary YAML does not make Copilot consume it automatically.

### Session inspection

Use conversation, session, and tool-history interfaces only when the current
host exposes them. They may help explain which files were read and which
actions occurred. They do not provide access to model weights, complete
internal reasoning, or an exact inventory of retained context.

Cursor's LevelDB history and `.cursorrules` are not Copilot interfaces.
The [cursor-mirror skill](../skills/cursor-mirror/SKILL.md) remains available
for Cursor-specific work; its commands must not be presented as Copilot
commands or as required MOOLLM startup steps.

### Other hosts

Keep host-specific behavior in the [drivers](drivers/README.md). Cursor,
Claude Code, and other hosts can use the same MOOLLM files through different
tools and instruction mechanisms. A custom integration may implement
automatic skill selection and context loading, but those capabilities must
be implemented and verified, not inferred from the presence of a driver.

---

## The Coherence Engine

Besides generating text, the LLM in MOOLLM does five jobs:

1. Computing dependencies: working out what depends on what
2. Cross-checking state: checking consistency against rules
3. Refereeing conflicts: resolving disagreements between agents working in parallel
4. Orchestrating simulations: running many characters in one call
5. Maintaining consistency: keeping the microworld coherent

The kernel provides the infrastructure for this; skills provide the meaning.

---

## The foundation: agents made of agents

This is the basic architectural principle of MOOLLM; everything else builds on it.

### Self and The Sims

MOOLLM's operating system layer combines ideas from two sources: the Self programming language (David Ungar and Randall Smith) and The Sims (Will Wright).

| From Self (Ungar) | From The Sims (Wright) |
|-------------------|------------------------|
| Prototypes & delegation | Advertisements & scoring |
| Slots (named references) | Needs/motives drive selection |
| Message passing | Dithering (random choice among the top few) for varied behavior |
| Everything clones | Everything advertises |

These aren't features of skills in particular. Everything in MOOLLM is built on them.

### Advertisements Are Everywhere

Skills have CARD files with advertisements; that is how skills are found and chosen. But any object, file or YAML section can have advertisements:

```yaml
# A room can advertise
examples/adventure-4/pub/ROOM.yml:
  advertisements:
    - name: "enter_pub"
      score: 0.8
      triggers: [drink, socialize, relax]

# A character can advertise
characters/cat-whiskers/CHARACTER.yml:
  advertisements:
    - name: "pet_cat"
      triggers: [pet, comfort, cute]

# A YAML section can advertise inline
inventory:
  magic_sword:
    advertisements:
      - name: "attack_with_sword"
        triggers: [combat, fight]
```

### Events Don't Require Reification

An advertisement is an event handler, but the event doesn't have to exist as a file:

```yaml
# The "event" can be:
- A word in chat           # "feed the cat" triggers hunt_mouse
- A concept                # Player feels lonely → pet_cat scores higher
- A delegated method       # Another skill routes a message here
- A need state             # Hunger > 0.7 activates food-related ads
- A plain message          # No file, no YAML, just intent
```

The handler can choose whether to write the event down:
- Just respond (no file created)
- Create YAML Jazz (YAML whose comments carry meaning) in the same directory, following a schema
- Route to an inbox subdirectory
- Delegate to another skill
- Multiple dispatch (fan out to several handlers)

### Advertisements as Lexically Scoped Agents

An advertisement is a lexically scoped agent, bound to the directory it is in. It:

- captures its environment (the directory, the object's state)
- responds to patterns (triggers)
- can create side effects (files, messages, state changes)
- or just returns a value

It works like a closure that receives messages and decides what to do.

### Agents made of agents

```mermaid
graph TB
    subgraph Directory["Directory (Agent)"]
        subgraph File["File (Agent)"]
            subgraph Section["YAML Section (Agent)"]
                Ad["Advertisement (Agent)"]
            end
        end
    end
    
    Ad -->|"receives message"| Handler["Handler (Agent)"]
    Handler -->|"may delegate"| Other["Other Agent"]
    Handler -->|"may create"| NewFile["New File (Agent)"]
    Handler -->|"may respond"| Response["Response"]
    
    style Ad fill:#e3f2fd
    style Handler fill:#fff3e0
```

Every advertisement is a small agent. Every file containing advertisements is an agent. Every directory containing files is an agent. This is Marvin Minsky's Society of Mind (a mind built from many simple agents) implemented as a file system.

### Skills Are Just Directories

Skills aren't special. They're directories that have:
1. `CARD.yml` (interface and advertisements)
2. `SKILL.md` (detailed protocol)
3. inheritance from the same prototype system everything else uses

Anthropic skills placed in MOOLLM get the same features every directory and file already inherits:
- Prototype inheritance (from `parents:`)
- Advertisement discovery
- Path variable resolution
- Empathic linking

Prototypes and advertisements weren't added for skills; they apply to everything, and skills are one use of them.

### Universal Composition

```mermaid
graph TB
    subgraph OS["MOOLLM Operating System"]
        subgraph Foundation["Self Prototype System + Sims Advertisements"]
            Proto["Prototypes & Delegation"]
            Ads["Advertisements & Scoring"]
        end
        
        Foundation --> Rooms["Rooms"]
        Foundation --> Objects["Objects"]
        Foundation --> Skills["Skills"]
        Foundation --> Files["Any File"]
        Foundation --> YAML["Any YAML Section"]
    end
    
    Rooms <--> Objects
    Objects <--> Skills
    Skills <--> Files
    
    style Foundation fill:#e1f5fe
    style OS fill:#f5f5f5
```

Any of these can be combined with any other, not only skills with skills.

### The Heritage

| Concept | Origin | In MOOLLM |
|---------|--------|-----------|
| Prototypes | Self (Ungar) | Every directory can have `parents:` |
| Slots | Self | Every file is a slot in a directory |
| Delegation | Self | Resolution walks parent chain |
| Advertisements | The Sims (Wright) | Any object can advertise capabilities |
| Dithering | The Sims | Random choice among the top N, for varied selection |
| Needs/Motives | The Sims | Context scores advertisements |
| Society of Mind | Minsky | Agents composed of agents |
| Actor Model | Hewitt/Agha | Everything is message passing |

See also `designs/MOO-HERITAGE.md` for the full analysis, including the MOO and LambdaMOO history.

---

## Design Principles

### From Unix

- Simple tools that compose
- Text as universal interface
- Convention over configuration

### From Self Language

- Prototypes and delegation
- Objects clone, not instantiate
- Everything is mutable
- Slots and messages are the basic primitives (see [Agents made of agents](#agents-made-of-agents) above)

### From The Sims

- Advertisements signal capabilities
- Needs/motives score relevance
- Dithering keeps behavior from being mechanically predictable
- Every object is an autonomous agent

### From Minsky's Society of Mind

- Mind as society of simple agents
- Agents composed of agents
- K-lines (Minsky's term for a link that reactivates a set of agents that were active together) activate those sets
- The file system is a distributed agent system

### From Robust-First Computing (Dave Ackley)

- Missing state → repair, not crash
- Local information, global behavior
- Homeostatic maintenance

### From Kay/Papert

- Microworld as operating system
- The repository is the world
- Learning through exploration

### From NeWS

- Magic dictionaries as system interface
- Code that doesn't know it's talking to the system
- Same API, different backing implementation

---

## File Organization (This Directory)

| File or directory | Purpose |
|-------------------|---------|
| [README.md](README.md) | Kernel quick reference |
| [constitution-core.md](constitution-core.md) | Shared principles |
| [constitution-template.md](constitution-template.md) | Constitution template |
| [context-assembly-protocol.md](context-assembly-protocol.md) | Context selection |
| [memory-management-protocol.md](memory-management-protocol.md) | Persistent context records |
| [event-logging-protocol.md](event-logging-protocol.md) | Event logging |
| [self-healing-protocol.md](self-healing-protocol.md) | Repair and recovery |
| [tool-calling-protocol.md](tool-calling-protocol.md) | Tool-use conventions |
| [naming/](naming/) | Naming documentation |
| [drivers/](drivers/) | Host adapters |
| [drivers/copilot.yml](drivers/copilot.yml) | Current Copilot workflow |
| [drivers/cursor.yml](drivers/cursor.yml) | Cursor-specific adapter |
| [drivers/claude-code.yml](drivers/claude-code.yml) | Claude Code adapter |
| [drivers/generic.yml](drivers/generic.yml) | Fallback adapter |
| [drivers/custom.yml](drivers/custom.yml) | Custom integration template |

---

## See Also

| Topic | Location |
|-------|----------|
| Foundational | |
| MOO/LambdaMOO heritage | `../designs/MOO-HERITAGE.md` |
| Directory as object | `DIRECTORY-AS-OBJECT.md` |
| Advertisement system | `../skills/advertisement/CARD.yml` |
| Kernel | |
| Kernel quick reference | `README.md` |
| Driver structure | `drivers/README.md` |
| Context assembly | `context-assembly-protocol.md` |
| Memory management | `memory-management-protocol.md` |
| Naming conventions | `naming/NAMING.yml` |
| Skills | |
| Skill architecture | `../skills/skill/SKILL.md` |
| CARD.yml format | `../skills/card/CARD.yml` |
| Startup and host-specific inspection | |
| Copilot capabilities and limits | [Copilot driver](drivers/copilot.yml) |
| Cursor-only session inspection | [cursor-mirror](../skills/cursor-mirror/SKILL.md) |
| Startup protocol | [bootstrap](../skills/bootstrap/CARD.yml) |
| Orchestrators | |
| Copilot driver | [drivers/copilot.yml](drivers/copilot.yml) |
| Cursor driver | [drivers/cursor.yml](drivers/cursor.yml) |
| MOOCO orchestrator | Orchestrator architecture (see orchestrator docs) |

---

The kernel is kept small and predictable, and application behavior is defined in skills.
