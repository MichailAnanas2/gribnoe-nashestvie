# GameFabrica Procedural Assets Spec

## 1. Источник данных

Run: `gamefabrica-game-10`, session `session-20260612-225326-d36d0e`; lock verified. Spec основан на `brief.md`, `game-design.md`, `technical-plan.md`, `design-direction.md`, `design-diversity-report.md`, `external-asset-style-unification-plan.md`, `asset-candidates.md`, `selected-assets-manifest.json`, `asset-license-report.md`, `external-assets-manifest.json`, `asset-map.json`, `asset-integration-report.md`, `ASSET_CREDITS.md` и procedural skill references.

External Asset Mode активен, `fallback_used=false`: main gameplay assets должны ссылаться на локальные файлы из `asset-map.json`, если они загрузились. Procedural assets в этой спецификации нужны для unification layers, UI/HUD, buttons, icons, effects, particles, simple backgrounds, projectiles/collectables и fallback при load failure. Внешние изображения не нужны для UI/effects/fallback; hotlinks/CDN запрещены.

Терминологический и локализационный контракт: **процедурные ассеты** — это рисуемые Canvas/SVG/CSS формы, эффекты, UI-оболочки и fallback-силуэты без зашитых строк. UI поддерживает **русский** и **английский** через localization dictionary; локализуемые подписи не рисуются внутри Canvas/SVG, а размещаются как DOM/CSS-текст рядом с ассетами.

## 2. Список обязательных ассетов

### Local external primary assets from `asset-map.json`

- Player: `assets/player/player_main_assassin_clean.png` — main ninja sprite, CC0.
- Enemies: `assets/enemy/enemy_mushroom_dude.png`, `assets/enemy/enemy_large_mushroom_boss.png` — mushroom variants/boss/tank/hive base.
- Weapons: 6 sword icons in `assets/items/` — backpack/active sword cards.
- Background: `assets/background/background_lost_garden_tiles.png` — optional terrain/tiles.
- Audio: local exploration/combat/boss music, sword attack/clash, mushroom squish.

### Procedural/GameFabrica-generated required assets

- Unified sprite wrapper: outline, shadow, rim light, hit flash, tint accents.
- 6 sword trails: Wind, Nodachi, Moon Tanto, Flame, Frost Cyber, Hunter.
- Mushroom hit/death effects: squash, coral flash, spore burst, ink flecks.
- Pseudo-3D contact shadows and depth cues.
- Procedural collectables/rewards: spores, heart talisman, dash energy.
- Procedural projectiles: poison/coral spore bullets.
- HUD/inventory/backpack cards, buttons, settings/menu/win/lose screens.
- Mobile controls: joystick + attack/dash/backpack buttons.
- Inline SVG icons: pause, settings, backpack, sword, heart, dash, warning, language/sound.
- Fallback silhouettes for player, mushrooms, swords, obstacles, background decals.

## 3. Игрок

Primary: use external assassin sprite if loaded. Procedural layer spec:

- **Silhouette:** sharp vertical anime ninja; sprite unified with 1–2 logical px ink outline, narrow ellipse shadow, cyan/silver moon rim from upper-left.
- **Palette role:** sprite original tinted only subtly; rim `Slash Cyan/Moon Silver`, shadow `Ink Night`, hit flash `Bloodless Coral` 80–120 ms.
- **States:** idle, moving, dash, attack, hit, defeated. Dash adds 2–4 afterimages/streaks for 140–220 ms. Hit adds coral flash + brief invulnerability blink.
- **Fallback only:** capsule body 20×34, masked head ellipse, triangular scarf 14×8 pointing opposite movement, two leg wedges, narrow shadow 28×8. No primary replacement if external image works.
- **Collision shape:** circle/ellipse around feet/body, radius 14–18 logical px; attack is separate sector.
- **Mobile readability:** body silhouette 42–56 logical px tall; scarf/afterimage must not hide enemies.

## 4. Основные препятствия или враги

Primary: external mushrooms. Procedural unification/variant overlays:

- **Small jumper:** base `Mushroom, Dude`, scale 24–34 px tall, small oval shadow; motion squash on jump. Shape cue: compact dome + big eyes.
- **Tank:** `Large Mushroom`, 46–58 px, wide shadow, heavier outline; shape cue: broad cap + thick stem.
- **Poison mushroom:** `Mushroom, Dude` with jagged green spots, poison trail dots, spiky warning outline on active dash. Hazard shape not only green.
- **Spore shooter:** cap overlay with one target-eye circle/crosshair and small barrel-like spore pore; projectile warning cone optional.
- **Hive:** large mushroom/nest, pulsating mycelium rings, violet aura, multiple small eye dots; spawn indicator before enemies appear.
- **Boss:** 96–140 px, multiple eyes, violet aura, large contact shadow, readable phase glow; death becomes large spore collapse.
- **Collision:** small/tank/boss circles/ellipses, not image bounds; projectiles small circles; hive static ellipse.

## 5. Бонусы или награды

- **Spore score:** procedural glowing oval/circle, 8–14 px, `Spore Lime` core + violet outer fleck; collect arc to player; collision circle radius 8–12.
- **Heart health:** talisman leaf-heart silhouette, 18–24 px, `Bloodless Coral` fill with `Moon Silver` shine; pickup pulse.
- **Dash energy:** small scroll/lightning capsule, 18–24 px, `Slash Cyan` zigzag; pickup restores dash.
- **Rank/zone tick:** HUD/overlay icon in `Hunter Gold`, star/seal shape, not world collectable.
- Rewards are round/soft/glowing; hazards are jagged/pulsing/spored.

## 6. Нейтральные объекты

- **Bamboo:** thin vertical strokes with lance leaves, dark `Bamboo Dusk`, soft shadow; decorative or soft obstacle.
- **Dojo slabs:** skewed quadrilaterals/rectangles, `Moon Indigo` + `Rice Paper` edge dust, sorted by y.
- **Rocks:** uneven polygons, blue-violet tint, shadow ellipse.
- **Mycelium decals:** clustered ellipses and lines, `Mycelium Violet`, may signal corrupted zone but not always damaging.
- **Safe lantern/checkpoint:** optional small stone base + moon glow; no localized text inside drawing.

## 7. Фон

Layering:

1. Base gradient `Ink Night -> Moon Indigo` behind stage/menu.
2. If external tileset loads: draw local tiles with cool blue-violet overlay, no raw daylight mismatch.
3. Procedural ground patches: bamboo dusk ovals, mycelium violet clusters, ruin slabs.
4. Parallax silhouettes: bamboo at stage/menu edges, slow spore dots.
5. Foreground vignette only subtle; do not reduce combat readability.

Pseudo-3D: all objects use base/feet anchors and y-sort; shadows scale with uniform object scale; decorative elements adapt, gameplay content never stretches independently.

## 8. Частицы и эффекты

- **Sword trails:** 120–260 ms, shape-coded per sword, alpha fade, not screen-filling.
- **Hit burst:** 6–14 particles normal, 3–6 lowFx; `Spore Lime`, `Mycelium Violet`, `Moon Silver`, occasional `Bloodless Coral` flash.
- **Ink flecks:** small dark triangles/dots, 80–160 ms, low count.
- **Dash streaks:** 2–4 cyan/silver afterimages or tapered lines, 140–220 ms.
- **Zone clear:** expanding moon ring + 12–24 spores desktop / 6–10 mobile.
- **Low-performance:** lower counts, no shadowBlur, no camera shake, trails still visible via solid arcs/polygons.

## 9. UI иконки

Inline SVG, no external icon font:

- Pause: two vertical lacquer bars in `viewBox="0 0 24 24"`.
- Settings: simple 8-tooth gear or sun seal, readable at 24px.
- Backpack: rounded talisman bag + strap, 24–32px.
- Sword: diagonal blade polygon + guard line, 24–48px.
- Heart/health: talisman leaf-heart, not realistic heart if space tight.
- Dash: three afterimage chevrons.
- Warning: jagged spore triangle/coral edge.

Icons use stroke/fill plus shape cues. Labels are DOM localization strings, not baked into SVG paths.

Для языков `русский` и `английский` SVG-иконки остаются одинаковыми; меняются только DOM labels из словаря. Процедурные ассеты не должны превращаться в носитель локализуемого текста.

## 10. Экранные кнопки телефона

Type: **hybrid controls — virtual joystick + action buttons**.

- Joystick: left bottom control zone, base 96–112px, inner knob 42–52px, dark ink circle + cyan rim.
- Attack: right bottom, 68–76px, largest, slash icon, vermilion/cyan feedback depending active sword.
- Dash: 56–64px, afterimage chevrons, conic cooldown ring.
- Backpack: 56–64px, talisman bag icon, opens overlay and pauses gameplay.
- States: normal, pressed, cooldown/disabled, hidden. Hidden on desktop and on menu/settings/backpack/pause/win/lose/result.
- Position: safe-area bottom padding; separate `.game-controls` zone, not over gameplay objects.

## 11. Меню и декоративные элементы

- Main menu: moon disk, bamboo silhouettes, drifting spores, title as DOM text, lacquer buttons.
- Loading: moon circle + rotating spore brush arc; minimum 2000 ms; controls hidden.
- Settings: lacquer panel, rice-paper chips/toggles, language/sound icons.
- Win: brighter moon, spore-lime fireflies, hunter-gold rank seal.
- Lose: mycelium fog, coral edge, no gore.
- Decorative elements must fit viewport and not cause scroll.

## 12. Состояния ассетов

- **Normal:** thin outline, stable shadow, no excessive glow.
- **Hover/focus UI:** cyan outline + slash notch; keyboard focus visible.
- **Pressed UI/control:** scale 0.92–0.96, darker fill, short rim flash.
- **Disabled/cooldown:** muted fog opacity, diagonal hatch or radial cooldown ring.
- **Hit:** coral/white flash 80–120 ms, squash, particles.
- **Collect:** pull arc, small pulse, HUD value pulse.
- **Win/clear:** hunter-gold ring and softened spore fireflies.
- **Lose/damage:** coral edge, small shake only if motion allowed.

## 13. Размеры и пропорции

- Не деформировать: player, mushrooms, sword icons, projectiles, collectables, controls, minimap cells, tiles. Uniform scale only.
- Canvas logical desktop: 1280×720 style viewport; mobile: 360×640 or 9:16 equivalent. Formula: `scale = min(availableWidth / designWidth, availableHeight / designHeight)`.
- DevicePixelRatio: backing buffer DPR-aware, cap on mobile; CSS size separated from logical draw size.
- Fixed proportions: player tall/narrow, mushrooms dome/stem, spore projectile circular, attack arcs radial, joystick circular.
- On small screen: simplify details; keep silhouette and outline, reduce particle count, preserve hit/trail state.

## 14. Collision shape рекомендации

- Player: circle/ellipse radius 14–18 at feet/base anchor.
- Small mushroom: circle radius 10–14.
- Tank: ellipse/circle radius 20–26.
- Boss: ellipse radius x 48–70, y 32–50; attacks/projectiles separate.
- Sword attack: sector arc centered at player, radius per sword, angle per sword; visual trail may be larger than hit sector but must not mislead.
- Spore projectile: circle radius 5–8.
- Collectable: circle radius 8–12.
- Obstacles: simple circles/rectangles/ellipses with safe margin; no pixel-perfect collisions.

## 15. Low-performance варианты

- Disable shadowBlur; use flat translucent ellipses/glows.
- Particle counts: mobile normal 40–70 total, lowFx 20–35; per-hit 3–6.
- Trails: draw one solid arc/polygon + fade, not multiple gradients.
- Fog/spore drift: static dots or update at low frequency.
- Sprite outline: if 4-pass outline too costly, draw shadow/rim only or precompute once after load.
- No screen shake for reduced motion; use border flash.
- Audio missing/blocked: no-op audio, visual feedback stays complete.

## 16. Acceptance Criteria ассетов

- External player/enemy/weapon/environment/audio assets are used locally via `asset-map.json` when loaded; procedural main fallback appears only after load failure or explicit procedural role.
- UI/HUD/buttons/menu/backpack/mobile controls are GameFabrica-generated, localized, readable, and do not require external images.
- Six swords differ by trail geometry, color, duration/feel and inventory card swatch.
- Mushrooms, hazards and rewards differ by shape and motion, not only color.
- HUD and controls never cover critical gameplay; overlays are separate visual states.
- Canvas uses logical coordinates, DPR-aware buffer, uniform scaling, y-sort and no independent X/Y stretch.
- SVG icons have `viewBox`, simple primitives, readable stroke/fill at 24–48px.
- CSS has variables, responsive mobile/desktop states, focus/pressed/disabled, `prefers-reduced-motion` fallback.
- All localizable labels are DOM/I18N strings, not baked into Canvas/SVG art.
- Works in Chrome and Яндекс.Браузер desktop/mobile without CDN, external fonts, frameworks, build step or WebGL.
