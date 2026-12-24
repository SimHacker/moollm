# Slideshow Index

Picture galleries made in the adventure world: 14 slideshows with more than 100 generated images.
Each picture has a caption and the prompts it was made from, and each slideshow tells part of
a story.

## The main story

| Slideshow | Images | What it shows |
|-----------|--------|-------|
| [The ACME Heist](../examples/adventure-4/street/lane-neverending/leela-manufacturing/lobby/acme-heist-footage/SLIDESHOW.md) | 10 | Security camera pictures of a failed break-in, with cartoon physics, tunnels that keep multiplying, and a fire. |
| [Donna's Surveillance Selfies](../examples/adventure-4/characters/fictional/donna-toadstool/selfies/SLIDESHOW.md) | 11 | The same heist seen by Donna Toadstool from the control room. |
| [Post-Heist Fellowship](../examples/adventure-4/pub/photos/post-heist-fellowship/SLIDESHOW.md) | 4 | Back at the pub after the heist, where the rivals make up. |
| [Don's MINE to OURS](../examples/adventure-4/characters/real-people/don-hopkins/selfies/SLIDESHOW.md) | 7 | Don's character, now a rabbit, goes from claiming the treasure vault to agreeing to share it. |

## Rooms that travel

| Slideshow | Images | What it shows |
|-----------|--------|-------|
| [Study Arrival Footage](../examples/adventure-4/street/lane-neverending/leela-manufacturing/lobby/study-arrival-footage/SLIDESHOW.md) | 8 | Richard Bartle's study appears in the Leela Manufacturing lobby, drawn as a cutaway like rooms in The Sims. |
| [The Great Picnic](../examples/adventure-4/forest/meadow/picnic-footage/SLIDESHOW.md) | 21 | A picnic in the meadow that goes wrong, with tacos, flowers shaped like pie menus, and a tornado. |

## Lane Neverending

| Slideshow | Images | What it shows |
|-----------|--------|-------|
| [Lane Neverending Photo Album](../examples/adventure-4/street/lane-neverending/slideshow/SLIDESHOW.md) | 5 locations | The street: NO AI Tower, Leela Manufacturing, the ACME tunnel, the Gezelligheid Grotto pub, and Seymour Blooms. |
| [ACME Tunnel Temporal Views](../examples/adventure-4/street/lane-neverending/leela-manufacturing/lobby/acme-tunnel-temporal-views/SLIDESHOW.md) | 4 | The same wall at different times, never broken through. |

## Character portraits

| Slideshow | Images | What it shows |
|-----------|--------|-------|
| [Selfies from Essex](../examples/adventure-4/characters/real-people/richard-bartle/study/selfies/SLIDESHOW.md) | 8 | Don, the simulated Richard Bartle, and Heuristic the dragon in Bartle's study. |
| [Palm's Portrait Session](../examples/adventure-4/pub/stage/palm-nook/study/palm-portrait-session/SLIDESHOW.md) | 1 | Palm at their desk, painted in the style of the Dutch Golden Age. |
| [Rocky and Friends](../examples/adventure-4/pub/rooms/room-4/rocky-and-friends/SLIDESHOW.md) | 8 | Rocky, a boulder character, in seven art styles. |

## The pub

| Slideshow | Images | What it shows |
|-----------|--------|-------|
| [Don's Pub Photos](../examples/adventure-4/pub/photos/dons-pub-photos-2026-01-19/SLIDESHOW.md) | 8 | An afternoon and evening at the pub, with cats, puppies and unlikely guests. |
| [Dusty Attic Art Styles](../examples/adventure-4/pub/attic/dusty-attic-art-styles/SLIDESHOW.md) | 7 | The same attic in seven art styles, from the *Monster Manual* to modern ones. |
| [Telescope Constellation Views](../examples/adventure-4/pub/rooftop/telescope-constellation-views/SLIDESHOW.md) | 2 | The view through the rooftop telescope, with skills drawn as stars in constellations. |

---

## How the pictures are made

```
two prompts → image generator → image → model describes the image → notes added to the YAML
     ↑                                                                        ↓
     └────────────── does it match what was intended? if not, try again ──────┘
```

1. **Describe the scene**: a YAML file lists the scene's characters, objects and what has happened so far. See [skills/yaml-jazz/](../skills/yaml-jazz/) for how comments in these files carry meaning.
2. **Write the prompt**: the scene is described twice, once as structured YAML and once as prose, and both go to the image generator. The [visualizer skill](../skills/visualizer/) calls this "semantic stereo vision".
3. **Generate the image**: [skills/visualizer/](../skills/visualizer/) renders it.
4. **Describe the result**: [skills/image-mining/](../skills/image-mining/) has the model look at the picture and record what is in it.
5. **Keep surprises**: details the generator added that weren't asked for become part of the story.
6. **Repeat**: each new picture is prompted with everything known from the earlier pictures and their descriptions.

Each slideshow follows the format in [skills/slideshow/](../skills/slideshow/).

---

**All in one**: [MASTER-SYNTHESIS-SLIDESHOW.md](../examples/adventure-4/MASTER-SYNTHESIS-SLIDESHOW.md) combines all the slideshows in order of the story.
