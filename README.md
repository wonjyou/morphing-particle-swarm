# Particle Engine — Morphing Universe

A WebGL particle simulation that morphs between four 3D shapes using 20,000 particles. Built as a single self-contained HTML file with no build step required.

**[▶ Try it live](https://wonjyou.github.io/morphing-particle-swarm/)**

[![20,000 particles forming a cube that shades from green to purple, with the shape and parameter controls on the right](screenshot.png)](https://wonjyou.github.io/morphing-particle-swarm/)

![Particle Engine](https://img.shields.io/badge/WebGL-Three.js_r160-green) ![No Dependencies](https://img.shields.io/badge/build-none-blue) ![Single File](https://img.shields.io/badge/dist-single_file-orange)

## Demo

Open `index.html` directly in any modern browser. No server required.

## Shapes

| Shape | Description |
|-------|-------------|
| **Sphere** | Golden-angle Fibonacci surface distribution — perfectly uniform coverage |
| **Cube** | 3D crystal lattice with compound Y+X axis rotation |
| **Pyramid** | Mathematically defined square pyramid using area-weighted face distribution |
| **Donut** | Sampled from a GLB mesh (`assets/donut.glb`) with slow Y-axis spin |

Shapes transition with a smoothstep morph blend. Particles flow continuously between configurations.

## Controls

| Input | Action |
|-------|--------|
| Left drag / 1-finger | Orbit |
| Scroll / pinch | Zoom |
| `←` / `→` arrow keys | Cycle shapes |
| Click a shape name | Jump to that shape |
| `Space` | Toggle controls panel |
| `R` | Reset camera |

## Controls Panel

Slide open from the right edge to access:

- **Scale** — overall particle cloud size
- **Turbulence** — noise displacement applied to each particle
- **Hold Duration** — how long each shape holds before auto-transitioning
- **Blend Duration** — transition speed between shapes
- **Anim Speed** — rotation and animation rate
- **Particles** — live particle count (1,000 – 40,000, default 20,000)

## Technical Details

**Stack**
- [Three.js r160](https://threejs.org/) via ES module importmap (CDN, no install)
- `OrbitControls` for mouse/touch navigation
- `GLTFLoader` for mesh loading

**Rendering**
- Custom `ShaderMaterial` with `AdditiveBlending` and a soft-glow fragment shader
- `THREE.Points` with `BufferGeometry` — position and color attributes updated each frame
- `setDrawRange` for dynamic particle count without reallocating buffers

**Particle Distribution**
- Sphere: golden-angle (`φ = 2.39996…`) for perfectly uniform surface coverage
- Cube: 3D grid wrapping via modulo, index-driven XYZ position
- Pyramid: analytically computed face area fractions ensure proportional distribution across all 5 faces
- Donut: area-weighted triangle surface sampling with square-root barycentric method; three independent quasi-random sequences prevent correlation

**GLB Embedding**
Both GLB models are base64-encoded directly in `index.html`, bypassing CORS restrictions when opened via `file://`.

**Performance**
- Buffers pre-allocated at `MAX_COUNT = 40,000` — no reallocation on particle count change
- Grid dimensions recomputed per-frame to match live particle count, keeping the cube lattice fully cubic at any count
- `_ctrlMap` caches slider values — `addControl()` is safe to call inside the per-particle loop

## Project Structure

```
Particle Engine/
├── index.html        # Everything — engine, shaders, UI, embedded GLB data
└── assets/
    ├── donut.glb     # Torus mesh (embedded as base64 in index.html)
    └── pyramid.glb   # Pyramid mesh (reference only; shape is now mathematical)
```

## Browser Support

Any browser with WebGL 2 support: Chrome 90+, Firefox 90+, Safari 15+, Edge 90+.
