# FAQ

## My Pokémon isn't doing anything

Check these in order:

1. **Is it yours and out in the world?** Only Pokémon you own that are sent out or in a pasture
   work. See [Workers](Workers#who-works).
2. **Can it do the job?** Look up its types on [Suitabilities](Suitabilities). A Water type won't
   light a furnace.
3. **Is the job within 32 blocks?** Workers only look that far.
4. **Is the job actually available?** For example, a furnace needs smeltable items in it, farmland
   needs the space above it empty, and a Planting worker needs seeds in a chest.
5. **Can it reach the spot?** If there's no path, the worker skips that spot for about a minute.
6. **Is the job working yet?** Mining, crafting and brewing aren't finished. See [Jobs](Jobs).

An operator can run `/palworks inspect worker` near the Pokémon to see what it's doing. See
[Commands](Commands).

## The harvest is left on the ground

Picking up drops needs the **Transporting** suitability (Flying or Psychic types). Grass types can
plant and harvest but can't pick items up. Add a Flying or Psychic worker to your farm.

## My worker is holding items and won't do anything else

It's trying to [deliver](Jobs#deliver-items) them but can't find a chest with room within 32 blocks
horizontally and 4 blocks vertically. Place a chest with free space nearby.

## My Pokémon's held item disappeared

A worker's held item is replaced by the first item in its work inventory. Take valuable held items
off a Pokémon before it starts collecting items. See [Workers](Workers#inventory).

## A worker chopped down something I built

Workers only chop groups of logs with at least 4 leaf blocks nearby. If a build has leaves next to
its logs, a Lumbering worker can mistake it for a tree. Keep Lumbering Pokémon away from builds
like that.

## Does it work on servers?

Yes. Palworks runs on the server, so all players need it installed along with Cobblemon.
