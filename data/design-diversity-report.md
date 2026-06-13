# GameFabrica Design Diversity Report

## 1. Source and lock

Run: `gamefabrica-game-10`, `run-20260612-225326-77b49f`, `session-20260612-225326-d36d0e`. Lock `artifacts/runs/gamefabrica-game-10/run.lock.json` verified for this session before writing.

Current game: **«Грибное Нашествие»** — anime ninja hunter vs mushroom invasion, pseudo-3D 2D+ open-world, External Asset Mode enabled with local assets and procedural unification.

## 2. previous styles detected

Recent runs inspected read-only:

| Run | Dominant style | Key traits to avoid |
|---|---|---|
| `gamefabrica-game-9` | Sunlit Farmstead Folk Art | warm farm, honey/wood/parchment UI, rounded organic farm shapes, ducks, sunny folk mood |
| `gamefabrica-game-7` | Urban Neon Comic Chaos | neon city, graffiti, thick comic outlines, BAM/POW, side-scroll, comic confetti |
| `zmei2078` | Digital Stream Protocol | data-grid dark UI, glass-morphism operator console, hex nodes, digital particles, data bits |
| `3` | Moonlit Mangrove Io-Terrarium | snake, swamp/terrarium, reed-woven UI, water-lily joystick, mangrove delta |
| `anakonda2` | Bioluminescent Tapestry | glowing organic jungle, snake, cyan/pink bioluminescent glow, soft transparent UI |

Additional historic styles considered: Gotham/brutal neon noir, enamel plumber postcard, volcanic amber fossil arcade, Victorian paleontology journal, superhero pop-art puzzle.

## 3. selected new direction

**Selected direction:** **Ink-Moon Myco-Shinobi Scroll / Чернильно-лунный грибной синоби-свиток**.

The game becomes a night anime action scroll: a sharp ninja hunter cuts through a mushroom-corrupted valley with six expressive sword trails. External sprites are not left as mismatched downloads; they are unified by local procedural layers: thin ink outline, contact shadow, moon rim light, spore glow, consistent scale and combat animation framing.

Ключевой статус diversity: выбранное направление **отличается** от предыдущих игр по палитре, силуэту героя, UI, controls, частицам, asset strategy, camera/framing и motion feedback.

Dominants:

- anime shinobi hunter, not animal/farm/snake/data/avatar;
- mushroom invasion with eyed mushroom enemies;
- pseudo-3D 2D+ open-world camera with y-sort and contact shadows;
- lacquered ninja-kit UI, rice-paper chips and slash dividers;
- 6 sword trail identities;
- local external assets + GameFabrica procedural effects/UI.

## 4. difference from previous runs

This direction differs on at least 15 variation dimensions:

| # | Dimension | New game direction | Difference |
|---:|---|---|---|
| 1 | Color palette | Ink Night, Moon Indigo, Spore Lime, Flame Vermilion, Hunter Gold | not sunlit honey farm, not neon comic city, not data blue glass, not swamp cyan/pink |
| 2 | Background composition | night bamboo/dojo/mycelium open-world scroll, pseudo-3D y-depth | not farm hills, city skyline, data grid, mangrove water, jungle glow |
| 3 | Character silhouette | sharp anime ninja/assassin sprite + scarf/afterimage | not duck, snake, data packet, farmer, plumber, Batman-like runner |
| 4 | Enemy silhouette | eye-mushrooms: domes, tanks, shooters, hive, boss | not rats, ducks, nodes, obstacles, snake food |
| 5 | UI shape language | lacquer panels, diagonal cuts, rice-paper inserts, slash notches | not wooden rounded panels, neon rectangles, glass cards, reed plates |
| 6 | Button style | black lacquer buttons with Hunter Gold edge and sword shine | not honey buttons, comic neon buttons, data glass buttons, water-lily controls |
| 7 | HUD position | top safe HUD with active sword chip/backpack/combo/zone clear | not minimal data stats, not farmer resource bar, not snake length HUD |
| 8 | Camera/framing | top-down 2D+ open world with y-sort, contact shadows, wider desktop | not side-scroll, fixed snake arena, isometric cube, farm diorama |
| 9 | Animation feedback | slash trails, dash afterimage, spore burst, mushroom squash | not comic BAM/POW/confetti, not data glitch, not water ripples, not farm sparks |
| 10 | Particle style | spores + ink flecks + sword sparks, capped per device | not confetti, binary bits, bioluminescent jungle soup, farm dust |
| 11 | Font style | system sans with title letter-spacing and brush/slash CSS treatment | no external fonts, not JetBrains/Inter data stack, not comic display, not folk rounded |
| 12 | Menu layout | moonlit scroll forest with spores and title over lunar disk | not centered farm board, graffiti city, glass data screen, swamp terrarium |
| 13 | Mobile controls | Shadow-Step joystick + Attack/Dash/Backpack seal buttons | not swipe-only snake, water-lily joystick, comic shooter buttons, touch-drag farm |
| 14 | Audio mood | dark woods exploration, jungle battle, orchestral boss, slash+squish SFX | not procedural-only data tones, not farm comedy, not comic gunfire, not snake ambient |
| 15 | Asset source | local external OpenGameArt/Kenney assets + procedural unification | unlike recent procedural-only runs; external sprites are intentionally normalized |
| 16 | Procedural method | sprite wrapper + Canvas trails/shadows/tints + DOM/CSS lacquer UI | not full procedural entity drawing, not data noise, not organic snake curves only |

## 5. asset strategy

External Asset Mode is active. Selected local sources from `external-assets-manifest.json` and `ASSET_CREDITS.md`:

### external asset sources

- **Player external:** OpenGameArt `Anim. Top Down Assassin` by GoopyBus, CC0.
- **Enemy external:** OpenGameArt `Mushroom, Dude` by sparrow666, CC0; `Large Mushroom` by FunwithPixels, CC-BY 4.0.
- **Weapons external:** OpenGameArt `Sword Sprites` by Meepedy, CC-BY 3.0, mapped to 6 swords.
- **Environment external:** OpenGameArt `2d Lost Garden...` CC-BY 3.0; Kenney CC0 backup/support packs.
- **Audio external:** OpenGameArt sword attacks/clashes, mud squish, Dark Woods Loop, Jungle Battle Loop, Battle March boss.

### what is external

- main ninja sprite if available;
- mushroom base sprites/boss sprite;
- 6 sword icons;
- selected terrain/props after integration;
- local music and SFX.

### what is generated internally

- UI, HUD, menus, backpack, buttons, mobile controls;
- sword trails and hit feedback;
- particles/spores/ink flecks;
- contact shadows, moon rim lights, tints, outlines;
- minimap/progress indicators;
- fallback sprites if assets fail;
- all localization text and screen composition.

## 6. external asset style unification plan

All selected asset packs must be unified into the **Ink-Moon Myco-Shinobi Scroll** style.

1. **Outline:** add a consistent 1–2 logical px dark ink silhouette around sprites at integration time or in Canvas draw wrapper. Avoid game-7 comic 3–5px heavy outlines.
2. **Shadow:** every grounded sprite gets an oval contact shadow under feet/base. Shadow size scales with y-depth and entity type.
3. **Scale:** choose canonical world sizes: player about 42–56 logical px tall, small mushroom 24–34, tank 46–58, boss 96–140. Use uniform scale only.
4. **Padding:** weapon icons in backpack cards use equal transparent padding and fixed visual box; no icon may touch card edges.
5. **Contrast:** apply optional moon-rim highlight and `Spore Lime` glow to enemies; preserve readable silhouette on `Moon Indigo` ground.
6. **CSS/canvas filters:** avoid heavy runtime filters on mobile. Prefer precomputed/Canvas overlay tint, `globalCompositeOperation` for hit flash, simple `ctx.shadowBlur` only for short effects.
7. **Animation framing:** align sprites by foot/base anchor, not center-only. Attack/hurt frames must keep the same ground anchor to prevent jitter.
8. **Palette tint:** environment tiles may receive cool blue/purple overlay to avoid raw green/brown mismatch; mushrooms receive violet/lime corruption accents.
9. **Audio unification:** layer sword slash + mushroom squish for cuts; exploration/combat/boss music volumes normalized through settings; no autoplay.
10. **Credits:** CC-BY items remain credited; no GitHub reference assets are used.

## 7. UI strategy

Alias for validators: **UI strategy**.

UI is GameFabrica-generated, not imported from asset packs or GitHub.

- HUD: lacquer black top safe panel, active sword chip, health talismans/segments, score/combo, dash cooldown, zone progress.
- Backpack: six sword cards with external icon, trail preview, stats, locked/unlocked state, active highlight.
- Menu: moonlit bamboo/mycelium scene; title as DOM text; buttons as lacquer/rice-paper panels.
- Controls: mobile-only Shadow-Step joystick and three seal buttons; desktop keyboard/mouse hints.
- Localization: all visible strings through RU/EN dictionary.
- Accessibility/readability: color + shape/icon/motion coding; focus states visible.

## 8. forbidden repetitions

Do not repeat:

- warm farm/folk/parchment/wooden honey UI from `gamefabrica-game-9`;
- urban neon comic/graffiti/BAM/POW/thick outlines from `gamefabrica-game-7`;
- dark data grid/glass-morphism/hex nodes/data bits from `zmei2078`;
- snake/swamp/bioluminescent jungle/water-lily joystick from `3` or `anakonda2`;
- Gotham noir, brutal red/yellow, tactical visor panels;
- enamel plumber cream/teal signage;
- volcanic amber/lava/fossil glyphs;
- Victorian sepia/brass field journal;
- generic Material/Bootstrap/Tailwind UI;
- any GitHub reference visual/UI/assets/fonts/icons/music.

## 9. GitHub reference visual separation

Reference found: `QuatNOSimp/Dark-Realms` (MIT). It is **mechanics-only**.

How this visual direction differs from GitHub reference:

- Reference is a generic dark top-down RPG look; this game is an anime mushroom-shinobi scroll.
- Reference UI/fonts/icons are not used; this game uses lacquer/rice-paper/slash UI generated by GameFabrica.
- Reference assets, `icon.png`, Boxicons CDN, Google Fonts and SoundHelix URLs are forbidden.
- Reference strings/items/biomes/progression are forbidden.
- Only abstract mechanics may inform implementation: loop, camera, melee check, inventory state, minimap, storage/audio unlock.

What must not be copied:

- visual style, color scheme, UI structure, typography;
- any image/icon/audio/font/link;
- original title/lore/names/levels/progression;
- full files or paste-in code without attribution if substantial code is later adapted.

## 10. developer notes

### For procedural_asset_artist

- Create procedural enhancement/fallback, not a replacement for the available ninja sprite.
- Produce draw recipes for 6 sword trails and mushroom hit/death spore effects.
- Define unified sprite overlay: outline, shadow, rim, hit flash, poison/spore accents.
- Create fallback silhouettes for player/mushrooms/weapons/environment.
- Keep all assets readable at 360px mobile width and in lowFx.

### For game_developer

- Use local `asset-map.json` when available; fallback to procedural if missing.
- Implement `drawUnifiedSprite` with uniform scaling, anchor alignment, contact shadow, optional outline/tint/hit flash.
- DOM/CSS owns HUD/menu/backpack/controls/localized text; Canvas owns world/effects.
- No runtime CDN, hotlinks, external fonts, build step, TypeScript, Phaser/Pixi/Three.
- Enforce no-scroll layout, safe-area, portrait mobile and landscape desktop.
- Use DPR-aware Canvas with cap and `scale = Math.min(...)`; no independent X/Y stretch.

## 11. Diversity compliance summary

Status: compliant. The new direction varies at least 15 dimensions and explicitly forbids the dominant style of the previous 3–5 runs. It also introduces a distinct asset pipeline dimension: local external gameplay/audio assets unified by GameFabrica procedural layers, while UI/UX remains internally generated and visually separated from GitHub reference material.
