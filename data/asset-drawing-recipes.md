# GameFabrica Asset Drawing Recipes

## 1. Источник данных

Recipes созданы для `gamefabrica-game-10` после проверки lock для `session-20260612-225326-d36d0e`. Основаны на `visual-style-guide.md` текущей стадии, `brief.md`, `game-design.md`, `technical-plan.md`, `design-direction.md`, `external-asset-style-unification-plan.md`, `asset-map.json`, `external-assets-manifest.json`, `asset-integration-report.md`, `ASSET_CREDITS.md` и procedural shape/animation/quality references.

Контракт: External Asset Mode дополняется, а не заменяется. `fallback_used=false`: primary gameplay assets загружать из локального `asset-map.json`; procedural drawing используется для unification layers, UI/HUD, effects, projectiles/collectables, controls и fallback silhouettes при load failure.

Явный контракт Stage 3.5: **процедурные ассеты** создаются только как Canvas/SVG/CSS графика без внешних изображений для UI, HUD, эффектов, частиц, controls и fallback. Локализация UI должна покрывать **русский** и **английский**; все переводимые labels выводятся DOM/I18N-текстом и запрещены к рисованию как текст внутри Canvas/SVG.

## 2. Общие правила рисования

- Canvas gameplay uses logical world coordinates, y-sort by base anchor, and uniform scale only. Запрещён independent X/Y stretch.
- Backing buffer: CSS size × capped `devicePixelRatio`; world scale = `Math.min(availableW / designW, availableH / designH)`.
- Layer order: background gradient/tiles -> ground decals -> shadows -> y-sorted props/entities -> attack trails/projectiles -> particles -> foreground hints; DOM HUD/overlays above Canvas.
- External sprite wrapper must be non-destructive: contact shadow, thin outline/rim, optional tint/hit flash, same base anchor.
- Text that must localize is DOM/I18N, not Canvas/SVG image text.
- Для `русский`/`английский` хранить строковые ключи отдельно от графики; Canvas/SVG рецепты рисуют только формы, иконки, outlines, частицы и состояния.
- Effects are short and gameplay-readable; lowFx/reduced-motion has simple shape fallback.

## 3. Canvas recipes

### Unified external sprite wrapper

Purpose: make local external assets feel like Ink-Moon Myco-Shinobi Scroll.

Logical inputs: image, baseX, baseY, visualHeight, anchor `{x: 0.5, y: 1}`, state flags `{hit, poison, boss, dash}`.

Draw order:
1. Shadow ellipse at base: player 28×8, small mushroom 24×8, tank 44×14, boss 110×30; fill `rgba(0,0,0,0.35)` normal, lower alpha for decor.
2. Optional 4-pass outline: draw image offset ±1–2 logical px in `Ink Night` tint/mask if feasible; lowFx may skip.
3. Draw image at uniform scale, anchored by base/feet.
4. Moon rim highlight: one or two short strokes/overlay shapes on top-left edge, `Moon Silver`/`Slash Cyan`, alpha 0.35–0.55.
5. Variant overlay: Spore Lime eyes/dots, poison jagged spots, boss violet aura.
6. Hit flash: for 80–120 ms overlay `Moon Silver` then `Bloodless Coral` alpha 0.3–0.5; no permanent recolor.

Acceptance: sprite reads against Moon Indigo at 360px mobile; base anchor does not jitter during animation.

### Pseudo-3D shadows

For every grounded gameplay object draw shadow before sprite. Size by type and y-depth, but scale uniformly. Never use CSS filter per entity. LowFx: flat ellipse only.

## 4. SVG recipes

Use inline SVG for UI icons. Each icon: `viewBox="0 0 24 24"` or `0 0 32 32`, `fill="currentColor"` or controlled CSS variables, `stroke-linecap="round"`, stroke 1.5–2.5.

- Sword icon: diagonal blade polygon from (6,20) to (18,4), guard line, small grip. State cue: selected adds gold ring path.
- Backpack icon: rounded bag/talisman body, flap line, strap arc; locked state adds small diagonal slash, not only gray.
- Dash icon: three right-facing chevrons/afterimages; cooldown adds circular progress ring in CSS/SVG stroke-dasharray.
- Health talisman: leaf-heart polygon/ellipse hybrid; low health uses jagged coral outline.
- Warning spore: triangle/jagged circle + center dot; readable in grayscale.

Labels beside icons must come from localization dictionary.

## 5. CSS recipes

CSS variables: `--ink-night`, `--moon-indigo`, `--bamboo-dusk`, `--mycelium-violet`, `--spore-lime`, `--poison-green`, `--slash-cyan`, `--flame-vermilion`, `--moon-silver`, `--hunter-gold`, `--bloodless-coral`, `--lacquer-black`, `--rice-paper`, `--muted-fog`.

DOM/CSS owns: layout, HUD, menus, settings, backpack, pause, win/lose/result, mobile controls, localized text.

Panel recipe:
1. Fill `Lacquer Black` with subtle vertical gradient.
2. Border 1–2px `rgba(221,232,242,.18)`; selected border `Hunter Gold`.
3. Diagonal corner cuts via `clip-path` or pseudo-elements; fallback normal radius 10–14px.
4. Rice-paper inserts for cards/chips with dark text only if contrast stays high.
5. Focus: `Slash Cyan` outline; pressed: scale 0.96/darker; disabled: `Muted Fog` opacity + diagonal hatch.
6. `prefers-reduced-motion`: remove continuous shimmer/spore drift, keep state color/outline changes.

## 6. Recipe: Player

Primary asset: `asset-map.json.assets.player.path = assets/player/player_main_assassin_clean.png`.

Canvas layer recipe:
- Size: 42–56 logical px tall mobile/world normal; desktop can show same logical size with camera scale.
- Anchor: feet/base center at `(x,y)`, draw image upward.
- Shadow: 28×8 ellipse, alpha 0.35; dash shadow elongated opposite movement.
- Rim: 1–2 short cyan/silver strokes top-left, alpha 0.4.
- Dash feedback: 2–4 afterimages behind player, same sprite/fallback silhouette, alpha 0.25 -> 0.05, lifetime 140–220 ms.
- Attack stance: do not stretch sprite; optional 1–2px offset lean in direction.
- Hit: coral/white flash 80–120 ms + invulnerability blink; no blood.

Fallback silhouette if image fails:
1. Shadow ellipse 28×8.
2. Legs: two dark wedges from base.
3. Body: vertical capsule 16×28 in `Lacquer Black` with `Moon Indigo` fill.
4. Head: ellipse 16×14, mask slit line `Moon Silver`.
5. Scarf: triangle 14×8 opposite movement, `Bloodless Coral` or muted vermilion.
6. Rim line `Slash Cyan` on upper-left.

Collision: circle/ellipse radius 14–18 at base. Acceptance: recognizable ninja silhouette at 42px, not confused with mushroom.

## 7. Recipe: Main Hazard

Primary enemies: `enemy_mushroom_dude`, `enemy_large_mushroom_boss`. Use wrapper.

### Mushroom hit effect
Trigger: sword hit.
Duration: 180–300 ms total.
Draw order:
1. Keep mushroom base anchor fixed.
2. Apply squash: scaleY 0.85–0.95 and scaleX reciprocal-ish but uniform sprite draw is preferred; if avoiding deformation, move cap overlay down and widen shadow slightly. Do not permanently stretch external sprite.
3. Flash overlay: `Moon Silver` at t 0–40 ms, then `Bloodless Coral` alpha fade until 120 ms.
4. Spore burst: 6–14 particles, radial but biased away from slash direction. Particles are circles/ellipses 2–5 px, colors `Spore Lime`, `Mycelium Violet`, `Moon Silver`.
5. Ink flecks: 2–5 tiny triangles/dots in `Ink Night`, 80–160 ms.
6. Optional SFX handoff: slash + clash/hit + squish from local audio, after user gesture.

Enemy variant overlays:
- Poison: jagged green spots + trailing 3–6 poison dots; hazard collision remains clear.
- Shooter: target-eye/crosshair cap overlay; projectile spore uses jagged/green outline.
- Boss: violet aura ring under cap, multiple eyes, phase glow; lowFx ring = flat ellipse stroke.

Fallback mushroom:
1. Stem rounded rect/ellipse `Rice Paper`/muted.
2. Cap half-ellipse or dome `Mycelium Violet`/mushroom red-violet.
3. Eyes: two Moon Silver ovals with Ink Night pupils.
4. Type markers: spikes/zigzags for poison, broad cap for tank, crosshair eye for shooter.

Collision: simple circle/ellipse; never pixel-perfect.

## 8. Recipe: Main Reward

### Spore score collectable
Size: 8–14 logical px, collision radius 8–12.

Draw order:
1. Outer soft glow: 2–3 translucent circles/ellipses `Spore Lime` alpha 0.08–0.18; lowFx skip glow.
2. Core circle/oval `Spore Lime`.
3. Tiny violet crescent/dot `Mycelium Violet` for mushroom identity.
4. Collect animation: move toward player on curved path for 180–300 ms, scale 1 -> 0.3, alpha fade; HUD score pulse via DOM.

### Health talisman
18–24 px. Shape: leaf-heart/talisman; fill `Bloodless Coral`, stroke `Moon Silver`, small rice-paper notch. Label/status via DOM if needed.

### Dash energy
18–24 px. Capsule scroll with cyan zigzag. Collected state: short cyan ring 120 ms.

Acceptance: reward is round/soft and never resembles jagged poison projectile.

## 9. Recipe: Background

Canvas background stage:
1. Clear stage.
2. Fill gradient `Ink Night` top/edges to `Moon Indigo` center.
3. If tileset loaded, draw visible tiles only; apply cool overlay `rgba(20,34,61,0.25)` or multiply-like tint, not heavy filter.
4. Procedural patches: bamboo dusk ellipses/grass strokes; mycelium violet nests; dojo slab quadrilaterals; rocks.
5. Parallax bamboo silhouettes on far layer: thin verticals + lance leaves, alpha 0.25–0.45.
6. Spore drift: 10–24 menu particles; gameplay capped based on performance.
7. Contact shadows for props drawn before props; foreground decorative silhouettes only at edges.

Mobile: reduce far-layer density; no scrolling layout. Desktop: side decoration allowed outside centered stage, not gameplay stretch.

## 10. Recipe: Particles

Particle fields use pooled simple objects: x,y,vx,vy,life,maxLife,size,color,shape.

- Hit burst: 6–14 normal, 3–6 lowFx, life 180–300 ms.
- Slash sparks: 2–8 along trail, life 100–180 ms.
- Ambient spores: 10–24 menu, 8–20 gameplay mobile, update slowly.
- Zone clear: 12–24 desktop, 6–10 mobile.
- Shapes: circle, ellipse, tiny triangle, short line.
- No heavy blur; glow imitation via alpha circles only for important particles.

Acceptance: particles never hide incoming projectiles or player body.

## 11. Recipe: HUD Elements

DOM/CSS, with optional inline SVG.

- HUD shell: top safe-area lacquer strip, flex-wrap, no overlap with stage. Mobile 1–2 rows; desktop top/corner strip.
- Health: talisman pips/segmented bar; low HP coral edge blink 120–180 ms, reduced motion = static coral outline.
- Score/combo: dark chip with Moon Silver text; combo shape cue = small slash stack icon; pulse on change.
- Active sword chip: local external sword icon 32–44px, equal padding, colored trail swatch, localized sword name.
- Dash meter: circular/conic cooldown around dash icon or segmented slash bar.
- Zone progress: spore-lime fill with mycelium icon; rounded/diagonal capsule.
- Backpack inventory: 6 cards, 2 columns mobile or 3×2 desktop, no scroll if possible; card has icon, trail preview shape, stats, locked/active state.

Acceptance: all labels come from I18N; Russian and English fit with `flex-wrap`/short labels.

## 12. Recipe: Mobile Controls

DOM/CSS; hidden on desktop and non-gameplay scenes.

### Joystick
- Zone: bottom-left `.game-controls`, safe-area aware.
- Base: 96–112px circle, `Lacquer Black`, cyan rim, alpha 0.82.
- Knob: 42–52px ink droplet/circle, moves within base; pressed rim brighter.
- States: normal, pressed/dragging, disabled hidden. `touch-action:none`.

### Action buttons
- Attack: 68–76px, largest, slash SVG, active sword rim color; pressed scale 0.92–0.96.
- Dash: 56–64px, chevron SVG, cooldown conic ring; disabled muted fog + ring progress.
- Backpack: 56–64px, talisman bag SVG; opens overlay, pauses gameplay, controls hidden.

Layout: action buttons in compact arc/cluster in controls zone, not over stage. Minimum touch target 44px. Labels optional and localized; icons must remain meaningful without text.

## 13. Animation Recipes

### Six sword trails

All trails are Canvas, centered on player, oriented to attack direction, lifetime short, drawn after entities enough to be visible but not under HUD.

1. **Wind Katana:** thin cyan S-arc, radius 52–70, width 4–7, 120–180 ms; particles 2–4 small cyan lines. LowFx: single arc.
2. **Heavy Nodachi:** wide vermilion brush stroke, radius 76–96, angle 95–120°, width 12–18, 180–260 ms, heavier hit pause cue. LowFx: one thick polygon/arc, no glow.
3. **Moon Tanto:** three short moon-silver ticks close to player, radius 34–46, each 40–60°, staggered 40 ms; fast series. LowFx: draw three static slashes.
4. **Flame Blade:** ragged orange smear with 4–8 ember particles, radius 58–76, 180–240 ms; lingering trail max 300 ms for damage zone but keep transparent. LowFx: no lingering particles.
5. **Frost Cyber Sword:** angular cyan shard fan: 4–6 triangular shards along arc, neon edge, 160–220 ms; slow effect cue on enemies. LowFx: 3 solid triangles.
6. **Hunter Blade:** violet + Hunter Gold sigil slash: medium arc plus small seal/diamond at apex, 160–220 ms; score/precision cue. LowFx: arc + tiny gold diamond.

### Screen feedback
- Win: 250–500 ms overlay fade, moon brightening, hunter-gold rank pulse.
- Lose: coral edge + rising mycelium fog, no gore; reduced motion static fog panel.
- Pause/backpack: background dim, gameplay frozen, no mobile controls.

## 14. Fallback Recipes

Fallback activates only if local asset missing/fails, or role is procedural by manifest.

- Player: sharp ninja silhouette described in Recipe 6.
- Mushroom: dome/stem/eyes with type markers described in Recipe 7.
- Sword icons: inline SVG/Canvas simple blade variants; still map to 6 localized names and trail recipes.
- Environment: procedural bamboo, rocks, dojo slabs, mycelium nests, ground patches.
- Audio: silent no-op; optional simple WebAudio tones only after user gesture, but visual feedback must be complete.
- Light masks: Canvas radial/conic gradients or solid glows; no required Kenney masks.

Acceptance: fallback art still matches Ink-Moon style and keeps gameplay clear; it does not become generic blocks.

## 15. Задачи для game_developer

1. Read `asset-map.json` and `ASSET_CREDITS.md`; use local assets first.
2. Implement an asset resolver: local image/audio -> procedural fallback on error/timeout.
3. Implement `drawUnifiedSprite` or equivalent wrapper with base anchor, uniform scale, shadow, outline/rim, hit flash.
4. Implement six Canvas trail functions using geometry above.
5. Keep HUD/backpack/menu/settings/win/lose/mobile controls in DOM/CSS with localized text.
6. Create inline SVG icons for UI; no icon font/CDN.
7. Enforce no-scroll layout, safe-area zones, mobile controls hidden outside gameplay, desktop controls hidden.
8. Add reduced-motion/lowFx paths for particles, shake, glow and fog.

## 16. Rendering quality checklist

- Canvas backing buffer uses DPR and cap; art is crisp on high-DPI.
- Gameplay uses uniform scale; no independent X/Y stretch.
- External sprites share outline/shadow/rim/tint treatment.
- Player, enemies, hazards, rewards are distinguishable by silhouette in grayscale.
- HUD and controls do not overlap critical gameplay.
- Trails/effects are short and do not hide projectiles/enemies.
- SVG icons readable at 24–48px and have shape-coded states.
- CSS focus/pressed/disabled states are visible.
- Localized text is not baked into graphics.
- Chrome and Яндекс.Браузер desktop/mobile work without CDN, external fonts, frameworks, WebGL or build step.

## 17. Frontend design bridge mapping

- `design-direction.md` -> theme `ink-moon-myco-shinobi-scroll`, palette variables, forbidden repeats, motion style.
- `visual-style-guide.md` -> CSS root variables, HUD/menu/control style, contrast rules.
- `procedural-assets-spec.md` -> asset role list, primary external vs procedural roles, sizes, states, collision recommendations.
- This file -> concrete Canvas draw functions/classes, inline SVG symbols, CSS components and animation constants.
- Canvas layer owns: world, sprites, shadows, sword trails, particles, projectiles, collectables, minimap projection if drawn.
- DOM/CSS owns: all screens, HUD, backpack, settings, win/lose/result, mobile controls, localized labels.
- Inline SVG owns: small icons and state glyphs; not large dynamic gameplay mobs.

## 18. Low-performance and reduced-motion fallbacks

- Global lowFx: lower DPR cap, reduce particles, disable shadowBlur, shorten trails, throttle ambient spores.
- `prefers-reduced-motion`: no camera shake, no continuous fog drift, no looping shimmer; use static outlines, quick fades and clear state colors.
- Mobile low height: reduce decorations and card padding, keep touch targets >=44px.
- Missing images: procedural silhouettes; missing audio: silent no-op; missing light masks: Canvas gradients/solid glows.
- Validation target: lowFx still shows sword direction, hit confirmation, danger/reward distinction, active sword, HP, score, dash/backpack state.
