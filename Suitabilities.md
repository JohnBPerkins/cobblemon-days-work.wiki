# Suitabilities

A **suitability** is a kind of work a Pokémon can do. A Pokémon gets suitabilities from its
**types**, and some species get extra ones. A Pokémon can only take a [job](Jobs) if it has that
job's suitability.

## From types

| Type | Suitabilities |
|---|---|
| Fire | Kindling |
| Water | Watering |
| Grass | Planting, Gathering |
| Electric | Generating Electricity |
| Rock | Mining |
| Ground | Mining |
| Psychic | Medicine Production, Transporting |
| Ice | Cooling |
| Fighting | Lumbering |
| Steel | Lumbering |
| Flying | Transporting |
| Ghost | Nether |
| Normal | Farming |

Dual-type Pokémon get the suitabilities of both types. For example, Pidgey (Normal/Flying) gets
Farming and Transporting.

Bug, Poison, Dragon, Dark and Fairy types don't give a suitability on their own yet.

## From species

These species get an extra suitability on top of their types.

**Handiwork:** Machop, Machoke, Machamp, Timburr, Gurdurr, Conkeldurr, Meowth, Persian, Aipom,
Ambipom, Mankey, Primeape, Annihilape, Pancham, Pangoro, Monferno, Infernape, Riolu, Lucario, Sawk,
Throh, Makuhita, Hariyama, Hitmonlee, Hitmonchan, Hitmontop, Slakoth, Vigoroth, Slaking

**Lumbering:** Treecko, Grovyle, Sceptile, Pinsir, Heracross, Scyther, Scizor, Durant, Escavalier,
Kartana, Phantump, Trevenant

**Gathering:** Tropius, Exeggutor, Shiftry, Cherubi, Cherrim, Bounsweet, Steenee, Tsareena

**Farming:** Miltank, Wooloo, Dubwool, Mareep, Flaaffy, Ampharos, Combee, Vespiquen, Tropius,
Shuckle, Chansey, Blissey

## What each suitability does today

| Suitability | Jobs | Status |
|---|---|---|
| Kindling | Light furnaces, blast furnaces and smokers | Working |
| Planting | Take seeds from chests and plant farmland | Working |
| Gathering | Harvest ripe crops and berries | Working |
| Lumbering | Chop trees and replant saplings | Working |
| Transporting | Pick up dropped items | Working |
| Nether | Plant nether wart on soul sand | Working |
| Mining | Mine ores | In progress |
| Handiwork | Crafting tables | Planned |
| Medicine Production | Brewing stands | Planned |
| Watering | Watering crops | Planned |
| Generating Electricity | Powering devices | Planned |
| Cooling | Cooling containers | Planned |
| Farming | Producing ranch items | Planned |

Any worker can deliver items it's holding to a chest, whatever its suitabilities. See
[Workers](Workers#inventory).

## Suitability levels

The code tracks a level for each suitability. For example, a Pokémon whose two types both give
the same suitability scores higher, and Machamp outranks Machop at Handiwork. Levels don't
affect how fast or well a Pokémon works yet.
