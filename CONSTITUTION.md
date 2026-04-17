# Constitution

Version: 1.0.0

## Purpose

A browser-playable Space Invaders clone delivering a polished single-player arcade experience with modern high-resolution graphics, smooth 60fps animation, and rich sound effects. Targets casual players on desktop browsers who want an instantly playable, zero-install arcade game. Non-goals: multiplayer, online leaderboards, user accounts, monetization, ads, and analytics. The game runs entirely client-side from a static file server with no backend dependencies.

## Principles

- Gameplay feel first — responsiveness and polish over feature count
- 60fps on mid-range hardware is non-negotiable
- Deterministic game logic decoupled from rendering
- Zero-install: runs from a static file server, no backend required
- Accessible controls (keyboard primary, mouse/touch secondary) with remappable keys
- Asset-light: lazy-load audio/sprites, keep initial bundle small

## Stack

- language: typescript
- package_manager: pnpm
- install: pnpm install
- test: pnpm test
- lint: pnpm lint
- typecheck: pnpm tsc --noEmit
- build: pnpm build

## Boundaries

- Will NOT require a backend server or network calls for core gameplay
- Will NOT add game-engine dependencies (Phaser, PixiJS, Three.js) — use Canvas 2D API directly
- Will NOT include multiplayer, online leaderboards, or user accounts
- Will NOT include monetization, ads, tracking, or analytics
- Will NOT ship assets larger than 5MB total in the initial bundle
- Will NOT couple game logic to rendering or DOM APIs
- Will NOT add new runtime dependencies without amending this constitution

## Quality Standards

- `pnpm tsc --noEmit` passes with zero errors under `--strict`
- `pnpm lint` (eslint) passes with zero warnings
- `pnpm test` (vitest) passes; game logic modules have ≥70% coverage
- `pnpm build` (vite) produces a bundle under 1MB gzipped, excluding assets
- Total asset payload (sprites + audio) stays under 5MB
- Maintains 60fps in Chrome and Firefox on mid-range hardware during typical gameplay
- No runtime errors or console warnings during a full playthrough

## Roadmap

- Player ship with smooth keyboard/mouse controls
- Classic invader formation with descending waves
- Shooting mechanics with projectile collisions
- Destructible shields/barriers
- Progressive wave difficulty and scoring
- High-res sprite graphics with particle effects
- Sound effects and background music with mute toggle
- Animated explosions and hit feedback
- Start/pause/game-over screens
- Local high-score persistence
- Responsive canvas scaling for different screen sizes
- Bonus UFO enemy with bonus points
