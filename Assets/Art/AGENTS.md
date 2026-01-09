# AGENTS.md — Assets/Art — Content Pipeline Rules (WMA)

This file applies to all art content under `Assets/Art/` (models, textures, materials, VFX).

Goal: **fast iteration + stable performance** in large horde scenes.

---

## 1) Non‑negotiables

- Prefer **simple, readable silhouettes** (cel‑shaded / Borderlands‑like).
- Keep draw calls low:
  - reuse materials
  - prefer atlas/shared palettes when practical
- Author LODs for anything that can appear in quantity.
- Never ship assets without license attribution (see `13_Licenses_Attribution.md`).

---

## 2) Import settings (defaults)

### Models (FBX/GLB)
- Scale: 1 unit = 1 meter
- Normals: Import (or calculate consistently per asset category)
- Read/Write: OFF unless required (skinning or runtime mesh ops)
- Optimize Mesh: ON (unless it breaks something)
- Rig: only if needed (avoid bones for static props)

### Textures
- Compression: enabled (platform-appropriate)
- Mipmaps: ON for world textures (OFF for UI unless needed)
- sRGB: ON for albedo, OFF for masks/data maps
- Avoid huge textures by default; justify >2k maps.

### Materials / Shaders (URP)
- Prefer URP Lit / SimpleLit with toon ramp where available.
- Avoid custom shader variants explosion:
  - keep keywords minimal
  - reuse the same shader graphs/material templates

---

## 3) Budgets (guidelines, measure + adjust)

### Enemies
- LOD0: ~1k–6k tris (depends on how many can be on screen)
- LOD1: ~50% of LOD0
- LOD2: ~15–25% of LOD0
- One material per enemy whenever possible.

### Props
- Small props: as low as possible, prioritize instancing.
- Large landmarks: LODs mandatory.

### VFX
- Overdraw is expensive; keep transparent quads tight.
- Cap emission rates; prefer fewer particles with clearer shapes.
- Pool particle systems; no Instantiate/Destroy spam.

---

## 4) Naming conventions (required)

- `MAT_*` materials
- `TEX_*` textures
- `VFX_*` effects prefabs
- `SFX_*` audio clips
- `LOD0/LOD1/LOD2` child naming inside prefabs

---

## 5) Colliders

- Prefer primitive colliders (box/capsule/sphere).
- Mesh colliders only if:
  - static environment
  - marked non-convex when appropriate
  - validated for performance

---

## 6) QA checklist before commit

- No missing materials / pink shaders.
- No broken scale (compare to 1m reference cube).
- No Read/Write enabled unless required.
- LODs present where needed.
- License entry added (asset source, license type, attribution text).

See: `Docs/AI/CONTENT_PIPELINE.md`.

