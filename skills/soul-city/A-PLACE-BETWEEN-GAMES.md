# Soul City: a place between games

**Author:** Don Hopkins
**Date:** December 2026
**Part of:** [Files, souls and machines](../../designs/DIGITAL-TOPOLOGY-REPLY.md), a reply to Orion Reed's ["Digital Topology & Economic Power"](https://www.orionreed.com/posts/app-file-topology/)

Why characters should live in files nobody can switch off, where the name comes from, and which games the first bridges go to.

## Soul City: Will's idea, held in files

[Soul City](README.md) is a place between games where characters can live
when the games they came from are gone, and a protocol for moving them across save-file
borders. It's named after Soul City, North Carolina, the Black-led planned town Floyd
McKissick founded in 1969. Its surprising ally was Richard Nixon: in 1972 his administration
made it one of thirteen projects in HUD's New Communities program, with $14 million behind it,
the first new town in America built with federal backing by a Black-led developer. Senator Jesse
Helms attacked it for years and forced a federal audit that froze its funding; the audit
cleared it, but the damage was done, HUD pulled out in 1979, and the town was foreclosed
([the namesake](https://github.com/SimHacker/WillWrightShowForFood/blob/main/repo-shows/will-wright-premiere/soul-city-namesake.md)).
Ours can't be shut down that way: there's no single copy that one owner, company or server controls.

A soul is a directory of YAML and Markdown. A person can read it, a program can parse it, and
a language model can play it. The pieces:

- [SOUL-MODEL.md](SOUL-MODEL.md): what a soul, a mind and a persona are.
- [SOUL-BRIDGES.md](SOUL-BRIDGES.md): the two gates a shipped game's save
  file has, and how a character crosses them.
- [PORTABLE-NPCS.md](PORTABLE-NPCS.md): how characters from different
  games share one world without knowing about each other in advance. Creatures from three
  old text adventures (Hunt the Wumpus from 1973, Zork, and Colossal Cave Adventure) already
  live together in one maze this way.
- [IMPORTS-AND-EXPORTS.md](IMPORTS-AND-EXPORTS.md): a character keeping a
  live link to a value in a game's save, such as a household's funds.
- [THE-UPLIFT.md](THE-UPLIFT.md): the story of one Sim, saved on a USB
  stick in 2001, waking up in Soul City.

The software side is in MicropolisCore
([soul-city.md](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/soul-city.md)),
and the creator catalogs, bridges and community plans are in Will Wright Show For Food
([Soul City catalog](https://github.com/SimHacker/WillWrightShowForFood/blob/main/catalogs/soul-city/README.md),
[the data-portability theme](https://github.com/SimHacker/WillWrightShowForFood/blob/main/bits/theme-data-portability-crown-jewel/theme-data-portability-crown-jewel.md)).
The first bridges go to games whose makers still let players share: Tiny Life first, then
others. Bridges read files the player already holds; they don't break anyone's protection.

Soul City is also what drives the Machine Room: the emulators are there so old characters can
be read out of the disks they live on, by their own programs, running. Three bridges are
partly built
([the cabinet's Apple \]\[ bridges](https://github.com/SimHacker/WillWrightShowForFood/tree/main/packages/cabinet/src/apple2)).
A Little Computer Person's record comes out of his house disk and goes back into another, on
the Apple ][ and the Commodore 64. Timothy Leary's Mind Mirror's saved minds are decoded and
written back. Wizardry's characters and scenario are read and written through the game's own
record layout on its Pascal disk.

Little Computer People is the furthest along: its screen angel already moves him in, talks with
him and looks after him. The next step is an API the bridge uses to read and write everything
that makes him who he is, his dog included: the whole record exported, translated to YAML a
person can read, and imported back so it round-trips unchanged. Every game's characters get
the same treatment, and Soul City's
[endosymbiosis](CHARACTER-ENDOSYMBIOSIS.md) is how a soul carries what it
brought from each game it has lived in.
Next are Tiny Life and Will's Proxi, which already exports to Minecraft: exchanging souls
between them and Soul City is planned, and I've talked it over with Ell, who wrote Tiny Life,
and with Will, who likes the idea.
