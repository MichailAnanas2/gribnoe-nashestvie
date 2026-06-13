# GameFabrica Design Direction

## 1. Источник данных

Документ создан для `project_slug: gamefabrica-game-10`, `run_id: run-20260612-225326-77b49f`, `session_id: session-20260612-225326-d36d0e`. Перед записью проверен lock: `artifacts/runs/gamefabrica-game-10/run.lock.json` принадлежит `session-20260612-225326-d36d0e`, запись разрешена.

Использованы входные файлы run-папки:

- `brief.md` — исходная концепция «Грибное Нашествие»: anime ninja hunter, грибы с глазами, 6 мечей, open-world 2D+ pseudo-3D, mobile/desktop, RU/EN.
- `game-design.md` — механики open-world action-adventure, рюкзак, 6 мечей, биомы, экраны, HUD, controls.
- `technical-plan.md` — controlled engine: vanilla HTML/CSS/JavaScript, Canvas 2D + DOM/CSS/SVG, no runtime network dependencies, no engines.
- `external-assets-manifest.json`, `external-asset-candidates.json`, `ASSET_CREDITS.md` — External Asset Mode включён; выбраны локальные ассеты OpenGameArt/Kenney для ниндзя, грибов, мечей, окружения и аудио.
- `github-reference-report.md`, `github-source-manifest.json` — GitHub reference `QuatNOSimp/Dark-Realms` разрешён только как механический reference, не как visual/UI/asset источник.
- Recent visual diversity comparison: `gamefabrica-game-9`, `gamefabrica-game-7`, `zmei2078`, `3`, `anakonda2` и связанные diversity reports.

## 2. Жанр и настроение

**Жанр:** браузерный 2D+ pseudo-3D open-world action-adventure / hack-and-slash с рюкзаком и 6 мечами.

**Настроение:** быстрая ночная охота в заражённой грибами долине. Игрок — стильный аниме-ниндзя-охотник, который не «бродит по лесу», а разрезает грибные очаги точными клинковыми дугами. Тон — героический, остроконечный, мистический, но без реалистичной жестокости: враги распадаются на светящиеся споры, чернильные всплески и мягкие грибные «squish» эффекты.

Эмоциональная цель: игрок должен чувствовать себя быстрым охотником в ночном свитке-сказании: глубина мира, опасные грибы с глазами, выразительные следы каждого меча, понятная мобильная читаемость.

## 3. Выбранная visual direction

**Named visual concept:** **Ink-Moon Myco-Shinobi Scroll / Чернильно-лунный грибной синоби-свиток**.

Это не generic anime forest и не pixel RPG. Мир выглядит как анимированный ночной японский боевой свиток, где локальные внешние спрайты «вклеены» в единую GameFabrica-generated сцену через чернильный контур, контактные тени, лунную подсветку и споровые ореолы.

Ключевые визуальные маркеры:

1. **Moon-ink atmosphere:** глубокий индиго-фон, холодная лунная дымка, тёмные бамбуковые силуэты, грибные споры как зелёно-лаймовые точки.
2. **Shinobi slash choreography:** каждый меч имеет свою форму следа: ветер — тонкая S-дуга, Нодати — широкая кистевая полоса, Танто — короткие серебряные засечки, огонь — рваный оранжевый мазок, лёд — угловатые cyan-осколки, Hunter Blade — фиолетово-золотой знак.
3. **External assets unified, not copied:** ниндзя, грибы, мечи и audio берутся из локальных лицензированных ассетов, но объединяются процедурным outline/shadow/tint/filter layer. Главного героя не перерисовывать процедурно, если локальный assassin sprite доступен.
4. **Pseudo-3D 2D+ world:** глубина через y-sort, contact shadows, масштаб объектов по y, параллаксные бамбуковые/руинные слои, мягкую камеру и ground decals; не использовать 3D engine.
5. **UI as lacquered ninja kit:** HUD и меню — тёмные лакированные панели, обрезанные углы, тонкая рисовая бумага внутри, клинковые засечки вместо generic rounded cards.

## 4. Почему это отличается от предыдущих игр

Выбранный стиль сознательно уходит от recent-доминант:

- Не `Sunlit Farmstead Folk Art`: нет солнечной фермы, деревянных медовых панелей, мягких округлых фермерских форм, уток и folk warmth.
- Не `Urban Neon Comic Chaos`: нет граффити, comic BAM/POW, толстых чёрных comic-контуров 3–5px, city neon, side-scroll и конфетти-взрывов.
- Не `Digital Stream Protocol`: нет glass-morphism дата-центра, GitHub-dark grid, hex data-nodes, mono data UI.
- Не `Moonlit Mangrove Io-Terrarium` и не `Bioluminescent Tapestry`: нет змеи, болотного террариума, водяной лилии-джойстика, общей биолюминесцентной «neon soup» палитры.
- Не Gotham/noir, не enamel plumber postcard, не volcanic fossil arcade, не Victorian field journal.

Новые измерения: anime shinobi hunter, mushroom invasion, лунно-чернильный свиток, 2D+ open-world camera, external asset unification, 6 sword trail language, lacquer/rice-paper UI, joystick + attack/dash/backpack controls.

## 5. Палитра

Палитру задавать CSS custom properties и Canvas constants. Цвета имеют роли, а не только декоративные названия.

| Роль | HEX | Использование |
|---|---:|---|
| `Ink Night` | `#070B18` | дальний фон, loading/menu backdrop, глубокие тени |
| `Moon Indigo` | `#14223D` | основной ночной лес, туман, stage surround |
| `Bamboo Dusk` | `#1E3A32` | бамбук, safe vegetation, вторичные ground patches |
| `Mycelium Violet` | `#4B2B6F` | грибница, boss aura, corrupted zones |
| `Spore Lime` | `#A6FF4D` | collectables, грибные споры, progress, safe reward glow |
| `Poison Green` | `#45D36D` | ядовитые грибы, danger spore projectiles, not UI primary |
| `Slash Cyan` | `#54D6FF` | Катана Ветра, ледяные эффекты, aim hints |
| `Flame Vermilion` | `#FF6A2A` | Огненный Клинок, hit flash, aggressive action |
| `Moon Silver` | `#DDE8F2` | Танто, лунные блики, primary text on dark |
| `Hunter Gold` | `#F5C15A` | rare sword, rank, CTA highlight, победа |
| `Bloodless Coral` | `#FF526F` | damage warning, low health, mushroom hurt flash без крови |
| `Lacquer Black` | `#11131C` | HUD/menu panels, button surfaces |
| `Rice Paper` | `#F4E9CF` | small labels on light chips, settings cards sparingly |
| `Muted Fog` | `#8FA3B8` | secondary text, disabled state |

Контрастные правила:

- Основной текст: `Moon Silver` на `Ink Night/Lacquer Black`.
- Награды: `Spore Lime` + круглая/капсульная форма + лёгкий ореол.
- Опасность: `Bloodless Coral/Poison Green` + зубчатая/пульсирующая форма + warning motion; нельзя полагаться только на цвет.
- Trail colors не должны заливать весь экран: каждая атака — короткий 120–260 ms слой.

## 6. Shape language

Shape language: **острый синоби / пухлый гриб / кистевая дуга / лакированный UI**.

- **Ниндзя-охотник:** использовать внешний top-down assassin sprite как основу. Визуально усилить силуэт процедурными слоями: узкая контактная тень, небольшой лунный rim highlight с верхне-левой стороны, короткий шарф/afterimage при рывке. Силуэт должен быть острым и вертикально-динамичным, не округлым фермерским.
- **Грибы:** пухлые шляпки + большие глаза, но разные угрозы имеют разные контуры: малый — маленький купол с прыжковой тенью; танк — широкий гриб с тяжёлой овальной тенью; ядовитый — зубчатые пятна и зелёный след; стрелок — шляпка с «прицельным» глазом; улей — пульсирующий нарост; босс — большая шляпа с несколькими глазами.
- **Мечи:** иконки берутся из external sword sprites, но в UI получают одинаковый padding, тонкий outline и цветовой trail-chip. В gameplay сами клинки можно показывать только в момент удара/иконкой; главное отличие мечей — форма Canvas trail.
- **Окружение:** бамбук — тонкие вертикали и листья-ланцеты; руины додзё — наклонные плиты/ступени; грибница — округлые, но пульсирующие «острова» спор; камни — неровные многоугольники.
- **UI:** панели с обрезанными диагональными углами, border 1–2px, внутренние rice-paper линии, маленькие slash notches. Кнопки не круглые и не generic rounded; radius 8–14px + diagonal cut pseudo-element.

## 7. UI/HUD style

**HUD style:** `Lacquered Shinobi HUD`.

Layout contract: `.game-shell`, `.game-hud`, `.game-stage`, `.game-controls`, `.game-overlay`. HUD/controls не перекрывают gameplay-critical объекты; Canvas text не используется для локализуемых UI-строк.

Mobile portrait:

- Верхняя зона HUD в 1–2 ряда: здоровье, счёт, комбо, активный меч, dash cooldown, progress очистки зоны, pause/settings/back.
- Минимальная высота touch targets 44px; боевые buttons 56–72px.
- Active sword chip: маленькая иконка меча + цветной slash-ring; не просто текст.
- Health: 3–5 paper talisman pips или segmented bar с `Bloodless Coral` warning при low HP.

Desktop landscape:

- HUD по верхней линии/углам: слева HP+score, центр combo/zone, справа active sword + pause/settings.
- Quick sword hints 1–6 как мини-card strip, но без перегруза.

Визуальные состояния: hover/focus — `Slash Cyan` outline; pressed — scale 0.96 + darker lacquer; disabled — `Muted Fog` opacity + diagonal hatch; danger — короткий coral edge blink; selected sword — Hunter Gold rim + trail preview.

## 8. Menu style

Главное меню — вид на ночной заражённый лес как на японский свиток:

- Фон: тёмный градиент `Ink Night -> Moon Indigo`, крупные силуэты бамбука по краям, слабый круг луны за названием, 10–24 медленно дрейфующие споры.
- Title DOM text: «Грибное Нашествие» / “Mushroom Invasion”, крупный, без внешнего шрифта; letter-spacing + text-shadow, акцент `Spore Lime` на слове «Грибное» и `Moon Silver/Hunter Gold` на «Нашествие».
- Подзаголовок: короткая локализуемая строка, например «Срежь очаги до рассвета» / “Cut the nests before dawn”.
- Primary button «Играть»: lacquer black panel с Hunter Gold edge и slash shine.
- Secondary buttons: settings/language/sound as small talisman chips.
- Loading screen минимум 2000 ms: лунный круг + вращающаяся споровая кистевая дуга; не показывать gameplay controls.
- Backpack menu: центральный scroll-free overlay с 6 sword cards; каждая card имеет иконку внешнего меча, trail preview, stats и locked/unlocked state.
- Win screen: очищенная луна, Spore Lime превращается в мягкие светлячки, Hunter Gold rank.
- Lose screen: грибная дымка и coral edge, без крови и хоррора.

## 9. Mobile controls style

**Mobile controls:** `Shadow-Step Joystick + Three Seal Buttons`.

- Слева снизу — виртуальный joystick как тёмный круг с тонким cyan rim, inner knob как чернильная капля. При движении — маленькая лунная trail-дуга, не водяная лилия и не неоновая арена.
- Справа снизу — три action buttons: Attack (самая большая, 68–76px, slash icon), Dash (56–64px, afterimage icon), Backpack (56–64px, small bag/talisman icon). Кнопки расположены дугой, но остаются в `.game-controls`, не поверх stage.
- Pressed: scale 0.92–0.96, короткая stroke вспышка; cooldown — conic-gradient ring с затемнением центра.
- Backpack открывает overlay и ставит gameplay на паузу; gameplay controls скрываются.
- `touch-action: none`, safe-area padding, reset input on `touchend/touchcancel/blur/scene change`.

## 10. Animation and feedback style

Motion style: **кистевой удар + лунный afterimage + споровый распад**.

- Idle world: очень лёгкий дрейф спор и тумана, без тяжёлого blur каждый кадр.
- Movement: ниндзя имеет contact shadow; при рывке — 2–4 полупрозрачных afterimage silhouettes/short streaks, 140–220 ms.
- Sword attack: Canvas trail shape зависит от меча; trail рисуется поверх entities, быстро затухает и не скрывает врагов.
- Hit mushroom: sprite flash `Moon Silver -> Bloodless Coral` на 80–120 ms, короткий squash, 6–14 частиц спор `Spore Lime/Mycelium Violet`, SFX slash + squish.
- Collect: spores втягиваются к игроку дугой, 4–8 частиц, HUD score pulse.
- Damage: coral vignette 120–180 ms, небольшой shake 2–4px; no blood.
- Zone clear: грибница схлопывается в лунное кольцо + Hunter Gold rank tick.
- Win: луна становится ярче, споры становятся светлячками, CTA glow.
- Lose: зелёно-фиолетовая грибная дымка поднимается, затем DOM overlay.
- `prefers-reduced-motion`: particles /2, no shake, no continuous fog animation, trail duration shorter but readable.

## 11. Asset usage plan

External Asset Mode включён, `fallback_used=false`. Основные gameplay/audio ассеты использовать локально, после Stage 3.45 normalization и `asset-map.json`.

**Внешние локальные ассеты:**

- Player: `Anim. Top Down Assassin / clean.png` — основной ниндзя-охотник. Не перерисовывать главного героя процедурно, если этот asset доступен и нормализован.
- Enemies: `Mushroom, Dude`, `Large Mushroom` — базовые гриб/танк/босс/obstacle variants после tint/scale/outline unification.
- Weapons: `Sword Sprites` — 6 иконок мечей для UI/backpack/active sword chips.
- Environment: `Lost Garden` tiles, Kenney backups/support after extraction — ground/ruins/props; можно использовать частично, не обязательно заполнять всё ими.
- Audio: sword attacks/clashes, mud squish SFX, Dark Woods Loop, Jungle Battle Loop, Battle March boss.

**GameFabrica-generated internally:** UI/HUD/menu/buttons/controls, sword trails, particles, contact shadows, minimap, procedural ground overlays, corrupted spore decals, loading effects, fallback sprites and all localization text.

## 12. Procedural fallback

Если `asset-map.json` отсутствует, локальный файл не загрузился или архивы ещё не извлечены, renderer обязан использовать fallback без сетевых зависимостей:

- Player fallback: маленький острый ninja silhouette из capsule body + triangle scarf + mask slit + contact shadow. Только fallback, не основной вид при доступном external sprite.
- Mushroom fallback: шляпка-овал + ствол + глаза + типовые shape markers.
- Sword icons fallback: inline SVG/Canvas simple blades, но с теми же 6 trail colors.
- Environment fallback: Canvas ground patches, bamboo strokes, ruin slabs, mushroom nests.
- Audio fallback: silent no-op или простые WebAudio tones только после user gesture; игра не ломается без audio.

Canvas правила: logical coordinates, DPR-aware backing buffer with mobile cap, uniform scale `Math.min(...)`, y-sort entities, no independent X/Y stretch, culling and particle limits.

## 13. What not to copy

Запрещено повторять:

- Солнечную ферму/folk art, honey buttons, мягкую округлую фермерскую пластику, уток (`gamefabrica-game-9`).
- Urban neon comic, граффити, BAM/POW, thick comic outline, neon city, side-scroll (`gamefabrica-game-7`).
- Glass/data UI, hex nodes, GitHub dark operator console, data bits (`zmei2078`).
- Биолюминесцентную змеиную джунгли/болото, water-lily joystick, glowing organic snake, cyan/pink glow soup (`3`, `anakonda2`).
- Gothic/Gotham noir, brutal red/yellow, tactical visor panels.
- Enamel plumber postcard, pipe cream/service teal, сантехнические иконки.
- Volcanic basalt/amber/lava, Victorian sepia/brass journal, generic Material/Bootstrap/Tailwind look.
- GitHub reference `Dark-Realms`: не копировать visual style, UI, icons, fonts, external music URLs, title, strings, assets, levels, progression.
- Реалистичную кровь, хоррор-gore, protected IP anime/franchise look, hotlinks/CDN/external fonts.

## 14. Instructions for procedural_asset_artist

1. Работай в концепции `Ink-Moon Myco-Shinobi Scroll`: лунная ночь, чернильные контуры, грибные споры, остроконечный ниндзя, пухлые грибы.
2. Не создавай основного героя процедурно как primary asset, если доступен `Anim. Top Down Assassin`; создай только fallback silhouette и procedural enhancement layers: shadow, rim light, dash afterimage.
3. Для внешних грибов подготовь unification overlays: thin dark outline, underside shadow, Spore Lime eye/glow accents, size variants, hit flash.
4. Для 6 мечей подготовь trail recipes: Wind S-arc cyan, Nodachi wide vermilion brush, Moon Tanto silver triple ticks, Flame ragged orange smear, Frost angular cyan shards, Hunter violet+gold sigil.
5. Окружение рисуй/унифицируй как pseudo-3D top-down: contact shadows, y-sort anchors, ground decals, bamboo silhouettes, dojo slabs, mycelium nests.
6. Иконки UI — inline SVG/CSS, no external icon font. Форма icons должна быть sword/talisman/slash-based.
7. Particle limits: mobile normal 40–70 active, lowFx 20–35, desktop 90–140. Не использовать blur-heavy effects в world loop.
8. Все силуэты должны читаться на ширине 360px: player, small mushroom, tank mushroom, projectile spore, collectable spore, active sword.

## 15. Instructions for game_developer

1. Реализуй тему `ink-moon-myco-shinobi-scroll` в `game/gamefabrica-game-10/` только когда придёт стадия game development; текущий Stage 3.35 код игры не меняет.
2. CSS variables: `--ink-night`, `--moon-indigo`, `--bamboo-dusk`, `--mycelium-violet`, `--spore-lime`, `--slash-cyan`, `--flame-vermilion`, `--moon-silver`, `--hunter-gold`, `--bloodless-coral`, `--lacquer-black`, `--rice-paper`, `--muted-fog`.
3. Canvas: world/entities/effects only. DOM/CSS: all UI, HUD, screens, backpack, controls, localized text. SVG: small icons.
4. Asset resolver: local `asset-map.json` first, procedural fallback second. Runtime must not use hotlinks/CDN/network assets.
5. Normalize external images at draw time or integration time: consistent anchor, padding, scale, outline, shadow, tint overlays; do not deform sprites non-uniformly.
6. Layout: no browser scroll, `100dvh`, safe-area, mobile portrait zones, desktop landscape zones, controls hidden outside gameplay and on desktop.
7. Localization: all visible text through RU/EN dictionary, title DOM text, no baked Canvas UI strings.
8. Audio: unlock after user gesture; local audio only; if missing/blocked, silent fallback.
9. Performance: DPR cap on mobile, cull offscreen objects, limit particles, reduced motion fallback, no heavy filters per entity every frame.

## 16. Visual craft quality gates

- За 3 секунды игрок понимает: ниндзя — player, пухлые грибы с глазами — enemies, светящиеся споры — rewards, зелёно/коралловые снаряды/пятна — hazards.
- Шесть мечей различаются не только цветом, но формой trail, cooldown feel и backpack card.
- External assets выглядят частью одного мира благодаря unified outline/shadow/scale/tint, а не разнородными скачанными картинками.
- HUD, stage, controls и overlay не overlap; текст читается на mobile portrait.
- Цвет не единственный носитель смысла: shape + motion + icon/outline всегда дополняют цвет.
- Никаких визуальных следов GitHub reference и recent dominant styles.
- Игра остаётся frontend-only: Canvas/SVG/CSS/DOM + локальные ассеты, no CDN.
- LowFx/reduced motion сохраняет silhouette readability и ударную обратную связь.

## 17. Frontend implementation bridge

Implementation-ready mapping:

- **Theme name:** `ink-moon-myco-shinobi-scroll`.
- **CSS root:** palette variables выше; body/background gradient `Ink Night -> Moon Indigo`; panels `Lacquer Black` with subtle border and diagonal cut pseudo-elements.
- **DOM screens:** loading/menu/settings/backpack/pause/win/lose/result as `.screen`/`.game-overlay`; no Canvas text for UI.
- **HUD:** `.game-hud` flex-wrap; mobile compact 1–2 rows; desktop top strip. Active sword chip includes icon + trail swatch.
- **Controls:** `.game-controls` mobile-only; `.joystick`, `.btn-attack`, `.btn-dash`, `.btn-backpack`; `touch-action:none`.
- **Canvas layers:** background gradient/ground -> parallax decor -> ground decals -> sorted props/entities by y -> attack trails/projectiles -> particles -> foreground vignette.
- **Asset draw wrapper:** `drawUnifiedSprite(ctx, img, x, y, opts)` should apply anchor, uniform scale, contact shadow, optional outline/tint overlay, hit flash; never stretch X/Y independently.
- **Sword trails:** functions like `drawWindKatanaTrail`, `drawNodachiTrail`, `drawMoonTantoTrail`, `drawFlameBladeTrail`, `drawFrostCyberTrail`, `drawHunterBladeTrail`.
- **Fallback gates:** if image/audio fails, log non-fatal and draw/use procedural fallback.

## 18. Canvas/SVG/CSS procedural feasibility

Feasibility: high.

- **Canvas 2D:** pseudo-3D y-sort, shadows, sprite draw wrappers, sword trails via arcs/quadratic curves/polygons, particles, minimap projection, ground decals, fog/spores with capped counts.
- **SVG:** scalable icons for pause/settings/language/sound/backpack/sword categories/health/dash/warning with `viewBox`, `currentColor`, readable stroke.
- **CSS:** lacquer panels, rice-paper chips, diagonal cut corners via pseudo-elements or `clip-path`, conic-gradient cooldown, safe-area, responsive mobile/desktop layouts, `prefers-reduced-motion`.
- **Performance:** DPR cap, no per-pixel noise every frame, no large `filter: blur()` on many elements, particle pooling, culling, DOM HUD updates only on value changes.
- **Localization:** all UI text DOM; Canvas text avoided except non-essential decorative glyphs.

## 19. Live dashboard visual notes

Если run dashboard будет стилизоваться под игру, использовать тот же язык: Ink Night background, Moon Indigo panels, Spore Lime active stage markers, Hunter Gold completed markers, Bloodless Coral failures, тонкие slash dividers и small mushroom/spore icons. Не копировать data-dashboard glass UI из `zmei2078` и не делать фермерскую/комиксную/болотную презентацию.

# GitHub reference visual separation

GitHub reference найден: `QuatNOSimp/Dark-Realms`, MIT, Stage 3.10. Он разрешён только как механический reference для update/render loop, camera, melee checks, dash cooldown, inventory state, minimap, localStorage/audio concepts.

Запрещено:

1. Не копировать visual style reference: title `Dark Realms`, тёмный RPG look, layout, colors, typography.
2. Не копировать UI: inventory panels, HUD placement/details, buttons, icons, fonts.
3. Не копировать assets: `icon.png`, любые изображения, external SoundHelix URLs, Boxicons CDN, Google Fonts.
4. Не копировать strings, item/enemy/biome names, progression/lore.
5. Финальная игра визуально отличается: anime ninja hunter, mushroom invasion, 6 мечей, лунно-чернильный свиток, GameFabrica-generated UI/HUD, локальные лицензированные external assets + procedural unification.
