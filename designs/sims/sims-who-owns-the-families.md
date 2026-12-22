# Who owns the families? The Sims, portable data and EA

**Author:** Don Hopkins
**Date:** December 2026
**Part of:** [Files, souls and machines](../DIGITAL-TOPOLOGY-REPLY.md), a reply to Orion Reed's ["Digital Topology & Economic Power"](https://www.orionreed.com/posts/app-file-topology/)

In 1996 Will Wright wanted your data to move from one game to another. This is what became of that at Maxis and EA, who holds the files now, and why the families should be able to leave.

## Will Wright asked for this in 1996

On 26 April 1996 Will Wright spoke to Terry Winograd's user-interface class at Stanford. A
student asked what he was working on. He said:

> "We've been kind of interested in our company for a long time about the idea of data
> portability."

He contrasted the game industry's "movie model" (one big title, it lives or dies, then the
next) with a "hobby model", like a train set, where some people build the hills and trees,
others the village or the track switching, and each person goes deep on their own part:

> "I want the games to actually be able to have persistent data that can move from one game
> to another, or have a large data set that I can reuse in different ways."

Then he showed what he meant: "This is a game I call Dollhouse. And if this looks familiar,
it's because I've just loaded a SimCity file into here." He zoomed from a SimCity 2000 city
down to the street, to little people walking around in it. Dollhouse became The Sims four
years later. I was in the audience; the talk is why I went to Maxis to work on The Sims.

The full talk, transcript and figures:
[the 1996 source bundle](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/will-wright/sources/1996-04-26-winograd-interfacing-to-microworlds/README.md)
· [video](https://www.youtube.com/watch?v=nsxoZXaYJSk)
· [my write-up on Medium](https://donhopkins.medium.com/designing-user-interfaces-to-simulation-games-bd7a9d81e62d)
· [moollm's summary](sims-will-wright-microworlds-1996.md).

That's what Orion Reed calls the norm of the file era, stated as a game design goal. The boundary in the demo is a file,
written by one program and read by another.

## What Maxis shipped, and what it didn't

Maxis delivered on it a few times:

- **SimCopter** (1996) let you fly a helicopter over any city you built in SimCity 2000.
- **Streets of SimCity** (1997) let you drive through them.
- **Spore** (2008) shared every creature, vehicle and building as a PNG picture with the
  creation's data inside it, so you could post a creation anywhere an image could go and
  someone else could drop it into their game.
- **The Sims** (2000) kept characters, houses and objects as files the player held. Maxis
  gave out tools to make more (the Transmogrifier, RugOMatic), and its Exchange website let
  players trade them. Fan sites such as SimFreaks and SimSlice built whole catalogs on those
  files. Steve Alvey's SimSlice even put a working SimCity inside The Sims.

The thing Will demonstrated did not ship. The Sims never loaded a SimCity 2000 city. The
data path from the city to the street, the core of the 1996 demo, stayed a prototype. And
there was never a general way to move a Sim, a house or an object between Maxis games, let
alone to anyone else's.

The sharing that did exist went the way Reed's essay describes. The Exchange ran on the
publisher's servers. When EA released the Legacy Collection of The Sims on Steam, the
Exchange wasn't in it. The files still open, but the layer that held their context (who made
what, which family album story a character came from, which objects a house needs) went with
the server. Our notes on that gap:
[sims1-legacy-collection-exchange-gap](https://github.com/SimHacker/WillWrightShowForFood/tree/main/characters/will-wright/sources/sims1-legacy-collection-exchange-gap).

## Why it's good that EA never built it

If EA had built cross-game data portability, it would have been EA's format, on EA's
servers, under EA's terms: an EA markup language, EAML for short. It would have moved your characters between EA
games and nowhere else, made leaving more expensive with each game you bought, and given EA
one place to decide what every character may be. That is portability used as enclosure.

Microsoft showed how that goes. Word's XML format, standardized as Office Open XML (ECMA-376,
then ISO/IEC 29500 after the most contested ballot ISO had run), is XML on the outside and
Word's own internal structures on the inside. It carries settings such as
`autoSpaceLikeWord95`, `lineWrapLikeWord6` and `footnoteLayoutLikeWW8`, which tell a
program to behave like an old version of Word without saying what that behaviour is. During
the ISO process they were moved into an annex and marked not to be used in new documents. The format is
readable text that only one program can really interpret: the first kind of enclosure in Reed's essay,
with a standards body's endorsement. That fight is the ODF fight in his footnote 4.

So the absence of an official bridge left room for a better one: a format nobody owns, in a
place nobody can switch off.

## Where the hobby model ended up

The "hobby model" Will described in 1996 had two parts. One was add-ons: like pieces for a
train set, each new thing you buy works with what you already have. The other was the data you
make moving from one game to the next. A documentary released this month,
["What The Hell Happened to The Sims"](https://www.youtube.com/watch?v=1ih_6OMNGgQ) by Nelvox
(17 December 2026), follows what EA did with each. (It also cites my recording of the 1998
build that got The Sims approved for release.) EA kept the first part and made it bigger:
expansions, then stuff packs, a store inside the game, kits and creator kits. On 30 November
2026 The Sims 4 had 116 add-ons on Steam, $1,600.84 at full price. The second part never
came. This year turned Reed's essay into a case study:

- **The marketplace, March 2026.** Approved "makers" sell packs inside the game for Moola, a
  currency sold only in bundles, which can't be earned by playing, refunded or transferred.
  Makers get about 30%. A maker pack must be exclusive: it can't be offered anywhere else,
  free or paid. In 2000 any object file worked in anyone's game and anyone could share it.
  The documentary: "The only question was who would be adding them and whether you would
  have to pay. 26 years later, the answer was anyone Electronic Arts approved." The object is
  still a file on your disk, but only EA may hand it to you.
- **The Sims Mobile, January 2026.** EA shut it down after seven years. Purchases worked
  until the last day and leftover currency wasn't refunded. "When the servers went, the house
  went, and so did everything bought for it." That's the cloud stage of Reed's story, finished.
- **No Sims 5.** EA's Laura Miele explained that players shouldn't have to start from
  scratch and give up what they'd created and the content they'd bought, 85 packs over ten
  years. Accumulated purchases are why the old game can't be allowed to end. When the indie
  life sim Paralives launched in May, players liked it and stayed anyway: "Their hundreds of
  dollars of packs were in The Sims 4, and so were their families." Leaving would have
  meant leaving their characters behind, and that is the cost that matters most.
- **"A unified ecosystem across games, marketplaces, and social spaces."** That was EA's CEO
  Andrew Wilson in 2025 on the plan for The Sims. It's the EAML I described above, announced
  as strategy: characters that move only among EA's own games and stores.

The documentary ends by noting that the hobby model was Maxis's plan before EA owned it, and
that "what Electronic Arts did was make it bigger." It made the add-ons bigger and left out
the part that would let what you made leave.

"And so were their families" is the problem Soul City exists to solve. Expansion packs and the
other add-ons are material possessions, things you bought, and they can stay where you bought
them. Will learned that the hard way: the 1991 Oakland Hills firestorm burned his house down,
his family got out safe, and rebuilding a life out of replaced things is part of where The Sims
came from. A family is something you made: people with names, histories, relationships and
stories, often played over years. Today they can only live in the save files of the game they
were made in, so leaving the game means leaving them. Soul City is the place between games they
can go instead: a family read out of a save, kept as plain files in git with its history, and
carried across into Tiny Life, an indie life sim already in the family, or whatever comes next,
without asking the publisher.

## Who owns the souls now

This stopped being abstract on 4 August 2026, when EA's sale to a group of investors
closed: Saudi Arabia's Public Investment Fund, Silver Lake and Jared Kushner's Affinity
Partners, for about $55 billion. The fund is chaired by Crown Prince Mohammed bin Salman.
The US Director of National Intelligence assessed in 2021 that he approved the operation to
capture or kill the journalist Jamal Khashoggi, who was killed and dismembered inside the
Saudi consulate in Istanbul in 2018
([ODNI assessment](https://www.dni.gov/files/ODNI/documents/assessments/Assessment-Saudi-Gov-Role-in-JK-Death-20210226v2.pdf)).
Same-sex relations are a crime in Saudi Arabia, and the law gives trans people no
recognition.

The Sims let same-sex couples fall in love in 2000, and over 25 years it added marriage,
gender-fluid options in character creation, top surgery scars and binders. For many players
it was the first place they could try being who they are. In a 2022 Maxis survey of more
than 18,000 players, 43% identified as LGBTQIA+. Those characters and the stories
players built around them now sit in a company owned by a state that criminalizes them.
Nothing has been removed yet. But the question isn't whether the new
owners will be kind. It's who holds the boundary. Today they do: the servers, the formats,
the gallery and the terms. Several of the best-known Sims creators have already left EA's
creator program over the sale
([our notes](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/will-wright/sources/sims1-legacy-collection-exchange-gap/ea-ownership-representation-creators.yml)).

My QGCon paper, "How Inclusivity Saved The Sims", argues that inclusion in The Sims was
built into the game's rules, not painted on top. The follow-on argument is that what keeps
it now has to be built into the infrastructure too
([the thesis](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/don-hopkins/sources/qgcon-inclusivity-paper/soul-city-soul-saver-thesis.md)).

## Sources

- Will Wright, talk to Stanford CS547, 26 April 1996:
  [source bundle](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/will-wright/sources/1996-04-26-winograd-interfacing-to-microworlds/README.md),
  [video](https://www.youtube.com/watch?v=nsxoZXaYJSk).
- SimCopter and Streets of SimCity loading SimCity 2000 cities:
  [SimCopter](https://en.wikipedia.org/wiki/SimCopter),
  [Streets of SimCity](https://en.wikipedia.org/wiki/Streets_of_SimCity).
- Office Open XML standardization and compatibility settings:
  [Standardization of Office Open XML](https://en.wikipedia.org/wiki/Standardization_of_Office_Open_XML);
  Brian Jones (Microsoft), [on moving compatibility settings to an annex](https://learn.microsoft.com/en-us/archive/blogs/brian_jones/500-national-body-comments-posting-today).
- EA sale closing, 4 August 2026:
  [EA announcement](https://www.ea.com/id/news/ea-announces-completion-of-acquisition),
  [AP via ABC7](https://abc7.com/post/video-game-giant-electronic-arts-closes-55-billion-go-private-sale-business/19631707/).
- nelvox, ["What The Hell Happened to The Sims"](https://www.youtube.com/watch?v=1ih_6OMNGgQ), YouTube, 17 December 2026.
- [ODNI assessment of the Saudi government's role in Jamal Khashoggi's death](https://www.dni.gov/files/ODNI/documents/assessments/Assessment-Saudi-Gov-Role-in-JK-Death-20210226v2.pdf), 26 February 2021.
