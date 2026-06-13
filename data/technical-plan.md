# GameFabrica Technical Plan

## 1. Источник данных

Документ создан для проекта `gamefabrica-game-10` в `runtime_game_generation_mode` на основе `artifacts/runs/gamefabrica-game-10/brief.md` и `artifacts/runs/gamefabrica-game-10/game-design.md`. В терминах legacy pipeline это run-эквиваленты обязательных входов `artifacts/brief.md` и `artifacts/game-design.md`; текущим source of truth являются именно файлы из `run_artifacts_dir`. Перед подготовкой плана проверен lock: `artifacts/runs/gamefabrica-game-10/run.lock.json` содержит `session_id: session-20260612-225326-d36d0e`, то есть запись разрешена текущей сессии.

Также учтены безопасные reference-артефакты: `github-reference-report.md`, `github-source-manifest.json`, `engine-decision.md`, `allowed-engine-manifest.json`, а также `asset-mode-decision.json` с `external_asset_mode=true` и `procedural_asset_mode=false`. GitHub reference `QuatNOSimp/Dark-Realms` разрешён только как механический ориентир для общих паттернов top-down Canvas movement, camera follow, dash cooldown, melee hit checks, enemy lists, minimap projection, inventory state separation, safe localStorage и audio unlock. Код, UI/UX, тема, уровни, персонажи, тексты, прогрессия, шрифты, иконки, музыка, SoundHelix URLs, Boxicons CDN, Google Fonts и `icon.png` из reference не используются. Если будущий агент адаптирует существенный фрагмент кода по MIT-лицензии, он обязан сохранить attribution, но текущий план требует оригинальную реализацию.

## 2. Краткое техническое резюме

Будущая игра «Грибное Нашествие» должна быть frontend-only статическим HTML/CSS/JavaScript проектом без TypeScript, backend, обязательной авторизации, build step, CDN, hotlinks и runtime external API. Внешние runtime dependencies как сетевые зависимости выполнения запрещены: нельзя требовать CDN, hotlink, backend, runtime login, runtime API, авторизацию или обязательный build step для запуска игры. Controlled engine: vanilla JavaScript + Canvas 2D + DOM/CSS/SVG. Внешний игровой engine не используется: Phaser, PixiJS, Three.js, Matter.js, Planck.js, Kaboom.js и аналогичные движки запрещены. Целевые режимы: телефон — вертикальный режим, ПК — горизонтальный режим/горизонтальная адаптация.

Gameplay — открытая 2D+ псевдо-3D арена с ниндзя-охотником, грибами с глазами, 6 мечами и рюкзаком. Canvas 2D отвечает за мир, камеру, персонажей, врагов, collectables, эффекты мечей, тени и псевдо-глубину. DOM/CSS отвечает за shell layout, HUD, меню, настройки, рюкзак, win/lose/result overlays, mobile controls и локализованные тексты. SVG/CSS используются для UI-иконок, простых декоративных элементов и fallback-визуалов там, где это легче масштабировать без растровых зависимостей.

External Asset Mode включён. Gameplay/audio assets при наличии должны загружаться как локально скачанные лицензированные файлы после asset stages, а не как сетевые ссылки. Локальные лицензированные ассеты в `game/gamefabrica-game-10/assets/` и локальная карта `game/gamefabrica-game-10/data/asset-map.json` разрешены и не считаются внешними runtime dependencies, потому что runtime не обращается к сети. Рендеринг обязан уметь использовать `asset-map.json` и при этом иметь процедурные equivalents/fallback, если asset не выбран, не скачан, повреждён или Stage 4.9 не дал нужный файл.

## 3. Выбранный подход к рендерингу

Выбран смешанный подход: Canvas 2D для gameplay stage, DOM/CSS для экранов и интерфейса, SVG/CSS для scalable UI-иконок и части процедурных fallback-эффектов. Это соответствует `engine-decision.md`: controlled engine / no external game engine.

Canvas stage должен работать в логической системе координат мира. Камера следует за игроком, clamp-ится в пределах карты и рендерит только видимую область. Псевдо-3D глубина создаётся через сортировку объектов по `y`, масштаб теней, параллаксные слои земли/травы/спор, разные размеры объектов и мягкие contact shadows. Локализованный текст по возможности не рисовать в Canvas: видимые строки HUD, меню, рюкзака, туториала и результата должны быть DOM-элементами, чтобы не ломать RU/EN, доступность и перенос строк.

Canvas backing buffer должен учитывать `devicePixelRatio`, но DPR на мобильных нужно ограничивать разумным cap, чтобы не перегружать Android. Gameplay content масштабируется только uniform scale: независимое растяжение по X/Y запрещено.

## 4. Обоснование выбора Canvas/SVG/DOM

Canvas 2D подходит для свободного open-world движения, множества динамических объектов, hitbox-ов, секторных атак мечом, частиц спор, следов клинков, camera follow и сортировки по глубине. Он легче контролируется без движка и позволяет реализовать update/render loop через `requestAnimationFrame`.

DOM/CSS лучше подходит для интерфейса: menu, settings, backpack, pause, win, lose, result, HUD и mobile controls должны быть адаптивными, локализованными, кликабельными и не зависеть от Canvas-текста. CSS Grid/Flex, `gap`, `flex-wrap`, `clamp()`, `min()`, safe-area и media queries проще обеспечат непересекающиеся зоны и no-scroll layout.

SVG/CSS нужны для небольших иконок мечей, сердец, dash indicator, кнопок, декоративных свитков и fallback-символов. SVG должен использовать `viewBox`, простые формы, читаемые контуры и не ссылаться на внешние файлы, если они не являются локальными лицензированными ассетами из manifest.

## 5. Планируемая структура файлов будущей игры

Следующий агент `game_developer` должен создавать игру в `game/gamefabrica-game-10/`, но текущий technical architect этот каталог не меняет. Планируемая структура будущей реализации:

- `game/gamefabrica-game-10/index.html` — статическая HTML-точка входа.
- `game/gamefabrica-game-10/style.css` — layout, responsive, HUD, controls, overlays, CSS variables.
- `game/gamefabrica-game-10/game.js` — controlled engine, state, scenes, input, update/render, audio, storage, platform adapter.
- `game/gamefabrica-game-10/assets/` — локальные лицензированные gameplay/audio assets после asset stages.
- `game/gamefabrica-game-10/data/asset-map.json` — runtime-карта локальных ассетов после sync, если `fallback_used=false`.
- `game/gamefabrica-game-10/ASSET_CREDITS.md` — credits/license attribution, если required.

Source asset manifest stage paths: `selected-assets-manifest.json`; downloaded assets path: `artifacts/runs/gamefabrica-game-10/downloaded-assets/`; production assets path: `game/gamefabrica-game-10/assets/`. Game build не должен зависеть от network assets, CDN или hotlink.

## 6. Роль index.html

`index.html` должен быть минимальной статической оболочкой без внешних CDN. Он подключает `style.css` и `game.js` локально, задаёт viewport для мобильных браузеров, содержит `.game-shell` и базовые DOM containers для экранов. HTML должен заранее иметь отдельные контейнеры или placeholders для menu screen, game screen, settings screen, win screen, lose/result screen, startup loading overlay и mobile controls.

Рекомендуемая структура DOM по смыслу: `.game-shell` как корневой viewport; `.game-hud` для HUD; `.game-stage` для Canvas wrapper; `.game-controls` для `.mobile-controls`/`.virtual-controls`; `.game-overlay` для menu/settings/backpack/pause/win/lose/result. Visible text в HTML допускается только как стартовые placeholders, которые сразу заменяются через `renderTexts()`; финальная видимая UI-строка не должна оставаться hardcoded вне I18N.

## 7. Роль style.css

`style.css` отвечает за layout architecture и запрет browser scroll. Обязательные правила должны быть отражены в CSS: `html, body { overflow: hidden; }`, `body { overscroll-behavior: none; }`, `.game-shell { height: 100dvh; overflow: hidden; }`. На touch zones, где нужен перехват жестов, применить `touch-action: none`.

CSS strategy: `box-sizing: border-box` глобально; Grid/Flex layout; `100dvh`; `flex-wrap`; `gap`; safe-area через `env(safe-area-inset-top/right/bottom/left)`; mobile portrait media query; desktop landscape media query; защита от overlap. `.game-shell` не должен превышать viewport. `.game-hud`, `.game-stage`, `.game-controls` и `.game-overlay` должны быть отдельными зонами. `.game-overlay` располагается поверх только для modal/screen states, а не как постоянная помеха gameplay. `.game-controls` на desktop скрыт; на mobile gameplay видим; на menu/settings/backpack/pause/win/lose/result скрыт.

CSS должен использовать custom properties для palette roles: фон ночного леса, зелёные споры, оранжевые/голубые/фиолетовые trail accents, панели HUD, danger/success states. Нужны visible focus/hover/pressed/disabled states и `prefers-reduced-motion` для снижения анимаций.

## 8. Роль game.js

`game.js` — единственный JS entrypoint без TypeScript и без сборщика. Он содержит controlled engine: `SCENES` или аналог, `currentScene`, `setScene(scene)`, `renderScene()` или аналог, input normalization, asset loading, GameReady state-machine, platform adapter, storage adapter, audio unlock, update loop через `requestAnimationFrame` и Canvas render.

Основные модули внутри одного файла можно оформить секциями: constants/config; I18N; storage; platform/Yandex adapter; assets; audio; input; scene manager; world state; entity definitions; sword definitions; combat; AI; collision; scoring; rendering; UI render/update; startup. Если файл станет большим, следующий агент всё равно должен сохранить отсутствие build step; дополнительные локальные JS-файлы допустимы только если подключаются обычными `<script>` без сборки и не нарушают простоту.

## 9. Дополнительные файлы, если они нужны

Дополнительные файлы допустимы только как локальные данные/credits/assets, а не как внешние зависимости. `asset-map.json` должен быть локально доступен из `game/gamefabrica-game-10/data/asset-map.json` после sync и описывать gameplay assets: player, enemy, obstacle, collectable, reward, powerup, creature/key items, weapon и audio, если `fallback_used=false`. Runtime не использует hotlink/CDN/login/API для ассетов. Важно различать: внешние runtime dependencies/CDN/hotlinks/backend/login/API/build step запрещены, а локальные лицензированные ассеты, уже скачанные и лежащие в `game/gamefabrica-game-10/assets/`, разрешены в External Asset Mode.

`ASSET_CREDITS.md` обязателен, если выбранные ассеты требуют attribution. Reference GitHub assets запрещены независимо от MIT-кода. Если после 50+ candidates внешние ассеты не найдены, или пользователь отдельно попросит procedural-only mode в другом запуске, rendering layer переключается на procedural fallback. В этом запуске External Asset Mode активен по умолчанию, поэтому план должен оставлять путь для локальных лицензированных assets.

## 10. Основные игровые состояния

Game state должен разделять lifecycle и gameplay. Минимальные состояния: startup/loading, menu, tutorial, playing, backpack, pause, settings, win, lose, result. Gameplay state: player, enemies, projectiles/spores, hives, boss, collectables, zones, camera, score, combo, health, dash cooldown, active sword, sword unlocks, session time, damage taken, rank data.

Pause gates обязательны: update AI/physics/combat выполняется только в `playing`; на `backpack`, `pause`, `settings`, `win`, `lose`, `result`, browser blur и будущих Yandex pause events gameplay останавливается, input сбрасывается, audio приглушается или ставится на паузу. Render может продолжать показывать последнюю сцену под overlay, но без симуляции мира.

## 11. Scene Flow

Screen architecture обязательна. В `game.js` должна быть структура `SCENES` или аналогичная: `LOADING`, `MENU`, `TUTORIAL`, `GAME`, `BACKPACK`, `PAUSE`, `SETTINGS`, `WIN`, `LOSE`, `RESULT`. Нужны `currentScene`, `previousScene`, `setScene(scene)`, `renderScene()` или аналогичный механизм синхронизации DOM visibility и game loop gates.

Отдельные DOM containers: menu screen, game screen, settings screen, win screen, lose/result screen. Рюкзак и пауза могут быть overlay containers, но должны иметь явные scene states. Flow: Loading с `MIN_STARTUP_SCREEN_MS = 2000` -> Menu -> Tutorial или Game -> Backpack/Pause/Settings как interrupt states -> Game resume -> Win/Lose -> Result -> Menu или Restart. Back button во время gameplay открывает pause/confirm, а не мгновенно теряет сессию. При каждом `setScene` сбрасывать pressed/touch states, закрывать неактуальные overlays, обновлять `.mobile-controls` visibility и вызывать `renderTexts()`.

## 12. Game Loop

Loop строится на `requestAnimationFrame`. Использовать delta time в секундах/миллисекундах, clamp большого delta после вкладки/пауз/лагов, например ограничить симуляционный шаг, чтобы враги и снаряды не телепортировались. Update вызывается только когда `currentScene === GAME`, `isPaused=false`, startup завершён и страница активна.

Рекомендуемая политика: variable timestep с capped delta для MVP; для столкновений и быстрых снарядов можно использовать substeps при необходимости, но без усложнения engine. Render Canvas может вызываться каждый frame для плавности, но тяжёлые эффекты отключать/сокращать на low-performance режимах. Separate world drawing, UI DOM updates и overlay rendering. Canvas очистка и отрисовка: background/parallax -> ground details -> sorted entities by y -> attack trails/projectiles/particles -> foreground hints -> optional minimap data передаётся DOM/SVG или Canvas layer.

## 13. Input System для ПК

Keyboard/mouse пишут в единый `inputState`, общий с touch. ПК controls: WASD/стрелки для движения; ЛКМ или Space для атаки; Shift для рывка; Tab или B для рюкзака; 1–6 для быстрого выбора меча; Esc/P для паузы. Mouse position в пределах `.game-stage` задаёт направление атаки; если mouse inactive/outside stage, использовать last movement direction.

Нужно предотвращать нежелательные browser actions: Tab для рюкзака перехватывать аккуратно только во время gameplay, Space не должен прокручивать страницу, Esc не должен ломать state. На blur/visibilitychange, смене scene и pause сбрасывать held movement/attack/dash. Нельзя обрабатывать gameplay input в menu/settings/win/lose/result, кроме UI buttons.

## 14. Input System для телефона

Control profile выбран как `hybridMovementAction`: virtual joystick + action buttons + tap selection в рюкзаке. В плане также зафиксировать поддерживаемые профили для будущего расширения: `noMovementTap`, `dpadMovement`, `analogJoystick`, `swipeMovement`, `dragInteraction`, `hybridMovementAction`; активный для этой игры — analog joystick/hybrid.

DOM/CSS zones: `.mobile-controls`, `.virtual-controls` или `.touch-controls`, `.move-controls`, `.joystick`, `.action-buttons`. Для этой игры нужны `.joystick` слева снизу и `.action-buttons` справа снизу: attack, dash, backpack, возможно компактный active sword button. Visibility: mobile gameplay visible; desktop hidden; menu/settings/backpack/pause/win/lose/result hidden.

Input события: `touchstart`, `touchmove`, `touchend`, `touchcancel` плюс pointer fallback, если выбран unified pointer handling. Все touch и keyboard/mouse пишут в один `inputState`: movement vector, attack pressed, dash pressed, backpack requested, selectedSword, aim vector, lastDirection. Touch zones должны использовать `touch-action: none`, не вызывать browser scroll/zoom и корректно сбрасываться при pause/scene change/blur. Атака на телефоне направляется по стику/last direction, с мягкой автоподстройкой к ближайшему грибу в небольшом секторе.

## 15. Responsive Strategy

Layout architecture: `.game-shell` — корневой viewport; `.game-hud` — верхняя или угловая зона информации; `.game-stage` — wrapper Canvas; `.game-controls` — mobile controls; `.game-overlay` — screens/modals. CSS использует Grid/Flex, `100dvh`, `box-sizing: border-box`, `flex-wrap`, `gap`, `env(safe-area-inset-*)`, mobile portrait query и desktop landscape query. Browser scroll прямо запрещён: `html, body { overflow: hidden; }`, `body { overscroll-behavior: none; }`, `.game-shell { height: 100dvh; overflow: hidden; }`.

Proportional scaling: base design sizes — `DESIGN_WIDTH=1280`, `DESIGN_HEIGHT=720` для desktop landscape stage 16:9; mobile logical viewport может использовать `DESIGN_WIDTH=360`, `DESIGN_HEIGHT=640` или 9:16 stage model. Uniform scale formula: `scale = min(availableWidth / designWidth, availableHeight / designHeight)`. `scaleX !== scaleY` запрещено для gameplay content. Для Canvas logical resolution отделена от CSS size; CSS size задаётся через wrapper, `aspect-ratio`, `max-width`, `max-height`, `min()`, `clamp()`, а backing buffer учитывает DPR. Canvas не растягивается по двум осям независимо.

Resize strategy: слушать `resize`, `orientationchange`, `visualViewport.resize`, пересчитывать `devicePixelRatio`, availableWidth/availableHeight, uniform scale, camera viewport, touch control geometry. Layout не должен превышать viewport; `.game-stage` масштабируется внутри доступного пространства, controls и HUD не overlap-ят gameplay-critical зоны. Для grid/board игр обязательный square board не актуален, но общий принцип сохраняется: не деформировать клетки/тайлы/персонажей; если появится мини-карта с grid, её cells должны оставаться квадратными.

## 16. Orientation Strategy

Телефон: основной режим portrait, то есть вертикальный режим. Mobile layout: HUD сверху, stage в центре, controls снизу, overlay поверх при modal states. Если телефон повёрнут в landscape, игра должна либо показать локализованную подсказку вернуться в вертикальный режим, либо безопасно уменьшить stage без scroll; gameplay не должен ломаться. Touch controls должны учитывать bottom browser bar и safe-area.

ПК: основной режим landscape, то есть горизонтальный режим и горизонтальная адаптация интерфейса. Desktop layout: stage 16:9 с широким обзором, HUD по верхней панели/углам, mobile controls скрыты. При сверхшироких экранах stage центрируется, боковые области могут быть декоративным фоном/панелями без растяжения gameplay. При маленьких desktop window применять compact HUD и перенос элементов через `flex-wrap`, но не создавать browser scroll.

## 17. Localization Strategy

Нужен единый I18N dictionary для `ru` и `en`, расширяемый на будущие языки. Обязательные языки интерфейса и локализации: русский язык (`ru`) и английский язык (`en`). Обязательные функции/контракты: `t(key)`, `setLanguage(lang)`, `renderTexts()` или аналог. Language state хранится отдельно от UI и gameplay, может определяться из Yandex SDK language, затем fallback language detection (`navigator.language`), затем localStorage, затем `ru` как безопасный default по контенту.

Запрещены hardcoded visible UI strings в runtime UI. Все кнопки, HUD labels, overlays, tutorial hints, sword names, enemy names, zone names, rank labels, result reasons, settings labels, asset loading/error messages и object names должны идти через keys. Локализация игровых объектов обязательна: 6 мечей, грибы, зоны, collectables, boss, progress messages. Карточной игры нет, но если появятся карточки/ранги как UI-представление мечей или результатов, rank/name localization также идёт через I18N keys; для card rank/name localization в карточных играх архитектура словаря должна позволять отдельные keys рангов и мастей, даже если в этом MVP они не используются.

При `setLanguage(lang)` обновить DOM, текущий HUD, overlay, backpack cards, tutorial, win/lose/result и сохранённую настройку. Canvas не должен содержать незаменяемый локализованный текст; если текст всё же нужен в Canvas, он берётся через `t(key)` и перерисовывается после `renderTexts()`.

## 18. Storage Strategy

Storage layer через `localStorage` с fallback. Все чтения/записи оборачивать в safe adapter с try/catch, проверкой доступности и in-memory fallback, чтобы private mode, quotas или ошибки Яндекс.Браузера не ломали игру. Сохранять: best score, unlocked swords, language, music/sfx settings, optional volume, tutorial seen, краткую статистику.

Ключи storage должны быть namespaced, например по `gamefabrica-game-10`, чтобы не конфликтовать с другими играми. Storage layer должен быть отделён от UI и готов к будущему cloud save через Yandex SDK: методы вида load/save могут позже переключиться на platform storage без переписывания gameplay. No mandatory authorization: игра работает без логина и без облака.

## 19. Audio Strategy

Звук запускается только после user gesture: Start button, первый click/tap или явное действие игрока. Web Audio API и/или HTMLAudioElement допустимы только с локальными лицензированными аудиофайлами из `assets/`/`asset-map.json`; если аудио отсутствует, игра работает с визуальной обратной связью и без ошибок. Нельзя autoplay до жеста пользователя.

Нужны audio channels: music exploration, combat, boss, jingles; SFX sword swing, hit, mushroom cut, spores, dash, damage, backpack open, sword switch, zone clear, win, lose. При pause/backpack/settings/future ad/game_api_pause music приглушается или ставится на паузу; при resume восстанавливается только если сцена допускает gameplay. Настройки music/sfx/mute хранятся в storage. На low-performance или blocked audio context не падать, а тихо отключить audio subsystem.

## 20. Procedural Assets Strategy

External Asset Mode активен, поэтому основные gameplay assets для player, enemy, obstacle, collectable, reward, powerup, creature/key items и weapons должны идти через локальный `asset-map.json`, если `fallback_used=false`. UI/HUD/buttons/menus/screens/effects остаются GameFabrica-generated. Procedural fallback обязателен для robustness: если локальный файл не загрузился, отсутствует, не выбран или Stage 4.9 ещё не синхронизировал ассет, renderer использует Canvas/SVG/CSS equivalent без сетевой зависимости.

Процедурно планировать: следы 6 мечей разного цвета/формы, частицы спор, вспышки удара, contact shadows, dash streaks, мягкие световые круги, grass/noise details, minimap, HUD ornaments, fallback silhouettes игрока/грибов/мечей. Rendering layer должен иметь asset resolver: сначала local asset from asset-map, затем procedural equivalent. Никаких hotlinks/CDN. GitHub reference assets запрещены. После 50+ failed candidates external asset pipeline может отметить fallback path; игра всё равно запускается.

## 21. UI/HUD Technical Strategy

HUD — DOM/CSS, не Canvas-текст, чтобы обеспечить локализацию, responsive и читаемость. `.game-hud` показывает health, score, best, combo, active sword, dash charge, zone progress, pause/settings/back controls. На mobile HUD компактный в верхней зоне, может быть две строки; на desktop — верхняя панель/углы. Тексты должны переноситься, длинные русские строки не ломают layout; использовать `clamp()` для font-size и `flex-wrap`.

Backpack overlay — 6 карточек мечей с локализованными names/descriptions, параметрами damage/range/cooldown/effect, status locked/unlocked и active state. Overlay ставит gameplay на паузу и скрывает mobile gameplay controls. Win/lose/result screens показывают score, best, rank C/B/A/S/Ninja Legend, time, damage taken, zones cleared, unlocked swords. Menu/settings/tutorial не должны показывать gameplay controls. Overlay должен иметь затемнение, но не скрывать critical text; focus/pressed states видимы.

## 22. Browser Compatibility Strategy

Поддерживаемые браузеры: Chrome desktop, Chrome Android, Яндекс.Браузер desktop, Яндекс.Браузер Android. Использовать стандартные Web APIs: DOM, Canvas 2D, CSS Grid/Flex, CSS variables, localStorage fallback, Web Audio after gesture, requestAnimationFrame, visibilitychange, resize/orientation APIs. Избегать экспериментальных API, обязательных import maps, modules с серверными требованиями, service workers как обязательной части, WebGL, backend, login, CDN, hotlinks и build step.

На Android учитывать browser UI bars через `100dvh` и safe-area. Touch должен не вызывать page scroll. Если `visualViewport` недоступен, fallback на `window.innerWidth/innerHeight`. Если localStorage/audio/assets недоступны, игра продолжает работу. Fonts — системные или локальные, без Google Fonts. Icons — CSS/SVG/local licensed only, без Boxicons CDN.

## 23. Performance Strategy

Цель — стабильная игра на средних Android устройствах и desktop Chrome/Yandex. Ограничить активных врагов, projectiles и particles; использовать object pooling для частиц/снарядов при необходимости; cull невидимые объекты вне camera viewport; collision делать простыми кругами/rectangles/sectors. Boss и hives не должны бесконтрольно создавать enemies.

Canvas crispness: logical coordinates, uniform scale, DPR-aware backing buffer, DPR cap на mobile, integer-ish positioning для UI-like canvas elements, clear silhouettes before decorative details. Эффекты не должны скрывать player/enemies/hazards. Low-performance fallback: меньше частиц, отключить тяжёлые shadows/blur, снизить spawn density или эффектные trails. DOM updates не делать каждый frame для неизменных текстов; HUD обновлять при изменении values или throttled. Изображения локальных assets предварительно загружать и не декодировать во время критического боя.

## 24. Error Handling и fallback-логика

Asset loading: каждый local asset должен иметь timeout/error handler и fallback. Если `asset-map.json` отсутствует или повреждён, использовать procedural equivalents и показать нефатальный status в loading/debug logs, но не блокировать игру навсегда. Audio load errors не должны мешать Start. Storage errors уходят в in-memory fallback. Canvas context failure — показать DOM error screen с локализованным сообщением и предложением обновить браузер.

Scene transitions должны быть guarded: нельзя стартовать gameplay до GameReady release; нельзя вызвать `gameplayStart()` из menu/settings; нельзя обновлять мир при `currentScene` не `GAME`; input сбрасывается при scene change, blur, pause, visibility hidden и Yandex pause. Browser scroll запрещён на уровне CSS и touch handling. Reference-code risks снижать полным запретом copy-paste и проверкой отсутствия external URLs.

## 25. Подготовка к будущей интеграции Яндекс Игр

SDK сейчас не подключать, но архитектура должна быть готова. Нужен safe SDK loader: проверяет наличие `window.YaGames`, не падает в local mode и не требует сети для локальной разработки. Platform adapter: local fallback by default; если SDK доступен, вызвать `YaGames.init()` guarded once. `yandexReadyState` должен отражать states вроде `not_available`, `loading`, `ready`, `failed`.

Подписки предусмотреть на `game_api_pause` и `game_api_resume`: pause event ставит игру на паузу, сбрасывает input и приглушает audio; resume возвращает только если предыдущая scene была gameplay-capable. GameplayAPI wrappers: `gameplayStart()` при входе в активный gameplay; `gameplayStop()` при menu/settings/backpack/pause/win/lose/result, blur и будущей рекламе. LoadingAPI.ready вызывать через GameReady state-machine ровно один раз, когда startup data/assets/I18N готовы, `MIN_STARTUP_SCREEN_MS = 2000` прошёл, startup loading overlay готов к скрытию и первый интерактивный экран можно показывать.

Startup loading overlay обязателен. SDK language detection: сначала SDK environment language, затем fallback language detection через browser, storage/default. No mandatory authorization: не требовать login. Storage layer подготовить к future cloud save: единый adapter interface для localStorage/Yandex storage, без переписывания gameplay. Реклама/leaderboards могут быть добавлены позже через adapter, но текущая версия не должна иметь обязательных SDK calls.

## 26. Ограничения для game_developer

`game_developer` не должен использовать TypeScript, backend, Phaser, PixiJS, Three.js, другие engines, build step, CDN, hotlinks, Google Fonts, Boxicons, SoundHelix URLs, GitHub reference assets, reference title/UI/levels/texts/progression. Код должен быть оригинальным, frontend-only, статические `index.html`, `style.css`, `game.js` и только локальные дополнительные файлы при необходимости.

Нельзя создавать browser scroll. Нельзя hardcode-ить visible UI strings вне I18N. Нельзя растягивать gameplay по X/Y независимо. Нельзя показывать mobile controls на desktop и нельзя показывать gameplay controls в menu/settings/backpack/pause/win/lose/result. Нельзя запускать audio до user gesture. Нельзя требовать авторизацию или доступность Yandex SDK. Нельзя использовать external assets как runtime network dependencies; разрешены только локально скачанные лицензированные assets с credits, если asset stages их предоставят.

## 27. Acceptance Criteria для будущей реализации

Игра запускается как frontend-only HTML/CSS/JavaScript в Chrome desktop, Chrome Android, Яндекс.Браузере desktop и Яндекс.Браузере Android без build step и backend. Внешние runtime dependencies отсутствуют: нет CDN, hotlinks, backend, runtime login/API и обязательной сборки; при этом локальные лицензированные ассеты из `game/gamefabrica-game-10/assets/` допустимы в External Asset Mode. Есть `index.html`, `style.css`, `game.js`. Controlled engine реализует `SCENES`, `currentScene`, `setScene`, `renderScene`/аналог, `requestAnimationFrame` loop с delta time и pause gates.

Есть loading overlay минимум 2000 мс, menu, tutorial, game, backpack, pause, settings, win, lose/result. Canvas stage масштабируется пропорционально; `devicePixelRatio` учтён; `scale = min(availableWidth / designWidth, availableHeight / designHeight)`; `scaleX !== scaleY` для gameplay не допускается. Browser scroll отсутствует. Mobile portrait/вертикальный режим имеет joystick/action buttons, desktop landscape/горизонтальный режим имеет keyboard/mouse, controls visibility корректная. RU/EN dictionary, `t(key)`, `setLanguage(lang)`, `renderTexts()` или аналоги работают для UI и object names; русский и английский интерфейсы доступны без смешения языков. localStorage fallback работает. Audio unlock только после user action. Asset resolver поддерживает local `asset-map.json` и procedural fallback. Yandex-ready adapter присутствует без обязательного SDK.

## 28. Риски технической реализации

Главный риск — перегрузить MVP открытым миром. Снижение: одна большая карта, ограниченные зоны, простой AI, capped enemies/particles. Второй риск — mobile overlap и scroll. Снижение: строгие `.game-shell`, `.game-hud`, `.game-stage`, `.game-controls`, `.game-overlay`, `100dvh`, safe-area, no-scroll CSS, touch-action. Третий риск — неравномерное растяжение Canvas. Снижение: uniform scale, aspect-ratio wrappers, DPR-aware resize.

Риск ассетов: локальные внешние файлы могут быть не найдены. Снижение: asset-map resolver + procedural fallback + no hotlinks. Риск reference contamination: случайное копирование UI/assets/code. Снижение: reference только read-only mechanics, оригинальный код, attribution only if substantial MIT code adapted. Риск аудио autoplay: браузер заблокирует звук. Снижение: audio unlock после gesture, silent fallback. Риск Yandex lifecycle: неправильный ready/pause. Снижение: GameReady state-machine, `yandexReadyState`, guarded LoadingAPI.ready, gameplayStart/Stop wrappers.

## 29. Что должен сделать следующий агент

Следующий агент `game_developer` должен реализовать игру в `game/gamefabrica-game-10/` по этому плану: создать `index.html`, `style.css`, `game.js`; построить controlled engine на vanilla JS + Canvas 2D + DOM/CSS/SVG; реализовать scenes, game loop, inputState, desktop/mobile controls, open-world camera, ниндзя, грибы, 6 мечей, рюкзак, score/progress/win/lose, RU/EN I18N, safe storage, audio unlock, asset resolver, procedural fallback и Yandex-ready platform adapter.

Перед реализацией он должен сверить asset stage outputs: `selected-assets-manifest.json`, `artifacts/runs/gamefabrica-game-10/downloaded-assets/`, будущий `game/gamefabrica-game-10/data/asset-map.json`, `game/gamefabrica-game-10/assets/`, `ASSET_CREDITS.md`. GitHub reference использовать только как механическую памятку для camera/dash/melee/inventory/minimap/localStorage/audio concepts, не копируя files или assets. Финальная проверка должна подтвердить отсутствие CDN/hotlinks/backend/build step, отсутствие browser scroll, корректную работу Chrome/Yandex desktop/mobile, portrait/landscape strategies, localStorage fallback, requestAnimationFrame delta loop, `devicePixelRatio` scaling и соблюдение всех ограничений GameFabrica.
