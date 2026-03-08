# Architecture

MeshObject is a pure client-side particle simulation pipeline.

## Runtime Pipeline

1. Renderer
- `THREE.WebGLRenderer`
- one `THREE.Points` for main particles
- one `THREE.Points` for extra-particle trails

2. Geometry Buffers
- main particle positions/colors updated every frame
- trail buffers updated for extra particles only

3. Shape State Machine
- click cycle:
  - `sphere -> cube -> plane -> fourier -> sphere`
- transitions are particle-level lerp with stagger and mode-specific easing

4. Surface Deformation
- ripple wave propagation (`speed`, `lifetime`, gaussian ring)
- sticky pointer drag field with decay
- active on `sphere`, `cube`, `plane`, `fourier`

5. Extra Particle System
- extra count = `plane_count - base_count`
- in `sphere/cube`: orbiting outside object
- in `plane/fourier`: joins target slots
- supports:
  - weak pointer pull
  - 1.5s fade trail
  - depth fade with camera distance

6. Fourier Mode
- spectral-height style surface (strong center + side lobes)
- camera profile blended for smooth entry/exit

7. Special Sequence (Fourier Click)
- `toGrid`: staggered full-screen grid fill
- `holdGrid`: brief hold
- `jitter`: multi-frequency cluster vibration + snap-like recohere
- `burst`: high-speed radial expansion
- `fade`: full-screen black overlay then redirect to `test.html`

## Camera Profiles
- base profile: sphere/cube/plane
- elevated profile: fourier
- special sequence uses fixed-view profile to avoid skew/snap artifacts

## Stashed Logic
- portrait dithering path remains in code but is disabled by flag (`ENABLE_PORTRAIT_STASH=false`)
