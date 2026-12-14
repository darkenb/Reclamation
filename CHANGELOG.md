# Changelog

## 1.0.4

- Use a separate Reclamation research ID with Astral.

## 1.0.3

- Fixed proliferator points (`inhandItemInc`) not scaling down when partially burning a held stack by hand or with the fill key (`Tab`).
- Fixed incinerator `fuelInc` clamping on large high-level burns: `fuelCount` is now capped by the `short.MaxValue` proliferator budget so rare-item power bonuses stay intact while excess energy overflows safely into `fuelEnergy` (with `long` saturation).
- Fixed `Feed()` consuming items for 0 points when a converter's `served[0]` is already at `int.MaxValue`.
- Fixed `Refund()` ordering on dismantle (delivers items before subtracting `fuelEnergy` and skips `UIItemup.Up` when `added == 0`).
- Added Shift/Ctrl-click hand-burning for the Incinerator window (matching the README) plus a `[General] ShiftClickBurn` config toggle (default `true`).
- Added `[HarmonyAfter("bug.dsp.oreenrichment")]` on `Picker.Open` to prevent load-order races in the recipe picker.
- Reduced baked 2048×2048 model texture VRAM usage by ~75% via runtime DXT compression (`Texture2D.Compress(true)`), skipped creating unused `Swatches` textures when baked PNGs are present (fixing 8 leaked GPU textures), and destroyed partial/failed textures in `Model` and `Icons`.
- Validated `TSM2` header counts and bulk-read triangle indices via `Buffer.BlockCopy`.
- Used unique initial names for output recipes `9704..9710` to avoid `LDBTool` `[CustomID]` conflict messages; scanned assemblies quietly for `Multifunction_mod` to avoid HarmonyX warnings; logged warnings if replicator cell or build-bar slot assignment fails; added `OnDestroy()` unpatching.
- Hardened `OnBelt` (`buffer[i]` `246..250` + cargo bounds), `Burned` (factory/item bounds), `Made` (`IndexOf` bounds), `Numbers` (fast-path non-converters before reflection, cached `FieldInfo`, Unity null checks, reused `Vector3[4]` buffers), and `BurnPanel` (cached `panel-bg` + `RectMask2D` clipping on long item names).

## 1.0.2

- The converter's point recipes stay out of the replicator, also with Multifunction's "all handcraft" on. The replicator planned Dark Fog items through them: a large count needed more points than a number can hold and the queue stopped for good. The items they make also no longer show "points -> item" as their own recipe in their tips.
- Points and heat have their own icons (a token with a gem, a flame) instead of the accumulator's.

## 1.0.1

- New package icon.

## 1.0.0

First release.

- Every item is worth points by its raw materials.
- Trash Converter: burns any item for points and makes the Dark Fog item its recipe asks for.
- Incinerator: burns any item for power. Fuels burn for their heat value; anything else gives energy and power by its rarity.
- Both are fed by sorters, by hand or with the fill key, and list what they have burned.
- Technology "Reclamation" unlocks both.
