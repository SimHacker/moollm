# MOOLLM Drivers

MOOLLM runs inside an existing AI coding tool such as Cursor or Claude Code. Those tools are
called orchestrators here: the program that sends prompts to the model and carries out its tool
calls. Each orchestrator offers different tools, under different names, with different limits.

A driver is a YAML file that describes one orchestrator: what it can do, what its tools are
called, where session files go, and what to do instead when a feature is missing. The shared
rules in [constitution-core.md](../constitution-core.md) stay the same; the driver fills in the
details for one tool.

## Available drivers

| Driver | Orchestrator | Tier | Notes |
|--------|-------------|------|-------|
| `copilot.yml` | GitHub Copilot in VS Code | 4 | Agent tools, search, terminal |
| `cursor.yml` | Cursor | 4 | File tools, search, terminal, MCP, browser |
| `claude-code.yml` | Claude Code | 5 | MCP servers, custom tools |
| `antigravity.yml` | Google Antigravity agent | 5 | Browser, terminal, runs autonomously |
| `custom.yml` | An orchestrator you write yourself | 6 | Full control, including enforcing rules in code |
| `generic.yml` | Anything else | 1 | Assumes as little as possible |

The tier is a rough measure of capability, defined in
[constitution-core.md §12](../constitution-core.md#12-capability-tiers): 0 is text only, 1 can
read files, 2 can write them, 3 adds search, 4 adds running commands, 5 adds custom tools
through [MCP](https://modelcontextprotocol.io/), and 6 means the orchestrator is MOOLLM's own
code.

## What a driver contains

Every driver has these sections. Some add more, such as `detection`, `limits`, `mcp` or `boot`.

```yaml
driver:
  name: "orchestrator-name"
  tier: 4
  # No version numbers: the file describes the orchestrator as it is now

capabilities:
  file_read: true
  file_write: true
  file_search: true
  terminal: true
  custom_tools: false
  why_parameter: false  # Can tool calls carry a 'why' argument?

paths:
  session_root: ".agent/sessions/"
  output_sink: "output.md"
  event_log: "session-log.md"

tools:
  # MOOLLM's generic operation names mapped to this orchestrator's tool names
  read_file: "read_file"
  write_file: "write"
  list_dir: "list_dir"
  search: "codebase_search"

adaptations:
  # What to do when a feature is missing
  why_parameter:
    supported: false
    fallback: "document_intent_in_response"
  append_only:
    supported: false
    fallback: "convention_only"
  event_logging:
    supported: "partial"
    fallback: "session_log_markdown"
```

## How a driver is chosen

At the start of a session the model:

1. Works out which orchestrator it is running in, from its system prompt and the tools it has
   (each driver's `detection` section lists the signs to look for).
2. Loads that driver's YAML file, or `generic.yml` if none matches.
3. Combines the driver's settings with the core rules.
4. Uses the driver's tool names, paths and fallbacks for the rest of the session.

The detection rules are in [constitution-core.md §11](../constitution-core.md#11-driver-loading).

## Fallbacks for missing features

| Feature | When supported | Fallback |
|---------|-------------|----------|
| `why` argument on tool calls | Passed with each call | Reason stated in the reply |
| Append-only logs | Enforced by the orchestrator | Followed by convention only |
| Event logging | YAML blocks in `session-log.md` | A plain Markdown log |
| Vector search | `search.vector` | grep or reading files by hand |
| Sandboxed commands | Run in an isolated container | Run normally, trusting the command |

The `why` argument is described in [tool-calling-protocol.md](../tool-calling-protocol.md).

## Writing a new driver

1. Copy `generic.yml`.
2. List what the orchestrator can do under `capabilities`.
3. Map the generic tool names to the orchestrator's real ones under `tools`.
4. Give a fallback under `adaptations` for each missing feature.
5. Try it in the real orchestrator.

## See also

- [kernel/](../) and the [project root](../../)
- [constitution-core.md](../constitution-core.md): the rules shared by all orchestrators
- [constitution-template.md](../constitution-template.md): the full template
- [tool-calling-protocol.md](../tool-calling-protocol.md): tool definitions
- [PROTOCOLS.yml](../../PROTOCOLS.yml): the index of named protocols
