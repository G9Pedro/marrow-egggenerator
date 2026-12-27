# Parity with upstream

Upstream: https://github.com/OffsetMods538/Egg-Generator, commit `791211a8ad3f0c731c3e7898ed9fbd2e3e359f92`.

| Upstream | Here |
|---|---|
| `egg-generator:tier_1_egg_generator` to `tier_4_egg_generator` | same ids |
| An egg every 41, 31, 21 and 11 ticks | same |
| Eggs pile up without limit | stops at 16, then goes on when some are taken |
| Hoppers take from below only, nothing can be put in | same |
| Strength, blast resistance and sound of iron, gold, diamond and netherite blocks | same; they are in the pickaxe tags, upstream in none |
| Pistons cannot move them | same |
| Chicken inside, facing the placer, spinning in tier 4 | same, drawn by this client within 64 blocks |
| Edge faces of the flower planes with no texture | removed, they have no width |
| Grass top tinted by the biome | same |
| Three shaped recipes and one smithing recipe | same |
| Functional Blocks tab after the blast furnace | same |
| Counts while its chunk ticks | counts while its chunk is loaded |
| `rotate` and `mirror` of structures | the Minecraft behaviour of a block with `facing` |
| Eggs kept in the block entity | kept in the mod's world save |

A generator added without a place event (by a world editor) stays empty until it is placed again.
