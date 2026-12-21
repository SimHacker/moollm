# Will Wright: Interfacing to Microworlds (1996)

> *"Our real end product is the mental model in the player's head."*

Will Wright, Stanford University, April 26, 1996

---

## Summary

This document summarizes Will Wright's lecture to Terry Winograd's user interface class at Stanford University on April 26, 1996. Wright demonstrates SimEarth, SimAnt and SimCity 2000, then shows a very early prototype of "Dollhouse", the game that became The Sims, four years before it shipped.

In the lecture Wright sets out his design ideas, and several of them are ones MOOLLM's architecture follows. MOOLLM is Don's system that treats a git repository as a world shared by people and LLMs: directories are rooms, YAML files are the objects and characters in them, and skills (Markdown and YAML instructions the model reads and follows) say what the agents can do. Most sections below end with the corresponding part of MOOLLM. Don Hopkins attended the lecture, took extensive notes, and later worked with Will Wright at Maxis on The Sims from 1997 to 2000.

Video: [YouTube - Will Wright - Maxis - Interfacing to Microworlds](https://www.youtube.com/watch?v=nsxoZXaYJSk)  
Stanford Archive: [searchworks.stanford.edu](https://searchworks.stanford.edu/view/yj113jt5999)  
Earlier version: [Don Hopkins' Medium article](https://donhopkins.medium.com/designing-user-interfaces-to-simulation-games-bd7a9d81e62d)

This document replaces the Medium article. The Medium version has the images from the talk and
the slides; this one is the reference text, and every quotation in the Medium version should also
appear here. Where the two disagree, this file is correct and the Medium post is the draft. A
quotation that appears in the Medium version but not here is an error in this file, not a
deliberate cut.

---

## Table of Contents

1. [The Anatomy of a Simulation Game](#the-anatomy-of-a-simulation-game)
2. [On the User Model](#on-the-user-model)
3. [On the Simulation Model](#on-the-simulation-model)
4. [On the Gameplay](#on-the-gameplay)
5. [On the User Interface](#on-the-user-interface)
6. [Post Mortems](#post-mortems)
7. [The Dollhouse Preview](#the-dollhouse-preview)
8. [The Julie Doll Lesson](#the-julie-doll-lesson)
9. [The Backseat Driver](#the-backseat-driver)
10. [The Storytelling Insight](#the-storytelling-insight)
11. [Failure Modes: Kids vs. Adults](#failure-modes-kids-vs-adults)
12. [The Calvin Syndrome](#the-calvin-syndrome)
13. [Key Design Principles](#key-design-principles)
14. [MOOLLM Parallels](#moollm-parallels)
15. [Historical Context](#historical-context)

---

## The Anatomy of a Simulation Game

Wright identifies several closely connected parts of a simulation game that have to be designed together:

| Part | Role | Challenge |
|------|------|-----------|
| Simulation Model | Modeling the real world | Must be tractable on hardware |
| Game Play | Problem solving, constraints, challenges | Must be engaging |
| User Interface | Visualizing and controlling the simulation | Must be intuitive |
| User's Model | The mental model in the player's head | The actual end product |

> *"In order for a game to be realizable, all of those different parts must be tractable. There are games that might have a great user interface, be fun to play, easy to understand, but involve processes that are currently impossible to simulate on a computer."*

### The Unrealized Sim Thunder Storm

> *"There are also games that are possible to simulate, fun to play, easy to understand, but that don't afford a useable interface: Will has designed a great game called 'Sim Thunder Storm', but he hasn't been able to think of a user interface that would make any sense."*

Some systems are hard to give the player control over, because there is no obvious interface metaphor for them, the way a desktop is a metaphor for a file system.

MOOLLM parallel: a natural language interface avoids much of this problem. When you can describe what you want in prose, many systems that had no workable graphical interface can be controlled:

| Traditional Interface | MOOLLM Interface |
|----------------------|------------------|
| Buttons, sliders, menus | Prose commands |
| "What does this control?" | "What do you want?" |
| Metaphor discovery required | Intent expression natural |
| Interface limits interaction | Imagination limits interaction |

---

## On the User Model

### The Mental Model Compiler

This is Wright's central claim about what a simulation game produces:

> *"The digital models running on a computer are only compilers for the mental models users construct in their heads."*

> *"The actual end product of SimCity is not the shallow model of the city running in the computer. More importantly, it's the deeper model of the real world, and the intuitive understanding of complex dynamic systems, that people learn from playing it, in the context of everything else about a city that they already know."*

SimCity, SimEarth and SimAnt are educational because they leave useful models in their players' minds. The computer simulation is an intermediate "incremental step" between reality and understanding.

MOOLLM parallel:

| Sims Mental Model | MOOLLM Mental Model |
|-------------------|---------------------|
| How cities work | How conversations work |
| How ecosystems balance | How characters interact |
| How ants organize | How skills compose |
| How life unfolds | How stories emerge |

In the same sense, MOOLLM skills compile mental models. The LLM processes the skill definitions, but what the player takes away is an understanding of:
- How to structure conversations
- How to develop characters
- How to build worlds
- How emergent behavior arises

This applies to every skill.

---

## On the Simulation Model

### Reverse Engineering the Simulator

> *"Many geeks have spent their time trying to reverse engineer the simulator by performing experiments to determine how it works, just for fun. This would be a great exercise for a programming class."*

Don's own experience:

> *"When I first started playing SimCity, I constructed elaborate fantasies about how it was implemented, which turned out to be quite inaccurate. But the exercise of coming up with elaborate fantasies about how to simulate a city was very educational, because it's a hard problem!"*

Trying to work out how the simulation works is itself the learning. Players who guess at the implementation learn more than players who read the documentation.

### Implication Is More Efficient Than Simulation

On how the simulation is actually built:

> *"The actual simulation is much less idealistically general purpose that I would have thought, epitomizing the Nike 'just do it' slogan... It sacrifices expandability and modularity for speed and size, just the right trade-off for the wonderful game that it is."*

> *"Because of its nature as a game, and the constraint that it must run on low end home computers, it tries to fool people into thinking it's doing more than it really is, by taking advantage of the knowledge and expectations people already have about how a city is supposed to work. **Implication is more efficient than simulation.**"*

### Players Attribute Causality That Doesn't Exist

> *"People naturally attribute cause and effect relationships to events in SimCity that Will as the programmer knows are not actually related. Perhaps it is more educational for SimCity players to integrate what they already know to fill in the gaps, than letting them in on the secret of how simple and discrete it really is."*

MOOLLM parallel: MOOLLM relies on the same effect.

| SimCity Implication | MOOLLM Implication |
|---------------------|-------------------|
| Player fills in city dynamics | Player fills in character psychology |
| Simple rules + player knowledge | Skill templates + LLM imagination |
| Attributed causality | Emergent narrative |
| More educational than "real" simulation | More meaningful than scripted dialogue |

MOOLLM's speed-of-light pattern (running many turns of a simulation inside one LLM call) depends on this. The LLM fills in detail from what it already knows, so not every detail has to be simulated; much of it can be implied.

### The SimRefinery Story

> *"Then there was the oil company who wanted 'Sim Refinery', so you could use it to lay out oil tanker ports and petroleum storage and piping systems, because they thought that it would give their employees useful experience in toxic waste disaster management, in the same way SimCity gives kids useful experience in being the mayor of a city."*

Phil Salvador of [The Obscuritory](https://obscuritory.com) later recovered and analyzed SimRefinery. The game existed, and it did teach oil refinery management through play.

MOOLLM parallel: a skill can teach any subject. The [`skill`](../../skills/skill/) framework is not tied to one domain.

### The Sim MIS Disaster

> *"And there was the X-Terminal vendor who wanted to adapt the simulator in SimCity into a game called 'Sim MIS', that they would distribute for free to Managers of Information Systems... The idea was that the poor overworked MIS would have fun playing this game in which they could build networks with PCs, X-Terminals, and servers... that had disasters like 'viruses' infecting the network of PC's, and 'upgrades' forcing you to reinstall Windows on every PC, and business charts that would graphically highlight the high maintenance cost of PCs versus X-Terminals."*

> *"Their idea was to use a fun game to subtly influence people into buying their product, by making them lose if they didn't. Unlike the oil company, they certainly realized the potential to exploit the indirect ways in which a game like SimCity can influence the user's mind, but **they had no grip on the concept of subtlety or game design**."*

Games made as propaganda fail because they are not fun, and players notice when a system is rigged. An educational game has to be a good game first.

MOOLLM parallel: MOOLLM skills likewise have to be useful in themselves, not propaganda for a framework or an ideology.

---

## On the Gameplay

### Games Are Separate from Simulations

> *"Usually the game is separate from the simulation. Games can be based on conflicts and goals, that are external to the simulation itself. The simulation goes on doing its thing, and the user can play different games with their own sets of goals."*

> *"The simulation does not consider fires spreading between buildings to be an error condition or a source of conflict — that's just the way the simulator's supposed to behave. But the user might, unless the game they're playing is pyromaniacal."*

The simulation itself has no goals. A game is a set of goals the player brings to the simulation.

MOOLLM parallel:

| Layer | Content | Example |
|-------|---------|---------|
| Simulation | Rooms, characters, objects | YAML files, skill definitions |
| Game | Goals, challenges, win conditions | Adventure scenarios, quests |
| Interpretation | Player's story, meaning | Session logs, narratives |

Players can use the same simulation for different games:
- Story game: create narrative arcs
- Optimization game: maximize character stats
- Social game: build relationships
- Building game: design rooms and worlds

### SimCity as Multiple Toys in One

You can use SimCity as:
- a sandbox or landscaping toy (terraforming without starting the city)
- a painting tool (drawing designs with land, water, roads, buildings)
- a scenario game (disasters with specific goals)
- a city builder (open-ended development)
- a personalization tool (naming roads, buildings, districts)

MOOLLM parallel: MOOLLM supports the same range of uses.

| SimCity Toy | MOOLLM Mode |
|-------------|-------------|
| Sandbox/landscaping | World building, room creation |
| Painting | Character design, atmosphere setting |
| Scenario | Adventure quests, challenges |
| City builder | Emergent world development |
| Personalization | Character naming, story crafting |

### SimCity as Story Medium

> *"There was some interesting discussion about using SimCity as a medium for story telling: encouraging people to imagine far beyond the bounds of what the computer is able to simulate."*

> *"You can build cities to empathize with, and tell stories about them, about their people, culture, buildings, and history."*

A proposed classroom exercise:

> *"A class of students could label different parts of a city, and each person could tell a story about a different part, that interacted with the stories going on in neighboring parts of the city. Then they could make a web site with the downloadable city, and an image map of the whole city, linking to all the stories on web pages, with screen snapshots of their neighborhoods, and lots of hypertext links between each story."*

MOOLLM parallel: MOOLLM does this with rooms, characters and session logs.

| SimCity Storytelling | MOOLLM Storytelling |
|---------------------|---------------------|
| City as story setting | Rooms as story settings |
| Neighborhood stories | Room-specific narratives |
| Hypertext links between stories | Links between sessions, characters, rooms |
| Web site with downloadable city | GitHub repo with shareable world |
| Image map of whole city | Directory structure as world map |

---

## On the User Interface

Wright demonstrated the close-up and overall views in SimEarth, and showed how SimCity 2000 combined them, with zooming, in one window. He discussed information density and screen size.

His main observations:
- Multiple views of the same data serve different purposes
- Zoom levels correspond to different types of thinking
- Information density must match the space available on screen

MOOLLM parallel: reading a world at different depths does the job of zoom levels.
- Overview: list the rooms in a directory
- Detail: read a room's ROOM.yml
- Close up: read individual object files
- Narrative: session logs give the view at the level of the story

---

## Post Mortems

Wright compared his games with SimCity Classic as the standard:

| Game | Assessment | Problem |
|------|------------|---------|
| SimEarth | Too complex | Users couldn't grasp or affect the simulation satisfyingly |
| SimAnt | Too simple | Popular with younger kids, but not enough depth |
| SimCity 2000 | Just right | Balance of complexity and accessibility |

### SimEarth Problems

> *"With SimEarth, anything you do is quickly wiped out by continental drift, erosion, and evolution; you can walk away from it for a while, come back later, and it will have evolved life or shriveled up and died without you, looking pretty much the same as if you had slaved over it for hours."*

> *"It was too complex a simulation for people to grasp or effect in a satisfying way."*

Players need to see that what they do has a lasting effect. If their actions are erased, they are not really playing.

SimEarth showed time scale in its layout: the view controls along the bottom of the screen were ordered by time scale, in the order you would need to use them, from continental drift to the technology display.

### SimAnt Problems

> *"SimAnt had just the opposite problem — it was too simple, but that made it popular with younger kids."*

> *"Like SimEarth, it didn't support creative personal imprinting as well as SimCity, since one ant farm looks pretty much like any other, and ants are quite disposable and devoid of personality…"*

SimAnt's educational subject is the emergent behavior of multi-cellular organisms.

> *"I think SimAnt would make a fascinating large scale multi player game."*

### Between Too Simple and Too Complex

MOOLLM parallel: MOOLLM aims for the middle column.

| Too Simple | Just Right | Too Complex |
|------------|------------|-------------|
| No emergence | Emergent behavior | Unpredictable chaos |
| Boring | Engaging | Frustrating |
| No learning | Discovery | Confusion |
| SimAnt | SimCity/The Sims | SimEarth |

MOOLLM tries to get there by composing skills: simple skills combine into complex behavior without the whole becoming too complex to follow.

---

## The Dollhouse Preview

In answer to a student's question, Wright showed Dollhouse, four years before it shipped as The Sims.

### The Student's Question

> **Student:** *"What projects are you working on now, and if you'd rather not talk about that, what projects or models had you considered before that were kind of interesting that you didn't do?"*
>
> **Will Wright:** *"You mean like what systems have I considered modeling?"*
>
> **Student:** *"Right."*
>
> **Will Wright:** *"Oh, God..."*
>
> **Student:** *"And also what systems are you currently working on, if you if you can talk about them?"*

What followed was a preview of the project that became The Sims, which went on to be the best-selling PC game of all time.

### Data Portability Is the Answer

Wright names the idea first, before any of the rest of it:

> *"Okay, well one thing we're working on, is a — we've been kind of interested in our company for a long time about the idea of data portability."*

> *"Really, let me back up just a little bit here, and this might be a little bit more of an answer than you were looking for, but…"*

The rest of the answer is that backing up. The hobby model, the train set and the Dollhouse demo
all support data portability, which is what he said he was working on. The train set is an
argument for persistent data; read as a remark about business models, it loses its connection to
the rest of the answer.

### The Hobby Model vs. Movie Model

> *"Most of the game industry right now is built on kind of the movie model. So you spend a lot of money developing one big title, you come out with it, you advertise it, either it goes or it dies, and then you do the next one separate. Except for sequels."*

> *"There's the one consistent genre that does better than any other genre in the game industry, it's sequels."*

> *"Now what we've tried to do, and we're kind of working on slowly over time, is to build our games more as a hobby model. Where people buy and collect things, but they relate to the last things they collected."*

> *"It's like a train set. You build this train set, and some people get into the building the hills, and the cliffs, and the mountains, and the trees, really detailed. They could care less about the train. Other people get into the village, or the track switching, and the scheduling. Everybody can kind of come into that, take their particular slant on it, their interest, and focus in that area in great detail."*

Then he returns to where he started. For MOOLLM, this is the most important sentence in the
lecture:

> *"I'd like to see the game industry kind of evolve that way, and part of that is I want the games to actually be able to have persistent data that can move from one game to another, or have a large data set that I can reuse in different ways."*

> *"Let me show you something real quick here which is kind of along those lines."*

He said this in April 1996 as a statement of intent, and then loaded a SimCity file into an
unreleased prototype to show it working. The demo that follows is his evidence for the claim.

MOOLLM parallel: MOOLLM follows the hobby model.

| Movie Model | Hobby Model | MOOLLM |
|-------------|-------------|--------|
| One-shot consumption | Ongoing collection | Session accumulation |
| Producer-controlled | Player-customized | User-created skills |
| Closed experience | Open extension | Community contributions |
| Buy next game | Extend this game | Fork and extend |
| One play style | Multiple focuses | Various skill loadouts |

Skills, rooms and characters can be collected, shared and combined. Players focus on what interests them: some on character development, others on world-building, others on game mechanics.

### Loading SimCity into Dollhouse

> *"This is just a kind of a little — this is one of the things I'm working on, by the way. But it'll give you some sense of what I'm talking about."*

> *"This is a game I call Dollhouse. And if this looks familiar, it's because I've just loaded a SimCity file into here."*

> *"Okay, so what we're seeing is a SimCity file, but now at this point I can actually zoom down to the street level. This, zoom in here, this little area right there by the street is what I'm zooming into."*

> *"I can keep zooming in, and now I can get a little person. This is me."*

> *"I'm actually controlling this person like a puppet. I can wave, and walk around, and do things."*

The world he walks around in is the SimCity save file. The demo is one continuous zoom from a
SimCity tile down to a person standing on a street in that tile, and the person is Wright himself.

> *"I can actually walk anywhere in the city here. We don't have a full database in this, but I have a database for all the roads and the terrain."*

> *"It's very feasible for us to put a database in for every building in SimCity, so that I could actually walk anywhere in the city I've created, and into any building."*

### The Architectural Tools

> *"So the tools in this game are more architectural tools. So I can, let's see, real quickly I'll build a foundation here. Oops, yeah there we go. This is a wall tool, I have different wall styles."*

> *"So what we're trying to do here is we're designing kind of like a little CAD program that a 10 year old could use, for instance. So very simple tools, kind of like you would build a little dollhouse."*

A CAD program that a ten year old could use is stated as the design constraint, in the same
lecture as the Julie doll and the Calvin Syndrome (both below). It is the kind of goal Seymour
Papert set for Logo, the programming language he designed for children.

> *"So I'll just make a really quick little, quick and dirty architecture here. We also have landscaping tools, so part of this game is planting my yard."*

> *"We've played around with some L-systems for generating the plants in real time, which is a little too slow actually."*

> *"So these are windows. I can zoom into the house."*

### Come Live In It

> *"So this right now is not much of a defined game, but this is almost more of what I would consider a hobby."*

> *"I could take a city that I built in SimCity and now I can come live in it."*

> *"I can actually stake a claim, I can build my house, and I can decorate it, and invite my friends over."*

This states the data portability claim concretely: the city you already built, in a game you
already own, becomes the place you live in a different game. Portability here is not an import
option; it gives the saved city a second use.

> *"We're looking at actually having like a little family model inside of here. So that there will be little personality models for these guys."*

MOOLLM parallel: rooms can be shared between adventures, characters can move between worlds, and skills apply in different contexts.

### The Distributed AI Architecture

The central idea of the architecture is that behavior is stored in the objects, not in the characters:

> *"There's behavior embedded in some of these objects. So for instance I click on an object."*

> *(Sim sits down on toilet — more laughter!)*

> *"Now what's interesting here is that that person, in the person's data structure, there's no knowledge of any objects in this environment whatsoever. The object itself contains the descriptions of how a person interacts with it, and why, what the animation sequence would be, and the scheduling."*

Then he adds autonomous Sims next to the one he is controlling, and says plainly what is not finished:

> *"So this is my person, this is my little avatar. I can also add, pop in some simulated people that'll walk around and do things right now. They they're kind of ghosts, because they don't know about the walls. They'll walk around, they'll have conversations, some of them will panhandle each other."*

> *"Well what's cool is that the behavior is entirely distributed in the environment."*

Objects advertise their affordances, the things a character can do with them:

> *"So a person's in a room, they have certain motivations, needs, they might be hungry, sleepy, lonely, angry. They scan the room for people and objects, and the objects are all kind of advertising: 'If you're angry, pick up me and throw me!', 'If you're hungry, eat me!'."*

Wright then names the kind of mechanism he is aiming for, which connects the design to earlier
work:

> *"All we have to do is deal with them at a very local kind of a state machine, [**Braitenberg Machine**](https://en.wikipedia.org/wiki/Braitenberg_vehicle) kind of level, and say that they're angry, and they're hungry, and they're sleepy."*

YouTube's automatic captions garbled this term. Recovering it took looking it up and then asking
Wright what he had said. The passage depends on it. Braitenberg's vehicles are thought-experiment
robots whose sensors are wired directly to their motors, and they show that convincing behavior
can come from a few local connections with no model of the world, which is the basis of the Sims
AI. An uncorrected transcript would have lost the term with no sign that anything was missing.
[`../NOISY-CHANNEL.md`](../NOISY-CHANNEL.md) explains why a fluent mistranscription is more
dangerous than a gap.

### From Grey Walter to Braitenberg to Wright

Braitenberg's vehicles continue W. Grey Walter's tortoises, the small light-seeking robots Walter
built in Bristol: the same two photocells, two motors and phototaxis (steering toward light),
extended as a thought experiment through fourteen vehicles. Michael Arbib writes that *Vehicles*
is "very much in the spirit of *M. speculatrix* and its elaboration" (*Machina speculatrix* was
Walter's name for the tortoises). The two even share a method: Walter's progression from
*M. speculatrix* to *M. docilis* and Braitenberg's from vehicle 1 to vehicle 14 are both "adding
features to a model 'to see what happens'." So when Wright cited Braitenberg in 1996 he was
citing, at one remove, a pair of robots built out of valves in Bristol in 1948.

All three men produced the same effect, and each took a different view of it.

| | Who | What happened |
|---|---|---|
| 1949 | W. Grey Walter | Mounted lit candles on Elmer and Elsie (his two tortoises) and photographed their paths on long exposures. Captioned the result "Social Organisation. The formation of a co-operative and a competitive society", for two machines with headlamps and photocells. Holland, going back to the archive decades later, calls that description *"rather misleading."* |
| 1984 | Valentino Braitenberg | Named the temptation and warned about it in his own preface: "we will be tempted... to use psychological language in describing their behavior. And yet we know very well that **there is nothing in these vehicles that we have not put in ourselves.** This will be an interesting educational game." |
| 1996 | Will Wright | Designed for the temptation on purpose. He keeps the Sims at the Braitenberg level (angry, hungry, sleepy), because the Julie doll (below) showed that a character that explains itself destroys what the player projects onto it. Simlish, the made-up language Sims speak, is his fix. |

Walter produced the effect and described it in the language it invites. Braitenberg identified
that as the thing to be careful about, and called it educational. Wright treated it as the
product. None of them disagrees about the mechanism; they disagree about whether it is an error,
a lesson or a feature.

The documents don't settle whether Walter was fooled by his own machines or was putting on a show
for the Festival of Britain. If he was fooled, the effect works even on the person who built the
machine. That would be the strongest form of Wright's claim: the Simulator Effect (players
imagining far more than the simulation actually computes) worked on the man who wired the robots,
before there was any player.

`verified: Arbib, "Rana computatrix to human language," Phil. Trans. R. Soc. A 361 (2003), on
Vehicles being "very much in the spirit of M. speculatrix." Braitenberg, Vehicles, MIT Press 1984,
preface. Walter's caption and Holland's assessment: Holland, "The first biologically inspired
robots," Robotica 21(4), 2003, from the Burden Neurological Institute archive. Wright's line is
verbatim from the 1996-04-26 lecture transcript.`

On 19 September 2026, in a Quora thread, Alan Kay pointed Don to Grey Walter's "seven steps from
chance to meaning" as something children should build from scratch. That is the first row of this
table, and it came thirty years after Will Wright gave Don the third row in Winograd's classroom.
Braitenberg's own term, *educational game*, describes the position of both Kay and Wright. See
[`../../../../git/WillWrightShowForFood/characters/alan-kay/sources/2026-09-19-grey-walter-minsky-essay/`](https://github.com/SimHacker/WillWrightShowForFood/tree/main/characters/alan-kay/sources/2026-09-19-grey-walter-minsky-essay).

The animations are stored in the objects too:

> *"And there's a communication there. It's all data driven. And even the animations."*

> *"So the animation of these people is done through this kind of component driven geometry."*

> *"So they don't have to know how to ride a bike, or sit on the toilet. The object tells them how to, when they come up and say, 'okay, you're gonna make me less hungry, I'm gonna interact with you, what do I do?'. The object tells it what to do."*

### The Extensibility Vision

> *"The cool thing about this is that we can drop new objects in later. Maybe it's network based, or maybe it's something else. We can even have tools where the users build these objects. Maybe one person is totally into designing furniture, or designing exercise equipment, I don't know what, exercise videos. But if we had a tool to where the user could build these things, they could then post them on the net, and other people could download them, and then the environment gets more rich."*

Tools that later did this include:
- SimShow: object viewer
- IFFPencil2: resource editor
- FreeTheSims: modding tools
- Transmogrifier: object creation
- RugOMatic: rugs with pictures that tell stories

Fan sites that distributed custom objects included:
- SimFreaks: professional custom content
- Simslice: unique objects
- SimBabes: wedding playsets and more

### Objects That Can Move From One Game To Another

Wright ends the demo by returning to the answer he started with:

> *"And so to me, this is what I want to move towards."*

> *"More of the hobbyist kind of a thing, distributed environment, with objects that can move from one game to another. So this might be one game I'm playing here."*

He says objects, not levels or save files, and the objects carry their own behavior with them.
That is why the distributed AI architecture and the data portability goal are one design rather
than two: an object that contains its own interactions can be moved somewhere else and still work.

### Doom-Compatible Data Structures

> *"This is actually a very similar data structure to Doom. I could be in here in a 3D point of view, shooting the person on the toilet if I wanted to. Maybe it's a different game player in a different game, but still running off the same server."*

> *"So in a way you can think of this as a graphic MUD or something like that."*

MOOLLM parallel: MOOLLM uses the same architecture.

| The Sims (1996 Vision) | MOOLLM (2025) |
|------------------------|---------------|
| Objects advertise affordances | Skills advertise via CARD.yml |
| Characters don't know objects in advance | Characters discover skill capabilities |
| Data-driven interactions | YAML-driven interactions |
| Drop new objects in later | Drop new skills in later |
| User-created objects | User-created skills |
| Network distribution | GitHub distribution |
| "Graphic MUD" | Text-based MUD with LLM |

---

## The Julie Doll Lesson

Wright describes the Julie doll, a $250 talking doll with voice recognition:

> *"They put this in focus groups with girls. And they played with it for a while, and then after about a half an hour they take the batteries out, and keep playing with it."*

He explains why:

> *"What was happening is that the girls were propping up this elaborate fantasy in their play, and the dolls were supposed to be a structure for that fantasy, they weren't supposed to BE the fantasy. The doll was telling them what the fantasy was, and it was conflicting with what the girls were saying, and so it was interfering actively with their fantasy and their play."*

His conclusion is that a character's AI should not be too specific, and should leave room for the player's imagination:

> *"We don't have to be doing a valid simulation of human personality. What we have to do is we have to put up something that's ambiguous enough to where somebody can read in what they want."*

MOOLLM parallel:

| Over-specific AI | Ambiguous AI |
|------------------|--------------|
| Scripted dialogue | Prose templates |
| Fixed personalities | Personality traits as guides |
| AI tells you the fantasy | AI supports your fantasy |
| Batteries come out | Engagement continues |

For the same reason, MOOLLM characters are described in prose rather than given scripted dialogue, which leaves room for the player's imagination. The LLM supplies the structure and the player supplies the meaning.

Related skill: [`empathic-templates`](../../skills/empathic-templates/), templates that give structure without specifying too much.

---

## The Backseat Driver

Wright observes that kids rarely play computer games alone:

> *"One of the interesting things I've noticed with my daughter is that she almost never plays computer games or video games by herself. But if a friend's over they'll both play them. And usually it's one at the controls, and the other one is the backseat driver. And it's the dialogue between the two that really makes the game interesting."*

For them, the game's value is the social interaction it supports:

> *"So really for them, the game is facilitating a social interaction. And the game itself is not interesting enough for them to really spend much time with it. But in terms of it facilitating a social interaction, that's when it really is valuable."*

What a player knows about the game becomes social currency:

> *"And they maybe have Super Mario Brothers, and I'm motivated to get better at it and find the hidden level, so I can tell Tommy. And it's kind of like social currency that I'm passing around, this knowledge I have about the system."*

MOOLLM parallel:

| Backseat Driver Pattern | MOOLLM Pattern |
|------------------------|----------------|
| Player + observer | User + LLM collaborating |
| Dialogue makes it interesting | Conversation IS the game |
| Social facilitation | Session logs as shared narrative |
| "Tell Tommy about the secret level" | Share sessions, discoveries, adventures |

Session logs like [`marathon-session.md`](../../examples/adventure-4/characters/real-people/don-hopkins/sessions/marathon-session.md) record this dialogue. The backseat driver is often the user, talking to the LLM about what the characters should do.

---

## The Storytelling Insight

Don made an observation during the lecture, and Wright agreed:

> **Don Hopkins:** *"They're using it as a medium to tell stories about."*
>
> **Will Wright:** *"Yeah!"*
>
> **Don Hopkins:** *"Where they're using it as a piece of paper, to write."*
>
> **Will Wright:** *"Yeah, that's exactly right. There's a parallel simulation going on here in the game. Everybody's taking a linear path through this, and they're basically, most people will attempt to understand things like this with a story. They'll think about 'I did this, then that happened, because of that', and so the story becomes kind of their logical connection, their logical reverse engineering, of the simulation that they're playing inside of."*

MOOLLM parallel:

| Insight | The Sims | MOOLLM |
|---------|----------|--------|
| The medium | Simulation | Rooms, skills, characters |
| The output | Stories | Session logs |
| Player's role | Storyteller | Author/player |
| Simulation's role | Paper | Paper |
| Meaning | Player-created | Player-created |

In Don's terms, the simulation is the paper and the player writes stories on it. In MOOLLM, the session logs are those stories.

---

## Failure Modes: Kids vs. Adults

Wright identifies a difference in how children and adults approach games.

### Adults

- Afraid of failure
- Timid, think twice before clicking
- Don't try random things
- When they fail, they want to know why
- If they don't understand a failure, they quit

### Kids

- Love failure
- Build towers of blocks just to knock them down
- Failure doesn't bother them because they're always failing
- What they don't like is boring failure
- Learn fast because they're not afraid to fail

> *"What's important for the kid is that the failure mode is fun and interesting. Adults are uncomfortable with failure in general. Which is what makes kids so cool. They're just really fun to watch. And that's, I think, one of the reasons they learn so fast. They're not afraid to fail, and the failure is really the basis of their learning."*

MOOLLM parallel:

| Design Principle | Implementation |
|------------------|----------------|
| Make failure fun | Interesting consequences, not just "game over" |
| Make failure understandable | Transparent YAML, traceable causality |
| Make failure recoverable | Git saves, session branches |
| Make failure informative | Failure teaches about the system |

Because a MOOLLM world is a set of files, failures are easy to understand and to recover from: you can see what went wrong by reading the files.

---

## The Calvin Syndrome

Wright found that the first thing people do with SimCity is find the bulldozer and start destroying things:

> *"The first thing they would do is they would find the bulldozer, because it was the first tool, and they'd try it. Generally it blows something up... And so, they would sit there, it was kind of like poking an ant colony with a stick to see what happens. They had to perturb the system to get a sense of is it fragile or not, or is this a painting, or is it really a simulation?"*

Both children and adults did this: they tested whether the simulation was real by breaking things.

> *"So we decided to name that the Calvin Syndrome. These people wanted to go in and wreak havoc on these things."*

Maxis's answer was the disaster menu: players can destroy things on purpose, get it out of their system, and then appreciate building more.

> *"It's really funny the disaster thing, because I think people have to see how fragile a system is before they really appreciate building it."*

MOOLLM parallel:

| Calvin Syndrome | MOOLLM Support |
|-----------------|----------------|
| "Is this real?" | Editable YAML files: poke the system |
| Test by destruction | Git branches: experiment safely |
| Disaster menu | The Grue, hazards, what-if scenarios |
| "Is this a painting?" | No, it's a simulation, and you can change it |

---

## Key Design Principles

### 1. Mental Model Compiler
The computer simulation is a compiler for the mental model in the player's head. The real output is understanding, not graphics.

### 2. Implication Over Simulation
Take advantage of what players already know. The simulation doesn't need to be complete; players fill in the gaps with their own knowledge.

### 3. Toys, Not Games
Leave goals open-ended. Let players decide what winning means. Allow several valid play styles.

### 4. Entertaining Failure
Failure should be fun and understandable. If players can't figure out why they failed, they'll quit. Make failure visible and recoverable.

### 5. The Calvin Syndrome
Let players destroy things. They need to test whether the simulation is real before they trust it, and destroying things first makes them appreciate building.

### 6. Distributed Intelligence
Put behavior in objects, not agents. Objects advertise what they can do; agents discover the affordances. New objects can be added without changing the characters.

### 7. Structural Ambiguity
Don't make AI too specific. Leave room for the player's imagination to fill in the gaps. Support the player's fantasy instead of dictating it.

### 8. Social Currency
Games facilitate social interaction. The conversation around the game matters as much as the game itself. Discoveries can be shared.

### 9. Stories as Reverse Engineering
Players understand simulations through stories. The narrative is their model of cause and effect.

### 10. The Hobby Model
Build games where new things relate to what players have already collected, with data portable between games. Players invest over time instead of consuming one game and moving on.

---

## MOOLLM Parallels

### Comprehensive Mapping

| Wright Concept (1996) | MOOLLM Implementation (2025) | Skill/Protocol |
|----------------------|------------------------------|----------------|
| Mental model compiler | Skills compile to player understanding | All skills |
| Implication over simulation | LLM imagination fills gaps | [`speed-of-light`](../../skills/speed-of-light/) |
| Toys, not games | Rooms are sandboxes, players set goals | [`adventure`](../../skills/adventure/) |
| Entertaining failure | Transparent YAML, traceable causality | Filesystem transparency |
| Calvin Syndrome | Editable files, "poke" the simulation | Git + YAML |
| Distributed intelligence | Skills advertise via CARD.yml | [`card`](../../skills/card/) |
| Objects contain behavior | Skills contain methods and protocols | [`skill`](../../skills/skill/) |
| Structural ambiguity | Prose descriptions, not scripted dialogue | [`empathic-templates`](../../skills/empathic-templates/) |
| Social currency | Session logs capture dialogue | Session system |
| Stories as reverse engineering | Sessions ARE the stories | Session logs |
| Data portability | Shared YAML files, skill inheritance | YAML Jazz |
| Hobby model | Collect and extend skills over time | Community skills |
| Network distribution | GitHub, community skills | Open source |
| User-created objects | User-created skills and rooms | Open format |
| "Graphic MUD" | Text-based MUD with LLM | MOOLLM itself |

### Trurl's Invention

In Stanislaw Lem's *The Cyberiad*, the robot constructor Trurl builds a kingdom in a box: a whole
simulated society that its owner controls through an interface of knobs. Wright named it as a
reason for his work:

> *"We're nowhere near building Trurl's invention, but I think to me that's kind of why I do a lot of this."*

MOOLLM has the same goal. What has changed between 1996 and 2025:

| Trurl's Invention | MOOLLM |
|-------------------|--------|
| "Really fancy knobs" | Natural language |
| Physical box | Filesystem as world |
| Kingdom to rule | Characters to befriend |
| Decrees and control | Conversation and collaboration |
| Electronics and mechanics | LLM and YAML |

Natural language and LLMs have brought the box closer than it was in 1996.

---

## Historical Context

### Don Hopkins' Involvement

> *"I was fascinated by Dollhouse, and subsequently went to work with Will Wright at Maxis (then EA) for three years. We finally released it as The Sims in 2000, after several name changes: TDS (Tactical Domestic Simulator), Project-X (everybody has one of those), Jefferson (after the president, not the sitcom), happy fun house (or some other forgettable Japanese whimsy)."*

> *"A couple of years before seeing this demo [1994], Will dropped by my office at Kaleida Labs, plugged his hard drive into my Mac, and gave me a demo of an early version of Dollhouse that I couldn't believe was remotely possible on the regular old computer I used every day."*

### The Sims Steering Committee Demo (June 4, 1998)

> *"After we finally decided to name it 'The Sims', but a year and a half before we finally released it on March 2000, we produced a private internal EA demo version for 'The Sims Steering Committee' on June 4, 1998. It was well received by the executives and decision makers at EA (i.e. their kids), so we were given the go-ahead to finish and ship The Sims."*

That demo got EA's approval to finish and ship the game, which became the best-selling PC game of all time.

### Chaim Gingold's Research

Chaim Gingold's PhD dissertation "Play Design" (UC Santa Cruz, 2018) includes:
- SimCity Reverse Diagrams, which show how SimCity's simulation works
- In-depth analysis of SimCity as a cultural artifact
- The story of open sourcing SimCity
- Interviews with Will Wright and other game designers
- Research on Doreen Nelson's Design Based Learning
- The foundations of the Micropolis educational version for OLPC (One Laptop per Child)

See [simcity-multiplayer-micropolis.md](./simcity-multiplayer-micropolis.md) for the Micropolis story.

---

## Stanford's Generative Agents (2023)

In 2023, twenty-seven years after Will Wright's lecture, Stanford researchers Joon Sung Park and Michael Bernstein built Generative Agents, which is in effect The Sims architecture with LLMs in place of the SimAntics virtual machine (the language The Sims' object behaviors are written in).

### The Parallel

| Wright's 1996 Vision | Generative Agents (2023) |
|----------------------|--------------------------|
| "Distributed AI across objects" | LLM-powered agents |
| "Mental model in player's head" | Emergent social dynamics |
| "Characters that feel alive" | Believable human-like behavior |
| "The Dollhouse" sandbox | Smallville sandbox |
| Natural language interface | Natural language biographies |

### What They Built

- 25 LLM-powered agents in a Sims-inspired town
- Memory stream (all experiences in natural language)
- Reflection (synthesize memories into beliefs)
- Planning (daily/hourly action sequences)
- Emergent behavior: agents organized a Valentine's Day party on their own

### What Generative Agents Leaves Out

Wright's design gave the player control. Generative Agents gives control to the agents themselves. MOOLLM adds ethical rules and human oversight to balance the agents' emergent behavior.

Full analysis: [../ethics/GENERATIVE-AGENTS-SMALLVILLE.md](../ethics/GENERATIVE-AGENTS-SMALLVILLE.md).

Video: [Joon Sung Park: Generative Agents](https://www.youtube.com/watch?v=nKCJ3BMUy1s) (1h 5min)  
Paper: [arXiv:2304.03442](https://arxiv.org/abs/2304.03442)  
Course: [CS 222: AI Agents and Simulations](https://joonspk-research.github.io/cs222-fall24/) (Stanford, Fall 2024)

---

## See Also

- [sims-design-index.md](./sims-design-index.md): index of the Sims documents
- [sims-happy-friends-home.md](./sims-happy-friends-home.md): Project X proposal (October 1996)
- [sims-maxis-requirements.md](./sims-maxis-requirements.md): Seven Points of Sim (December 1996)
- [sims-find-best-action.md](./sims-find-best-action.md): the advertising algorithm
- [sims-simantics-vm.md](./sims-simantics-vm.md): the distributed behavior system
- [sims-team-history.md](./sims-team-history.md): Lem, *The Cyberiad*, Trurl
- [simcity-multiplayer-micropolis.md](./simcity-multiplayer-micropolis.md): Micropolis and open source SimCity
- [MOOLLM-EVAL-INCARNATE-FRAMEWORK.md](../MOOLLM-EVAL-INCARNATE-FRAMEWORK.md): Trurl's vision and MOOLLM

---

## References

- Video: [Will Wright - Maxis - Interfacing to Microworlds (YouTube)](https://www.youtube.com/watch?v=nsxoZXaYJSk)
- Stanford Archive: [searchworks.stanford.edu](https://searchworks.stanford.edu/view/yj113jt5999)
- Don's Medium article (replaced by this file): [Will Wright on Designing User Interfaces to Simulation Games (1996)](https://donhopkins.medium.com/designing-user-interfaces-to-simulation-games-bd7a9d81e62d)
- Chaim Gingold's PhD: [Play Design (ProQuest)](https://search.proquest.com)
- SimRefinery recovery: [The Obscuritory](https://obscuritory.com)
- GDC 2001: [Those Darned Sims: What Makes Them Tick?](https://www.gdcvault.com)

Rights on the recording, from the Stanford University Archives record. This is why the
quotations here are transcribed and the video is linked rather than copied:

> *"Use and reproduction: The materials are open for research use and may be used freely for non-commercial purposes with an attribution. For commercial permission requests, please contact the Stanford University Archives (universityarchives@stanford.edu)."*

What became of the data portability goal at Maxis and EA, and how Soul City and moollm take it up: [DIGITAL-TOPOLOGY-REPLY.md](../DIGITAL-TOPOLOGY-REPLY.md).
