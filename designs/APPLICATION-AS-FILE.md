# The application is a file too

**Author:** Don Hopkins
**Date:** December 2026
**Part of:** [Files, souls and machines](DIGITAL-TOPOLOGY-REPLY.md), a reply to Orion Reed's ["Digital Topology & Economic Power"](https://www.orionreed.com/posts/app-file-topology/)

What happens to lock-in when the program sits in the same repository as the data, as text, with the same history. And what files and git still don't settle.

## moollm: the application is a file too

Orion Reed describes two kinds of enclosure: a format only one program can read, and an application that swallows the file. Both work on the line between application and file. moollm
removes that line in the user's favour.

moollm treats a git repository as a world that people and language models share, like a
text adventure or a MUD. Directories are rooms, files are the objects in them, and
characters are files a person or a model can play. The programs, which moollm calls skills,
are Markdown and YAML that the model reads and follows, the way an interpreter runs a
program. So the program sits in the same repository as the data, in the same plain text,
under the same history. iTunes absorbed your music into its library. Here, your repository
holds the program along with everything else.

That answers the end of his essay in a specific way. The things he says can't be exported
have no other place to live:

- **Relations** are links between files.
  [DIRECTORY-AS-OBJECT.md](../kernel/DIRECTORY-AS-OBJECT.md) puts it as "the filesystem IS the
  object graph."
- **Versions** are the git log ([GIT-AS-FOUNDATION.md](GIT-AS-FOUNDATION.md)).
- **Authorship** is in the commits.
- **Collaborative context** is kept as files: play sessions, decisions, correspondence.

A clone takes all of it, because there was never a separate store to leave behind. A fork is
both the train-set hobby model Will described (one person adds a skill, another a room, a
third a character, and they send pull requests;
[GITHUB-AS-MMORPG.md](GITHUB-AS-MMORPG.md)) and the right to leave: if the main repository
goes bad, every fork is a complete world.

Two places where his critique still bites, and what we do about them:

1. **GitHub's own database.** Issues, pull request reviews, discussions and stars are rows on
   GitHub's servers, not in git, and a clone doesn't carry them. That's internalization at
   the community layer. Our rule is that anything that matters gets committed as a file,
   not left only in a thread.
2. **The interpreter.** Skills are plain text, but what runs them is usually a hosted model,
   so the dependency moves from the data to the interpreter. Skills are written as ordinary
   prose that any capable model can follow; moollm runs today in both Cursor and Claude Code.
   The rule is never to depend on one vendor's model in a way another model couldn't pick up
   from the text alone. And the model's share is meant to shrink. Skills grow by
   [play-learn-lift](../skills/play-learn-lift/README.md): play a task by hand with the model,
   learn which parts repeat and come out the same every time, then lift those parts into
   TypeScript or Python scripts (or, lord forbid, Bash scripts), modules and command-line
   wrappers that run with no model at all. TypeScript is preferred: the same module runs in
   Node or the browser, and other modules, screen angels and pages can import it and build
   on it, where a Python or Bash script can only be run from outside. What's left for the
   model is the judgment, and everything deterministic becomes ordinary code in the
   repository, which runs anywhere, with no model at all.

## Files are not sufficient: agreed

A week after the essay Reed wrote that applications should become *users* of data rather than
*containers* for it, the way IBM was made to unbundle software from hardware in the late
1960s. When the replies turned to files, he said filesystems are not entirely the point,
and not sufficient. I agree, and moollm is built on that difference.

A bare file is no better a container for your relational structure than an export is. What
makes the repository sufficient is three things on top of the files: the history and
authorship git keeps; links between files, so the relations are data too; and programs that
are themselves files in the same tree. In moollm a skill reads and writes the world's files
and owns none of them. Delete every skill and the world is still there, readable by a person
or by the next program. That is his "applications as users of data", with the application
unbundled down to a text file you can read.

What files and git don't settle is governance: who may merge, who decides what a shared
character may become, how a commons of souls is run. Forks give everyone the right to leave,
which disciplines whoever runs the main repository, but the right to leave isn't a
governance framework. Soul City's
[membership model](https://github.com/SimHacker/WillWrightShowForFood/blob/main/catalogs/soul-city/membership-model.md)
and [publish gates](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/don-hopkins/sources/qgcon-inclusivity-paper/soul-city-soul-saver-thesis.md)
are our first attempt, and it's the part I'd most like criticized.
