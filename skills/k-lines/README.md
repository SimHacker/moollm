# K-Lines

> Names that activate conceptual clusters (Minsky, "K-Lines: A Theory of Memory", 1979/1980; *Society of Mind*, 1986).

## MOOLLM K-Lines

| K-Line | Why Related |
|--------|-------------|
| [moollm/](../moollm/) | Master K-Lines index |
| [leela-ai/](../leela-ai/) | K-lines power Leela's industrial inference |
| [manufacturing-intelligence/](../manufacturing-intelligence/) | The phrase is itself a K-line, with seven readings |
| [society-of-mind/](../society-of-mind/) | K-lines are Minsky's memory mechanism |
| [skill/](../skill/) | Skills are K-line factories |
| [bootstrap/](../bootstrap/) | All K-lines activated on boot |
| [yaml-jazz/](../yaml-jazz/) | Comments carry meaning: semantic YAML interpretation |
| [markdown/](../markdown/) | Tables are K-line indexes |
| [postel/](../postel/) | Liberal input, conservative output: charitable interpretation |
| [play-learn-lift/](../play-learn-lift/) | Explore, find the pattern, share: the methodology |
| [sniffable-python/](../sniffable-python/) | Structure for LLM comprehension |
| [plain-text/](../plain-text/) | Everything persists: the foundation |
| [PROTOCOLS.yml](../../PROTOCOLS.yml) | Full symbol index |

Quick links:
- [Full Specification](SKILL.md): the complete protocol

---

## What Are K-Lines?

A K-line is a mental structure that, when activated, reactivates a whole group of related knowledge, skills, and associations. Minsky defined them in a 1979 MIT AI Lab memo, published in *Cognitive Science* in 1980, then built *Society of Mind* (1986) on them:

> "When you get an idea and want to remember it, you create a K-line for it. When later activated, the K-line induces a partial mental state resembling the one that created it."

This is a description of what prompt engineering does, written in 1979.

Primary sources:

- [K-Lines: A Theory of Memory, MIT AI Memo 516, June 1979 (PDF, CSAIL mirror)](https://courses.csail.mit.edu/6.803/pdf/aim-516.pdf)
- [MIT DSpace catalog entry](https://dspace.mit.edu/handle/1721.1/5739)
- [Journal version, Cognitive Science 4(2):117-133, 1980](https://doi.org/10.1207/s15516709cog0402_1)
- [Wikipedia: K-line (artificial intelligence)](https://en.wikipedia.org/wiki/K-line_(artificial_intelligence))
- [Wikipedia: Society of Mind](https://en.wikipedia.org/wiki/Society_of_Mind)

Link check, 19 October 2026: the legacy DSpace PDF URL returned HTML;
the CSAIL mirror returned `application/pdf`. Use the catalog entry for
repository metadata, not as a direct PDF link.

Wikipedia URLs work as K-lines: every Wikipedia page is in the training data, associated with its URL, so citing the URL brings up the article without pasting it.

```
YAML-JAZZ         ← Activates: semantic comments, jazz interpretation
POSTEL            ← Activates: charitable interpretation, robustness
PLAY-LEARN-LIFT   ← Activates: exploration, pattern-finding, sharing
```

MOOLLM protocol symbols are Minsky's K-lines made concrete and greppable.

---

## Why K-Lines Work on LLMs

The MOOLLM K-Lines table format is documentation, and it also loads context into the model before the task starts.

When an LLM sees:

```markdown
| [files-as-state](../plain-text/) | Soul IS a file (soul.yml) |
```

Three things are activated at once:

1. The link: all the training associations with that skill's documentation.
2. The K-line name: pattern recognition from the constitution, the kernel and everywhere else it appears.
3. The contextual meaning: ties the abstract concept to this room's concrete use.

### Why This Works

| Feature | Effect on LLM |
|---------|---------------|
| Linked names | Activate billions of training tokens associated with that concept |
| Contextual meanings | Answer "What does it mean here?" with a room-specific activation |
| Table structure | Lets the model process rows in parallel, and uses few tokens |
| Markdown format | Common in LLM training data |

### Contextual Activation

The same K-line activates different clusters depending on which room it appears in:

| Room | K-Line | Contextual Meaning |
|------|--------|-------------------|
| `incarnation/` | `files-as-state` | Soul IS a file (soul.yml) |
| `sniffable-python/` | `files-as-state` | Scripts are first-class objects |
| `mind-mirror/` | `files-as-state` | Profiles persist |

Rooms change the meaning. The K-line table is a relevance map, not a glossary.

### Cost-Benefit

- Cost: about 50 tokens for a K-Lines table.
- Benefit: it activates associations from billions of training tokens.

So the cost is small compared with the context it brings in, and the table gives the model a short path to the intended meaning.

---

## Naming Convention

| Rule | Example |
|------|---------|
| UPPER-CASE-HYPHENATED | `YAML-JAZZ` |
| Findable via grep | `grep YAML-JAZZ` |
| Self-documenting | Name implies behavior |
