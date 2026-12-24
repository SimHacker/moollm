# 🎮 Adventure 4: The Gezelligheid Grotto

The main MOOLLM world: a text adventure in which every room is a folder and every object and
character is a file. It has a pub (the Gezelligheid Grotto, from the Dutch word for coziness),
a garden, a kitchen, a costume shop, a dark maze, a street of shops, and the characters who
live there. You play it by opening the repository in an AI coding editor and typing commands;
the model reads the files and plays the world.

## How characters are built

adventure-4 is built on [Soul City](../../skills/soul-city/), a reusable setting of rooms,
streets and shops. In Soul City a character is a body with a location and an inventory, plus a
"soul": the part that persists and carries the character's identity, which can hold one or more
minds. [`skills/soul-city/SOUL-MODEL.md`](../../skills/soul-city/SOUL-MODEL.md) explains the
layers. The skills involved: [`character`](../../skills/character/) ·
[`soul`](../../skills/soul/) · [`mind`](../../skills/mind/) · [`room`](../../skills/room/) ·
[`vehicle`](../../skills/vehicle/). The street's central square is
[`street/lane-neverending/e2/soul-plaza/`](street/lane-neverending/e2/soul-plaza/).

## 🌍 Overview

- **Characters in folders**: each character has its own folder, with a `CHARACTER.yml` file and anything else that belongs to them
- **The Cat Cave**: a small cabinet in the pub that is much bigger inside, home to 10 cats
- **The Pie Menu Round Table**: a table for debates, with seats named by compass direction
- **The Gong of Gezelligheid**: a gong for pausing a conversation or ending one
- **Marieke the budtender**: runs the pub's cannabis counter, as in an Amsterdam coffeeshop

## 📁 Structure

```
adventure-4/
├── ADVENTURE.yml           # Simulation state (turn, flags, party)
├── LOG.md                  # Summary table of turns
├── TRANSCRIPT.md           # The story as narration
├── README.md               # This file
│
├── characters/             # One folder per character
│   ├── real-people/        # Characters based on real people (don-hopkins, richard-bartle, ...)
│   ├── fictional/          # Invented characters (bumblewick-fantastipants, marieke, ...)
│   ├── animals/            # Cats, dogs, a monkey, turtles, a worm
│   └── robots/, abstract/, liminal/
│
├── personas/               # Identities a character can put on
│   └── captain-ashford.yml # Captain Ashford, the grue slayer
│
├── garden/                 # Back garden: where you start, and where the lamp is
├── kitchen/                # Mother's note, the fridge, the ACME catalog
├── coatroom/               # Costume shop with Maurice's mirror
├── pub/                    # The Gezelligheid Grotto
│   ├── bar/cat-cave/       # The Cat Cave
│   ├── pie-table.yml       # Round table with addressable seats
│   ├── gong.yml            # The gong
│   └── menus/              # Drinks, snacks, games and the cannabis menu
├── street/                 # Lane Neverending and its shops
├── forest/                 # The meadow
├── maze/                   # Ten dark rooms and a crystal cave
├── end/                    # The treasury
└── home/                   # Where you finish
```

## 🎯 Goals

[Mother's note](kitchen/mothers-note.yml) on the kitchen table asks you to:

1. **Find treasure** somewhere past the maze
2. **Bring gold home**
3. **Come home safely**

Replying to the note, with whatever promises you choose to make, is part of the game.

## 🗺️ World map

```mermaid
flowchart TB
    subgraph VICTORY["🏠 HOME"]
        HOME[Goal!<br/>Return with treasure]
    end
    
    subgraph DEPTHS["🏛️ THE DEPTHS"]
        TREASURY["💎 TREASURY<br/>Treasure awaits"]
        
        subgraph MAZE_AREA["🌑 THE MAZE (DARK!)"]
            direction LR
            A[A] --- B[B] --- C[C]
            D[D] --- E[E] --- F[F]
            G[G] --- H[H] --- I[I]
            J[J] --- GARDEN["🌿 Garden"]
            CRYSTAL["💎 Crystal<br/>Cave"]
        end
    end
    
    subgraph HUB["🚪 THE HUB"]
        direction LR
        KITCHEN["🍳 KITCHEN<br/>Mom's note<br/>Fridge, ACME catalog"]
        START["⭐ GARDEN (start)<br/>🪔 LAMP"]
        COATROOM["🎭 COATROOM<br/>Maurice's mirror<br/>Personas"]
    end
    
    subgraph GROTTO["🍺 THE GEZELLIGHEID GROTTO"]
        PUB_MAIN["🏮 Main Floor<br/>Pie Table, Gong<br/>Fireplace, Seating"]
        
        subgraph PUB_WINGS["   "]
            direction LR
            BAR["🍸 Bar<br/>Marieke"]
            CATCAVE["🐱 Cat Cave<br/>TARDIS-like<br/>10 cats"]
            STAGE["🎭 Stage<br/>Palm's nook"]
            ARCADE["🕹️ Arcade"]
            GAMES["🎲 Games"]
        end
        
        subgraph PUB_VERTICAL["   "]
            direction TB
            ROOFTOP["☀️ Rooftop"]
            ATTIC["🧹 Attic"]
            BASEMENT["🍷 Basement<br/>Cellar"]
        end
    end
    
    subgraph CHARS["👥 CHARACTERS"]
        direction LR
        CHAR_DIR["📁 characters/<br/>real-people/<br/>animals/<br/>fictional/"]
    end

    HOME -.-> TREASURY
    TREASURY --> MAZE_AREA
    MAZE_AREA --> START
    KITCHEN <--> START
    START <--> COATROOM
    START --> PUB_MAIN
    PUB_MAIN --- BAR
    PUB_MAIN --- CATCAVE
    PUB_MAIN --- STAGE
    PUB_MAIN --- ARCADE
    PUB_MAIN --- GAMES
    PUB_MAIN -.-> ROOFTOP
    PUB_MAIN -.-> ATTIC
    PUB_MAIN -.-> BASEMENT
    
    style HOME fill:#90EE90,stroke:#228B22,stroke-width:3px
    style START fill:#FFD700,stroke:#DAA520,stroke-width:3px
    style TREASURY fill:#FFD700,stroke:#DAA520
    style MAZE_AREA fill:#1a1a2e,color:#fff
    style PUB_MAIN fill:#8B4513,color:#fff
    style CATCAVE fill:#DDA0DD
    style STAGE fill:#FF69B4
    style CRYSTAL fill:#E0FFFF
    style GARDEN fill:#98FB98
```

**Legend:** solid lines are ordinary exits; dotted lines go up or down.

## ✨ Features

### 🥧 The Pie Menu Round Table

An eight-sided table with seats named by compass direction (N, NE, E, SE, S, SW, W, NW).

- **Addressable seats:** `pub/pie-table.yml#SW` refers to one seat
- **Robert's Rules** for running a debate
- **SUMMON_PANEL**: fills the seats with characters who hold different views on a topic
- **MUSICAL_CHAIRS**: a game of musical chairs around the table; the last one seated wins

### 🔔 The Gong of Gezelligheid

| Strikes | Effect |
|---------|--------|
| 1 | All conversation pauses |
| 2 | Emergency interrupt |
| 3 | Ends a failing performance or a stuck debate, as on *The Gong Show* |

### 🐱 The Cat Cave

A small wooden cabinet that is bigger on the inside.

- **Outside:** 60 cm × 40 cm × 50 cm
- **Inside:** at least 50 meters, possibly endless
- **Residents:** Terpie, Stroopwafel and their 8 kittens, each named after a terpene
- **Areas:** Vestibule, Nap Zone, Great Hall, The Depths

### 🌿 The cannabis counter

Marieke van der Berg runs the budtending station.

- **Menu:** strains with MOOLLM-themed names
- **Effect:** each strain gives a temporary effect on the character (a "buff")
- **Her line:** "Gezelligheid cannot be translated, only experienced."

## 📜 Session logs

| File | Purpose |
|------|---------|
| **[LOG.md](./LOG.md)** | Summary table: turns, locations, files changed |
| **[TRANSCRIPT.md](./TRANSCRIPT.md)** | The story as narration, with YAML objects and diagrams |

This README describes the world and doesn't change during play. Play is recorded in LOG.md
and TRANSCRIPT.md.

## 🧬 Earlier adventures

The earlier worlds are kept in [examples/old/](../old/):

| Adventure | Hero | What happened |
|-----------|------|-------------|
| [1](../old/adventure-1/) | *(template)* | The first version of the world |
| [2](../old/adventure-2/) | **Captain Ashford** | Killed the grue with cheese and kept all 8 promises |
| [3](../old/adventure-3/) | **Don Hopkins** | Built the structure of the world and met the cats |
| 4 | *(you)* | This world |

## 🎬 Quick start

```
> GET LAMP              # In the garden. Don't go into the maze without it.
> GO WEST               # The kitchen
> READ NOTE             # Mother's note. Make promises and write back.
> GO EAST               # Back to the garden
> GO NORTH              # The pub: meet Marieke, visit the Cat Cave
> GO SOUTH              # Back to the garden; south again is the maze
```

## 🎞️ Picture galleries

The world has 14 slideshows with more than 100 generated images, each with captions and the
prompts it was made from.

**[📋 Slideshow index](../../indexes/SLIDESHOWS.md)**: every slideshow, with a description.
**[🌀 All slideshows in story order](./MASTER-SYNTHESIS-SLIDESHOW.md)**

**Some of them:**
- [The ACME Heist](./street/lane-neverending/leela-manufacturing/lobby/acme-heist-footage/SLIDESHOW.md) (10): security camera pictures of a break-in
- [Donna's Selfies](./characters/fictional/donna-toadstool/selfies/SLIDESHOW.md) (11): the same heist from the control room
- [Don's MINE to OURS](./characters/real-people/don-hopkins/selfies/SLIDESHOW.md) (7): Don's rabbit character learns to share
- [The Great Picnic](./forest/meadow/picnic-footage/SLIDESHOW.md) (21): a picnic in the meadow

---

## 📚 References

| Resource | Purpose |
|----------|---------|
| [ADVENTURE.yml](./ADVENTURE.yml) | Simulation state |
| [skills/](../../skills/) | Game mechanics |
| [kitchen/mothers-note.yml](./kitchen/mothers-note.yml) | Mother's letter, which sets up the game |
| [pub/README.md](./pub/README.md) | The pub, its cat family and menus |
