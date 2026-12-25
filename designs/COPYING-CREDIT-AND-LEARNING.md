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

**Hightower used AI in the worst possible way.** He made one request from a few seconds of someone else's video, never ran the result, and used it to humiliate a person. Everyone in the thread can agree he behaved badly, me included. Using AI well takes much more work, described below.

**Rozz, please don't give up.** What saddens me most is Rozz leaving just as he is close to succeeding. Version 1.0 is a month away and players like the game. The people who told him to kill himself wanted him gone, and leaving gives them that.

He has something rare: tenacity. He stuck with one game for five years, the way I have stuck with SimCity for thirty-five. That proves to any publisher, investor or employer that he can commit to a long project and finish it. The game industry needs people like that, and his name is now known for exactly that quality.

AI tools are tenacious too. That makes them a good match for the last stretch of a game, which is testing, debugging, measuring and tuning:
- They write tests and run them.
- They chase bugs without getting tired.
- They write measurements and use them to tune code over and over.

For example, this week Claude and I took a scene with 256 animated Sims in [VitaMoo](https://vitamoo.space/), our open-source Sims character renderer for the browser, from 48 to 120 frames a second. We checked every step of the optimization against the original code ([the change](https://github.com/SimHacker/MicropolisCore/commit/44ed5b3)). For one person without a staff, that last stretch can take years by hand. The same tools also help with promoting a game, answering players, and turning their feedback into improvements.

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

## Good points from the discussion

- **Michael Sanchez** drew the clearest line: copying is "I'm gonna make what that guy made"; influence is "I like what that guy made, I'm going to make my own version." Courts have used the same line. In [Tetris Holding v. Xio](https://en.wikipedia.org/wiki/Tetris_Holding,_LLC_v._Xio_Interactive,_Inc.) (2012), a clone that reproduced Tetris's look was found to infringe, though the rules of Tetris themselves are free.
- **Shiri Solomon Bailem** explained copyright, patents and trademarks carefully, and corrected herself in public when she got a detail wrong. **Jeff Whyte** corrected me: some game mechanics are patented.
  - Warner Bros. holds [US 10,926,179](https://www.patentarcade.com/2021/02/warner-brothers-granted-patent-for-nemesis-system-from-middle-earth-video-games.html) on the Nemesis system.
  - Sega sued over Crazy Taxi's guide arrow under [US 6,200,138](https://www.patentarcade.com/?p=902).
  - Shiri's two fixes for patents are a properly funded patent office and a use-it-or-lose-it rule. Both are good ideas, and the Nemesis patent, sitting unused, is an example of why.
- **Mustafa Sarikaya** put the basic rule in a sentence: you cannot copyright an idea.
- **Andreas Schoerk** and **Mark Borok** pointed out that a clean-room reimplementation is legal. The industry has done this for decades, starting with the [IBM PC BIOS clones](https://en.wikipedia.org/wiki/Clean_room_design). Mark also observed that, legally, an AI is a tool used by a person, like a hired reverse engineer, so the person is responsible.
- **Jesse Thacker** said Hightower could have made his point by comparing SPGP with the older games it honors, without copying Rozz's own game. I agree.
- **Robert Godfrey** asked the designer's question: how does it actually play, and is it fun? That is where the work of a game is. Hightower said he never booted his copy.
- **Jonathan Thompson** explained why the copy was easy: racing games have been made so many times that models have seen countless examples. When someone said AI does mathematics on its own, he noted that mathematicians do that work with the models. I work the same way.
- **Oliver Twist** and **Adam Werth** pointed out that nobody in the thread knows why SPGP took five years. One person with a job and a life works on a different schedule from a studio.
- **Kyle Hodges** said his objection to AI is "the severe lack of empathy demonstrated by AI's biggest advocates." The messages Rozz received prove his point. People who advocate for AI, me included, should be the first to say so.
- **Vojtěch Matouš** raised jobs: if nobody cares what tool wrote the code, who cares about programmers losing work? My answer is to teach as many people as possible, kids especially, to use these tools to make their own things.
- **Tim Luther Lewis** said knowing how to make things is important in itself. That is the whole idea behind constructionist education, below.
- **Clay Pierce** noted that you still review every change before it goes in. Using AI doesn't move responsibility off the programmer.
- **Steven Ioselev** builds city-wide augmented reality, including a hedge maze spanning downtown Portland. He asked the right question: who is holding the tool?
- **Étienne Côté** bought SPGP to support an indie developer even though he doesn't play racing games. That was the best response in the thread.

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

**Try it yourself, free, in your browser.** I learned Lisp and played Zork on the MIT-AI Lab's PDP-10 when I was in high school. With Claude's help, I wrote an emulator that runs that same system:
- [Logo](https://hyperties.org/machine/languages/logo/)
- [MacLisp](https://hyperties.org/machine/languages/maclisp/)
- [the original Zork in MDL](https://hyperties.org/machine/games/zork/)
- [SimCity in PostScript on the NeWS window system](https://hyperties.org/machine/systems/news-workstation/simcity-hyperlook/detroit/)
- [multiplayer SimCity on X11](https://hyperties.org/machine/systems/news-workstation/simcity-x11/play/)

Play [Micropolis](https://micropolisweb.com/), then read [its source](https://github.com/SimHacker/MicropolisCore), copy it, and make your own city game. If you make something, tell me; I'd love to see it.

Related: [AI and old machines: where I stand](AI-AND-OLD-MACHINES.md), and the other essays and designs in [this folder](README.md).

More about me and my work: [Wikipedia](https://en.wikipedia.org/wiki/Don_Hopkins) · don@DonHopkins.com
