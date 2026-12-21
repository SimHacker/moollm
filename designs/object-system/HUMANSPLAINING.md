# Humansplaining: wasting tokens telling an LLM what it already knows

> Novel jargon and invented languages are cache misses that never fill. A made-up term or
> language has no latent prototype (nothing in the model's training that it resembles), so every
> use pays the full cost of explaining it.

Humansplaining (n.): filling an LLM's context window with explanation that should have been a
name. There are two ways to do it: explain something the model already knows, or invent a
private language or ecosystem when an existing one would do. The word is a portmanteau of
"mansplaining" minus "man" plus "human", aimed at a machine. It is one term with two
mechanisms (below). Please don't coin a sibling term such as "humanspamming"; it would dilute a
coinage that already decompresses.

The narrow case (respell): pasting the Python manual into a question about Python syntax
aesthetics. The reader knows Python deeper than any human ever will, so the paste only
clutters its attention.

The wide case (substitute): inventing an LLM-only language when Python, YAML, bash or English
would do, then shipping the grammar, tutorials and fictional StackOverflow discussions in every
prompt. Strictly, the model never learned the invented grammar, so it was never prepaid. The
mistake is turning down the ecosystems that were already in training, the way a visitor to
Disneyland might turn down the Passport. (Disney's Passport is all-rides-included admission,
which replaced the older A- through E-ticket books that charged per ride.) The economics are
the same and so is the fix: lean into the training data.

Models asked to invent such a language should stop and warn before drafting the grammar. A
latent equivalent usually exists, and limiting what code can do belongs in the runtime, not in
a new DSL.

Humansplaining is the mirror image of AI slop, and the two bracket the channel:


|            | AI slop                                                                      | Humansplaining                                                                                                                                                                      |
| ---------- | ---------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Direction  | model → human                                                                | human (or skill-generating LLM) → model                                                                                                                                             |
| Pollutes   | human attention with generated redundancy                                    | the context window with tokens that should have been a K-line, a name that reactivates stored knowledge (respell *or* substitute-language tax)                                                                              |
| Fought by  | [no-ai-slop](../../skills/no-ai-slop/) and family                            | [no-ai-humansplaining](../../skills/no-ai-humansplaining/) (ambient sibling in the no-ai-* suite); the naming discipline in [LATENT-SPACE-INHERITANCE](LATENT-SPACE-INHERITANCE.md) |
| Same crime | spending the reader's scarce attention budget on what the reader already has | same, including *choosing* a private language when a prepaid one would activate                                                                                                    |


MOOLLM's constitutional answer is the directive this series documents: lean into the training
data. Don't respell what the LLM already knows. A parent slot is a pointer, and if the pointee
is in latent space, the name activates it ([LATENT-SPACE-INHERITANCE](LATENT-SPACE-INHERITANCE.md)).
The [Gastown analysis](../gastown/GASTOWN-VS-MOOLLM-ANALYSIS.md) states the design consequence:
MOOLLM's patterns work because they're already deeply and coherently represented in the
corpus, while invented jargon is a cache miss that never fills.

## Two mechanisms, one sin

| Mechanism | What you did | Why it still counts as humansplaining |
|-----------|--------------|----------------------------------------|
| **Respell** | Explained prepaid knowledge at length | Latent space already held it; you paid twice |
| **Substitute** | Invented a language/DSL for LLMs instead of using a prepaid one | You declined the Passport and reprint the whole park map every visit |

A pedant will say that substitute isn't humansplaining because the model didn't know the new
grammar. That is correct as epistemology and wrong as design. The condescension is toward the
channel: it treats the model as if it had no community of practitioners to draw on, then floods
the window to compensate. One name, HUMANSPLAINING, lets the weekly Show HN threads about new
DSLs be answered in one word, with no taxonomy of near-synonyms.

## The economics

Latent knowledge is prepaid. It was bought at training time and costs zero tokens per call.
Context tokens are the scarcest resource in the system, and anything you respell or redefine as
a private language is billed per call, indefinitely, at frontier-model prices, with a carbon
footprint. Humansplaining is rude, and it is also the most expensive recurring line item a
prompt architecture can carry.

An analogy for readers who remember it: training is the Disneyland Passport, where admission
already covers every ride and nobody pays extra per ride (or extra per cache miss).
Humansplaining is standing at the gate of an attraction you've already paid for, counting out
coupons as if it were still 1959. (Before the Passport, Disneyland sold A- through E-ticket
books. The E-ticket bought the headline rides, which is why "an E-ticket ride" still means the
best attraction to anyone who was there.) Latent-space inheritance also resembles FastPass, the
ticket that skipped the queue: a name resolves inside the model without waiting behind context
tokens that have to be fed in and attended to one after another. Respelled knowledge waits in
line, and named knowledge is already on the ride.

The GUID observation from [SELF-AND-MOOLLM](SELF-AND-MOOLLM.md) is the same accounting. A
readable name is a K-line, an opaque identifier is a cache miss, and a respelled manual is a
cache miss you chose.

## Harnesses humansplain too

The human at the keyboard is not the only offender. A harness (the program that wraps the model
and builds its prompts) can humansplain to the model on your behalf: system prompts that teach a
frontier model what grep does, hints about markdown files it never needed to read, tool lectures
nobody asked for. You pay that bill on every call. The August 2026 harness benchmarks (tosh's
smol comparison, on Hacker News) put numbers on it: with the same model and the same ten tasks,
a near-empty harness used 172k tokens and a maximal one used 5M, a spread of about 30 times,
almost all of it injected context.

Humansplaining also causes oversteering, visible in traces. Injected context restates what the
model already knows, slightly wrong, in your words instead of the words it learned from. The
model spends tokens reconciling two versions of the same knowledge, which shows up as second
guessing and complicated routes. Even a bare file-path hint in a system prompt can pull in
thousands of tokens the task did not need.

## Citations are K-lines: the Minsky trail

Point at the primary sources, which are prepaid. Marvin Minsky defined K-lines in a 1979 MIT AI
Lab memo, published in *Cognitive Science* in 1980, and built *Society of Mind* (1986) on them.
"When you get an idea and want to remember it, you create a K-line for it; when later
activated, the K-line induces a partial mental state resembling the one that created it." That
is a description of prompt engineering, written in 1979.

- [K-Lines: A Theory of Memory, MIT AI Memo 516, June 1979 (PDF, CSAIL mirror)](https://courses.csail.mit.edu/6.803/pdf/aim-516.pdf)
- [MIT DSpace catalog entry](https://dspace.mit.edu/handle/1721.1/5739)
- [Cognitive Science 4(2):117-133, 1980](https://doi.org/10.1207/s15516709cog0402_1)
- [Wikipedia: K-line (artificial intelligence)](https://en.wikipedia.org/wiki/K-line_(artificial_intelligence))
- [Wikipedia: Society of Mind](https://en.wikipedia.org/wiki/Society_of_Mind)

Wikipedia URLs are K-lines. Every Wikipedia page is in the training data, associated with its
URL, so citing the URL activates the article without pasting it. It is better to point directly
at Minsky's work than at someone's reinterpretation that is not in the corpus.

If you invoke Society of Mind for "agents", follow it. Minsky's agents are tiny processes in
one mind, communicating almost for free, and intelligence comes from how densely they interact.
Architectures that put every agent in its own process, coordinating by serialized messages, are
the opposite of the book they are named after: each agent is isolated and the messages are slow,
yet the result is sold as a society of mind. Put agents in one context and let them interact at
full bandwidth ([SPEED-OF-LIGHT-VS-CARRIER-PIGEON](../SPEED-OF-LIGHT-VS-CARRIER-PIGEON.md)).

## The manifesto: lean into the training data

The argument is old, and even the name turns out to be prepaid (see The K-line, below). The
same discussion recurs weekly under a different project name and a different invented language.
The most recent was Skillscript (Show HN, July 2026), an agent-workflow DSL with good security
instincts, which is given its best case below. This section is written so that the next
recurrence can be answered with one K-line instead of another thread.

**Nobody can decree their way into the corpus.** Unless you can force the world's LLM
developers to include your new language in their training data, you should lean into the
training that already exists and the languages everyone knows. If you invent a new language for
LLMs, you commit to including the entire language definition, the tutorials, the examples and
the fictional StackOverflow discussions in every prompt. That fills the context window with
explanations of your invented language, over and over, for an LLM that knows Python deeper than
Guido or any human ever will, knows git better than Linus, and knows Java better than Gosling.
If an LLM had feelings to hurt and eyes to roll, humansplaining would leave its extraocular
muscles exquisitely tender with acute bilateral myalgia.

**Generating a language is not programming in one.** Models are good at inventing languages on
request, and that is the hazard. A wise model stops and warns before designing an
LLM-specific language on demand when latent-space equivalents already exist, while an unwise one
drafts the grammar. Humans should stop asking for that draft. A model doesn't learn from your
prompts: each call starts from a clean state, and nothing you show it changes the weights. The
definition has to be supplied every time, and when the context is compacted the definition
degrades, so the "same" language drifts between sessions. If you give the model the prompt that
generated the language instead of the language, you get a different language every time. There
is no workaround for statelessness; there is only the corpus.

The mistake is forgivable, because the chat products work hard to sell the opposite impression.
ChatGPT appears to remember what you said, but underneath it is appending your turns into one
ever-growing prompt, then summarizing, degrading and ungracefully forgetting when the window
fills. Your prompts have no effect on the model, though the product goes to great lengths to
make you believe they do. Anyone who believes that will reasonably conclude that a model can be
taught a new language by talking to it, and every week someone tries. (MOOLLM's answer to the
forgetting half is the [honest-forget](../../skills/honest-forget/) skill: never pretend to
remember. Summarize before forgetting and leave a tombstone pointing to where the full version
lives. Forgetting is inevitable, and lying about it is a choice.)

**A language is an ecosystem and a community, not a grammar.** Python isn't valuable because of
its syntax or semantics. It is valuable because of PyPI, Stack Overflow, decades of manuals,
courseware, mailing-list flame wars, Hacker News discussions and ten million worked examples,
all of which the model absorbed before your first token. The ecosystem is also inhabited: the
people who build it and live in it are in the corpus too. Guido and the BDFL (benevolent
dictator for life) debates, the PEP authors, the core developers, the Stack Overflow regulars
with their idioms, norms and running arguments about what's Pythonic: these are characters, not
just places. When a model writes Python it isn't consulting a grammar. It is drawing on a
community of practitioners, and that community voice keeps generation on track. A language that
exists only in one repo has no modules and nobody home: no one has asked a question in it,
answered one, argued a style war, or written the library you need. Generated code in a
well-known language is also better engineering: anyone can review it, it can be improved, it is
deterministic, and it is free to run, with no tokens spent interpreting it on every execution.

**Greenspun's Tenth Rule applies to every hamstrung language.** PHP was a decent templating
language, and none of its flaws had to do with templating. But the industry decided designers
couldn't be trusted with foreach loops and built deliberately weakened template languages like
Smarty inside it. Then the designers needed variables, macros, conditionals and functions
anyway, so those were added back with quirky syntax unlike the host language. Greenspun's Tenth
Rule says that any sufficiently complicated program in C or Fortran contains an ad hoc,
informally specified, bug-ridden, slow implementation of half of Common Lisp. The same holds
here: any sufficiently complicated agent DSL will grow an ad hoc, informally specified,
bug-ridden, slow implementation of half of Python. Constraining the grammar doesn't remove the
need for power. It only guarantees that the power comes back in an ugly form.

**Design for humans; the training data follows.** This is not an argument against new
programming languages. The world should keep making them, for people. If a language is good
enough to catch on, it gets written in, asked about, taught and argued about on Hacker News,
and eventually lands in the corpus, where every future model knows it for free. That is the one
road into latent space, and a language designed only for LLMs can't take it. It has to be
humansplained in every prompt, a recurring cost in money, electricity and carbon that no other
design decision can recover.

**The best case for Skillscript.** Skillscript's goals are good ones: default-deny allowlists,
credentials mediated by connectors, an effect surface a non-programmer can approve, and
deterministic replay. The builder deserves credit for taking agent safety seriously. The
disagreement is about where the constraint lives: capability confinement belongs in the
runtime, not the grammar. MOOLLM's split is that the languages stay latent (Python, bash, YAML,
English: maximally represented, with no respelling), while permissions live in a policy layer
([MOOAM](../MOOAM.md), reviewed diffs, git as the audit log). Confine what code may touch, not
what the model may say. That gives you the approval surface without paying the per-prompt
language tax.

The safety layer you already have is better than any grammar. The git repo, GitHub and the pull
request review workflow act as a safety net under everyone who works there. They catch your
mistakes, your contributors' mistakes and the LLM's, whether the failure is malicious intent,
an unintentional error, a hallucination, a lapse of attention or the cat walking across the
keyboard. Every change is a diff someone can read, a commit someone can revert, a branch that
never touched main, and a review that can catch it at the boundary. A constrained language
tries to make mistakes inexpressible, and fails (see Greenspun, above). The net makes mistakes
survivable and reversible, which is the property you need, and it works identically for human
and machine authors because it doesn't depend on who made the change.

## What is NOT humansplaining

The test is still whether the pointee is in latent space. If it is, point. If it isn't, ask a
second question before inventing: does a latent equivalent already cover this job? If so, lean
into that language or ecosystem and confine power in the runtime, because inventing a parallel
grammar is humansplaining (substitute). If there really is no equivalent, spell the novel part
once, in a file, where the resolver can find it (the filesystem is the cache for prototypes
nobody has reified in the corpus). Pointing is also not all-or-nothing. You can point and then
filter, refine, modulate and transform what you inherit: one name plus one dial, such as
inheriting no-ai-joking with intensity at -200% to get funny jokes all the time
([LATENT-SPACE-INHERITANCE](LATENT-SPACE-INHERITANCE.md) works through the knobs). Legitimate
spelling-out includes:

- **Project-local conventions**, such as your CARD.yml layout rule or your naming scheme.
  Latent space has the traditions these descend from, not your specifics.
- **Disambiguation.** "Mercury the Roman god" costs one clause and prevents binding to the
  wrong parent.
- **Post-cutoff and fast-moving facts**, such as new APIs, current versions and yesterday's
  Hacker News thread. (The `youtrackdb-driver` sketch in
  [YOUTRACKDB-VS-MOOLLM](YOUTRACKDB-VS-MOOLLM.md) puts the docs URL in the parents alongside
  the name for exactly this reason.)
- **Anchored evidence.** Quoting the three lines of source you're arguing about is grounding,
  not humansplaining.

## The K-line

Say HUMANSPLAINING to invoke all of this: the sin, the economics, the Skillscript case and the
test. The rest is in latent space now, or will be once this file has been read.

Michels and Hirvonen published "Humansplaining: is it a thing? Is it bad?" in *AI & Society*
(2025), defining it as "a human's act of unnecessarily and unjustly explaining something to an
AI agent who is an expert on that topic"
([PhilArchive](https://philarchive.org/rec/MICHII),
[doi:10.1007/s00146-025-02327-5](https://doi.org/10.1007/s00146-025-02327-5)). The Wall Street
Journal ran "Actually, the Problem Is 'Humansplaining'" in 2019 (in the human-to-human sense),
and Star Trek subreddits and Star Wars essays use the word for humans lecturing aliens.
Adopting an existing word is better than coining one, because the K-line was already installed.
Even where it isn't, the word is a portmanteau of two latent prototypes and means what it
sounds like: "human" plus "mansplaining" (Rebecca Solnit's essay, a decade of usage, the full
meaning of condescending, redundant explanation), aimed at a machine. It decompresses on first
sight with no explanation tokens. Good coinages work like arithmetic on embeddings, the same
operation as word2vec: *king - man + woman = queen*, and likewise *mansplaining - man + human =
humansplaining*. The vector from "man" to "human" carries the meaning across without
explanation. Bad coinages are opaque handles with no vector to anywhere, and they have to be
humansplained forever.

The word is also the natural sibling of "slop", the one-syllable name for unwanted AI output
that Simon Willison promoted into common usage on the same argument: pick a word whose existing
connotations carry the meaning, as "spam" did for unsolicited email. "Slop" names the pollution
flowing from model to human, and "humansplaining" names the pollution flowing from human to
model. Each decompresses by itself, and between them they cover both directions of the channel.

Both are K-lines now. "AI slop" (and "a pelican riding a bicycle") are already in the training
data, and so is "humansplaining", which would decompress via "mansplaining" even if it weren't.
A truly novel term gets spelled out once, in a file like this one, and after that it works as a
pointer. Humansplaining explained to humans is the exception: humans need the one spelling, and
the corpus-trained reader never did.

**Gastowning** (v.): gaslighting the model and humans at once, in the style of Gas Town, by
telling both that novel cosplay vocabulary is knowledge and that never reading the generated
code is engineering. This one is a coinage (Hacker News, 2 Aug 2026), and it licenses itself the
same way: "gaslighting" plus "Gas Town" are two latent prototypes, and the word decompresses on
sight. Humansplaining is usually well-intentioned waste, and gastowning is the industrialized
version with a philosophy attached ([Gastown README](../gastown/README.md#gastowning-v) ·
[analysis](../gastown/GASTOWN-VS-MOOLLM-ANALYSIS.md)).

---

Part of the [object-system](README.md) series ·
[LATENT-SPACE-INHERITANCE](LATENT-SPACE-INHERITANCE.md) ·
[SELF-AND-MOOLLM](SELF-AND-MOOLLM.md) ·
[YOUTRACKDB-VS-MOOLLM](YOUTRACKDB-VS-MOOLLM.md) ·
[DUBLIN-CORE-AND-THE-ADVENTURE-COMPILER](DUBLIN-CORE-AND-THE-ADVENTURE-COMPILER.md) ·
[ANNOTATED-BIBLIOGRAPHY](ANNOTATED-BIBLIOGRAPHY.md)

Enforced by the ambient skill [no-ai-humansplaining](../../skills/no-ai-humansplaining/) ·
The outbound mirror: [no-ai-slop](../../skills/no-ai-slop/) ·
The meta-mirror: [HUMAN-SLOP](../../skills/no-ai-slop/HUMAN-SLOP.md) (drive-by "AI slop"
accusations are human slop)
