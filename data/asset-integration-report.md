# Stage 3.45 Asset Integration Report — «Грибное Нашествие»

## Lock and source of truth

- Project: `gamefabrica-game-10`
- Run: `run-20260612-225326-77b49f`
- Session: `session-20260612-225326-d36d0e`
- Lock checked before writing: `artifacts/runs/gamefabrica-game-10/run.lock.json` belongs to `session-20260612-225326-d36d0e`.
- Run context was taken from the explicit user-provided paths, not from `artifacts/current-run.json`.

## Inputs read

- `external-assets-manifest.json`
- `external-asset-candidates.json`
- `external-asset-search-report.md`
- curator `ASSET_CREDITS.md`
- `design-direction.md`
- `external-asset-style-unification-plan.md`
- `technical-plan.md`
- external asset contracts: license, asset-map, normalization

## Mode decision

- Manifest status: `selected-assets-downloaded`
- External Asset Mode: enabled
- Overall fallback: not used (`fallback_used=false`)
- Checked candidates: 82
- No HTML response, failed download, GitHub reference asset, unknown-license asset, GPL asset, or hotlink-only asset was promoted to production.

## Production assets normalized

Normalized into `game/gamefabrica-game-10/assets/` using role folders:

| Role folder | Files | Notes |
|---|---:|---|
| `assets/player/` | 1 | Main top-down assassin/player spritesheet. |
| `assets/enemy/` | 2 | Mushroom Dude and Large Mushroom boss/tank/obstacle base. |
| `assets/items/` | 6 | Six sword icons with stable gameplay names. |
| `assets/background/` | 1 | Lost Garden tilesheet for local environment/background use. |
| `assets/audio/` | 48 | 3 music loops + 45 extracted OGG SFX variants. |

Total production-normalized files: **58**.

Direct copied files: **13**.
Extracted browser-safe audio files: **45**.

## Archive handling

Runtime-safe audio archives were unpacked selectively:

- sword attack source archive → `assets/audio/sfx_sword_attack_01..10.ogg`
- sword clash source archive → `assets/audio/sfx_sword_clash_01..10.ogg`
- mud squish source archive → `assets/audio/sfx_mushroom_squish_01..25.ogg`

Archives/support packs not promoted to production gameplay assets:

- Kenney Platformer Kit source archive — mostly 3D model formats and preview PNGs; fallback mapping: procedural bamboo, rocks, ground patches, and ruins.
- Kenney Mini Dungeon source archive — mostly 3D model formats and preview PNGs; fallback mapping: procedural dojo slabs, walls, stairs, and ruin silhouettes.
- Kenney Light Masks source archive — optional support pack; fallback mapping: Canvas radial/conic gradients and lowFx solid glows.

This does not break External Asset Mode: primary player/enemy/weapon/environment/audio assets are local external assets, while unsupported/optional archive roles have explicit procedural fallback mappings.

## Normalization decisions

- Stable lowercase production names were used.
- Assets were copied into role folders only; raw archives were removed from staging/raw runtime folders and are not referenced as runtime assets.
- UI/HUD/buttons/menus/backpack layout remain GameFabrica-generated.
- Visual unification should be non-destructive at runtime: thin ink outline, contact shadows, moon rim/tint, Spore Lime accents, and consistent sword icon padding.

## Output files

- `artifacts/runs/gamefabrica-game-10/asset-map.json`
- `artifacts/runs/gamefabrica-game-10/ASSET_CREDITS.md`
- `artifacts/runs/gamefabrica-game-10/asset-integration-report.md`
- `game/gamefabrica-game-10/assets/` production assets
- `game/gamefabrica-game-10/ASSET_CREDITS.md`
- `game/gamefabrica-game-10/data/asset-map.json`

## Instructions for `game_developer`

1. Read `asset-map.json` first.
2. Do not hotlink and do not load runtime assets from the network.
3. Load gameplay assets from `game/gamefabrica-game-10/assets/` using game-relative paths from the map.
4. Use the external player, mushroom enemies, six sword icons, local SFX, music loops, and Lost Garden tiles when available.
5. Use procedural fallback only if a local file fails to load, or if an entry is explicitly marked as procedural/archive fallback.
6. Keep UI/HUD/buttons/menus/backpack screens GameFabrica-generated.
