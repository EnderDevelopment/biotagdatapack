# BioTagDatapack – Minecraft Mod (Datapack)

BioTagDatapack is a Minecraft datapack that adds vanilla biome tags such as `#minecraft:is_forest`, `#minecraft:is_taiga`, `#minecraft:is_overworld` and others to the biomes added by the Environmental mod. Because many modpacks, datapacks and mods filter biomes by vanilla biome tags, Environmental biomes are otherwise invisible to those filters; this datapack makes them appear in the correct vanilla tags so structure placement, mob spawning rules, biome-based commands and other tag-driven features treat Environmental biomes just like vanilla ones. The pack ships as plain JSON tag files under `data/minecraft/tags/worldgen/biome/`, is fully editable, uses `"replace": false` everywhere so it never removes entries from existing tags, and targets pack format 15 (Minecraft 1.20).

## Install

1. Install the **Environmental** mod on your client instance or server.
2. Copy the `environmental-biome-tags` folder (or a `.zip` of it) into the `datapacks` folder of your world save. On a server, place it in the world's `datapacks` folder.
3. Run `/reload` in-game, or restart the world/server.
4. Verify with `/datapack list` that `environmental-biome-tags` is listed as enabled.

## Use

The datapack works automatically once installed; no commands are needed. To adapt it:

- All tag files live in `environmental-biome-tags/data/minecraft/tags/worldgen/biome/`. Each file contains only Environmental biome IDs, so if a mod update renamed a biome, edit the matching `.json` file and change the ID.
- After any edit, run `/reload` (no recompilation required).
- To extend the pack with your own tags or biomes, add entries to the existing `values` arrays or create new tag files with `"replace": false` to stay additive.
- Tag coverage: `is_overworld` (bayou, dunes, fir_grove, fir_taiga, frozen_fir_taiga, muskeg, marsh, mushroom_fields), `is_forest` and `is_taiga` (fir_grove, fir_taiga, frozen_fir_taiga, muskeg), `is_jungle` (marsh, mushroom_fields), `is_swamp` (bayou), `is_cold` (muskeg, frozen_fir_taiga), `is_beach` (dunes), `is_deep_ocean` (abyssal_depths).

---

More Minecraft mod projects by EnderDevelopment: https://github.com/EnderDevelopment

Project page: https://dash.enderdevelopment.com/community/a4e54eda-9439-47cc-9830-d50391bf48d4?utm_source=github&utm_medium=readme&utm_campaign=auto_publish&utm_content=a4e54eda-9439-47cc-9830-d50391bf48d4
