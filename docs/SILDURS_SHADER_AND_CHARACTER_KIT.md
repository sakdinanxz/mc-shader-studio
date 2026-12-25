# Sildur's Vibrant WebGL2 Shader & Mascot Character Kit

Locked production identity developed and verified across our horizontal and vertical Minecraft Shader productions.

---

## 1. Sildur's Vibrant Shaders v2.03 Extreme-VL (WebGL2 Port)

Ported faithfully from the official Modrinth shaderpack (`sildurs_v203_extreme_vl.zip`):

- **Sky & Volumetric Clouds (`deferred.vsh` / `deferred.fsh`):** Physically-inspired Rayleigh + Mie atmospheric scattering with warm sunlit horizon glow and soft layered 3D volumetric voxel clouds.
- **Shader Water (`gbuffers_water.fsh`):** 3-layer fine animated ripple normals, sunlit specular sparkle, Fresnel sky reflection, and underwater caustics.
- **2-Pass HDR Post-Processing (`composite.fsh` + `final.fsh`):**
  - Renders full 3D scene into a `HalfFloatType` `WebGLRenderTarget`
  - **7-tap Gaussian Bloom** + **Radial Sun Godrays** projected dynamically from world sun coordinates to screen UV
  - **Uncharted 2 Filmic Tonemapping** (`A=0.28`, `B=0.29`, `C=0.10`, `D=0.20`, `E=0.02`, `F=0.35`)
  - Balanced exposure so grass stays natural emerald (never neon yellow), charcoal streetwear folds never crush to solid black, and shadows remain crisp.

---

## 2. Locked Channel Mascot (`streetwear_king`)

- **Head & Hair:** Warm peach pixel skin (`#FBC696`), expressive vertical dark-brown pixel eyes with live expression swaps (`normal`, `happy`, `grin`, `shock`, `panic`, `blink`), fluffy 3D tousled jet-black wolf-cut/mullet hair tufts at bangs and nape.
- **3D Studio Headphones:** Sculpted matte-black over-ear studio headphones with metallic slider accents resting cleanly over the head.
- **Outfit:** Lifted matte-charcoal oversized crewneck sweatshirt with readable pixel folds, baggy cargo pants with pocket detail, and black-and-white Panda streetwear sneakers.
- **Articulated Minecon 2015 Iron Golem Cape (`iron_golem`):** 10×16 pixel grid with mossy cracked iron face, physics-synced swing angle (`capePivot`) responding to idle, sprint, panic, and blast knockback.

---

## 3. Reusable 3D Hat Stock (`HAT_LIST`)

Physically mounted above the head/headphones (`hatSlot`):

1. **`christmas_hat`:** Sculpted 3D voxel Santa hat with fluffy white faux-fur brim, holly leaf + red berries, stepped tapered crimson tiers, and a hinged bouncy white pom-pom that sways with movement speed.
2. **`royal_crown`:** Real volumetric 3D gold crown with crimson velvet interior, 8 gold spikes, and emissive ruby/emerald/sapphire gems.

---

## 4. Typography & Ironclad Production Rules

- **JUNGLE SMP 3D Chiseled Block Typography:** `LINESeedSansTH` Heavy + `MonaDisplay` Black with vertical sunlit gradient, specular top bevel rim, deep 3D block extrusion, and dark espresso contour.
- **Subtitles:** Strictly **1–3 Thai words max**, positioned at YouTube Shorts safe zone `y = 1320` (with Top-Safe Minecraft Hotbar + Hearts + Hunger at `y = 158..265`).
- **Vanilla Physics Rule:** Visual actions must obey real Vanilla Minecraft mechanics (tool tiers, crafting recipes, blast damage, eating to restore hunger/health) — never lecture rules out loud; show pure comedic storytelling.
- **Mandatory Pre-Production Approval Gate:** Always deliver a **9-panel visual storyboard (`storyboard_9panel.jpg`)** + **3 vertical covers** + **1 caption** for review BEFORE rendering the final 60fps MP4.
