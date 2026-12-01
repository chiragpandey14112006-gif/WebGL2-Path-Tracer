# WebGL2-Path-Tracer


# LUMINA // Real-Time WebGL2 BVH Path Tracer

A zero-dependency, single-file physically based Monte Carlo path tracer written in vanilla JavaScript and GLSL 300 ES. LUMINA builds a flat Bounding Volume Hierarchy (BVH) on the CPU, packs geometry and acceleration nodes into `RGBA32F` GPU textures, and progressively renders global illumination, caustics, refractions, and rough metallic reflections directly in the browser.

![WebGL2](https://img.shields.io/badge/Graphics-WebGL2%20%2F%20GLSL%20300%20ES-38bdf8?style=flat-square)
![Architecture](https://img.shields.io/badge/Architecture-Single%20File%20HTML-34d399?style=flat-square)
![Dependencies](https://img.shields.io/badge/Dependencies-Zero-0f172a?style=flat-square)

> **Live Demo:** `https://chiragpandey14112006-gif.github.io/<your-repo-name>/` *(Enable GitHub Pages after renaming `pathtracer.html` to `index.html`, or link directly to `/pathtracer.html`)*

<!--
Capture a 500+ SPP render using the built-in "Save PNG Snapshot" button,
upload it to your repo as `preview.png`, and uncomment the line below:
![LUMINA Path Tracer Render](preview.png)
-->

---

## Key Capabilities

* **GPU-Accelerated Flat BVH:** Recursive median-split BVH construction along the longest AABB axis (leaf threshold of 4 triangles) traversed iteratively on the GPU via a 32-entry stack with near-child-first ordering.
* **Physically Based Materials:**
  * **Dielectric Glass:** Snell's law refraction, Total Internal Reflection (TIR), Schlick Fresnel approximation, and Beer-Lambert volumetric absorption.
  * **Rough Metals (Gold & Chrome):** Importance-sampled GGX microfacet BRDF with conductor Fresnel (`F0`).
  * **Lambertian Diffuse:** Cosine-weighted hemisphere sampling paired with Next Event Estimation (NEE) direct area-light shadow rays.
* **Progressive Monte Carlo Accumulation:** Ping-pong floating-point framebuffers (`RGBA32F` with automatic fallback to `RGBA16F` / `RGBA8`) with sub-pixel jittered anti-aliasing, Russian Roulette path termination after bounce 3, and firefly clamping.
* **Filmic Post-Processing:** Dedicated display shader applying ACES filmic tone mapping, real-time exposure control (without resetting sample accumulation), and gamma correction (`2.2`).
* **Real-Time Telemetry & Export:** Live HUD reporting Samples Per Pixel (SPP), FPS, primary ray throughput (`MPrimary/s`), BVH node count, triangle count, active framebuffer precision, and one-click PNG snapshot export.

---

## Architecture & GPU Memory Layout

LUMINA avoids vertex buffers entirely by rasterising a full-screen triangle via `gl_VertexID` across two passes:

```text
CPU (Scene & BVH Setup)
  Procedural Meshes (Boxes, Quads, Subdivided Icospheres)
        │
        ▼
  Flat BVH Builder (Longest-Axis Median Split, 1e-4 AABB Padding)
        │
        ▼
  Pack into 1024-wide RGBA32F Data Textures (uBvhTex, uTriTex)
        │
        ▼
GPU Pass 1: Path Tracing (Ping-Pong FBO A <-> FBO B)
  PCG Hash RNG -> Jittered Primary Ray -> Iterative BVH + Möller-Trumbore Hit
  -> Barycentric Normal Interpolation -> Material BSDF / NEE -> Running Mean Blend
        │
        ▼
GPU Pass 2: Display & Tone Mapping (Screen Backbuffer)
  HDR Texel Read -> Exposure Multiplier -> ACES Filmic Curve -> Gamma 2.2
```

### Packed `RGBA32F` Texture Layout

Data is fetched via `texelFetch` using 2D bitwise indexing (`ivec2(idx & 1023, idx >> 10)`):

| Texture | Stride | Texel Offset | R | G | B | A |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`uBvhTex`** | 2 texels / node | `+0` | `aabbMin.x` | `aabbMin.y` | `aabbMin.z` | `leftChildIdx` or `triStartIdx` |
| **`uBvhTex`** | 2 texels / node | `+1` | `aabbMax.x` | `aabbMax.y` | `aabbMax.z` | `triCount` (> 0 leaf) or `-rightChildIdx` (< 0 internal) |
| **`uTriTex`** | 6 texels / tri | `+0` | `v0.x` | `v0.y` | `v0.z` | `materialId` |
| **`uTriTex`** | 6 texels / tri | `+1` | `edge1.x` | `edge1.y` | `edge1.z` | `0` |
| **`uTriTex`** | 6 texels / tri | `+2` | `edge2.x` | `edge2.y` | `edge2.z` | `0` |
| **`uTriTex`** | 6 texels / tri | `+3 .. +5` | `n0..n2.x` | `n0..n2.y` | `n0..n2.z` | `0` |

---

## Built-In Scenes

1. **Cornell Glass & Gold:** Classic Cornell box containing a rotated rough gold monolith, a high-subdivision smooth dielectric glass sphere, a chrome sphere, and a faceted warm emissive icosahedron.
2. **Caustic Lens & Prism:** Oversized central refractive glass orb flanked by gold and silver spheres over a floor pedestal to highlight focused light transmission.
3. **Faceted Metal Studio:** Flat-shaded gold icosphere paired with smooth dielectric glass, mirror chrome geometry, and a reflective plinth.

---

## Controls & Interactive Parameters

| Input / Control | Action |
| :--- | :--- |
| **Left-Drag** | Orbit camera (yaw / pitch) |
| **Right-Drag** | Pan camera target |
| **Scroll Wheel** | Zoom in / out |
| **`W` / `S` / `A` / `D`** | Dolly zoom and horizontal orbit |
| **Glass IOR (`1.05` - `2.40`)** | Adjust refractive index of dielectric geometry |
| **Metal Roughness (`0.01` - `0.65`)** | Control GGX microfacet spread on gold and chrome |
| **Max Bounces (`2` - `10`)** | Set maximum ray recursion depth |
| **Exposure (`0.40` - `2.60`)** | Live HDR exposure adjustment (preserves accumulated samples) |
| **Resolution Scale (`0.35x` - `1.00x`)** | Dynamically resize internal path-tracing render target |
| **Save PNG Snapshot** | Downloads the current render as `lumina_pt_<spp>spp.png` |

---

## Quick Start

### Run Locally
No build tools, bundlers, or package installs are required:

```bash
git clone [https://github.com/chiragpandey14112006-gif/](https://github.com/chiragpandey14112006-gif/)<your-repo-name>.git
cd <your-repo-name>
```

Open `pathtracer.html` directly in any WebGL2-capable browser (Chrome, Edge, Firefox, or Safari).

### Host on GitHub Pages
1. Rename `pathtracer.html` to `index.html` (or keep it as `pathtracer.html` and append `/pathtracer.html` to your Pages URL).
2. Go to **Settings > Pages** in your GitHub repository.
3. Under **Build and deployment**, select **Deploy from a branch**, pick `main` (`/root`), and save.

---

## Roadmap for Next Iterations

* **Surface Area Heuristic (SAH) BVH:** Replace median splitting with binned SAH to accelerate ray traversal on denser meshes.
* **Custom `.OBJ` Drag-and-Drop Loader:** Parse arbitrary user meshes on the client and rebuild the flat BVH on the fly.
* **Multiple Importance Sampling (MIS):** Combine BSDF and area-light PDFs with a balance heuristic to reduce variance on glossy highlights.
* **Thin-Lens Camera Model:** Add aperture and focal-distance sliders for physically accurate depth of field.
