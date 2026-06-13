# Asset License Report — «Грибное Нашествие»

## Status

Stage 3.25 completed research and handoff only. No asset is downloaded, normalized, copied to `game/gamefabrica-game-10/assets/`, or marked `used_in_game=true` in this stage.

## Contract compliance

- External Asset Mode is active: research was performed and candidates are documented.
- No procedural-only skip was applied.
- No GitHub reference assets were used as an asset source.
- No runtime hotlinks/CDN dependencies are introduced.
- No assets were downloaded in this stage; download/normalization belongs to Stage 3.30/3.45.
- `selected-assets-manifest.json` uses `used_in_game=false` for all unverified assets.

## Source/license findings

| Source | License confidence | Notes |
|---|---|---|
| Kenney | High for listed Kenney packs | MCP reports `CC0`; safe candidates include `Platformer Kit`, `Light Masks`, `Input Prompts`, `Development Essentials`. These are mostly utility/fallback, not exact ninja/mushroom assets. |
| OpenGameArt | Medium/low until page verification | Search returned many relevant assets, but MCP details returned 404 for several IDs and license metadata stayed `unknown`. Curator must verify page license and attribution. |
| itch.io | Low until page verification | Many exact-fit candidates, but MCP metadata mostly `unknown`; some pages may be games rather than asset packs. Curator must verify free license, file type, redistribution, commercial/game use, and no rip/franchise issue. |
| Freesound | Unavailable | Source status `available=false`; audio search should be retried if API key/source becomes available. |

## Safe / preferred candidates

Currently license-safe candidates from MCP are Kenney CC0 packs:

- `kenney:platformer-kit` — CC0, possible environment fallback.
- `kenney:light-masks` — CC0, lighting/effects support.
- `kenney:input-prompts` — CC0, controls prompt icons if needed.
- `kenney:development-essentials` — CC0, utility UI/icons if needed.
- `kenney:flag-pack` — CC0, map markers/zone flags if needed.

These do not fully satisfy the main gameplay character/enemy/audio needs, so Stage 3.30 should continue verification/download of more relevant OGA/itch.io candidates.

## High-priority license verification queue

### Player

1. `opengameart:anim-top-down-assassin` — likely best player match; verify exact license and author.
2. `opengameart:ninja-adventure-free-sprite` — verify license/orientation.
3. `itchio:rafael-soledad.itch.io/demon-hunter` — verify if asset pack and free license.
4. `itchio:gabriel-game-dev.itch.io/anime-fights-red-ninja` — verify carefully for rip/franchise issues; reject if unclear.

### Enemies

1. `itchio:pinogames.itch.io/evil-mushroom-pixel-art-pack` — exact role; verify free license.
2. `itchio:republic32.itch.io/mushroom-enemy` — exact role; verify license.
3. `itchio:kynarethgoddess.itch.io/haunted-forest-enemy` — animated mushroom; verify license and top-down usability.
4. `opengameart:mushroom-dude` / `opengameart:lpc-big-mushroom` — verify OGA/LPC terms.

### Weapons

1. `opengameart:sword-sprites` — verify license and modification permission for six variants.
2. `itchio:royniel.itch.io/sci-fi-katana-sword` — verify free license and asset format.
3. `opengameart:lpc-short-sword` — verify LPC attribution/share-alike compatibility.

### Environment

1. `itchio:pixivan.itch.io/top-down-forest-tileset` — exact top-down forest candidate.
2. `opengameart:2d-lost-garden-zelda-style-tiles-resized-to-32x32-with-additions` — open-world RPG terrain candidate.
3. `itchio:cloud-guy.itch.io/dark-forest-sprites-pixel-art` — strong visual fit for night forest.
4. Kenney CC0 fallback packs if exact candidates fail.

### Audio

1. `opengameart:20-sword-sound-effects-attacks-and-clashes` — sword attacks/clashes.
2. `opengameart:punches-hits-swords-and-squishes` — mushroom hit/cut/squish candidate.
3. `itchio:guntex17.itch.io/sword-slash` — exact slash candidate.
4. `opengameart:mystical-world-loop-battle-version`, `opengameart:bamboo-blitz`, `itchio:fablefly-music.itch.io/daydream-of-a-deity` — exploration/battle/boss music candidates.

## Rejection / caution rules for curator

- Reject assets with `unknown` license if page/download does not clearly permit game use.
- Reject CC-BY-NC/non-commercial assets.
- Reject GPL/viral assets for bundled game art/audio unless the project explicitly accepts license implications.
- Reject likely ripped anime/franchise assets even if marked free.
- Treat HTML downloads as failed download, not usable assets; continue searching.
- Do not hotlink; every accepted asset must be local under `artifacts/runs/gamefabrica-game-10/downloaded-assets/` then copied/normalized into `game/gamefabrica-game-10/assets/` by later stages.

## Procedural fallback note

Procedural fallback remains allowed for robustness in the future renderer, but this stage does not declare procedural-only and does not use fallback to avoid asset research. External candidates have been provided for curator acquisition.
