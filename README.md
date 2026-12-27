# Egg Generator (Unofficial Marrow Port)

<!-- pictures -->
<img src="./docs/logo.svg" width="96" align="right" alt="">

![Egg Generator in the game](./docs/cover.webp)

![closeup](./docs/closeup.webp)
<!-- /pictures -->

Unofficial Marrow port of [Egg Generator](https://github.com/OffsetMods538/Egg-Generator) by OffsetMonkey538 (MIT), for Minecraft `26.4.1` and Marrow `0.3.16`.

Not made by, endorsed by, or affiliated with OffsetMonkey538 or Mojang Studios.

## What this mod does

Four tiers of glass blocks with a small chicken inside. Tier 1 makes an egg about every 2 seconds, tier 2 every 1.5, tier 3 every second and tier 4 every half second. Put a hopper under a generator to take the eggs.

## Install

In the Marrow launcher, or `marrow add egggenerator`.

## Status

Its in-game test, [`tests/e2e/egggenerator.json`](./tests/e2e/egggenerator.json), passes in the real Minecraft 26.4.1.

Tested in `SimHost`, `check --strict-wiring`, `pack`, a full compile and a short fuzz.

## Better than the original

- **You get the block back.** Upstream copies the settings of metal blocks, which ask for the right tool, but puts its blocks in no mining tag (no tags under `data`), so a broken generator drops nothing. Here a pickaxe of the tier of the metal gets it back.
- **The eggs stop at a full stack.** Upstream adds eggs without a limit (`AbstractEggGeneratorBlockEntity.java:55`), past what the save can hold.
- **Breaking it drops the eggs inside.** Upstream never drops them.

## License

Port code is MIT (`LICENSE`). The upstream license is in `LICENSE-UPSTREAM`. See `THIRD_PARTY_NOTICES.md`.
