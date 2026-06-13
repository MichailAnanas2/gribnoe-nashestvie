# External Asset Style Unification Plan — «Грибное Нашествие»

## 1. Purpose

Unify local external assets from OpenGameArt/Kenney into the selected GameFabrica visual direction: **Ink-Moon Myco-Shinobi Scroll / Чернильно-лунный грибной синоби-свиток**.

This plan is for Stage 3.45 asset integration and later game implementation. It does not modify game files.

## 2. Lock and source files

Lock verified before writing: `artifacts/runs/gamefabrica-game-10/run.lock.json` belongs to `session-20260612-225326-d36d0e`.

Sources:

- `external-assets-manifest.json`
- `external-asset-candidates.json`
- `ASSET_CREDITS.md`
- `brief.md`, `game-design.md`, `technical-plan.md`
- `design-direction.md`, `design-diversity-report.md`

## 3. External asset sources

Selected local assets:

| Role | Asset | Source/license | Use |
|---|---|---|---|
| Player | `Anim. Top Down Assassin / clean.png` | OpenGameArt, GoopyBus, CC0 | main ninja hunter sprite |
| Enemy | `Mushroom, Dude` | OpenGameArt, sparrow666, CC0 | basic mushroom enemy |
| Enemy/boss | `Large Mushroom` | OpenGameArt, FunwithPixels, CC-BY 4.0 | tank/boss/hive/large prop |
| Weapons | `Sword Sprites` x6 | OpenGameArt, Meepedy, CC-BY 3.0 | backpack/active sword icons |
| Environment | `Lost Garden` tiles | OpenGameArt, CC-BY 3.0 | terrain/ruins after normalization |
| Environment backup | Kenney Platformer/Mini Dungeon/Light Masks | Kenney, CC0 | optional props/light masks |
| Audio | sword attacks/clashes, mud squish, woods/combat/boss music | OpenGameArt CC0/CC-BY | local music/SFX |

No GitHub reference asset is allowed.

## 4. Style target

All assets must look like they belong to one night anime action scroll:

- cool moon-indigo world;
- thin ink outline, not thick comic outline;
- oval contact shadows;
- Spore Lime / Mycelium Violet corruption accents;
- Flame/Cyan/Silver/Violet sword trails generated procedurally;
- GameFabrica-generated lacquer/rice-paper UI.

## 5. Unification rules

### Outline

- Add consistent 1–2 logical px dark ink outline to gameplay sprites.
- Do not use 3–5px comic outlines; that would repeat `Urban Neon Comic Chaos`.
- For small mobile sprites, outline can be drawn as 4-pass offset draw or preprocessed mask.

### Shadow

- Every grounded object gets a contact shadow: ellipse under foot/base anchor.
- Player shadow: narrow, responsive to dash.
- Mushroom shadow: wider for tank/boss, smaller for jumpers.
- Prop shadows: lower opacity, sorted by y.

### Scale

- Use uniform scale only; no independent X/Y stretch.
- Suggested logical sizes: player 42–56px tall, small mushroom 24–34px, tank 46–58px, boss 96–140px, sword icons 40–56px inside cards.
- Depth scaling allowed only via uniform factor based on y/camera layer.

### Padding

- Weapon icons use identical transparent padding inside backpack cards.
- Cards must reserve safe space for lock icon, stats, trail preview and localized text.
- Sprites should not touch card edges; use 8–12px visual padding on mobile.

### Contrast

- Ensure sprites read against `Moon Indigo` and `Bamboo Dusk` ground.
- Add moon rim highlight on player/top edges and Spore Lime highlights on enemy eyes/spore points.
- Damage/hurt state: short coral/white flash, not permanent recolor.

### CSS/canvas filters

- Avoid heavy `filter: blur()` or CSS filters on many moving sprites.
- Prefer Canvas overlays: tint fill with alpha, shadow ellipse, rim stroke, short-lived trail layer.
- On mobile lowFx: disable shadowBlur and use solid glows/extra outlines.

### Animation framing

- Anchor sprites by feet/base, not visual center, to prevent y-sort jitter.
- Dash/attack afterimages align to the same ground anchor.
- Mushroom hit squash must keep base anchored so enemies do not appear to slide.
- Boss/hive pulses expand around base-center but do not change collision anchor.

## 6. Role-specific normalization

### Player ninja

- Primary: use `Anim. Top Down Assassin` if available.
- Add: contact shadow, moon rim, short scarf/dash afterimage overlay.
- Do not recolor into neon comic or Gotham noir.
- Procedural player drawing is fallback only.

### Mushrooms

- Use `Mushroom, Dude` and `Large Mushroom` as base shapes.
- Add eyes/glow accents where needed, but preserve cartoon mushroom readability.
- Variants by overlay and scale: small jumper, tank, poison, spore shooter, hive, boss.
- Poison variant: green spore trail + jagged spot overlay.
- Boss: multiple eye/glow overlays, larger shadow, mycelium violet aura.

### Weapons

- Use external sword icons in backpack/active sword UI.
- Gameplay sword identity comes mainly from procedural trails, not from large sprite display.
- Each icon gets equal padding, thin outline, colored trail swatch.

### Environment

- Terrain/tiles may receive cool blue-violet overlay to match night mood.
- Add procedural bamboo silhouettes, dojo slabs, spore decals and mycelium nests over raw tiles.
- Avoid raw asset pack mismatch: no bright daylight tile colors without tint.

### Audio

- Sword cut = sword slash/attack + clash/hit + mushroom squish layer.
- Exploration/combat/boss music normalized by volume settings.
- Audio unlock only after user gesture.
- If audio missing or blocked, visual feedback remains complete.

## 7. Generated internally

The following remain GameFabrica-generated even in External Asset Mode:

- HUD, menu, settings, pause, win/lose/result screens;
- backpack layout and sword cards;
- mobile joystick/buttons;
- sword trails, particles, spore bursts, hit flashes, dash afterimages;
- minimap/zone progress;
- fallback sprites;
- localization text and title treatment.

## 8. Forbidden reuse

- Do not use `Dark-Realms` GitHub assets, icon, fonts, Boxicons, SoundHelix URLs or UI.
- Do not copy external asset page previews as runtime hotlinks.
- Do not use unknown-license itch.io candidates.
- Do not make UI look like previous runs: farm wood/parchment, neon comic, data glass, swamp reed, bioluminescent snake.

## 9. Acceptance checks for integration

- External player/enemy/weapon assets load locally through `asset-map.json` or gracefully fallback.
- All sprites share outline/shadow/scale/padding treatment.
- Player, enemies, rewards and hazards remain distinguishable in grayscale by silhouette/shape.
- Runtime has no hotlinks/CDN/network asset dependencies.
- CC-BY attributions from `ASSET_CREDITS.md` are preserved in production credits.
- Mobile lowFx still shows readable silhouettes and critical feedback.
