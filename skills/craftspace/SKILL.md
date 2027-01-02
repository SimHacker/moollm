# CraftSpace

A CraftSpace shows a collection as a space you move through: every item a picture on a plane you
pan and zoom, searches as magnets that pull what matches them, things you can grab, push and
throw. This skill is how to make one from any collection, and keep it.

The tools are in [WillWrightShowForFood/packages/craftspace](https://github.com/SimHacker/WillWrightShowForFood/tree/main/packages/craftspace).
Its first instances are [CatSpace](https://hyperties.org/machine/cats/catspace/) and SeminarSpace.

## The parts

- **A collection list in git**, `COLLECTION.yml` (CatSpace's is `CATSPACE.yml`): the collection's
  id, title and room, its facets, and its items. YAML Jazz: comments say why, and are read by
  people and models alike. It names this skill as a parent: `inherits: [craftspace]`.
- **Media out of git**, in a directory on the working machine and on the server's data volume:
  small pictures for the space (480 pixels), large ones for the pages, and videos or audio.
- **A room** in a catalog that runs it: `runs: { machine: craftspace, collection: /packs/craftspace/ID/, facet: ..., facets: [...] }`.
- **A pack**, built from the list and the media: `things.json`, `media/`, `full/`, `pages/`, an
  atlas of thumbnails, and an optional `arrangement.json`.

## An item

Every item is a picture with words, whatever kind of thing it is. The fields, all optional but
`id` and `title`:

| Field | What it is |
|---|---|
| `id` | lower case, unique, big-endian: `1996-04-26-will-wright`, `nelson-blep-on-the-couch` |
| `file` | its picture in the media directory: a photo, a video's still, a title card |
| `title`, `label` | the full title, and a short one for the space |
| `kind` | photo, video, audio, meme, talk, book: anything |
| facets | any facet the collection declares: `cat`, `year`, `speaker`, `topic`... one value or a list |
| `keywords` | the standard words a search should find, the same every time |
| `caption` | what's in it, in plain words |
| `paragraphs` | more text for its page: an abstract, a bio, a story |
| `embed` | a player to show in an iframe: YouTube's `/embed/` form, a library's player |
| `media_url` | the file itself: an mp4, an mp3; the page plays it |
| `source`, `source_label` | where it came from |
| `credit`, `rights` | whose it is, and on what terms |
| `links` | more links: `{ url, label }` |
| `sources` | where the media comes from: `{ kind, page, file, size, rights, checked, there }` |
| `mirrors` | its copies, in order of preference: `{ kind, url, checked, there }` |
| `captions` | its transcript or captions in git: `{ file, from, proofread }`; corrections go out to every mirror |
| `date`, `year` | when |
| `reviews` | what people think of it: `{ by, name, date, text, picture }`, the reviewer's own words; every item can be reviewed |
| `said` | what someone said about it in a talk: `{ at, video, words, by, transcript }`, the words with links to that moment in the video and in the talk's transcript; `by` defaults to the collection's `said_by`, `transcript` to its `said_transcript` plus `#t-<seconds>` |
| `transcript` | a proofread transcript of the thing's video, linked beside it on its page (YouTube has no link that opens its own transcript) |
| `related` | what it led to, or goes with, in the collection: a list of ids, or `{ id, why }`; drawn as lines between them, with an arrow toward the one it led to |
| `dup_of` | a near repeat of another item, kept in the list, left out of the space |

A collection adds whatever else it needs; the pack keeps what it knows and ignores the rest.

## Naming one

CraftSpace is meant to be white labeled: anyone can use it for whatever they collect, and call
their collection whatever they like. The Machine Room's own collections mostly take a -Space name
(MachineSpace, SciFiSpace, CatSpace, SeminarSpace, CrackSpace, DemoSpace, HackSpace, HyperSpace,
NeWSSpace), because they interlink and the names work together. That is a convention, not a rule.
The Reading Room, the collection of a person's posts, keeps a general name on purpose, at the
level of "blog" rather than one person's blog, so anyone who clones it can keep the name and put
their own writing in it. Paths and ids are lower case (`crackspace`, `reading-room`); the title
people see is whatever reads best.

## Making one

1. **Gather.** The media into its directory, the list started: by hand, from a catalog, or by a
   script that reads a source (`seminarspace.py` reads a site, a tape catalog and a repository).
2. **Describe.** For pictures that have no description, look at each one and write its title,
   caption, facets and keywords, in the collection's voice, from a shared keyword list
   (`media-stubs.mjs` lists what's new). Consistent words are what make the magnets work.
3. **Pack.** `node packages/craftspace/scripts/media-pack.mjs COLLECTION.yml SMALL_DIR FULL_DIR`.
4. **Arrange.** Choose starting magnets that each pull a good share and leave the rest in the
   middle; settle and save an arrangement (`spacecraft-export.mjs` shows how).
5. **Upload.** `bash packages/craftspace/scripts/craftspace-packs-upload.sh`: the atlases, then
   only what changed, by rsync, to the server's data volume.
6. **Room.** A room in the catalog that runs it, and deploy.

## Keeping it

Media disappears. Keep copies: the metadata declares an item's sources and mirrors, a check
updates whether each is still there, and captions corrected in git go out to every mirror.


Add items to the list and their media to the directory, describe them, pack and upload again.
Correct a description by editing its YAML: every change is a diff someone can review.
