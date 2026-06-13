# ASSET CREDITS — «Грибное Нашествие»

Stage 3.45 нормализовал выбранные production assets в `game/gamefabrica-game-10/assets/` и создал `asset-map.json`. Runtime должен использовать только локальные файлы; hotlink/CDN запрещены.

## CC0 / Public Domain / Kenney free assets

- `Anim. Top Down Assassin` by GoopyBus — OpenGameArt — CC0 — https://opengameart.org/content/anim-top-down-assassin
  - Production file: `assets/player/player_main_assassin_clean.png`
  - Note: copied locally; runtime outline/shadow/rim light may be applied non-destructively.
- `Mushroom, Dude` by sparrow666 — OpenGameArt — CC0 — https://opengameart.org/content/mushroom-dude
  - Production file: `assets/enemy/enemy_mushroom_dude.png`
  - Note: copied locally; variants may use procedural tint/outline/scale overlays.
- `20 Sword Sound Effects (Attacks and Clashes)` by StarNinjas — OpenGameArt — CC0 — https://opengameart.org/content/20-sword-sound-effects-attacks-and-clashes
  - Production files: `assets/audio/sfx_sword_attack_01..10.ogg`, `assets/audio/sfx_sword_clash_01..10.ogg`
  - Note: browser-safe OGG files extracted from selected archives; archives are not runtime assets.
- `25 CC0 mud sfx` by rubberduck — OpenGameArt — CC0 — https://opengameart.org/content/25-cc0-mud-sfx
  - Production files: `assets/audio/sfx_mushroom_squish_01..25.ogg`
  - Note: browser-safe OGG files extracted from selected archive.
- `Dark Woods Loop` by beardalaxy — OpenGameArt — CC0 — https://opengameart.org/content/dark-woods-loop
  - Production file: `assets/audio/music_dark_woods_loop.ogg`
- `Jungle Battle Loop` by omfgdude — OpenGameArt — CC0 — https://opengameart.org/content/jungle-battle-loop
  - Production file: `assets/audio/music_jungle_battle_loop.ogg`
- `Platformer Kit`, `Mini Dungeon`, `Light Masks` by Kenney — CC0 / Kenney free assets — https://kenney.nl/
  - Stage 3.45 note: retained as credited fallback/support source only; archives were not promoted to production runtime gameplay assets because selected runtime-safe external/procedural alternatives are sufficient.

## CC-BY attribution required

- `Large Mushroom` by FunwithPixels — OpenGameArt — CC-BY 4.0 chosen from page's available licenses — https://opengameart.org/content/large-mushroom
  - Production file: `assets/enemy/enemy_large_mushroom_boss.png`
  - Change note: copied locally; runtime may add outline, contact shadow, violet aura, and eye overlays without hiding attribution.
- `Sword Sprites` by Meepedy — OpenGameArt — CC-BY 3.0 chosen from page's available licenses — https://opengameart.org/content/sword-sprites
  - Manifest titles: `Sword Sprites / sword1.png`, `Sword Sprites / sword2.png`, `Sword Sprites / sword3.png`, `Sword Sprites / sword4.png`, `Sword Sprites / sword5.png`, `Sword Sprites / sword6.png`
  - Production files: `assets/items/item_sword_wind_katana.png`, `assets/items/item_sword_heavy_nodachi.png`, `assets/items/item_sword_moon_tanto.png`, `assets/items/item_sword_flame_blade.png`, `assets/items/item_sword_frost_cyber_sword.png`, `assets/items/item_sword_hunter_blade.png`
  - Change note: copied locally with stable filenames for backpack/active sword icons; UI padding/outline/trail chips are GameFabrica-generated.
- `2d Lost Garden Zelda style tiles resized to 32x32 with additions` by Daniel Cook, Jetrel, Saphy (TMW), Zabin, Bertram — OpenGameArt — CC-BY 3.0 — https://opengameart.org/content/2d-lost-garden-zelda-style-tiles-resized-to-32x32-with-additions
  - Production file: `assets/background/background_lost_garden_tiles.png`
  - Change note: copied locally; runtime may apply cool moon tint and procedural spore/dojo/bamboo overlays.
- `Battle March - Epic Orchestral Music Loop` by PlayOnLoop — OpenGameArt — CC-BY 3.0 — https://opengameart.org/content/battle-march-epic-orchestral-music-loop
  - Production file: `assets/audio/music_battle_march_boss.wav`
  - Change note: copied locally as boss music loop; preserve attribution in any game credits screen/about panel if one is shown.

## Integration status

- External Asset Mode remains active: `mode=external-assets`, `fallback_used=false`.
- Production-normalized local files: 58.
- Partial procedural fallbacks are documented for non-promoted archives/support roles and for UI/HUD/buttons/menus, which remain GameFabrica-generated.
