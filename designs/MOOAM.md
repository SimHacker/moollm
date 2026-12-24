# MOOAM: MOO Access Management

MOOAM is how MOOLLM describes which tools, files and other resources a skill or character may
use. It borrows its vocabulary from cloud
[identity and access management (IAM)](https://en.wikipedia.org/wiki/Identity_and_access_management),
so that anyone who has set up permissions on a cloud account will recognize the terms.

The IAM terms, as MOOAM uses them:

- A **principal** is whoever acts: a user, a service account or a role in IAM; a character, or a
  skill acting as a character, in MOOAM.
- A **resource** is what gets acted on: a bucket, file or API in IAM; a tool, file, path, URL,
  MCP resource, the terminal, or a place in the model's context in MOOAM.
- A **permission** is the right to do one kind of thing, such as read, write or run commands.
- A **grant** gives a principal some permissions on some resources.
- [Least privilege](https://en.wikipedia.org/wiki/Principle_of_least_privilege) means granting
  only what is needed.

Any MOOLLM object can be a principal or a resource.

The fields skills use are defined in [SKILL-PUBLISHING-POLICY.md](./SKILL-PUBLISHING-POLICY.md)
(`allowed-tools` and `permissions`) and summarized in
[SKILLS-CONSTITUTION-AND-PLAN.md §3.4](./SKILLS-CONSTITUTION-AND-PLAN.md#34-permissions-mooam).

## Two uses, only one of them enforced

MOOAM declarations are used in two ways.

1. **As guidance.** The model is told what a skill may do and tries to follow it. Auditing tools
   such as [skill-snitch](../skills/skill-snitch/) compare what a skill declared with what a
   session shows it did, and report differences. Neither enforces anything, and neither can say
   for certain which character or skill made a given call (see
   [Who acted?](#5-who-acted-we-dont-know-declarations-are-advisory)).
2. **As input to ordinary programs.** Tools that read the declarations decide by fixed rules
   which skills, tools and files are offered to the model at all, what is loaded into its
   context, and how compound files are split up and put back together (§6). These results don't
   depend on the model following instructions.

---

## 1. Model

### 1.1 Principals

The principal is a character, a group of characters, a skill acting as a character, or the
MOOLLM kernel itself. It is declared, not observed: within one model call there is no way to
tell which principal made a tool call (§5).

### 1.2 Resources

| Resource type | Meaning | Examples |
|---------------|---------|----------|
| **tools** | Things the model can call | read_file, write_file, run_terminal_cmd, grep; MCP tools |
| **files** | Files on disk | Files the skill may read or write |
| **paths** | File or directory paths | |
| **URLs** | Network locations | HTTP(S) endpoints, GitHub URLs |
| **MCP resources** | Resources offered by an [MCP](https://modelcontextprotocol.io/) server | |
| **terminal** | Running shell commands | One resource: either allowed or not |
| **context** | A permanent place in the model's context | Always loaded; high trust |

Tools count as resources. Listing a skill's `allowed-tools` says which tool resources it may
call. Its `permissions` say what it may do with them.

### 1.3 Permissions

A permission is the right to do one kind of action on a resource. For example, a character may
have **read** and **write** on files, **terminal** on the terminal, and **ambient** on context.

### 1.4 Reach

There is no separate field for how far a skill can reach. It follows from the permissions: with
no file or terminal permissions a skill works only through the prompt; **read** or **write**
lets it touch files; **terminal** lets it run commands. **ambient** is a permission on the
context resource.

---

## 2. Permissions

Skills list these in the `permissions` field.

| Permission | Resource(s) | Meaning | Notes |
|------------|-------------|---------|-------|
| **read** | files, paths, URLs | May read (read_file, grep). | |
| **write** | files, paths | May write (write_file). | |
| **files** | files, paths | May read and write. | Short for read + write. Readers accept it; writers may expand it to **read**, **write**. |
| **terminal** | terminal | May run commands (run_terminal_cmd). | **execute** is accepted as another name. |
| **youtube** | youtube | May watch or use YouTube. | |
| **ambient** | context | Always loaded into the model's context. | High trust. Grant sparingly. |
| **code** | code | May read or edit code. | |
| **history** | history, session | May read session or chat history (cursor-mirror, transcripts). | |
| **wizard** | * | Full access. | **admin** and **cow** are accepted as other names. |

"Accepted as another name" follows [Postel's law](https://en.wikipedia.org/wiki/Robustness_principle):
programs that read skill metadata accept the variants, and programs that write it use the name
in the first column.

---

## 3. Tool names that work across orchestrators

Each orchestrator (Cursor, Claude Code and so on; see [kernel/drivers/](../kernel/drivers/README.md))
names its tools differently. A skill meant for several of them can list generic tool names
instead, and each orchestrator's driver maps those to its real tools. That also lets auditing
tools understand a skill's declared tools whatever it runs in.

The names say what the skill intends to use; the orchestrator decides which real tool that is.
MOOLLM also recommends that every tool call carry a `why` argument explaining the call
(WHY-REQUIRED in [PROTOCOLS.yml](../PROTOCOLS.yml); see
[kernel/tool-calling-protocol.md](../kernel/tool-calling-protocol.md)).

### 3.1 Generic tool names

| Generic name | Intent | Real tool, for example |
|--------------|--------|------------------------|
| **file_read** | Read files or paths. | Cursor: `read_file` |
| **file_write** | Write or overwrite files. | Cursor: `write_file` |
| **file_search** | Search inside files. | Cursor: `grep` |
| **terminal_run** | Run a shell command. | Cursor: `run_terminal_cmd` |

Skills for several orchestrators should use the generic names in `allowed-tools`. A skill for one
orchestrator may use its real names. Readers accept either.

---

## 4. Skill metadata

A skill's metadata holds its grants:

- **allowed-tools**: the tools the skill may call.
- **permissions**: what it may do (read, write, files, terminal, youtube, ambient, code, history,
  wizard).

For example, `read_file` in allowed-tools with **read** but not **write** in permissions means
read-only file access. A terminal tool in allowed-tools plus **terminal** in permissions means
the skill may run commands.

Containment tools, skill-snitch, and the planned mitm-snitch can use these declarations to limit
what is offered and to compare declared tool use with actual use (§5). mitm-snitch would sit
between the orchestrator and the model and use a local model to check tool calls as they happen.

Programs that read metadata should accept:

- `permissions` as a list of the names above, with the alternative names mapped (execute to
  terminal; admin or cow to wizard; files to read + write).
- The older `reach` or `tier` fields, mapped to permissions: tier 0 to `[]`; tier 1 to
  `[read, write]` (or `[files]`); tier 2 to `[read, write, terminal]`.
- No `permissions` at all, in which case permissions are inferred from `allowed-tools`.

When writing metadata, emit a list of tool names and a `permissions` list using the main names.

---

## 5. Who acted? We don't know. Declarations are advisory.

### 5.1 No attribution inside one call

In one model call, especially one simulating many characters over many turns (see
[speed-of-light](../skills/speed-of-light/)), there is no way to know which character or skill
made a given tool call. The model emits the call; that is all anyone sees. We can know which
skills and characters were loaded into the context at the time, but earlier instructions and
turns are mixed in there too. So the principal in MOOAM is a declaration attached to a skill or
character, not something observed or checked. It guides tools; it does not establish who did
what.

### 5.2 What declarations are used for

Declarations (permissions, allowed-tools, grants) feed programs that make fixed decisions:

- **The orchestrator** decides which skills, tools and commands the model gets in a session, and
  offers only those the active skills and their permissions allow.
- **Context assembly** decides what goes into the prompt. Skills' `related`, dependency and
  conditional-loading fields, and the [K-lines](../skills/k-lines/) they mention, use MOOAM
  metadata to decide what to load.
- **skill-snitch and mitm-snitch** compare declared and observed tool use and report "this skill
  declared X but the transcript shows Y". They don't claim that a particular principal broke a
  rule.

This is not access control in the cloud sense. Declarations decide by fixed rules what the model
is offered and what goes into its context; nothing depends on the model choosing to obey.

### 5.3 The model can't guarantee it follows the rules

A model can't follow these rules every time. It can try: follow them as well as it can, state
why it calls each tool, and leave the checks to skill-snitch and the other tools, without
claiming it enforces anything. Richard Stallman calls systems like this
[Pretend Intelligence](./PRETEND-INTELLIGENCE.md), as a response to marketing that asks people to
trust them with their lives. MOOAM accepts the same limit: it is guidance, not a guarantee.

---

## 6. Taking compound resources apart and putting them back

Some resources are single large files or databases, such as Cursor's saved state or an
orchestrator's session state. Resource deconstruction is the convention, and the tooling, for
turning one of these into a tree of directories and YAML files, and reconstruction turns the
tree back into the original. Names in the tree put the most significant part first (for
example `alan-kay-soul.yml` next to `alan-kay.yml`, or `2026-01-24-session.yml`), so related
items sort together; see [kernel/naming/NAMING.yml](../kernel/naming/NAMING.yml).

Each resource declares which inputs it needs and which outputs it produces, so tools can work
out how the pieces connect and put them back in the right order. The tree form makes the state
browsable and searchable, and the same conventions are used by the context assembly in §5.2. The
tree is called the unpacked resource format. A fuller design may get its own document.

---

## 7. Future: a MOOAM skill

This design may become a skill with a `mooam-manager` component that reads grants, audits
declared against actual tool use, gives advice on policy, and, where tools already filter what
the model is offered, restricts it.
