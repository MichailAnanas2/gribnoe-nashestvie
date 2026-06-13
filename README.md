# «Грибное Нашествие» / Mushroom Invasion

Playable Stage 4 build for `gamefabrica-game-10`, сделанный на HTML, CSS и JavaScript.

## Запуск

Откройте `index.html` в браузере. Backend, npm, сборка, CDN и игровые движки не требуются.

## Управление

- ПК: WASD/стрелки — движение, Space/ЛКМ — атака, Shift — рывок, Tab/B — рюкзак, 1–6 — выбор меча, Esc/P — пауза.
- телефон: виртуальный стик + кнопки атаки, рывка и рюкзака.

## Возможности

- 2D+ open-world Canvas-арена с камерой, y-sort и псевдо-3D тенями.
- Ниндзя-охотник против грибов, ульев и босса.
- 6 мечей в рюкзаке: разные урон, радиус, откат и Canvas-trails.
- Победа, поражение, пауза, настройки, счёт, рекорд через safe localStorage.
- русский и английский языки через единый `I18N` словарь.
- Локальные assets из `assets/` используются при загрузке; при ошибке включается процедурный fallback.
- Audio unlock после действия пользователя, music/SFX/mute controls.
- Yandex-ready fallback adapter: игра не падает без `YaGames`.

## Файлы

- `index.html` — DOM shell, screens, HUD, canvas, controls.
- `style.css` — no-scroll responsive layout и Ink-Moon Myco-Shinobi Scroll UI.
- `game.js` — vanilla controlled engine, input, combat, rendering, assets/audio/storage/platform adapters.
- `README.md` — этот файл.

## Ограничения MVP

Это первая playable-версия: мир один, AI простой, рюкзак показывает все 6 мечей сразу. Игра использует встроенную локальную карту ассетов и процедурный fallback, поэтому открывается обычным `index.html` без сетевых запросов.
