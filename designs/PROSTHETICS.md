# Prosthetics

This page states once what the projects in these repositories have in common. Each is a
prosthetic: a device built for one unreliable mental faculty. There are five, and one question
separates a prosthetic from a device that serves someone else's goals.

The page was prompted by Alan Kay's September 2026 Quora answer. In it, Kay describes science as
a heuristic prosthetic, built because the unaided commonsense apparatus is poor (his reading of
Jerry Bruner's *Goedelisation*). Everything in these repositories is the same kind of device,
aimed at a different weakness.

Companions: [TELEOLOGY.md](TELEOLOGY.md) (whose setpoint, meaning whose goal the system steers
toward, and where it is stored) ·
[../skills/design-sense/lenses/reasoning-is-not-science.md](../skills/design-sense/lenses/reasoning-is-not-science.md)
(why the check has to be outside the reasoner)

## The definition, and the inversion that follows from it

A prosthetic is a device built because a faculty is unreliable. Science is the standard example.
It had to be invented, so the unaided version was not good enough, so feeling confident in the
unaided version is no reason to put the device down. That confidence is the symptom the device
was built for.

This inversion is the main argument of the page, and it applies to every row below. Eyeglasses
don't make you a careful observer. They make it possible to be one, and you still have to look.

## The five

| Repo | Prosthetic for | The failure it is aimed at |
|---|---|---|
| moollm | a society of mind | Thinking alone collapses into one voice. Your internal committee exists but its members are invisible, so the loudest agent wins and reports back as consensus |
| WillWrightShowForFood | memory of other people | Recall shifts credit toward whoever you spoke to last and away from whoever asked the good question. It is the most flattering faculty there is |
| webtop | attention | You can see a paragraph but not a corpus; you forget your own path through it within a day; you have no way to record that you understood one part and only glanced at another |
| MicropolisCore | model-skepticism | A simulation teaches its assumptions as facts, and the player's imagination fills the gaps. This is the simulator effect, aimed at the player |
| GitHub-as-MMORPG | community | The group thins out as peers die, retire or fall out with you, and from inside it still feels as if the arguments are going well |

### moollm: the parts that disagree, each with an address

The masters shelf (a set of character files representing people whose views are consulted) with
votes and vetoes, the adversarial ambient skills (skills that load on every task), and the claim
ledger, which requires every incoming assertion to be confirmed, disputed or sourced before a
reply is written. The mechanism is that disagreement becomes addressable: you can't lose an
argument without noticing if you never knew it was happening, because the objector is a file.

The important detail is that these skills load whether or not anyone asks for them. A prosthetic
you can switch off when it disagrees with you is a crutch.

### WillWrightShowForFood: a correction memory alone doesn't make

Claims accumulate instead of overwriting each other. Two dated observations that disagree are
kept as a finding rather than cleaned up. The archive also has portrayal standards, consent
records with evidence, and a right to correct.

The clearest evidence that it works is the time it changed the record most. An entry in the
archive credited a friend as the person who prompted open-source SimCity. The archive's own
sources moved that credit back to two audience members at a Long Now talk, whose names had to be
looked up. An unaided memory doesn't produce that correction, because nothing in a person's head
pushes them to demote a friend in favor of two strangers who asked a good question in 2006.

### webtop: where you focus, and the path you forget taking

The ladder of resolutions (the same material summarized at several levels of detail), semantic
zoom, reading cursors shown as characters with locations, a fog of war that remembers what has
been seen, and torches (markers a reader places) with authors and decay
([webtop/READ-UNREAD.md](webtop/READ-UNREAD.md),
[../skills/mind-mirror/HALLS-AND-ROOMS.md](../skills/mind-mirror/HALLS-AND-ROOMS.md)).

Gwern's footnote supplies the engineering half: the author writes the level of detail they care
about and the model fills in the other levels. The harder half is writing the reader's verdicts
back into the material, so that attention state becomes an object with a location instead of a
feeling.

### MicropolisCore: opening the model

Two audience members at a Long Now talk asked Will Wright to open the source, so the built-in
rules and assumptions could be seen and changed. Kay had been criticizing SimCity for lacking
exactly that. It is a request for a prosthetic: make the model inspectable, because a player who
can't see the assumptions absorbs them as facts.

The eggs and the screen angel (a device that shows machine state as light on a screen) go
further: they make machine state readable from outside, as light a camera can read.

### GitHub-as-MMORPG: a group that keeps its members

[GITHUB-AS-MMORPG.md](GITHUB-AS-MMORPG.md) lists the mechanics: issues are quests, pull requests
are public proposals to merge one timeline into another, branches are parallel universes, forks
are shards owned by players, teams are factions, and Actions are NPCs that wake on a trigger.
That document asks what you can build with them. This one asks what they repair.

They repair who is in the group. The failure described in
[reasoning-is-not-science](../skills/design-sense/lenses/reasoning-is-not-science.md) is that
peers are replaced by an audience and the change can't be seen from inside, because the arguments
keep going well. Four of GitHub's mechanics address that directly:

- Asynchrony means you can join a conversation late, so the participants aren't limited to the
  people who happened to be free that evening.
- Disagreement is public and in writing, so neither party loses face settling it, and the
  settlement is dated.
- The artifact holds the state, so nothing is lost when somebody leaves. In an institution, by
  contrast, a retirement can erase a decade of knowledge.
- Standing is cheap. A stranger with a fork has the same access as a founder. `ROPE-ME-IN` needs
  the same property when it grants invocation rights to anyone who can quote the file: a check
  that only trusted people may apply disappears exactly when you stop trusting the right people.

A character is a lower-stakes identity than a reputation, and people will say things in a role
that they won't say as themselves. This is the finding from Richard Bartle's work and from MUDs,
and it is why a repo that admits it is a stage gets contributions a strictly professional one
doesn't. What keeps this from becoming puppeteering is a set of constraints: `real_being`,
consent records, a right to correct, and K-lines (a name that calls up a body of work, in
Minsky's term) rather than impersonation. Invoke the tradition; never claim the identity. Without
those constraints, a stage with real people on it is someone putting words in their mouths.

GitHub advertises version control for code. What it actually makes possible is an asynchronous,
multiplayer institution with provenance, and software development is one use of that. This is
the lesson of the advertisement economy: what a tool makes possible lies in how it connects to
its users, not in its description of itself ([TELEOLOGY.md](TELEOLOGY.md) calls this the
wherecatchem: purpose located in that connection).

## Three are Minsky's mechanisms, moved outside. Two are not.

The first three correspond to the machinery in Minsky's *Society of Mind*, built outside the
head for a reason the book doesn't give: an internal mechanism can't be audited by the apparatus
it belongs to.

| Minsky | Inside | Outside |
|---|---|---|
| Agents and censors | a committee you cannot poll | files with votes and vetoes |
| K-lines | a name reactivating a state | filenames, citations, dated correspondence |
| Level-bands, P-trees | attention you cannot inspect | the fog, the torches, the ladder of resolutions |

The last two aren't faculties, and calling them faculties would be tidy and false.
Model-skepticism and community are conditions: the model you absorbed, and the group you are in.
They fail from outside in, which is why the remedies are structural rather than mental.

## The distinguishing question

Whose loop is this closing?

A prosthetic needs no purpose of its own and should not have one. The setpoint stays with the
person; the device is like eyeglasses, which have no opinions. That answers the standing
objection in [TELEOLOGY.md](TELEOLOGY.md): there is no autopoietic closure here (no
self-maintaining system with its own purposes) and no subjective unity, and neither absence is a
defect. A machine that claimed its own purposes would be the zombie the objection warns about.

So the test isn't whether someone is inside. It is whose loop closes. This stack can answer for
a mechanical reason, not a moral one: the motives are in YAML, in git, with an author and a
timestamp, and you can change them. When purpose is a coordinate you can print, any frame can be
asked what it is for ([korz purpose-dimension](korz/korz-prime/examples/purpose-dimension.md)).
Handing the checks to a device is fine. Hiding that you did is the problem.

## Anti-prosthetics

Every row above has a commercial opposite: a device that takes the same faculty and closes the
loop on someone else's goal. They belong together, because each is what the matching prosthetic
competes against, and each has more funding.

| Faculty | Prosthetic | Anti-prosthetic | Whose loop it closes |
|---|---|---|---|
| Attention | your lighting rig, saved and diffable | the folding, resetting thread that drops you a thousand miles from where you were | engagement |
| Attention | torches you placed, with authors | the recommendation feed | time on site |
| Memory of others | claims accumulating with dates | the timeline optimized for what you last engaged with | the same |
| Model-skepticism | opening the source | "explainable AI," which Jens Mönig is right to call a lie once there is one hidden layer | procurement |
| Society of mind | parts that disagree, ambient | one confident assistant that agrees | retention |
| Community | a fork with standing | a follower count | the platform |
| Agency | an agent driving the same named commands you drive | a chat box where the surface used to be | whoever owns the model |

The last row is the newest, and it is being installed everywhere now, so the mechanism is worth
stating rather than just the complaint. Replacing an interface with an agent removes two things
at once: your ability to do the task, and anyone's ability to see how it was done. A capability
you can reach only by asking can't be inspected, scripted, taught or refused, which fits the
definition of an anti-prosthetic exactly: the loop closes on a setpoint you can't read. The
repair isn't fewer agents. It is symmetry of access: you can do directly anything the agent can
do. That rule is stated as a lint in
[interfaces-to-agency](../skills/design-sense/lenses/interfaces-to-agency.md), and
[AXES-NOT-CAMPS](AXES-NOT-CAMPS.md) uses it to dissolve a well-known opposition between two
camps.

The diagnostic is the same in every row, and it isn't about features: who set the setpoint. That
is why the anger at a folding thread that started this line of work was justified and not just
irritation. Twenty minutes spent assembling a view is destroyed because the product's loop closes
on engagement and yours closes on reading.

## Four tests

1. Does it still report when you are wrong, especially when you are sure? A prosthetic that
   flatters you fails in the way most specific to you.
2. Can you switch it off when it disagrees with you? If so, it is a crutch. That is why these
   checks are ambient rather than optional.
3. Is the grade recorded where you can't lose it without noticing? Git, dated, with an author.
   This is the test [reasoning-is-not-science](../skills/design-sense/lenses/reasoning-is-not-science.md)
   applies to a practice, applied to the tools.
4. Whose loop is it closing? And can you find out by reading a file rather than trusting a claim?

## Limits

- No prosthetic prevents the failure it is for. It makes the failure expensive, visible and
  citable by someone else. That is the most any of them do, and it is enough, because it means a
  correction doesn't require winning an argument first.
- Nothing here does causal reasoning. It organizes what a correlator (a statistical model)
  produces and makes that organization inspectable. Kay's request on that point is unmet, and
  recorded as unmet.
- Nothing here has closure: no metabolism, no maintained boundary, nothing that would be worse
  off if it stopped. That is the specification, not a gap a better prompt would fix.
- A prosthetic can be worn as a credential, which is the oldest way to ruin one. Announcing that
  you have moved your checks outside yourself is exactly what unaided, evolved reasoning does
  (the lens calls this the most Palaeolithic move available).

## Repo shows: writing and performing at once

The register for a repo show, meaning a live show built around a repository and performed from
it, is better illustrated by one clip than it might seem.

Bill O'Reilly's teleprompter failure ([1.8 million views](https://www.youtube.com/watch?v=vu2NK5REvWM)):
*"I'll write it and we'll do it live."* Then the countdown, five, four, three, and the live read
is clean.

His competence was never in question; the script was. He could do it without the prompter, and a
repo show makes the same bet. The preparation is the repo, so you can improvise on air because
the material is already loaded. You don't need a script if the material is on disk.

Writing and performing become one act. "I'll write it and we'll do it live" describes the whole
format: the artifact is written during the show, and the show is the writing. That is why the
center of the work is a repository and not a video file.

The failure is part of the content. For the same reason, the negative results, the unmet
requests, and the pages annotated as wrong years later are kept in these repos on purpose.

See also: [GITHUB-AS-MMORPG.md](GITHUB-AS-MMORPG.md) (the mechanics this page reads as
repairs) · [GIT-AS-FOUNDATION.md](GIT-AS-FOUNDATION.md) ·
[TELEOLOGY.md](TELEOLOGY.md) (where the setpoint question comes from) ·
[webtop/README.md](webtop/README.md) (the attention prosthetic under construction) ·
[../skills/design-sense/lenses/reasoning-is-not-science.md](../skills/design-sense/lenses/reasoning-is-not-science.md)
(the lens that says the check must be outside the reasoner)
