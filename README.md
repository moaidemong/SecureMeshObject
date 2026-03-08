# MeshObject

Particle-based shape morph demo for web title experiments.

## Current Modes
- `sphere`
- `cube`
- `plane`
- `fourier`

Click cycles modes in this order:
- `sphere -> cube -> plane -> fourier -> sphere`

## Core Visual Style
- black background
- 1px particle rendering (`THREE.Points`)
- grayscale depth shading (near bright, far dark)
- HUD removed (clean full-screen view)

## Interaction
- pointer move: ripple + sticky drag on active surfaces (`sphere/cube/plane/fourier`)
- extra particles (plane shortage only): orbit motion + subtle pointer response
- extra particle trails: ~1.5s fade-out

## Fourier Click Sequence
When clicking in `fourier` mode:
1. particles animate into a full-screen grid (staggered)
2. hold for ~1.5s
3. jitter escalation with partial recohere
4. high-speed radial burst
5. full-screen fade-out, then redirect to `test.html`

## Stack
- `three`
- `vite`

Note:
- `@dimforge/rapier3d-compat` remains in `package.json` from earlier prototypes, but current runtime path is non-Rapier.

## Quick Start
1. Install
- `npm install`

2. Run
- `npm run dev -- --host 0.0.0.0`

3. Open
- `http://127.0.0.1:5173`

## Key Files
- `src/main.js`
  - mode state machine and per-particle target solve
  - ripple/sticky deformation
  - orbit extras + trail buffers
  - fourier uplift + special sequence (grid/jitter/burst/fade)
  - camera profile blending
- `src/style.css`
  - full-screen black canvas + fade overlay
- `test.html`
  - post-burst redirect target page
- `assets/fourier.jpg`
  - stashed portrait source asset (currently disabled in flow)
