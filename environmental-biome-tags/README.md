# Environmental Biome Tags

A datapack that adds vanilla biome tags (`#minecraft:is_forest`, `#minecraft:is_taiga`,
`#minecraft:is_overworld`, etc.) to the biomes added by the **Environmental** mod,
so modpacks, datapacks and other mods that filter by vanilla tags also treat
Environmental biomes correctly.

## How to install

1. Put the `environmental-biome-tags` folder (or a `.zip` of it) into your
   world's `datapacks` folder, or into `datapacks` on a server.
2. Make sure the **Environmental** mod is installed on the same instance/server.
3. Run `/reload` in-game (or restart the world/server).

## What tags are added where

- `#minecraft:is_overworld` - bayou, dunes, fir_grove, fir_taiga, frozen_fir_taiga, muskeg, marsh, mushroom_fields
- `#minecraft:is_forest`    - fir_grove, fir_taiga, frozen_fir_taiga, muskeg
- `#minecraft:is_taiga`     - fir_grove, fir_taiga, frozen_fir_taiga, muskeg
- `#minecraft:is_jungle`    - marsh, mushroom_fields
- `#minecraft:is_swamp`     - bayou
- `#minecraft:is_cold`      - muskeg, frozen_fir_taiga
- `#minecraft:is_beach`     - dunes
- `#minecraft:is_deep_ocean`- abyssal_depths

## Notes

- All tag files use `"replace": false`, so they only add to the existing
  vanilla tags and never remove anything from them.
- Every tag entry is an Environmental biome ID (`environmental:...`). If your
  version of Environmental uses a slightly different name for one of these
  biomes (mod updates sometimes rename them), edit the matching `.json` file in
  `data/minecraft/tags/worldgen/biome/` - each file is small and lists only
  Environmental biome IDs, so it is a one-line fix.
- Datapack biome tag data is datapack data, not mod code, so this does not need
  to be recompiled for the mod to work - just reload after any edit.
