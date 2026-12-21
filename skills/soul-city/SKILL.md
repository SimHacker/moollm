---
name: soul-city
description: Place prototype between games: rooms, shops, tools, objects; souls walk here
license: MIT
tier: 1
related: [soul, mind, character, persona, room, object, vehicle, adventure, micropolis, incarnation, party, inventory, memory-palace]
tags: [moollm, soul-city, prototype, place, city, map, rooms, roads, shops]
---

# Soul City

A reusable place prototype: rooms, roads, shops, tools, objects, plazas and
vehicles. Souls walk here ([soul](../soul/)). It is the shared hub that bridged games trade
through, and it sits between games.

Human entry: [README.md](README.md) → [SOUL-MODEL.md](SOUL-MODEL.md)

Inspiration: Will Wright's 1996 Stanford lecture, where he named data portability as the
thing he was working on and then demoed an unreleased Dollhouse by loading a SimCity city into
it ([lecture notes](../../designs/sims/sims-will-wright-microworlds-1996.md)).

## Grain

```mermaid
flowchart TD
    soul["skills/soul/: continuity body, zero or more minds"]
    city["skills/soul-city/: rooms, shops, tools"]
    map["Instance map: concrete rooms, roads, plazas, shops"]
    inhabitant["Soul + minds + character; bridges to other games"]
    soul -->|Instantiate / compose| map
    city -->|Instantiate / compose| map
    inhabitant -->|Inhabit| map
```

## Contents

- Rooms, roads, maps, plazas: the spatial index
- Shops, tools, objects: what the city offers its inhabitants
- Vehicles: movable places that characters can occupy
- Souls: citizens and visitors; each authors its own mind graph
- Parties: groups of souls traveling together

## Cross-game

Souls may bridge to characters, personas, and minds in other games. Each game keeps its own
organization: one mind per game, kept as an organelle (a part of a character in that game's own
format, not converted to a common one).
See [incarnation](../incarnation/) for the grant and author architectures.

Two kinds of crossing at a save-file border, and they are different primitives:

| Gate | Who crosses | Received as |
|------|-------------|-------------|
| Hydraulics | A displaced population | A conserved quantity: `measure` / `drain` / `squirt` |
| Role gate | A named traveler | An office, a byline, a seat |

The act is called transmigration, and we don't call it import or export. Souls are travelers,
and most are refugees (from delisted games, retired servers and formats locked on purpose), so
the statuses that apply are the ones borders use: traveler, expat, immigrant, refugee. A soul
is never cargo.

Identity rule: fork and sync, never transport. Both sides stay alive; shared fields sync;
the soul is saved before any ending is played. Conservation means nobody vanishes at the border,
and no soul is returned to a world that can no longer hold it.

Media pages are a separate interoperability layer: capture and caption do not
require a save parser, although capture availability and permissions still
apply. Pages use Dublin Core metadata and form a graph. Linear albums,
slideshows, and books are selected routes through that graph, not its only
storage structure. Users can also author pages without a source game.

Planned content tools consume pages and routes, attach target-specific build
metadata, and generate or update game objects. Keep stable source IDs,
generated object IDs, and save-placement records separate. Rebuilding an
object should reuse its allocated ID; changing instances in saves requires
an explicit placement/update operation. Preserve unknown metadata, disclose
lossy conversions, and check rights before publication or redistribution.

Protocol: [SOUL-BRIDGES.md](SOUL-BRIDGES.md). Luggage: [SOUVENIRS.md](SOUVENIRS.md).
Terms: [GLOSSARY.md](GLOSSARY.md). World-to-world travel that doesn't involve a save file:
[PORTABLE-NPCS.md](PORTABLE-NPCS.md).

## Instances

| Instance | Role |
|----------|------|
| [`examples/characters/robin/`](examples/characters/robin/) | Worked SOUL-MODEL character: body, persona, soul, three minds |
| [`examples/adventure-4/`](../../examples/adventure-4/) | Bootstrap seed you can walk through; three imported games interoperating |
| [`examples/soul-city/`](../../examples/soul-city/) | Sims-citizen seed |
| [MicropolisCore](https://github.com/SimHacker/MicropolisCore) | Design and implementation: product, roadmap, bridge SDK |
| [Soul City catalog](https://github.com/SimHacker/WillWrightShowForFood/tree/main/catalogs/soul-city) | Platform layer: object shops, content pipeline, GUID registry, distribution and rights |

## Bound documents

MOOLLM-side machinery underneath the soul files:
[object-system/](../../designs/object-system/) ·
[LATENT-SPACE-INHERITANCE.md](../../designs/object-system/LATENT-SPACE-INHERITANCE.md) ·
[ENDOSYMBIOSIS.md](../../designs/object-system/ENDOSYMBIOSIS.md) ·
[sims-design-index.md](../../designs/sims/sims-design-index.md)

MicropolisCore-side design and implementation:
[soul-city.md](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/soul-city.md) ·
[characters-as-hydrogen.md](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/characters-as-hydrogen.md) ·
[roadmap](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/soul-city-uplift-roadmap.md) ·
[role sheets](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/micropolis-role-sheets.md) ·
[peer games](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/federation-peer-games.md) ·
[pet shop](https://github.com/SimHacker/MicropolisCore/blob/main/documentation/designs/pet-shop-soul-surgery.md) ·
[sims-io](https://github.com/SimHacker/MicropolisCore/tree/main/packages/sims-io) (field mapping, TypeScript) ·
[vitamoo](https://github.com/SimHacker/MicropolisCore/tree/main/packages/vitamoo) (layered resource I/O) ·
[soul-angel modules](https://github.com/SimHacker/MicropolisCore/tree/main/apps/screen-angel/modules/soul-angel)

Vocabulary mapping between the two repos: [README.md](README.md#one-vocabulary-two-repos).

## Public entry

[skills/soul-city/](https://github.com/SimHacker/moollm/tree/main/skills/soul-city)

## Part of MOOLLM

[README](../../README.md) · [skills/](../) · [INDEX.yml](../INDEX.yml)
