# Jobs

A **job** is a piece of work a [worker](Workers) can do. Workers find jobs on their own within 32
blocks. All you have to do is set up the blocks.

| Job | Who does it | Status |
|---|---|---|
| [Light furnaces](#light-furnaces) | Kindling | Working |
| [Harvest crops](#harvest-crops) | Gathering | Working |
| [Plant crops](#plant-crops) | Planting | Working |
| [Plant nether wart](#plant-nether-wart) | Nether | Working |
| [Chop trees](#chop-trees) | Lumbering | Working |
| [Pick up drops](#pick-up-drops) | Transporting | Working |
| [Deliver items](#deliver-items) | Any worker | Working |
| [Mine ores](#mine-ores) | Mining | In progress |
| [Crafting, brewing and cooking](#crafting-brewing-and-cooking) | Handiwork, Medicine Production, Kindling | Planned |

## Light furnaces

**Who:** Kindling (Fire types)
**Blocks:** furnace, blast furnace, smoker

Put smeltable items in the input slot. **You don't need fuel.** A Kindling worker walks over, uses
Ember on the furnace and lights it, and keeps relighting it until the input slot is empty.

Workers only light a furnace whose input can be smelted in it, so a blast furnace full of raw food
is left alone.

## Harvest crops

**Who:** Gathering (Grass types and some berry-picking species)

Workers harvest these when they are fully grown:

- Wheat, carrots, potatoes and beetroot
- Nether wart
- Cocoa beans
- Sweet berries and glow berries
- Cobblemon berry trees and Galarica nut bushes

After a harvest, a Transporting worker picks up the drops, and a Planting worker replants the
crop. The worker that harvested is preferred for both if it can do them. Berry bushes regrow on
their own, so they aren't replanted.

## Plant crops

**Who:** Planting (Grass types)

A Planting worker plants on **farmland** with an empty space above it. It gets seeds from a nearby
**chest** or **trapped chest**, filling its 3-slot inventory, and keeps them until it has planted
them all.

Seeds it can plant: wheat seeds, carrots, potatoes, beetroot seeds, pumpkin seeds, melon seeds.

## Plant nether wart

**Who:** Nether (Ghost types)

Works like [planting crops](#plant-crops), but on **soul sand** with **nether wart** from a chest.
Regular Planting workers don't plant on soul sand.

## Chop trees

**Who:** Lumbering (Fighting and Steel types, plus some species)

A Lumbering worker chops down a **whole tree** at once, up to 256 logs. Afterwards, a Transporting
worker picks up the logs and a Lumbering worker replants a matching sapling at the base.

To protect your builds, a group of logs only counts as a tree if it has at least **4 leaf blocks**
near it. A log cabin won't be chopped down. Cobblemon apricorn trees are always left alone.

Any block in the `#minecraft:logs` tag counts as a log, so trees from other mods work too. See
[Datapacks and Tags](Datapacks-and-Tags).

## Pick up drops

**Who:** Transporting (Flying and Psychic types)

After a harvest or a tree is chopped, a Transporting worker picks up items lying within about 2
blocks of the spot and stores them in its inventory. It then [delivers](#deliver-items) them.

## Deliver items

**Who:** any worker

A worker holding items it doesn't need puts them in the nearest chest with space, within 32 blocks
horizontally and 4 blocks vertically. This comes before any other job. Planting and Nether workers
keep their seeds.

If no chest has room, the items stay in the worker's inventory.

## Mine ores

**Who:** Mining (Rock and Ground types)
**Status:** in progress

Mining workers already find ore blocks and walk to them, but **they don't break the ore yet**. The
blocks that count as ore come from the `#palworks:ores` tag. See
[Datapacks and Tags](Datapacks-and-Tags).

## Crafting, brewing and cooking

**Status:** planned

Crafting tables (Handiwork), brewing stands (Medicine Production) and campfires (Kindling) are
recognised as work stations, but workers don't use them yet.

## Job priority

When several jobs are available, a worker weighs how close each one is against how important it
is. From most to least important:

1. Deliver items
2. Harvest crops
3. Light furnaces, mine ores
4. Take seeds from a chest
5. Plant crops
6. Chop trees
