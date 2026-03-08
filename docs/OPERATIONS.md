# Operations

## Prerequisites
- Node.js 20+
- npm 10+

## Install
- `npm install`

## Start
- `npm run dev -- --host 0.0.0.0`

## Build
- `npm run build`

## Preview
- `npm run preview`

## Runtime Controls
- pointer move:
  - ripple + sticky response (sphere/cube/plane/fourier)
- click:
  - mode cycle `sphere -> cube -> plane -> fourier -> sphere`
  - in fourier mode: starts fullscreen-grid special sequence

## Main Tuning Constants (`src/main.js`)
- particle sizing/count
  - `CUBE_SIDE`, `BASE_PARTICLE_COUNT`, `PLANE_GRID_SIDE`, `EXTRA_PARTICLE_COUNT`
- ripple/sticky
  - `RIPPLE_*`, `STICKY_*`
- extra orbit + trail
  - `ORBIT_*`, `TRAIL_*`
- fourier uplift
  - `FOURIER_*`
- special sequence
  - `GRID_*`, `JITTER_*`, `BURST_*`
  - `BURST_FADE_*`

## Performance Notes
- if FPS drops:
  1. reduce `CUBE_SIDE`
  2. reduce trail load (`TRAIL_SECONDS` or `TRAIL_FPS`)
  3. relax ripple frequency (`RIPPLE_INTERVAL_SEC`)

## Troubleshooting
- unexpected JSON parse errors after editing package files:
  - ensure `package.json` and `package-lock.json` are UTF-8 without BOM
- transition appears too abrupt:
  - tune `FOURIER_*`, `GRID_*`, `JITTER_*`
- fade-out too fast/slow:
  - tune `BURST_FADE_DELAY`, `BURST_FADE_DURATION`
