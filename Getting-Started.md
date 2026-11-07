# Getting Started

## Requirements

- Minecraft **1.21.1**
- [Cobblemon](https://cobblemon.com) **1.7.1**
- **Fabric Loader + Fabric API**, or **NeoForge**
- Java **21**

## Installing

Palworks isn't on a mod host yet, so for now you build the jar yourself. You need JDK 21 and Git.

```bash
git clone https://github.com/JohnBPerkins/Palworks.git
cd Palworks
./gradlew build
```

Then:

1. Take the jar for your loader: `fabric/build/libs/palworks-fabric-*.jar` or
   `neoforge/build/libs/palworks-neoforge-*.jar`.
2. Put it in your `mods/` folder next to Cobblemon (and Fabric API, on Fabric).
3. Launch the game.

## Your first worker: an automatic furnace

The quickest way to see Palworks working is a furnace run by a Fire-type Pokémon.

1. Place a **furnace** and put something smeltable in the top slot, for example raw iron. You
   don't need fuel.
2. Send out a **Fire-type** Pokémon you own, such as Charmander, within 32 blocks of the furnace.
3. The Pokémon walks to the furnace, uses Ember on it, and lights it. It keeps relighting the
   furnace until everything in the input slot is smelted.

Blast furnaces and smokers work the same way.

## A small automatic farm

For a farm that harvests and replants itself:

1. Till some **farmland** and put a **chest** nearby with **seeds** in it (wheat seeds, carrots,
   potatoes, beetroot seeds, pumpkin seeds or melon seeds).
2. Send out a **Grass-type** Pokémon. Grass types can both plant and harvest.
3. Send out a **Flying-type** or **Psychic-type** Pokémon to pick up the harvest.
4. Put a **chest** with free space nearby for the harvest to go into.

The Grass type takes seeds from the chest and plants the empty farmland. When crops are fully
grown, it harvests and replants them. The Flying or Psychic type picks up what was harvested and
puts it in a chest.

Without step 3 the farm still plants and harvests, but nobody picks up the harvest, so it stays
on the ground.

See [Jobs](Jobs) for every job and [Suitabilities](Suitabilities) to find out what your Pokémon can
do.
