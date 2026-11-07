# Workers

A **worker** is one of your Pokémon that is doing jobs for you.

## Who works

Any Pokémon that **you own** and that is **out in the world** becomes a worker automatically.
That includes:

- Pokémon sent out from your party
- Pokémon roaming around a Cobblemon pasture

Wild Pokémon never work, and Pokémon stored in your PC don't work because they aren't in the world.

What a worker can do depends on its [suitabilities](Suitabilities). A Pokémon with no
suitability that matches a job nearby just carries on as normal.

## How workers find jobs

- Workers look for jobs within **32 blocks** of themselves, both horizontally and vertically.
- Each job is reserved by one worker at a time, so two Pokémon won't fight over the same furnace or
  crop.
- A worker picks the best job based on how close it is and how important it is. Delivering items
  comes first, then harvesting ripe crops, then lighting furnaces, and so on. See [Jobs](Jobs) for
  the full order.
- If a worker can't reach a job, it skips that spot for about a minute before trying again.
- After harvesting a crop or chopping a tree, the same worker is preferred for the follow-up work,
  such as picking up the drops or replanting.

## Inventory

Each worker carries a small **3-slot inventory** for the items it collects: seeds, harvested crops,
dropped logs, and so on.

**To open it:** use Cobblemon's interaction wheel on your Pokémon and choose **Inventory**. You can
move items in and out like a normal chest.

**Delivering:** if a worker is holding items it doesn't need for its own work, it takes them to the
nearest chest with room within 32 blocks horizontally and 4 blocks vertically. Workers that plant
keep their seeds so they can carry on planting.

**Held item:** a worker shows the first item in its inventory as its held item.

> **Caution:** this replaces any held item the Pokémon already had, such as Leftovers or a Choice
> item. Take valuable held items off a Pokémon before it starts collecting items.

## Chests

Workers use regular **chests** and **trapped chests**, both to take seeds and to drop off items.
Barrels, shulker boxes and storage from other mods aren't supported yet.
