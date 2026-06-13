# GameFabrica GitHub Reference Report

## 1. Mode

GitHub reference mode: **ON**. Stage 3.10 was executed as a mechanic/reference-code scout stage only. No code was copied into `game/gamefabrica-game-10/`.

## 2. User requested from scratch?

No. The source prompt did not contain «с нуля», «без GitHub», «без референса», «не ищи GitHub» or «не используй чужой код».

Lock check passed before writing: `artifacts/runs/gamefabrica-game-10/run.lock.json` contains `session_id: session-20260612-225326-d36d0e`.

## 3. Search queries

- `javascript html5 top-down rpg game canvas license:mit`
- `javascript canvas action rpg inventory game license:mit`
- `html5 canvas top down game javascript combat license:mit`
- `browser game javascript rpg inventory canvas license:mit`
- `javascript canvas rpg game license:mit`
- `topdown javascript game canvas license:mit`
- `vanilla javascript rpg game canvas license:mit`

Provider used: GitHub REST API. `gh` CLI was checked and was not available.

## 4. Candidates

See `github-candidates.json` for structured details. Shortlist:

1. **QuatNOSimp/Dark-Realms** — selected. MIT, vanilla JS/Canvas/CSS, top-down action RPG/roguelite with dash, melee, inventory/equipment, enemies, minimap, localStorage and Web Audio.
2. **arnav30000/star-wars-topdown-game** — rejected due to Star Wars/IP/asset risk and weaker inventory/RPG match.
3. **error311/vimmonsters-academy** — rejected because mechanics are less similar and educational Vim flow is not relevant.
4. **adamclasic/corona-fighter** — rejected because Phaser 3 conflicts with project restrictions.
5. **nexthazeem07/Pokemon-RPG-** — rejected due to Pokemon/IP/asset risk and turn-based focus.
6. **sanj1895/2d-browser-rpg-game-engine-** — rejected because it is closer to an engine/pipeline and not needed for the controlled-engine requirement.
7. **kwamesompimpong-build/Redwall-Game** — rejected due to protected literary setting/IP risk.

## 5. Selected repository

- Repository: `QuatNOSimp/Dark-Realms`
- URL: <https://github.com/QuatNOSimp/Dark-Realms>
- Clone path: `artifacts/runs/gamefabrica-game-10/source-reference/`
- Branch: `main`
- Commit: `07aa63de7c0d6ea95f2d97100a009bfe511efc1d`
- License: MIT

## 6. License decision

MIT is permissive and acceptable for reference-code study. If a later agent adapts substantial code, it must preserve MIT copyright/license notice and attribution.

No reference assets are approved for reuse. The selected repo contains `icon.png` plus external runtime URLs for Boxicons, Google Fonts and SoundHelix music; these are explicitly forbidden for the final game.

## 7. Mechanic similarity

High mechanical similarity for architecture study:

- top-down Canvas world;
- player movement and camera follow;
- dash/cooldown behavior;
- melee attack range/direction/cooldown;
- enemy update/chase/spawn lists;
- inventory/equipment UI separated from gameplay;
- minimap projection;
- localStorage save/load pattern;
- Web Audio/SFX concepts.

The final game remains different: anime ninja hunter, mushrooms with eyes, 6 swords, backpack sword switching, mushroom zones, RU/EN localization, mobile portrait and desktop landscape layouts.

## 8. Engine/library decision

Use **controlled engine / no external engine**.

Reference uses vanilla JavaScript, HTML5 Canvas and CSS, which supports the project restriction: no Phaser, no PixiJS, no Three.js, no backend, no build step. However, the final game must not use the reference's CDN dependencies.

## 9. What can be reused

Allowed only as ideas/patterns, not direct final-game content:

- structure of a small `requestAnimationFrame` loop;
- camera clamping/following ideas;
- simple circular/range collision and melee hit checks;
- dash cooldown and stamina ideas;
- inventory panel state transitions;
- minimap coordinate projection;
- safe localStorage wrapper concept;
- audio unlock/SFX synthesis concepts.

If any substantial code is later adapted, preserve MIT attribution.

## 10. What must be redesigned

- All visuals, UI, HUD, fonts/icons and color style.
- World, biomes, levels, progression, resources and story.
- Player/enemy/item names and all text.
- Inventory UX for exactly 6 swords in a backpack.
- Mobile portrait controls and desktop landscape layout.
- Localization structure for Russian and English.
- Audio asset plan using local licensed files or procedural fallback.

## 11. What assets are forbidden

- `source-reference/icon.png`.
- Any image, icon, font, music or SFX from the reference.
- External SoundHelix MP3 URLs in `script.js`.
- Boxicons CDN link in `index.html`.
- Google Fonts import in `style.css`.
- Dark Realms title/logo/theme, Vietnamese strings, item names, biome names, enemy names and progression content.

## 12. Attribution requirements

Reference code is MIT. If later used beyond high-level study, include attribution such as:

> Reference mechanics/code study: Dark Realms by QuatNOSimp, MIT License, <https://github.com/QuatNOSimp/Dark-Realms>.

Do not credit or include assets from the repo because assets are not approved for reuse.

## 13. Fallback if not used

If the technical architect or game developer decides not to use this reference, proceed with the same controlled-engine plan from the game design:

- Canvas 2D gameplay stage;
- DOM/CSS screens and HUD;
- custom update/render loop;
- scene manager with pause/backpack/settings gates;
- normalized keyboard/mouse/touch input;
- procedural fallback graphics and local licensed assets only.

## 14. Instructions for technical_architect

- Treat `source-reference/` as read-only reference material.
- Do not copy files into `game/gamefabrica-game-10/`.
- Document the controlled-engine architecture explicitly: scene state, input state, update/render loop, pause gates, asset readiness and GameReady lifecycle.
- Preserve project restrictions: HTML/CSS/JavaScript, no TypeScript, no Phaser/PixiJS/Three.js, no backend, no runtime CDN.
- If mentioning the reference, list only the mechanical patterns studied and how they are adapted to «Грибное Нашествие».

## 15. Instructions for game_developer

- Implement original code in `game/gamefabrica-game-10/`; do not paste the reference project.
- Do not use reference assets or external URLs.
- Build original anime-ninja/mushroom mechanics, 6-sword backpack, mobile portrait controls, desktop landscape controls and RU/EN localization.
- If adapting any non-trivial code pattern, preserve MIT attribution in future credits/license notes.
- Replace all reference audio/icon/font ideas with local licensed assets or procedural fallback approved by future asset stages.

## Stage 4.17 Mandatory GitHub Reference Contract

- GitHub reference stage is complete and not skipped.
- Required artifacts were created: `github-reference-report.md`, `github-candidates.json`, `github-source-manifest.json`, `engine-decision.md`, `allowed-engine-manifest.json`.
- Selected source was cloned only into `artifacts/runs/gamefabrica-game-10/source-reference/`.
- GitHub assets are not approved for use as game assets.
- Reference is for mechanics/architecture ideas only and only under permissive MIT license.
