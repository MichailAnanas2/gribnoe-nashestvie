# GameFabrica Visual Style Guide

## 1. Источник данных

Run: `gamefabrica-game-10`, `run-20260612-225326-77b49f`, `session-20260612-225326-d36d0e`. Перед записью проверен lock: `artifacts/runs/gamefabrica-game-10/run.lock.json` принадлежит `session-20260612-225326-d36d0e`.

Использованы: `brief.md`, `game-design.md`, `technical-plan.md`, `design-direction.md`, `design-diversity-report.md`, `external-asset-style-unification-plan.md`, `asset-candidates.md`, `selected-assets-manifest.json`, `asset-license-report.md`, `external-assets-manifest.json`, `asset-map.json`, `asset-integration-report.md`, `ASSET_CREDITS.md`, а также read-only procedural skills: Canvas/SVG/CSS shape language, visual style kits, animation rules, asset quality checklist. GitHub reference `Dark-Realms` разрешён только как механический ориентир; его визуальные ассеты, UI, fonts/icons/music/URLs запрещены.

External Asset Mode активен: `asset-map.json` сообщает `mode=external-assets`, `fallback_used=false`, `partial_fallbacks_used=true`. Поэтому главный герой, грибы, мечи-иконки, tileset и audio должны использовать локальные лицензированные assets при успешной загрузке. Этот документ задаёт GameFabrica-generated визуальную систему для unification layers, UI, HUD, effects, particles, mobile controls и procedural fallback, а не заменяет найденные внешние gameplay assets.

Локализационный визуальный контракт: **процедурные ассеты** не должны содержать зашитый локализуемый текст. Интерфейс обязан поддерживать **русский** и **английский** через DOM/I18N dictionary; любые labels, названия мечей, подсказки, кнопки и сообщения результата выводятся DOM/CSS-текстом, а не рисуются в Canvas/SVG.

## 2. Выбранный style kit

Основной kit: гибрид **Neon Vector** + **Clean Mobile Arcade**, адаптированный в named concept **Ink-Moon Myco-Shinobi Scroll / Чернильно-лунный грибной синоби-свиток**.

- От Neon Vector берём тёмный фон, светящиеся короткие следы мечей, частицы спор, ясные motion lines.
- От Clean Mobile Arcade берём крупные читаемые формы, простые контуры, сильный mobile contrast и ограничение деталей.
- Не используем generic cyberpunk, comic neon, farm folk, data glass, swamp bioluminescent snake или UI из GitHub reference.

## 3. Общее визуальное направление

Игра выглядит как ночной аниме-свиток: локальные external sprites «вклеены» в один мир через тонкий чернильный outline, овальные contact shadows, холодную лунную rim-подсветку и зелёно-фиолетовые споровые accents. Gameplay Canvas — динамический мир с y-sort и pseudo-3D depth. DOM/CSS — lacquered ninja kit UI: тёмные панели, диагональные срезы, rice-paper inserts, slash notches. Inline SVG — простые иконки рюкзака, паузы, мечей, сердца, dash, warning.

Главные визуальные маркеры:

1. **Moon-ink atmosphere:** глубокий `Ink Night`, `Moon Indigo`, силуэты бамбука, круг луны, дрейф спор.
2. **Shinobi slash choreography:** 6 мечей различаются формой trail, не только цветом.
3. **Myco corruption:** грибы пухлые и глазастые, опасные варианты получают зубчатые пятна, споровый ореол или прицельный глаз.
4. **Pseudo-3D:** объектный anchor у основания, y-sort, масштаб глубины только uniform, shadow ellipse под каждым grounded объектом.
5. **No gore:** попадания — coral flash, squash и распад на споры, без крови.

## 4. Палитра и роли цветов

Роли должны стать CSS variables и Canvas constants.

| Роль | HEX | Назначение |
|---|---:|---|
| `--ink-night` | `#070B18` | дальний фон, loading/menu backdrop, глубокие тени |
| `--moon-indigo` | `#14223D` | основной ночной лес, stage surround, туман |
| `--bamboo-dusk` | `#1E3A32` | безопасная растительность, ground patches |
| `--mycelium-violet` | `#4B2B6F` | грибница, boss aura, corrupted zones |
| `--spore-lime` | `#A6FF4D` | collectables, progress glow, награда |
| `--poison-green` | `#45D36D` | ядовитые следы/снаряды, hazard accent |
| `--slash-cyan` | `#54D6FF` | Wind Katana, Frost, aim hints, focus outline |
| `--flame-vermilion` | `#FF6A2A` | Flame Blade, hit flash, aggressive action |
| `--moon-silver` | `#DDE8F2` | основной текст, moon rim, Moon Tanto |
| `--hunter-gold` | `#F5C15A` | rare sword, rank, CTA, победа |
| `--bloodless-coral` | `#FF526F` | урон, low health, hurt flash без крови |
| `--lacquer-black` | `#11131C` | HUD/menu panels, button surface |
| `--rice-paper` | `#F4E9CF` | light chips/cards sparingly |
| `--muted-fog` | `#8FA3B8` | secondary text, disabled state |

Опасности и бонусы обязаны отличаться формой: reward = круг/капсула/мягкий glow; hazard = зубчатый/пульсирующий/стреловидный контур. Цвет не является единственным смысловым сигналом.

## 5. Силуэтные правила

- **Player:** primary — локальный `player_main_assassin_clean.png`; усиливать силуэт shadow/rim/afterimage. Fallback только если image load fails: острый ninja silhouette из capsule torso, triangular scarf, mask slit, narrow legs.
- **Mushrooms:** primary — `enemy_mushroom_dude.png` и `enemy_large_mushroom_boss.png`; варианты различать contour/overlay: small jumper — маленький купол; tank — широкий тяжёлый овал; poison — зубчатые пятна; shooter — глаз-прицельник; hive — пульсирующая грибница; boss — несколько глаз и violet aura.
- **Swords:** primary icons — 6 локальных sword sprites; gameplay identity — Canvas trails: S-arc, wide brush, triple ticks, ragged flame, angular shards, violet-gold sigil.
- **Rewards:** споры-очки — маленькие светящиеся круглые/капсульные частицы; сердце — talisman leaf/heart shape; dash energy — lightning scroll.
- **Obstacles:** bamboo thin verticals, dojo slabs as angled quadrilaterals, rocks as uneven polygons, mycelium nests as clustered ellipses.

## 6. Правила контраста

- Основной текст: `Moon Silver` на `Ink Night/Lacquer Black`, минимум визуально близко к WCAG AA для UI.
- HUD panels: background alpha 0.82–0.92, border `Slash Cyan`/`Hunter Gold` only for focus/selected.
- Gameplay sprites: thin dark outline 1–2 logical px + optional moon rim highlight на верхне-левой стороне.
- Trail effects: alpha fade, short duration 120–260 ms; trail не должен закрывать грибы, player или projectiles.
- Damage: coral vignette/edge flash 120–180 ms; low motion fallback — static coral border pulse без screen shake.

## 7. Правила читаемости на телефоне

- Target viewport: portrait, stage + HUD + controls без scroll. HUD сверху, gameplay stage в центре, controls снизу; controls не накрывают stage-critical объекты.
- Минимальный gameplay silhouette: player 42–56 logical px tall, small mushroom 24–34, tank 46–58, boss 96–140, projectile spore 10–16.
- Touch targets: минимум 44×44px; attack 68–76px, dash/backpack 56–64px.
- Тексты не рисовать как часть Canvas/SVG art, если они должны локализоваться. Все labels — через localization dictionary.
- Для локализации `русский`/`английский` использовать отдельные строковые ключи; процедурные ассеты могут рисовать только формы, иконки и декоративные знаки без смыслового текста.
- На 360px ширины должны читаться: player, mushroom enemy, hazard spore, collectable spore, active sword chip, health, controls.

## 8. Правила читаемости на ПК

- Target stage 16:9, например logical 1280×720, centered; widescreen показывает больше мира или декоративные side areas, но не растягивает gameplay X/Y независимо.
- Mobile controls hidden on desktop. Keyboard/mouse hints — compact DOM/SVG chips, не постоянная перегрузка HUD.
- HUD — top strip/corners: health+score, combo/zone, active sword+pause/settings. Quick sword hints 1–6 могут быть mini-card strip.

## 9. UI стиль

UI: **Lacquered Shinobi Kit**.

- Panels: `Lacquer Black`, 1–2px border, diagonal cut corners, internal rice-paper lines, slash notches.
- Buttons: black lacquer surface, Hunter Gold edge for primary, Slash Cyan outline for focus, pressed scale 0.96, disabled muted fog opacity + diagonal hatch.
- Menus/settings/backpack/win/lose/result: DOM/CSS screens, no Canvas text for localizable strings.
- Backpack: 6 cards, external sword icon, colored trail swatch, stats, locked/unlocked/active state. Card padding 8–12px mobile; icons never touch edges.
- Title: DOM text with letter spacing and shadow; no external fonts/CDN. Background: moon disk, bamboo silhouettes, slow spores.

## 10. HUD стиль

HUD: **Lacquered Shinobi HUD**.

- Health: 3–5 talisman pips or segmented bar; low HP uses `Bloodless Coral` + jagged warning notch.
- Score/combo: compact DOM chips; combo pulse 80–160 ms only on change.
- Active sword: icon from asset-map + trail color ring + tiny shape cue; name via localization.
- Dash: conic cooldown ring or segmented slash meter; disabled ring dimmed.
- Zone progress: spore-lime/violet bar with small mycelium icon; not a generic rectangle.
- HUD does not cover gameplay on mobile; it owns top safe zone.

## 11. Правила анимации

- Micro feedback: 80–160 ms (button press, hit flash, score pulse).
- Normal feedback: 180–300 ms (attack trail, collect arc, dash afterimage).
- Screen transition: 250–500 ms (menu/win/lose overlay fade).
- Dash afterimage: 2–4 silhouettes/streaks, 140–220 ms, anchored to feet.
- Mushroom hit: coral/white flash 80–120 ms, squash with base anchor fixed, 6–14 spore particles.
- `prefers-reduced-motion`: particles /2, no camera shake, no continuous fog animation; silhouettes and state changes remain clear.

## 12. Правила эффектов

- Sword trails are Canvas effects drawn over sorted entities but under HUD/DOM; each sword has unique geometry.
- Mushroom hit/death effects: spore burst + ink flecks + squash, no gore.
- Pseudo-3D shadows: Canvas ellipses under grounded sprites before drawing sprite; alpha/size by entity type.
- Background effects: limited spore drift, ground decals, bamboo silhouettes, no heavy blur loops.
- Effects have low-performance fallback: reduce particle counts, replace blur with solid alpha shapes, shorten trail lifetime.

## 13. Ограничения производительности

- Canvas DPR-aware backing buffer; cap DPR on mobile (например 1.5–2) and use uniform scale `Math.min(...)`.
- No independent X/Y stretch for gameplay assets, tiles, particles, UI controls or board-like minimap cells.
- Particle budgets: mobile normal 40–70 active, lowFx 20–35, desktop 90–140.
- Avoid large per-frame CSS filters/blur and per-pixel noise. Use gradients and simple primitives.
- DOM HUD updates only on value/state changes or throttled; moving gameplay objects stay on Canvas, not many DOM nodes.
- Cull offscreen world objects and particles.

## 14. Что запрещено визуально

- Не заменять main gameplay external assets процедурными при `fallback_used=false`, кроме load-fail fallback.
- Не использовать hotlinks/CDN, Google Fonts, icon fonts, Boxicons, GitHub reference assets, unknown-license assets.
- Не копировать `Dark-Realms` UI, title, icons, colors, fonts, music URLs, levels/progression.
- Не повторять farm folk, neon comic/graffiti, glass data dashboard, swamp/bioluminescent snake, Gotham noir, volcanic fossil, Victorian journal.
- Не делать danger/reward различие только цветом.
- Не делать gameplay текст частью graphics; labels must be localized.
- Не использовать WebGL/engines/frameworks/build step.

## 15. Что должен использовать game_developer

- `asset-map.json` first: local external player/enemy/sword/environment/audio paths; preserve `ASSET_CREDITS.md` attributions.
- Canvas: gameplay world, sprite unification wrapper, shadows, sword trails, particles, projectiles, procedural fallback silhouettes.
- DOM/CSS: screens, HUD, backpack, settings, win/lose/result, localized text, mobile controls.
- Inline SVG: scalable UI icons with `viewBox` and shape-coded states.
- CSS variables listed above; no external fonts/CDN.
- Rendering rules: logical coordinates, DPR-aware buffer, uniform scale, y-sort, no X/Y distortion, lowFx and reduced-motion fallbacks.
