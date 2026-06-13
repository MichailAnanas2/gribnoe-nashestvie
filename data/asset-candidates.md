# Asset Candidates — «Грибное Нашествие»

## Summary

- External Asset Mode: active.
- Download in this stage: no.
- Sources searched through FreeGameAssetMCP/REST: `opengameart`, `itchio`, `kenney`; `freesound` unavailable.
- Search result rows reviewed: 250+ including duplicates/broad irrelevant rows.
- Named broad candidates recorded below: 82.
- Candidates selected into manifest for Stage 3.30 verification/download: 25.
- Important risk: most OpenGameArt/itch.io candidates currently report `license=unknown` in MCP metadata; curator must verify on source page before download/use.

## Source diagnostics

| Source | Status | Notes |
|---|---:|---|
| OpenGameArt | available for search | Details endpoint returned 404 for several OGA IDs; use page URL verification. |
| itch.io | available | Details worked for some pages; license usually `unknown` in MCP metadata. |
| Kenney | available | CC0-safe but many results are broad/utility packs, not exact ninja/mushroom gameplay art. |
| Freesound | unavailable | Retry in Stage 3.30 if `FREESOUND_API_KEY` is configured. |

## Player / anime ninja candidates

| # | Candidate | Source | License from MCP | URL | Fit | Risk / next action |
|---:|---|---|---|---|---:|---|
| 1 | Ninja Adventure - Free Sprite | OpenGameArt | unknown | https://opengameart.org/content/ninja-adventure-free-sprite | High | Verify license/author; likely good player candidate if top-down/sideview usable. |
| 2 | Ninja Girl - Free Sprite | OpenGameArt | unknown | https://opengameart.org/content/ninja-girl-free-sprite | Medium | Verify license; alternate player skin. |
| 3 | Ninja | OpenGameArt | unknown | https://opengameart.org/content/ninja | Medium | Verify animation directions and license. |
| 4 | Ninja [Animated] | OpenGameArt | unknown | https://opengameart.org/content/ninja-animated | High | Verify license; animated player candidate. |
| 5 | 8-Bit Ninja | OpenGameArt | unknown | https://opengameart.org/content/8-bit-ninja-0 | Medium | Style may be too retro, but safe fallback if license clear. |
| 6 | Ninja Run - Free Sprites | OpenGameArt | unknown | https://opengameart.org/content/ninja-run-free-sprites | Medium | Likely side-run; verify if usable for top-down 2D+. |
| 7 | Anim. Top Down Assassin | OpenGameArt | unknown | https://opengameart.org/content/anim-top-down-assassin | Very high | Strong top-down match; verify license first. |
| 8 | Assassin, Mage, Viking Sprites Pixel Art | OpenGameArt | unknown | https://opengameart.org/content/assassin-mage-viking-sprites-pixel-art | High | Could provide assassin silhouette; verify terms. |
| 9 | Dark Elf Assassin | OpenGameArt | unknown | https://opengameart.org/content/dark-elf-assassin | Medium | Candidate for ninja-like silhouette, verify fantasy fit. |
| 10 | Anime Fights - Red Ninja | itch.io | unknown | https://gabriel-game-dev.itch.io/anime-fights-red-ninja | Medium | Looks exact theme but higher rip/franchise-style risk; strict verification. |
| 11 | Ninja Zombies Hunter | itch.io | unknown | https://dotlions.itch.io/ninja-zombies-hunter | Medium | May be a full game, not asset pack; verify downloadable assets/license. |
| 12 | Demon Hunter | itch.io | unknown | https://rafael-soledad.itch.io/demon-hunter | Medium | Could match hunter archetype; verify content and license. |
| 13 | ShinobiClash | itch.io | unknown | https://archravenger.itch.io/shinobiclash | Low | Likely game page; only use if explicit asset license exists. |
| 14 | Shinobi Sprint | itch.io | unknown | https://anome.itch.io/shinobi-sprint | Low | Likely game page; maybe unsuitable. |

## Mushroom enemy / creature candidates

| # | Candidate | Source | License from MCP | URL | Fit | Risk / next action |
|---:|---|---|---|---|---:|---|
| 15 | Mushroom Enemy | itch.io / Republic | unknown | https://republic32.itch.io/mushroom-enemy | Very high | Exact role; verify license and downloadable spritesheet. |
| 16 | Animated Sprites 2D - Platformer Mushroom Enemy | itch.io / KynarethGoddess | unknown | https://kynarethgoddess.itch.io/haunted-forest-enemy | High | Animated enemy; may be sideview; verify license. |
| 17 | Evil Mushroom Pixel Art Pack | itch.io / PinoGames | unknown | https://pinogames.itch.io/evil-mushroom-pixel-art-pack | Very high | Exact evil mushroom pack; verify license/redistribution. |
| 18 | Fantasy Enemy - Mushrooms 16x16 px | itch.io / QuillGrafit | unknown | https://quillgrafit.itch.io/fantasy-enemy-mushrooms-16x16-px | High | Good for variants; verify terms. |
| 19 | Forest Fiends - Free Character Pack | OpenGameArt | unknown | https://opengameart.org/content/forest-fiends-free-character-pack | High | Forest creature pack; verify if mushrooms included. |
| 20 | Blarumyrran's publicdomain Wesnoth sprites | OpenGameArt | unknown | https://opengameart.org/content/blarumyrrans-publicdomain-wesnoth-sprites | Medium | Title suggests public domain; verify page before use. |
| 21 | Mushroom, Dude | OpenGameArt | unknown | https://opengameart.org/content/mushroom-dude | High | Exact mushroom creature; verify license. |
| 22 | Large Mushroom | OpenGameArt | unknown | https://opengameart.org/content/large-mushroom | Medium | Useful as tank/boss base if license clear. |
| 23 | Giant Mushroom (Red) | OpenGameArt | unknown | https://opengameart.org/content/giant-mushroom-red | Medium | Good boss/obstacle candidate; verify. |
| 24 | [LPC] Big Mushroom | OpenGameArt | unknown | https://opengameart.org/content/lpc-big-mushroom | Medium | Environment/enemy prop; LPC attribution/compatibility check required. |
| 25 | Platformer Art: Mushroom Land | OpenGameArt | unknown | https://opengameart.org/content/platformer-art-mushroom-land | Medium | Environment + mushrooms; verify license. |
| 26 | MycoCrawler - Stylized Mushroom Creature | itch.io / DuendeDS | unknown | https://duendeds.itch.io/mycocrawler-stylized-mushroom-creature-animated-low-poly-character | Low | 3D low-poly; maybe too heavy/not 2D; verify. |
| 27 | Dark Fantasy Enemy Sprites | itch.io / catalone | unknown | https://catalone.itch.io/dark-fantasy-enemy-sprites | Medium | Could provide enemy variety; verify. |
| 28 | Mushroom Houses | OpenGameArt | unknown | https://opengameart.org/content/mushroom-houses | Low | More environment than enemy; useful for hive/ruins if license clear. |

## Sword / weapon candidates

| # | Candidate | Source | License from MCP | URL | Fit | Risk / next action |
|---:|---|---|---|---|---:|---|
| 29 | Sci fi Katana (Sword) | itch.io / royniel | unknown | https://royniel.itch.io/sci-fi-katana-sword | High | Good for Frost Cyber Sword; verify format/license. |
| 30 | Low Poly Katana | itch.io / TheLeggies | unknown | https://theleggies.itch.io/low-poly-katana | Low | 3D; use only if 2D render/icons acceptable. |
| 31 | Katana Master Sword | itch.io / authenticlyosha | unknown | https://authenticlyosha.itch.io/katana-master-sword | Medium | Verify free/license. |
| 32 | Sword Sprites | OpenGameArt | unknown | https://opengameart.org/content/sword-sprites | High | Likely useful for 6 sword variants; verify license. |
| 33 | [LPC] Short Sword | OpenGameArt | unknown | https://opengameart.org/content/lpc-short-sword | Medium | LPC attribution/compatibility check. |
| 34 | Sword | OpenGameArt | unknown | https://opengameart.org/content/sword-0 | Medium | Generic sword fallback; verify. |
| 35 | 32x sword icon | OpenGameArt | unknown | https://opengameart.org/content/32x-sword-icon | Medium | Useful HUD/backpack icon; verify. |
| 36 | Scimitar Sword | OpenGameArt | unknown | https://opengameart.org/content/scimitar-sword | Medium | Could reskin as hunter blade; verify. |
| 37 | Battle Sword | OpenGameArt | unknown | https://opengameart.org/content/battle-sword | Medium | Weapon icon candidate; verify. |
| 38 | Medieval Sword | OpenGameArt | unknown | https://opengameart.org/content/medieval-sword | Low | Generic; verify. |
| 39 | Katana San | itch.io / Jonathan | unknown | https://jonathan-gauvin.itch.io/katana-sam | Low | Likely game page; verify if asset pack. |
| 40 | Steel Sword (Low poly) | itch.io / Kaatana | unknown | https://kaatana.itch.io/steel-sword-low-poly | Low | 3D; only if renderable to icons. |

## Environment / tiles / background candidates

| # | Candidate | Source | License from MCP | URL | Fit | Risk / next action |
|---:|---|---|---|---|---:|---|
| 41 | The mana world: Forest Tileset | OpenGameArt | unknown | https://opengameart.org/content/the-mana-worldforest-tileset | High | Top-down RPG forest; verify license/attribution. |
| 42 | WIP - OHRRPGCE Compatable Forest Tiles | OpenGameArt | unknown | https://opengameart.org/content/wip-ohrrpgce-compatable-forest-tiles-0 | Medium | Verify license and format. |
| 43 | Top Down Forest Tileset | itch.io / PixiVan | unknown | https://pixivan.itch.io/top-down-forest-tileset | Very high | Exact map style; verify license/download. |
| 44 | Top-Down Forest Tileset | itch.io / GameToolkit.com | unknown | https://gametoolkit.itch.io/top-down-forest-tileset | Very high | Exact map style; verify license. |
| 45 | Top down forest tileset pack | itch.io / REIMONKEY | unknown | https://reimonkey.itch.io/forest-tileset-pack | High | Verify license. |
| 46 | 2d Lost Garden Zelda style tiles 32x32 | OpenGameArt | unknown | https://opengameart.org/content/2d-lost-garden-zelda-style-tiles-resized-to-32x32-with-additions | High | Good open-world ground; verify license. |
| 47 | ZRPG Tiles | OpenGameArt | unknown | https://opengameart.org/content/zrpg-tiles | High | RPG tiles; verify. |
| 48 | World Map Tiles | OpenGameArt | unknown | https://opengameart.org/content/world-map-tiles | Medium | Useful for minimap/terrain; verify. |
| 49 | Dark Forest - Sprites - Pixel art | itch.io / Nerd_Gengar | unknown | https://cloud-guy.itch.io/dark-forest-sprites-pixel-art | Very high | Fits night forest; verify license. |
| 50 | Forest tilemap | itch.io / Lukas311202 | unknown | https://lukas311202.itch.io/forest-tileset | Medium | Verify. |
| 51 | Cute Forest Tilemap | itch.io / Sleet Studios | unknown | https://sleet-studios.itch.io/cute-forest-tilemap | Medium | Could be too cute; verify. |
| 52 | Forest Tileset | itch.io / rubberTriangle | unknown | https://rubbertriangle.itch.io/forest-tilemap | Medium | Verify. |
| 53 | Forest Tileset16x16 | itch.io / Z.dextiny | unknown | https://zdextiny.itch.io/forest-tilemap | Medium | Verify. |
| 54 | Platformer Kit | Kenney | CC0 | https://kenney.nl/assets/platformer-kit | Medium | Safe CC0 fallback, not exact top-down. |
| 55 | Mini Dungeon | Kenney | CC0 | https://kenney.nl/assets/mini-dungeon | Low/medium | Safe CC0 for ruins/dungeon props. |
| 56 | Light Masks | Kenney | CC0 | https://kenney.nl/assets/light-masks | Medium | Safe CC0 for lighting overlays/effects. |
| 57 | Modular Dungeon Kit | Kenney | CC0 | https://kenney.nl/assets/modular-dungeon-kit | Low | 3D-ish/props; use only if fit. |

## Audio candidates — sword slash/cut/hit/music

| # | Candidate | Source | License from MCP | URL | Fit | Risk / next action |
|---:|---|---|---|---|---:|---|
| 58 | Sword Slash | itch.io / Guntex17 | unknown | https://guntex17.itch.io/sword-slash | Very high | Exact SFX; verify license/download. |
| 59 | Sword Slash | itch.io / Solanum Team | unknown | https://solanumteam.itch.io/sword-slash | High | Verify. |
| 60 | Sword Slash | itch.io / Floop_12 | unknown | https://floop-12.itch.io/sword-slash | High | Verify. |
| 61 | Sword slash | itch.io / Fabio.Coro10 | unknown | https://fabiocoro10.itch.io/sword-slash | High | Verify. |
| 62 | HellFire Slash | itch.io / Grimmeon Studio | unknown | https://grimmeon.itch.io/hellfire-slash | High | Good special sword SFX; verify. |
| 63 | 20 Sword Sound Effects (Attacks and Clashes) | OpenGameArt | unknown | https://opengameart.org/content/20-sword-sound-effects-attacks-and-clashes | Very high | Strong SFX pack; verify license. |
| 64 | Sword Swing | OpenGameArt | unknown | https://opengameart.org/content/sword-swing | Very high | Exact swing SFX; verify. |
| 65 | Medieval sound effects - Weapon impacts | OpenGameArt | unknown | https://opengameart.org/content/medieval-sound-effects-weapon-impacts | High | Good hit/cut impact; verify. |
| 66 | Punches, hits, swords and squishes | OpenGameArt | unknown | https://opengameart.org/content/punches-hits-swords-and-squishes | Very high | Could cover mushroom squish/cut; verify. |
| 67 | Fantasy Weapons and Apparel SFX Library | OpenGameArt | unknown | https://opengameart.org/content/fantasy-weapons-and-apparel-sfx-library | High | Broad SFX; verify. |
| 68 | Knife sharpening slice 2 | OpenGameArt | unknown | https://opengameart.org/content/knife-sharpening-slice-2 | Medium | Secondary cut texture; verify. |
| 69 | Battle March - Epic Orchestral Music Loop | OpenGameArt | unknown | https://opengameart.org/content/battle-march-epic-orchestral-music-loop | High | Combat/boss candidate; verify. |
| 70 | battle loop | OpenGameArt | unknown | https://opengameart.org/content/battle-loop | Medium | Verify. |
| 71 | Jungle Battle Loop | OpenGameArt | unknown | https://opengameart.org/content/jungle-battle-loop | High | Forest battle candidate; verify. |
| 72 | Mystical World Loop + Battle version | OpenGameArt | unknown | https://opengameart.org/content/mystical-world-loop-battle-version | Very high | Exploration+combat pair; verify. |
| 73 | Fast fight / battle music (looped) | OpenGameArt | unknown | https://opengameart.org/content/fast-fight-battle-music-looped | High | Verify. |
| 74 | Bamboo Blitz | OpenGameArt | unknown | https://opengameart.org/content/bamboo-blitz | Very high | Name fits bamboo/ninja zone; verify. |
| 75 | Forest 01 | OpenGameArt | unknown | https://opengameart.org/content/forest-01 | High | Exploration loop candidate; verify. |
| 76 | Glizzy Elf Forest [RPG MUSIC PACK] | OpenGameArt | unknown | https://opengameart.org/content/glizzy-elf-forest-rpg-music-pack | Medium | Verify pack license. |
| 77 | DAYDREAM OF A DEITY: Free Epic Boss Battle Music Loop | itch.io / Fablefly Music | unknown | https://fablefly-music.itch.io/daydream-of-a-deity | Very high | Boss loop candidate; verify license. |
| 78 | JRPG style boss battle music pack | itch.io / adonicipher | unknown | https://adonicipher.itch.io/jrpg-battle-pack | High | Verify license. |
| 79 | Free Dark Fantasy Boss Battle Music Pack Vol. 2 | itch.io / alkakrab | unknown | https://alkakrab.itch.io/fantasy-boss-battle-music-pack-vol-2 | High | Verify license. |

## Utility / UI / collectable-adjacent candidates

| # | Candidate | Source | License from MCP | URL | Fit | Risk / next action |
|---:|---|---|---|---|---:|---|
| 80 | Input Prompts | Kenney | CC0 | https://kenney.nl/assets/input-prompts | Medium | Safe UI controls icons; UI remains GameFabrica-generated but this is safe. |
| 81 | Flag Pack | Kenney | CC0 | https://kenney.nl/assets/flag-pack | Low/medium | Safe markers/zone flags if needed. |
| 82 | Development Essentials | Kenney | CC0 | https://kenney.nl/assets/development-essentials | Medium | Safe common icons/buttons; not gameplay-critical. |

## Recommended short list for external_asset_curator

Prioritize these if their licenses are clear:

1. `opengameart:anim-top-down-assassin` or `opengameart:ninja-adventure-free-sprite` for player.
2. `itchio:pinogames.itch.io/evil-mushroom-pixel-art-pack`, `itchio:republic32.itch.io/mushroom-enemy`, `opengameart:mushroom-dude` for enemies.
3. `opengameart:sword-sprites`, `opengameart:lpc-short-sword`, `itchio:royniel.itch.io/sci-fi-katana-sword` for weapons/icons.
4. `itchio:pixivan.itch.io/top-down-forest-tileset`, `opengameart:2d-lost-garden-zelda-style-tiles-resized-to-32x32-with-additions`, `itchio:cloud-guy.itch.io/dark-forest-sprites-pixel-art` for environment.
5. `opengameart:20-sword-sound-effects-attacks-and-clashes`, `opengameart:punches-hits-swords-and-squishes`, `opengameart:mystical-world-loop-battle-version`, `opengameart:bamboo-blitz`, `itchio:fablefly-music.itch.io/daydream-of-a-deity` for audio.

Do not use any `unknown` license asset in runtime until Stage 3.30 verifies license and downloads a real ZIP/image/audio/font/asset file, not HTML.
