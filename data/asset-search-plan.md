# Asset Search Plan — «Грибное Нашествие»

## Run context

- Project: `gamefabrica-game-10`
- Run: `run-20260612-225326-77b49f`
- Session: `session-20260612-225326-d36d0e`
- Artifacts dir: `artifacts/runs/gamefabrica-game-10`
- Game dir: `game/gamefabrica-game-10`
- Lock check: `run.lock.json` принадлежит `session-20260612-225326-d36d0e`; запись в run artifacts разрешена.
- Source of truth for asset mode: `asset-mode-decision.json` → `external_asset_mode=true`, `procedural_asset_mode=false`.

## Inputs read

- `brief.md` — пользовательская игра: 2D+ псевдо-3D open world, аниме-ниндзя-охотник, грибы с глазами, 6 мечей, музыка и SFX срезания.
- `game-design.md` — подтверждает обязательные gameplay/audio asset needs: player, mushroom enemies, swords, forest/ruins environment, collectables, music/SFX.
- `technical-plan.md` — подтверждает frontend-only runtime, no hotlinks/CDN, локальные лицензированные assets после Stage 3.30/3.45.
- Game asset contracts:
  - `.opencode/skills/game-assets/free-assets-contract.md`
  - `.opencode/skills/game-assets/asset-license-contract.md`
  - `.opencode/skills/game-assets/asset-diversity-contract.md`

## External Asset Mode decision

External Asset Mode активен. Нельзя считать игру procedural-only. UI/HUD/buttons/effects/fallback могут быть GameFabrica-generated, но основные gameplay/audio entities должны быть переданы curator для внешнего asset acquisition:

1. Player/main character: anime ninja / assassin / sword hunter.
2. Enemy/creature: mushroom enemy with eyes, mushroom boss, hive/mycelium.
3. Weapons/key props: 6 sword silhouettes/katana/nodachi/tanto/fantasy blade.
4. Environment: top-down/open-world/2D+ forest, bamboo/ruins/dark mushroom valley tiles/backgrounds.
5. Collectables/rewards: spores, hearts, dash energy, shrine/chest markers.
6. Audio: sword slash, sword hit/cut, mushroom/squish, pickup, dash, combat/exploration/boss music loops.

## MCP / source diagnostics

FreeGameAssetMCP REST bridge was reachable:

- `GET http://127.0.0.1:3000/health` → `status: ok`
- Available sources:
  - `opengameart`: available
  - `itchio`: available
  - `kenney`: available
  - `freesound`: unavailable; вероятная причина — отсутствует/неактивен `FREESOUND_API_KEY` или provider disabled.

OpenGameArt search worked, but `get_asset_details` for several OpenGameArt IDs returned 404 via current bridge route. Candidate URLs are still recorded for Stage 3.30 manual/curator verification. itch.io detail fetch worked for some assets, but licenses remained `unknown` in MCP metadata and must be verified on page/download.

## Search query plan used

Core 3–6 precise search groups required by contract were expanded into 30 source/type-specific MCP searches to satisfy broad research and Stage 4.17 acquisition expectations.

### Primary required searches

1. `anime ninja`, type `sprite`, sources `opengameart/itchio/kenney`
2. `ninja hunter sword anime`, type `sprite`, sources `opengameart/itchio`
3. `mushroom enemy eyes`, type `sprite`, sources `opengameart/itchio`
4. `katana sword slash`, type `sprite`, sources `opengameart/itchio`
5. `top down forest tileset`, type `tilemap`, sources `opengameart/itchio/kenney`
6. `sword slash` / `sword hit cut`, type `sound`, sources `opengameart/itchio/freesound`

### Expanded searches for curator handoff

- `mushroom creature`, `mushroom enemy`, `forest fiends`, type `sprite`
- `sword`, `katana sword`, `slash`, `weapon impact`, type `sprite/sound`
- `battle music loop anime action`, `forest adventure music loop`, `boss battle music loop`, type `music`
- `2d open world forest tileset`, `dark forest sprites`, `rpg forest tiles`, type `tilemap`
- `collect spore pickup`, `pickup`, `dash`, type `sound`

## Candidate coverage target

- Search result rows reviewed: 250+ across all searches, including duplicates and broad/irrelevant rows.
- Named candidates recorded in `asset-candidates.md`: 82.
- Manifest handoff candidates selected for Stage 3.30: 25.
- No assets downloaded or copied to `game/gamefabrica-game-10/assets/` in this stage.

## License filtering rules for Stage 3.30

Accept only after verification:

- CC0 / Public Domain
- Kenney free assets (CC0)
- CC-BY with attribution metadata
- itch.io free assets only when page/download license explicitly permits game use and redistribution in project zip

Reject or keep as fallback-only:

- unknown license with no page confirmation
- CC-NC / non-commercial
- GPL/viral licenses for bundled game assets
- unclear rip of anime/franchise assets
- HTML page download instead of asset archive/image/audio/font
- hotlink-only assets

## Curator priorities

1. Verify and download 1–2 safe player ninja sprites. Avoid franchise/rip-looking anime packs.
2. Verify and download a mushroom enemy pack with clear license; top priority: animated mushrooms with eyes.
3. Verify at least one sword/katana sprite/icon pack; 6 sword variants can be recolored/procedurally trailed if license allows modification.
4. Prefer OGA/Kenney/clearly licensed itch.io for forest tiles/backgrounds; runtime must use local files only.
5. Audio is important: prioritize CC0/CC-BY OGA or verified itch.io loops/SFX; Freesound should be retried by curator if API key becomes available.
