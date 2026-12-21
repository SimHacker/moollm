# The Noisy Channel: Alan Kay, Claude Shannon, and nine layers of loss

**The artifact:**
[Alan Kay: Shannon Gave Us a Way of Dealing with Noisy Channels](https://www.youtube.com/watch?v=Cjntrqhn8pk)
(Don Hopkins, published 2026-08-28, 2:33).

**The occasion:** the Kristen Nygaard 100 Years Celebration Symposium, Aarhus
University, 2026-08-27. Kay was scheduled to speak on *How The First Simula
Catalyzed Early Thoughts About Objects*. His title slide, under portraits of
Nygaard and Dahl, is screen-shared through the whole incident.

**Kay was not in Aarhus.** He was at home in London, calling in over Zoom. That
explains the delay and the loop: the delay exists because he was remote, and the
loop exists because the far end of a link he could not see had a speaker and a
microphone within earshot of each other.

`verified: that Kay now lives in London is something he has explained publicly
himself, including on Quora. It is his own disclosure, not an inference.`

**What happened:** this was the AV setup and sound check before his talk, the
part of the schedule whose purpose is to find problems like this. Someone in
Aarhus left the live stream playing out loud near an open Zoom microphone. Kay's
voice went out, came back through the stream into the room, out of the room's
speaker, into the room's open mic, and back to Kay's own ears about 21 seconds
later, over and over, while he was saying this:

> "Shannon gave us a way of dealing with noisy channels."
>
> "I think about that almost every day. I realize what the fuck is going on and
> it's just so amazing."

`verified: transcript of Cjntrqhn8pk, verbatim`

Shannon's noisy-channel coding theorem is the mathematics of exactly the kind of
channel that was garbling Kay while he praised it. The channel demonstrated the
theorem, unrequested, on the topic he was speaking about.

## Why this is a design document and not a video description

The recording is an unusually complete example of something this repository
deals with constantly and usually cannot see: a signal passing through a stack of
lossy transformations, where each layer fails differently. Some of the failures
are repairs, some are corruptions, and one is a policy decision.

Every argument here about transcription, dictation, patina (the wear that is
evidence of a source's history) and channel repair
([`readings/`](readings/README.md),
[`readings/DICTATE.md`](readings/DICTATE.md), Article VI of
[`../skills/no-ai-parrot/CONSTITUTION.md`](../skills/no-ai-parrot/CONSTITUTION.md))
is an argument about what a layer of this stack is allowed to do. In this case
seven of the layers ran at once during the call and left evidence.

## The stack, layer by layer

| # | Layer | Where | What it did to the signal |
|---|---|---|---|
| 1 | Kay speaking into his own microphone | his home | the source |
| 2 | Zoom, outbound | the wire | compression, packetization |
| 3 | The live stream | a CDN | encoding, and **segment buffering, where most of the 21 seconds lives** |
| 4 | The stream played out loud on a speaker | the Aarhus room | digital back to acoustic |
| 5 | The room's acoustics, into an open Zoom mic | the Aarhus room | reverberation, and **the loop closes here** |
| 6 | Zoom again, inbound, lap after lap | the wire | ~21 s per lap, artifacts compounding |
| 7 | Panopto's automatic captions, burned into the symposium recording | Aarhus | recognition under a **Danish** language prior |
| 8 | Don's screen recording | Don's desk | re-encode |
| 9 | YouTube's speech recognizer, on the re-encode | Google | recognition, plus **profanity censoring** |

The geography matters: the loop passes through a room that Kay is not in. He is
the only participant who cannot see why it is happening, and the only one
hearing it.

The number of layers matters less than the fact that layers 7 and 9 are
categorically different from layers 2 through 6. That difference is the subject
of the rest of this page.

Layer 3 is where the 21 seconds comes from. It is not distance. An HTTP
live-streaming stack deliberately buffers several seconds of video so that it
never runs dry, and the loop pays that cost on every lap. The delay is a queue,
which is worth knowing if you ever have to fix one.

## Three kinds of loss, and only one of them is noise

### Noise: the analog and network layers

Delay, dropout, compression artifact and acoustic re-entry. This is the
classical case, it is what Shannon's theorem addresses, and it is content-free:
it degrades the signal without any view of what the signal should have been. The
fix is the one Kay himself supplied, and it is the correct engineering answer:
"Just turn off the audio at your end on Zoom." That breaks the loop.

### Hallucination under a prior: Panopto hearing Danish

This layer makes the recording valuable. It is visible on screen in the
symposium player, timestamped, labelled with the disclaimer *"Auto-generated
captions may contain errors."*

The recognizer was running in a Danish context, at a Danish university. So:

| It heard | He said |
|---|---|
| "Sådan gaves A way of life with noisy channels" | "Shannon gave us a way of dealing with noisy channels" |
| "Og som. I kan se." | (English, unrecognizable at this point in the loop) |
| "So this is being we road to Mars and back in a streaming" | "So this is being rerouted to Mars and back" |
| "We just eat your hands" | (ditto) |
| "That it can I her? Can you hear my free?" | "Can you hear me?" |

`verified: read from the Panopto caption pane in the symposium recording,
timestamps 2:30:56–2:33:45`

"Shannon gave us" became "Sådan gaves." The recognizer did not fail to hear. It
heard confidently, in the wrong language, and produced fluent Danish function
words from an English proper noun, the name of the man whose theorem describes
what was happening to the audio.

This is not noise. It is a prior overriding evidence: the machine supplied
structure the signal did not contain, because its model said that structure was
likely. It is the same mechanism as the simulator effect and as apophenia
(seeing patterns in noise), running in a transcription pipeline. See
[`../skills/no-ai-parrot/corpus/CANON.md`](../skills/no-ai-parrot/corpus/CANON.md)
on Wright's simulator effect, and
[`../skills/simulator-effect/`](../skills/simulator-effect/).

The practical consequence for anything in this repository that touches
transcripts is that a confident wrong transcription is worse than a gap, because
a gap announces itself and a fluent mistranscription does not.

There is a worked case in another transcript in this repository, and it took
real effort to fix. In Will Wright's 1996 Stanford lecture, YouTube's recognizer
mangled the term *Braitenberg Machine*, a proper noun naming the mechanism
Wright was claiming for the AI in The Sims. Recovering it took looking the term
up and then asking Wright himself what he had said.

The repair had four steps, and they apply generally:

1. Someone noticed that a phrase was not a phrase.
2. They researched the candidate and found a term that made the sentence mean
   more, not less.
3. They went to the source, the speaker, rather than guessing.
4. They linked the result so the next reader inherits the work.

That is what channel repair costs when it is done honestly, and it is why the
cleanup pass in [`readings/DICTATE.md`](readings/DICTATE.md) is a human pass. A
recognizer cannot do step 3, and a proper noun it has never heard is where its
prior does the most damage: the rarer and more precise the term, the likelier it
is to be smoothed into something common and wrong. The words most worth
transcribing are the ones most likely to be lost. `align.py` in
[`readings/`](readings/TRANSCRIPTS.md) exists for this reason. It reports its
own coverage and monotonicity so that a bad alignment cannot pass unnoticed.

### Policy: YouTube bleeping the enthusiasm

The third kind of loss is one nobody models as loss. YouTube's automatic
transcript renders Kay's expletive as `[ __ ]`.

Consider what was removed. The word was not incidental. It carried the
enthusiasm, in a sentence about a man who has thought about information theory
daily for decades and finds it amazing. A transcript that keeps the proposition
and drops the intensity has preserved the semantics and deleted the person.

This violates Article VI by infrastructure. Article VI holds that perfection is
the enemy of patina and that the wear is the evidence. Here a pipeline removed
the most human feature of the utterance automatically, by default, with no one
deciding to. The constitution's rule against correcting anyone's typos (`[sic]`
exists for this) is the same rule, and the machine broke it at scale before any
human had a say.

That gives a taxonomy of loss, which is the reusable part of this document:

> **Noise degrades. Priors invent. Policy censors.**
> Only the first is what "channel repair" means, and only the first is what
> [`DICTATE.md`](readings/DICTATE.md) authorizes a cleanup pass to touch.

## The accidental Lucier

Kay's setup reproduced Alvin Lucier's *I Am Sitting in a Room* (1969). In that
piece Lucier recorded himself speaking, played the recording into the room,
re-recorded it, and repeated the process until the words dissolved and only the
room's resonances remained. The piece is about what a channel contributes when
you iterate a signal through it.

The difference is what remained, and where. Lucier's loop converged on the room:
standing waves, with the architecture made audible. Kay's loop ran through a room
and a network, so the residue is both: Aarhus reverberation plus delay, codec
artifacts and dropout, with two recognizers at the end disagreeing about what
language he was speaking.

Lucier was sitting in his room, as the title says. Kay was in another country,
being reprocessed by the acoustics of a lecture hall he had never stood in, at a
symposium he was attending by wire. The 1969 piece is a man listening to a room
he is in. The 2026 accident is a man listening to a room he is not in, hearing
himself late, on top of himself, in Danish.

It is also in the same family as video feedback and cellular automata. That
connection is the methodology argued for in
[`readings/README.md`](readings/README.md) under bootstrapping, and it appears
again in the adventure compiler acting as a linter for the next iteration.
Iterating a system against its own output is how the character of the system
becomes visible.

The other difference is intent. Don draws the same distinction about the
simulator effect and procedural rhetoric: these are double-edged tools, they
operate whether or not anyone chose them, and it is better to be thoughtful and
intentional about them. Lucier chose the loop. Kay was handed one.

## Mars, briefly

Kay joked that his voice was "being rerouted to Mars and back." Since 21 seconds
is a number, it can be checked.

Light travels about 6.3 million km in 21 seconds, which is roughly eight round
trips to the Moon. Mars would have cost him about six minutes at closest approach
and about twenty-five on an average day.

For the same arithmetic taken seriously, see
[`SPEED-OF-LIGHT-VS-CARRIER-PIGEON.md`](SPEED-OF-LIGHT-VS-CARRIER-PIGEON.md).

## Why the occasion matters

Nygaard and Dahl built Simula. Simula catalyzed Kay's early thinking about
objects, which was the subject of the talk he was about to give. Kay's thinking
produced Smalltalk, which led to Self by way of Ungar and Smith, and Self is the
direct ancestor of the prototype-and-slots architecture this repository runs on.
See [`object-system/SELF-AND-MOOLLM.md`](object-system/SELF-AND-MOOLLM.md) and
[`SELF-ISH-INFLUENCES.md`](SELF-ISH-INFLUENCES.md).

So at the centenary of one of the co-inventors of objects, minutes before a talk
about how objects were invented, the founder of the next link in that chain met a
feedback loop and used it to praise the person whose mathematics explains
feedback loops. The lineage and the accident belong to the same story. Ole
Lehrmann Madsen, the Aarhus end of the Simula lineage, is in the Zoom participant
strip while it happens.

## The sound check worked

This part makes the episode an engineering story and not only a blooper.

The talk itself went off without trouble. The loop happened during the setup and
testing block, which exists to find problems of this kind. It found one, Kay
diagnosed it correctly on the spot (*"just turn off the audio at your end on
Zoom"*), the fix was applied, and the channel behaved for the duration of the
actual talk.

That is the content of the theorem he was praising. Shannon does not promise a
channel without noise. He proves that a noisy channel still has a definite
capacity, and that with the right arrangement you can transmit across it reliably
anyway. Nobody eliminated the physics here. Somebody broke the loop, and then the
talk got through clean.

So the recording does not show the technology failing. It shows a rehearsal doing
its job, on camera, with the person best qualified to name what was happening
naming it while it happened.

`verified: slide title, portraits and participant names read from the recording;
identify the two portraits explicitly before asserting they are Nygaard and
Dahl.`

## What to take from it

**For transcription work in this repository.** There are three kinds of loss.
Distinguish them, and repair only the first. Record the other two instead of
fixing them silently. The corrections ledger in
[`readings/TRANSCRIPTS.md`](readings/TRANSCRIPTS.md) is the right shape, and the
Danish case argues for one addition: log the recognizer's language and context,
because a prior is part of the provenance of a transcript.

**For the argument about machines and language.** This clip demonstrates the
point better than most arguments, and it cuts against both sides. The recognizer
produced fluent, confident, grammatical Danish from an English sentence. That is
an answer-shaped string, in the sense discussed in
[`../skills/no-ai-parrot/corpus/ARGUMENTS.md`](../skills/no-ai-parrot/corpus/ARGUMENTS.md):
no path, no checking, no iteration, just a prior and a plausible output. It is
the clearest available example of the failure mode critics describe, produced by
a system nobody was defending, and it should be conceded whenever that failure
mode comes up.

**And the reverse.** The same statistics, pointed the other way and steered by a
human hand, are MacKay's Dasher (a text-entry interface driven by prediction),
the entry in `CANON.md` immediately adjacent to Shannon's. Prediction measured a
human in 1951, assisted a human in the 2000s, and invented Danish in 2026 when
nobody was steering. The mechanism is the same in all three. What differs is
whether a person is in the loop, and which loop.

## See also

- [`readings/README.md`](readings/README.md): patina, channel repair,
  and the proofreading boundary
- [`readings/DICTATE.md`](readings/DICTATE.md): what a cleanup pass may
  and may not touch
- [`SPEED-OF-LIGHT-VS-CARRIER-PIGEON.md`](SPEED-OF-LIGHT-VS-CARRIER-PIGEON.md):
  latency and bandwidth arithmetic
- [`object-system/SELF-AND-MOOLLM.md`](object-system/SELF-AND-MOOLLM.md): the
  Simula-to-Smalltalk-to-Self line this talk was about
- [`../skills/no-ai-parrot/corpus/CANON.md`](../skills/no-ai-parrot/corpus/CANON.md):
  Shannon 1951, MacKay's Dasher, Kay on why the mediocre survives
- [`../skills/simulator-effect/`](../skills/simulator-effect/): priors
  inventing structure, as a design tool rather than a bug
