# GameFabrica Engine Decision

## Decision

Use **controlled engine / no external game engine**.

The future implementation should be plain `index.html`, `style.css`, `game.js` with Canvas 2D for the gameplay stage and DOM/CSS/SVG for screens, HUD, overlays and mobile controls.

## Allowed

- Vanilla JavaScript requestAnimationFrame loop.
- Canvas 2D world rendering, camera and hit checks.
- DOM/CSS overlays for menu, pause, backpack, settings, win/lose/result.
- Web Audio API only after a user gesture.
- localStorage only through safe try/catch fallback.
- Local licensed assets and procedural fallback effects.

## Forbidden

- Phaser, PixiJS, Three.js or other game engines.
- Runtime CDN/hotlinks.
- Backend, auth/login, server storage.
- Mandatory build step or TypeScript-only code.
- Copying GitHub reference assets, title, UI, levels, progression or theme.

## Reference impact

Selected GitHub reference: `QuatNOSimp/Dark-Realms` (MIT). It confirms that a top-down action RPG with dash, camera, melee combat, inventory, minimap, localStorage and Web Audio can be built with vanilla JS/Canvas/CSS. The final game must implement original code and adapt only broad mechanical ideas to «Грибное Нашествие»: anime ninja, mushroom enemies, 6 swords, backpack sword switching, mobile portrait controls, desktop landscape controls and RU/EN localization.
