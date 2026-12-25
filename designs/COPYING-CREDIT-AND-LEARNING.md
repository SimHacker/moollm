# Copying, credit, and learning to make things: notes from the SPGP clone thread

Don Hopkins, 25 December 2026

These notes respond to [Gizmodo's article](https://gizmodo.com/insufferably-smug-ai-advocate-steals-game-to-ridicule-developers-refusal-to-use-ai-2000855434) about the ChatGPT clone of [SPGP Super Polygon Grand Prix](https://store.steampowered.com/app/2459860/), and to the long Facebook discussion under it. They collect my points in one place and credit the people in that discussion who made good arguments, whether or not they agreed with me.

## What happened

- [Rozz Games](https://x.com/games_rozz) is one developer. He spent five years making SPGP by hand, and it has been in Steam Early Access since August 2024 with 92% positive reviews.
- Dustin Hightower gave ChatGPT a short video of the game, posted the generated copy on GitHub, and wrote on LinkedIn that he did it to show that five years "is not a good strategy for getting to the market." In the same post he said: "I never even booted the game up to see how it plays." ([Futurism](https://futurism.com/artificial-intelligence/ai-steal-video-game-anti-ai), [PC Gamer](https://www.pcgamer.com/gaming-industry/game-development/indie-dev-will-be-thinking-very-hard-about-my-future-after-an-ai-slop-clone-of-their-racing-game-rattled-them/))
- The copy came down on 20 December.
- Rozz says he received abuse, including messages telling him to kill himself, and plans to leave game development after v1.0 ships in January ([Chris Jones Gaming](https://chrisjonesgaming.com/super-polygon-grand-prix-chatgpt-clone/), [Dexerto](https://www.dexerto.com/gaming/indie-dev-quitting-games-after-chatgpt-used-to-clone-his-game-in-20-minutes-3438299/)).

## My points

**I feel for Rozz, and I hope he keeps making games.** Nobody should get messages like the ones he got. People in the Facebook thread called for violence against Hightower, and that is the same kind of cruelty from the other direction. I also think this is the worst time in history to give up making games and software, because the tools have never been better. I have programmed for over forty years, shipping games long before AI could help. Now I get far more done, and enjoy it more, than ever before. I would not go back, for the same reason that before AI I would not have traded my modern tools for the ones I had on my Apple ][.

In fact I'm now using AI to build better live programming tools for the Apple ][ itself. The idea comes from [microM8](https://paleotronic.com/software/microm8/), April and Melody Ayres-Griffiths' Apple emulator, which they describe as "upcycling" ([their KansasFest 2018 talk](https://www.youtube.com/watch?v=DSnVe0xvkos)). You run the old machine faithfully, then give it what it never had. For example:
- [Little Computer People](https://hyperties.org/machine/games/little-computer-people/), Activision's 1985 game, runs from its original disk with a helper that watches the screen. It flips the disk for you, fills in the prompts, and gives you buttons for the commands you used to have to memorize ([how it works](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/UPCYCLING-LCP.md)).
- [The ProDOS Forth I wrote as a teenager](https://hyperties.org/machine/languages/don-hopkins-prodos-forth/) boots in the browser, with the H19 terminal emulator I built on it to reach the ARPANET ([notes](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/don-hopkins/artifacts/Apple2Forth/README.md)).
- At the other end of that phone line, [Zork runs on ITS](https://hyperties.org/machine/games/zork/) on the MIT-AI Lab's PDP-10, where I played it in high school ([the story](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/don-hopkins/mit-ai-lab-grateful-tourist-hn.md)).

These links go to my [machine room](https://hyperties.org/machine/), and it exists for a reason. For decades I've described things I built or used, like pie menus on the NeWS window system, SimCity in PostScript, multiplayer SimCity on X11, and logging into MIT's PDP-10s from an Apple ][ as a high school student. People didn't understand, or didn't believe me. Now I don't have to describe them. Each link jumps straight into a running game, programming environment, operating system or version of Emacs, and you can play with it, hack it, and read its source yourself. More in [See it running](#see-it-running) below.

**Hightower used AI in the worst possible way.** He made one request from a few seconds of someone else's video, never ran the result, and used it to humiliate a person. Everyone in the thread can agree he behaved badly, me included. Using AI well takes much more work, described below.

**Rozz, please don't give up.** What saddens me most is Rozz leaving just as he is close to succeeding. Version 1.0 is a month away and players like the game. The people who told him to kill himself wanted him gone, and leaving gives them that.

He has something rare: tenacity. He stuck with one game for five years, the way I have stuck with SimCity for thirty-five. That proves to any publisher, investor or employer that he can commit to a long project and finish it. The game industry needs people like that, and his name is now known for exactly that quality.

AI tools are tenacious too. That makes them a good match for the last stretch of a game, which is testing, debugging, measuring and tuning:
- They write tests and run them.
- They chase bugs without getting tired.
- They write measurements and use them to tune code over and over.

For example, this week Claude and I took a scene with 256 animated Sims in [VitaMoo](https://vitamoo.space/), our open-source Sims character renderer for the browser, from 48 to 120 frames a second (open [vitamoo.space](https://vitamoo.space/) and choose the Stadium scene to see it). We checked every step of the optimization against the original code ([the change](https://github.com/SimHacker/MicropolisCore/commit/44ed5b3)). For one person without a staff, that last stretch can take years by hand. The same tools also help with promoting a game, answering players, and turning their feedback into improvements.

Rozz, and every developer near the end of a long project: the end is exactly when you need the help most, and it takes nothing away from your authorship. Chris Trottier, a designer on The Sims and The Sims Online, named this stage. The Sims and SimCity were "designed by accretion", assembled from many separate pieces until they reached critical mass, and only then could "tuned emergence" begin: the balancing that makes the game fun. Before tuning, The Sims was known inside Maxis as "the toilet game." In her words, "the gameplay didn't start to really come together until a couple of months before ship," and SimCity 2000 wasn't fun until about six weeks before it shipped ([Tuned emergence and design by accretion](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/chris-trottier/tuned-emergence.md), [the full interview](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/will-wright/sources/2004-02-21-chris-trottier-tuned-emergence/article.md)). The design, the taste, and every decision about what feels right stay yours. AI does the measuring and the tedious, repetitive work, so you can do more rounds of tuning in the time you have.

Used that way, AI would amplify Rozz's talent. Whether to try it is his choice, and SPGP shows what he can do by hand. Either way I hope he stays in games, and I would gladly help him, or anyone, learn these tools.

**How I use AI, and why it gets much better results than a one-shot clone.** You can get a rough copy of a game from a few seconds of video, as Hightower did. It will have broken physics and one track, and nobody will have played it. I don't use AI to make artwork. I use it to write up and refine designs I have written over decades, to write new designs, and to write code, giving it those designs and the code I wrote before AI as context. Then I read the code, test it, play it, measure it, fix it, and repeat, every day. That sustained work is what makes the results good, and it's the part Hightower skipped.

I like teaching other people how to work this way, and it's what two of my projects are for. [MicropolisCore](https://github.com/SimHacker/MicropolisCore) is the SimCity engine, its designs and its web app, all developed in the open with AI. [moollm](../README.md), where this page lives, is a set of skills, documents and tools for working with language models on real projects. Both are free and open source, and I'm not selling anything. I have been making and promoting free software for a long time. Richard Stallman [took the word "copyleft"](https://www.gnu.org/gnu/thegnuproject.html) from a letter I mailed him in the mid-1980s, with "Copyleft—all rights reversed" among the sayings on the envelope.

**Genres are shared; specific work is not.** Every racing game builds on the ones before it, and SPGP says so proudly: its Steam page invites you to "relive the style and excitement of 90s arcade racing boom" and calls its tracks "homages to some of histories greatest tracks." That is how art has always worked. Copyright law draws the same line: ideas, genres and mechanics are free to everyone, while code, art and specific levels belong to their makers (the [idea–expression distinction](https://en.wikipedia.org/wiki/Idea%E2%80%93expression_distinction)). Earlier in the thread I put this badly by saying "inspired" means "copied." Influence and copying are different things, and Michael Sanchez's definition below is the better one. I also attributed a quote to Norbert Steele that was actually Zeb Kayne's. Sorry, Norbert.

**I want my ideas copied, with credit.**
- John Callahan, Mark Weiser, Ben Shneiderman and I published [pie menus](https://en.wikipedia.org/wiki/Pie_menu) at CHI '88 ([history](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/don-hopkins/pie-menus-chi-88-and-beyond.md)). I put them in SimCity and The Sims.
- They were [never patented](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/don-hopkins/sources/2007-11-11-james-tobias-why-no-pie-menu-patent.md).
- Grand Theft Auto's weapon wheel is a pie menu; Wikipedia lists GTA V. I'm delighted it is there.

**Copy with consent, and give back.**
- I worked with Will Wright and EA to release SimCity's source under the GPL as Micropolis, for the One Laptop per Child project ([the story](https://donhopkins.medium.com/open-sourcing-simcity-58470a275446), [OLPC port](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/don-hopkins/olpc-micropolis-python-pygtk.md)).
- Today it runs in the browser at [micropolisweb.com](https://micropolisweb.com/), with pie menus. The source is at [SimHacker/MicropolisCore](https://github.com/SimHacker/MicropolisCore), and you are welcome to copy it by hand or with AI.
- That is the difference from the SPGP clone. Micropolis was copied with the owner's permission and credit, so that people can learn from it. Hightower copied a living solo developer's current game without asking, to make fun of him, and never ran it.

## The Sims refuted GamerGate fourteen years before it started

GamerGate began in 2014 and called itself a movement about "ethics in games journalism." It was a harassment campaign against women in games, and reasonable people, game developers above all, know it. Its targets were women: the developers Zoë Quinn and Brianna Wu and the critic Anita Sarkeesian got rape and death threats and were driven from their homes. Sarkeesian cancelled a talk at Utah State University after an anonymous threat of "the deadliest school shooting in American history." The record is in [Wikipedia](https://en.wikipedia.org/wiki/Gamergate_(harassment_campaign)) and [Britannica](https://www.britannica.com/topic/Gamergate-campaign). [Axios](https://www.axios.com/2022/10/20/gamergate-right-online-harassment-joan-donovan-meme-wars) and [WIRED](https://www.wired.com/story/gamergates-aggrieved-men-still-haunt-the-internet/) trace how its methods and many of its people moved into the alt-right and MAGA politics.

Its premise was that games belong to young straight men, that women and queer people in games are an imposition, and that inclusion ruins games commercially. Every part of that premise had already been disproved by the best-selling PC game of its time, which I helped make. I lay out the full case, claim by claim, in [OG Cozy Games](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/og-cozy-games.md).

- **Sales.** The Sims franchise had made more than $2.5 billion and sold 125 million copies by 2010 ([GameSpot](https://gamespot.com/articles/the-sims-turns-10-tops-125-million-units/1100-6249485/)). By 2019 it had passed $5 billion, by EA's own count ([GameSpot](https://www.gamespot.com/articles/the-sims-series-has-surpassed-5-billion-in-lifetim/1100-6471124/)).
- **Players.** More than half of its players were women ([GamesRadar, 2008](https://www.gamesradar.com/au/38-of-gamers-are-female/)), and the teams that made it were anything but a boys' club.
- **Same-sex relationships from day one.** They shipped on 31 January 2000, and the documents show they were not an accident:
  - In my review of the design document on 7 August 1998, I called the prototype's relationship code "Heterosexist and Monosexist." In that code, a woman who tried to kiss another woman got slapped. I proposed modeling each Sim's interest in each sex on a scale from 0 to 100 ([the marked-up design document](https://donhopkins.com/home/TheSims/TheSimsDesignDocumentDraft3-1998-08-07-DonsReview.pdf), [all the design documents](https://donhopkins.com/home/TheSims/)).
  - The next drafts said heterosexual romance "will not be the only type available."
  - Patrick J. Barrett III implemented same-sex relationships, and two women kissed in the live demo at E3 1999.
  - PC Gamer covered the documents in [Unearthed The Sims design docs show the internal debate over same-sex relationships](https://www.pcgamer.com/unearthed-the-sims-design-docs-show-the-debate-over-same-sex-relationships). The full record, with every source: [How same-sex relationships really got into The Sims](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/patrick-j-barrett-iii/same-sex-relationships-the-record.md).
  - The Sims was not the very first game with same-sex romance (Fallout 2 had a same-sex marriage in 1998). It was by far the biggest, and it put that option in front of tens of millions of players.
- **It helped the game.** Inclusion cost The Sims nothing, and I argue it helped save it: [How Inclusivity Saved The Sims](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/don-hopkins/sources/qgcon-inclusivity-paper/abstract.md). I have made this argument on Hacker News for years ([my comments on GamerGate](https://hn.algolia.com/?query=gamergate&type=comment&dateRange=all&sort=byDate&author=DonHopkins)).

I'm glad other games copied it. In [Grand Theft Auto VI](https://en.wikipedia.org/wiki/Grand_Theft_Auto_VI), released in November 2026:
- After a wild night with his friend Cal, Jason wakes up in his underwear next to him, and answers a call from his girlfriend Lucia in prison. Plenty of players read the scene as implying the obvious.
- Streamers recoiled on camera. One yelled "Did I fuck the dude?" ([Out](https://www.out.com/gay-entertainment/gta-6-jason-cal-bed-scene)).
- Other critics were upset that the game rewards Jason for treating Lucia well. [Forbes](https://www.forbes.com/sites/danidiplacido/2026/11/27/the-strange-backlash-against-gta-6-explained/) traced that backlash to reactionary commentators who dislike seeing a loving relationship between the two leads.

**The market for these games is everybody.** Alexander Avila's video essay [Did The Sims Make You Gay?](https://www.youtube.com/watch?v=Xi-HWyh0Ybk) has had more than 415,000 views and drew more than 1,712 comments. I analyzed them and sorted them into fourteen themes ([the analysis](sims/sims-queer-identity-formation.md#community-response-comment-analysis)):
- The top comment, with 9,700 likes, is from a kid who built their lesbian Sim family's house below ground level to hide it from their parents.
- Many commenters say The Sims helped them understand who they were years before they could say it.
- Just as many are straight players who loved the game's world without homophobia, were "too busy building," or say plainly that it didn't make them gay and they loved it anyway.

Games where you build, care for people, and let anyone love anyone, now dismissed as "woke" or "cozy," are what the biggest audience in the medium chooses. That audience is not just women, and not just queer players.

This is the same panic The Sims faced in 1999, and The Sims outsold it for twenty-six years. If this section feels confrontational, ask yourself why. To the GamerGate and incel crowd: if two men waking up in the same room, or being asked to treat a woman like a human being, frightens you this much, the problem is not the game, and it is not the women and queer people you tried to drive out. Games never belonged to you. They belong to everyone who plays them, and the sales prove that the people you wanted gone were the audience all along.

## To the people who made good points

Many people in the Facebook discussion argued in good faith, some of them against me. These are the points I think were right or important, quoted in your own words, with what I would add.

**Shiri Solomon Bailem**: "you can't copyright game mechanics. Copyright on the code covers just the file, not the resulting game."

Shiri, yours was the clearest explanation of the law in the thread, and I was wrong to answer it with "nobody in their right mind patents game mechanics." Jeff Whyte and Jamie Young were right that some companies do:
- Warner Bros. holds [US 10,926,179](https://www.patentarcade.com/2021/02/warner-brothers-granted-patent-for-nemesis-system-from-middle-earth-video-games.html) on the Nemesis system.
- Sega sued over Crazy Taxi's guide arrow under [US 6,200,138](https://www.patentarcade.com/?p=902).

I agree with both of your fixes, a properly funded patent office and a "use it or lose it" rule. The Nemesis patent, held and unused, is the example. Correcting yourself about the Palworld case in public, in the middle of an argument, is something I don't see often enough.

**Jesse Thacker**: "The AI bro could have made his point much clearer by referencing the older games the developer was inspired by, rather than taking a clip from the developer's game."

Jesse, I agree completely, and you said it better than I did. Comparing SPGP with the 90s arcade racers it honors would have made Hightower's point about genres honestly. Copying Rozz's own game made it about Rozz.

**Michael Sanchez**: "there's a huge difference between copying and being influenced. Copying is: 'I'm gonna make what that guy made.' Influence is: 'i like what that guy made, im going to make my own version.'"

Michael, you're right, and I conceded the point above. Courts draw the same line. Ideas and mechanics are free to everyone, which is the [idea–expression distinction](https://en.wikipedia.org/wiki/Idea%E2%80%93expression_distinction). But in [Tetris Holding v. Xio](https://en.wikipedia.org/wiki/Tetris_Holding,_LLC_v._Xio_Interactive,_Inc.) (2012), a clone that reproduced Tetris's look was found to infringe. By your definition, Hightower copied and Rozz was influenced.

**Robert Godfrey**: "How does this thing it generated ACTUALLY play in real life? No testing? … Was it fun?"

Robert, that is the question that matters, and it's the one a game designer asks. Hightower answered it himself: "I never even booted the game up to see how it plays" ([Futurism](https://futurism.com/artificial-intelligence/ai-steal-video-game-anti-ai)). Rozz reports the copy had broken physics and broken opponents ([Chris Jones Gaming](https://chrisjonesgaming.com/super-polygon-grand-prix-chatgpt-clone/)). Play and tuning are where a game is made, and AI is useful there only if someone plays the result and keeps going.

**Jonathan Thompson**: "There's a reason it was trivial to prompt to get something similar: huge amounts of training parameters because it has been done so many times." And: "there are actual real human mathematicians working with the models."

Jonathan, both points are right. The copy was easy because the genre is everywhere in what the models learned from, which says more about racing games than about Rozz. The second point describes how I work: the results come from a person who knows the field working with the model, not from the model alone.

**Mark Borok**: "this is equivalent to hiring a software engineer to reverse-engineer a piece of software, and should be legally treated the same … for legal purposes it should be treated as a tool."

Mark, that is the most precise framing of responsibility in the thread. The person who directs the tool is responsible for what it makes. Reimplementing software legally has a long history: the [clean-room](https://en.wikipedia.org/wiki/Clean_room_design) IBM PC BIOS clones, which Andreas Schoerk also raised. That history shows the line runs between reimplementing what something does and copying what someone made.

**Kyle Hodges**: "My being against AI has nothing to do with impeding progress, and everything to do with the severe lack of empathy demonstrated by AI's biggest advocates."

Kyle, the messages Rozz received prove your point. Picking a developer to humiliate proves it too. People who advocate for AI, me included, have to say so plainly, and I'm saying it. I also hope I can show you over time that it's possible to be enthusiastic about these tools and still care about the people they affect.

**Vojtěch Matouš**: "if nobody cares what tool did the coding, then nobody cares programmers lost their jobs. Do you not see a problem with that?"

Vojtěch, I do see the problem, and I don't have a tidy answer to it. What I can do is make sure as many people as possible, kids especially, learn to use these tools to make their own things, and are not just replaced by them. That is why everything I make is free, open source, and written to be learned from.

**Étienne Côté**: "Went and bought the original. Don't care for racing games, but I care about indie devs."

Étienne, thank you. You did the most useful thing anyone in the thread did, and you got insulted for it. I hope everyone reading this follows you.

**Steven Ioselev**: "I don't make pictures, I make city wide AR experiences." And the challenge: "an entire AR hedge maze that takes up all of Downtown Portland."

Steven, your question "who's prompting the AI?" is the heart of this whole argument, and your work sounds fascinating. I work on city simulation and on putting cities on maps, and I'd like to hear more about how you build at the scale of a city. My email is at the bottom of this page.

Others who made points I agree with:
- **Mustafa Sarikaya**: you cannot copyright an idea.
- **Andreas Schoerk**: clean-room copies are legal and the industry has used them for decades.
- **Jeff Whyte** and **Jamie Young**: game mechanics can be patented, as the Nemesis system and the Crazy Taxi arrow show.
- **Oliver Twist** and **Adam Werth**: nobody here knows why SPGP took five years, and one person with a job and a life works on a different schedule from a studio.
- **Tim Luther Lewis**: knowing how to make things is important in itself.
- **Clay Pierce**: you still review every change before it goes in.

## What you can do

**Support the people who make things.**
- [Buy SPGP](https://store.steampowered.com/app/2459860/), play it, and tell Rozz what you liked.
- Buy work from artists and indie developers, credit them by name, and ask before you copy their work.

**Learn to code, with AI as your tutor.**
- Ask it to explain code line by line, to show you examples, and to answer the questions you would be embarrassed to ask a person.
- Then copy the examples, change them, break them and fix them. That is how everyone has learned, and AI gives you a patient teacher at any hour.

**Learn the way kids at MIT did.** This approach has a long history.
- Seymour Papert called it [constructionism](https://en.wikipedia.org/wiki/Constructionism_(learning_theory)): people learn best by building things they care about.
  - He made [Logo](https://en.wikipedia.org/wiki/Logo_(programming_language)) with Wally Feurzeig and Cynthia Solomon so children could program a turtle.
  - He wrote [Mindstorms](https://en.wikipedia.org/wiki/Mindstorms_(book)) (1980) about it.
- Marvin Minsky, who ran the MIT AI Lab with Papert, wrote [The Society of Mind](https://en.wikipedia.org/wiki/Society_of_Mind) about how minds are built from simple parts.
- Alan Kay described the [Dynabook](https://en.wikipedia.org/wiki/Dynabook) in 1972 as "a personal computer for children of all ages," and built Smalltalk to make it real.
- Their ideas became the [One Laptop per Child](https://en.wikipedia.org/wiki/One_Laptop_per_Child) project, which is why SimCity became free software.
- More on this lineage: [constructionist lineage](https://github.com/SimHacker/WillWrightShowForFood/blob/main/process/trails/constructionist-lineage.md).

## See it running

I learned Lisp and played Zork on the MIT-AI Lab's PDP-10 when I was in high school. With Claude's help, I wrote emulators that run that system and the others I've worked on, all sharing one core, in the browser. Each link opens a machine already running, ready to use.

Operating systems:
- [ITS](https://hyperties.org/machine/systems/its/), MIT's Incompatible Timesharing System, and [TOPS-10](https://hyperties.org/machine/systems/tops-10/), on a PDP-10 ([notes](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/PDP10.md))
- [PDP-7 Unix](https://hyperties.org/machine/systems/pdp-7-unix/), the first Unix
- [SunOS 4.1.4](https://hyperties.org/machine/machines/sparcstation/sunos-4-1-4/) and [Solaris 2.1](https://hyperties.org/machine/machines/sparcstation/solaris-2-1/) on a SPARCstation
- [ProDOS](https://hyperties.org/machine/machines/apple-ii/prodos/) and [DOS 3.3](https://hyperties.org/machine/machines/apple-ii/dos-3-3/) on the Apple ][ ([notes](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/APPLE2.md))

Languages and editors:
- [MacLisp](https://hyperties.org/machine/languages/maclisp/), [MACSYMA](https://hyperties.org/machine/languages/macsyma/), [Logo](https://hyperties.org/machine/languages/logo/) on ITS, and [Terrapin Logo](https://hyperties.org/machine/languages/terrapin-logo/) on the Apple ][ (my first commercial code, at 17, shipped on Terrapin's Logo utilities disk for the Commodore 64: [the story](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/don-hopkins/logo-adventure-c64-terrapin.md))
- [Emacs 18](https://hyperties.org/machine/systems/news-workstation/emacs18/) and [NeMACS](https://hyperties.org/machine/systems/news-workstation/nemacs/) on the NeWS window system
- [PSIBER](https://hyperties.org/machine/systems/news-workstation/psiber/), the visual PostScript programming environment I wrote for NeWS
- [Self 4](https://hyperties.org/machine/systems/news-workstation/self-4/), [Garnet](https://hyperties.org/machine/systems/news-workstation/garnet/), and [Snap!](https://hyperties.org/machine/applications/snap/)

Games:
- [Zork on ITS](https://hyperties.org/machine/games/zork/), [Colossal Cave Adventure](https://hyperties.org/machine/games/adventure/) and [MUD](https://hyperties.org/machine/games/mud/)
- [Little Computer People](https://hyperties.org/machine/games/little-computer-people/) and [Timothy Leary's Mind Mirror](https://hyperties.org/machine/games/mind-mirror/)
- [SimCity in PostScript on HyperLook](https://hyperties.org/machine/systems/news-workstation/simcity-hyperlook/detroit/), with pie menus, and [multiplayer SimCity on X11](https://hyperties.org/machine/systems/news-workstation/simcity-x11/play/)
- [Ivan Sutherland's Sketchpad](https://hyperties.org/machine/applications/sketchpad/) and [Heinz Lemke's PIXIE](https://hyperties.org/machine/applications/pixie-symelec/), the 1969 pie menu ancestor

It also proves some technical points. The emulators are fast because a dispatch layer called Korz compiles runs of the emulated machine's instructions into JavaScript functions ([how Korz dispatches](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-DISPATCH.md), [the compiler](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/KORZ-COMPILER.md)). Every machine shares one core and one set of devices ([the machine room's design](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/README.md), [its manifesto](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/MANIFESTO.md)). And all of it was built with AI in the way this page describes: designs first, then code, then testing against the original machines, the original code, and every other emulator I could find, including [SIMH](https://github.com/simh/simh) and [microM8](https://paleotronic.com/software/microm8/), until they behave the same.

Play [Micropolis](https://micropolisweb.com/), then read [its source](https://github.com/SimHacker/MicropolisCore), copy it, and make your own city game. If you make something, tell me; I'd love to see it.

Related: [AI and old machines: where I stand](AI-AND-OLD-MACHINES.md), and the other essays and designs in [this folder](README.md).

More about me and my work: [Wikipedia](https://en.wikipedia.org/wiki/Don_Hopkins) · don@DonHopkins.com
