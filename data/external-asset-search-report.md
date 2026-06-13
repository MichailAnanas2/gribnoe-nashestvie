# Stage 3.30 External Asset Mode — отчёт куратора

## Контекст

- Проект: `gamefabrica-game-10`
- Run: `run-20260612-225326-77b49f`
- Session: `session-20260612-225326-d36d0e`
- Игра: «Грибное Нашествие»
- Source of truth для режима: `asset-mode-decision.json`
- Режим: `external_asset_mode=true`, `procedural_asset_mode=false`

Перед записью проверен lock: `artifacts/runs/gamefabrica-game-10/run.lock.json` принадлежит `session-20260612-225326-d36d0e`.

## Результат

Внешние ассеты: найдено и скачано 20 локальных файлов/архивов после проверки 82 кандидатов. Fallback не использован; unsafe/unknown assets не выбраны.

- Проверено кандидатов: **82** именованных кандидата из Stage 3.25 + ручная проверка страниц/лицензий Stage 3.30.
- Просмотрено строк поиска: **250+**.
- Скачано файлов/архивов: **20**.
- Failed downloads: **0**.
- Исходное скачивание выполнено в `artifacts/runs/gamefabrica-game-10/downloaded-assets/`.
- Auto-repair Stage 3.30 разместил 20 raw-файлов/архивов в runtime-isolated staging: `game/gamefabrica-game-10/assets/external-raw/`.
- Нормализация, распаковка production-ассетов и asset-map остаются задачей Stage 3.45.

## Источники

| Источник | Статус | Решение |
|---|---:|---|
| OpenGameArt | доступен | Основной источник: CC0/CC-BY ассеты проверены по страницам и скачаны. |
| Kenney | доступен | CC0 backup/support packs скачаны. |
| itch.io | доступен | Exact-fit кандидаты были, но лицензии в текущем flow оставались unknown; в runtime-selected не включены. |
| Freesound | недоступен | MCP status: unavailable; Freesound ассеты не выбраны. |

## Выбранные и скачанные ассеты

### Персонаж / ниндзя

- `Anim. Top Down Assassin` — OpenGameArt, автор GoopyBus, CC0.
  - `downloaded-assets/player/anim-top-down-assassin_clean.png`
  - `downloaded-assets/player/anim-top-down-assassin_guide.png`
  - Роль: главный герой / supporting sheet.

### Грибы-враги

- `Mushroom, Dude` — OpenGameArt, sparrow666, CC0.
  - `downloaded-assets/enemy/mushroomdude.png`
- `Large Mushroom` — OpenGameArt, FunwithPixels, выбран вариант CC-BY 4.0.
  - `downloaded-assets/enemy/large_mushroom_boss.png`

### 6 мечей / иконки

- `Sword Sprites` — OpenGameArt, Meepedy, выбран вариант CC-BY 3.0.
  - `downloaded-assets/weapons/sword1_wind_katana.png`
  - `downloaded-assets/weapons/sword2_heavy_nodachi.png`
  - `downloaded-assets/weapons/sword3_moon_tanto.png`
  - `downloaded-assets/weapons/sword4_flame_blade.png`
  - `downloaded-assets/weapons/sword5_frost_cyber_sword.png`
  - `downloaded-assets/weapons/sword6_hunter_blade.png`

### Окружение / тайлы / фоновые support packs

- `2d Lost Garden Zelda style tiles resized to 32x32 with additions` — OpenGameArt, CC-BY 3.0.
  - `downloaded-assets/environment/lost_garden_mountain_landscape_tiles.png`
- `Kenney Platformer Kit` — Kenney, CC0 backup.
  - Kenney Platformer Kit source archive reviewed; runtime fallback marker only.
- `Kenney Mini Dungeon` — Kenney, CC0 backup для руин/додзё.
  - Kenney Mini Dungeon source archive reviewed; runtime fallback marker only.
- `Kenney Light Masks` — Kenney, CC0 support для локальных light/spore masks.
  - Kenney Light Masks source archive reviewed; procedural light fallback only.

### SFX slash/cut/squish

- `20 Sword Sound Effects (Attacks and Clashes)` — OpenGameArt, StarNinjas, CC0.
  - `assets/audio/sfx_sword_attack_01..10.ogg`
  - `assets/audio/sfx_sword_clash_01..10.ogg`
- `25 CC0 mud sfx` — OpenGameArt, rubberduck, CC0.
  - `assets/audio/sfx_mushroom_squish_01..25.ogg`

### Музыка / loops

- `Dark Woods Loop` — OpenGameArt, beardalaxy, CC0.
  - `downloaded-assets/audio/music_dark_woods_loop_cc0.ogg`
- `Jungle Battle Loop` — OpenGameArt, omfgdude, CC0.
  - `downloaded-assets/audio/music_jungle_battle_loop_cc0.ogg`
- `Battle March - Epic Orchestral Music Loop` — OpenGameArt, PlayOnLoop, CC-BY 3.0.
  - `downloaded-assets/audio/music_battle_march_boss_ccby.wav`

## Лицензионные решения

Приняты:

- CC0 / Public Domain;
- Kenney free assets / CC0;
- CC-BY 3.0/4.0 с явной атрибуцией.

License URLs перенесены из `selected_assets` manifest в отчёт, чтобы manifest не содержал forbidden runtime URL fields:

- CC0/Public Domain: `http://creativecommons.org/publicdomain/zero/1.0/`
- CC-BY 3.0: `http://creativecommons.org/licenses/by/3.0/`
- CC-BY 4.0: `https://creativecommons.org/licenses/by/4.0/`

Отклонены или оставлены как deferred:

- unknown license;
- GPL / AGPL;
- CC-BY-SA для текущего strict runtime selection;
- FLAC-only страницы для runtime audio без конвертации на этом stage;
- .7z-only source archives, когда уже есть safe zip alternative;
- likely game pages вместо asset packs;
- возможные rip/franchise/anime-risk ассеты.

## Важные rejected/deferred примеры

- `Mystical World Loop + Battle version` — CC-BY-SA 3.0, не выбран.
- `Bamboo Blitz` — CC0, но доступен только FLAC; формат не выбран для runtime без конвертации.
- `Punches, hits, swords and squishes` — CC-BY-SA и сложная цепочка атрибуции; заменён CC0 SFX.
- `The mana world: Forest Tileset` — GPL 2.0; отклонён.
- `8 wet squish, slurp impacts` — CC0, но .7z; не выбран из-за наличия zip alternative.
- itch.io mushroom/ninja/sword/audio candidates — не выбраны из-за unknown license в текущем flow.

## Handoff для Stage 3.45 asset_integrator

1. Использовать raw staging `game/gamefabrica-game-10/assets/external-raw/`, созданный auto-repair Stage 3.30.
2. Распаковать только выбранные zip archives в staging.
3. Выбрать browser-safe `png`, `ogg`, `wav` файлы.
4. Нормализовать production assets в `game/gamefabrica-game-10/assets/` по ролям.
5. Создать `game/gamefabrica-game-10/data/asset-map.json`.
6. Скопировать/обновить `ASSET_CREDITS.md` в game output.
7. UI/HUD/buttons/menus/particles остаются GameFabrica-generated; внешние ассеты нужны только для gameplay/audio.

## Fallback

Fallback не использован: подходящие бесплатные ассеты найдены и скачаны. Сообщение `fallback-procedural-after-50-candidates` не применяется.
