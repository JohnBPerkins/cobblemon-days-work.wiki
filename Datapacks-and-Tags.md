# Datapacks and Tags

Some of what counts as work comes from **block tags**, so modpacks and servers can change it with a
datapack instead of editing code.

## `#palworks:ores`

The blocks [Mining](Jobs#mine-ores) workers go to. By default it holds every vanilla ore: coal,
iron, copper, gold, diamond, emerald, lapis and redstone (stone and deepslate versions), plus nether
gold ore and nether quartz ore.

To add ores from another mod, create this file in your datapack:

`data/palworks/tags/block/ores.json`

```json
{
  "replace": false,
  "values": [
    "examplemod:tin_ore",
    "examplemod:deepslate_tin_ore"
  ]
}
```

Keep `"replace": false` so your entries are added to the defaults instead of replacing them.

> Mining workers don't break ore yet. See [Jobs](Jobs#mine-ores).

## Logs: `#minecraft:logs`

[Lumbering](Jobs#chop-trees) workers treat any block in the vanilla `#minecraft:logs` tag as a log,
and any block in `#minecraft:leaves` as leaves. Most mods already add their wood to these tags, so
modded trees usually work without changes.

Cobblemon apricorn trees (`#cobblemon:apricorn_logs` and `#cobblemon:apricorn_leaves`) are always
excluded, so workers never chop them.

## Berries: `#cobblemon:berries`

[Gathering](Jobs#harvest-crops) workers harvest any block in Cobblemon's `#cobblemon:berries` tag
once it's fully grown.
