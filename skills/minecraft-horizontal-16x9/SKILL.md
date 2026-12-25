---
name: minecraft-horizontal-16x9
description: End-to-end 16:9 Widescreen (1920x1080, 60fps) Minecraft Shader Animation workflow modeled on final_1225_sildurs_v2.mp4 (Chicken Chase) — reference frame analysis, mandatory storyboard.md, Sildur's Vibrant v2.03 Extreme-VL WebGL2 port, clean short-hair Streetwear Mascot + 3D Headphones + Hat Stock + Iron Golem Cape, 3000+ InstancedMesh Mob Swarms, FPV ViewModel, JUNGLE SMP 3D Typography, and 6-point visual pre-render QA before HyperFrames 60fps MP4 rendering.
---

# Minecraft Horizontal 16:9 Shader Video Skill (Chicken Chase Reference Engine)

Use this skill whenever the user wants a **16:9 Widescreen (`1920×1080`, `60fps`)** Minecraft Shader storytelling video replicating the visual craft, camera grammar, crowd scale, and Sildur's Vibrant v2.03 Extreme-VL look of `minecraft-shader-1225` (`final_1225_sildurs_v2.mp4`).

## 1. Mandatory Non-Skippable Steps
1. **Analyze Reference (if provided):**
   - Run `ffprobe` for exact `duration`, `fps`, `resolution`.
   - Extract frames every `0.5s` (`ffmpeg -vf "fps=2,scale=640:-1"`) into `ref/` and transcribe audio with local Whisper (`--model small`).
2. **Write `storyboard.md` BEFORE Writing Any Code:**
   - Map every shot: `start-end`, camera rig move (Dolly / Orbit / Close-Up / FPV / Top-Down Map), character & mob choreography, exact transition, and 1–3 word spoken Thai subtitles.
3. **Clone & Adapt the Locked 16:9 Engine (`/Users/dovyqwe/minecraft-shader-1225/`):**
   - **Shader (`src/shader/mcShaders.js`):** 2-Pass HDR `HalfFloatType` `WebGLRenderTarget` porting Sildur's Vibrant v2.03 Extreme-VL (`deferred` sky/volumetric clouds, `gbuffers_water` 3-layer fine ripples, `composite` 7-tap Gaussian bloom + radial godrays, `final` `Uncharted2Tonemap` balanced so dark clothes never crush and grass stays natural emerald).
   - **Hero (`src/actors/mcActors.js`):** `streetwear_king` with **clean short masculine black haircut (NO long side hair locks!)**, 3D studio headphones with metallic titanium accents, warm peach palms (`palmBottomMat = 0xfbc696`), `iron_golem` Minecon 2015 Cape, and swappable 3D Hat Stock (`christmas_hat` / `royal_crown`).
   - **Massive Mob Swarms (`InstancedMesh`):** Deterministic (`mulberry32`) multi-part instanced rigs supporting 3,000+ animated mobs at 60fps (overflowing swarms, chase waves, and giant mob pyramids with cleared terrain radii so no trees poke through).
   - **FPV ViewModel:** Camera-attached 3D arm/tool/weapon rig for first-person action beats.
   - **Typography (`src/overlay/hudOverlay.js`):** JUNGLE SMP 3D Chiseled Block (`LINESeedSansTH` Heavy + `MonaDisplay` Black) — strictly **1–3 Thai words max** per beat, plus mission chapter headers (`#1`, `#2`, `#3`) and bottom progress icon bar.
4. **Mandatory 6-Point Visual QA Gate Before Full Render:**
   - Run `npx hyperframes check <dir> --json` (must pass with `0 errors`).
   - Capture keyframe snapshots (`npx hyperframes snapshot <dir> --at ... --json`) and visually verify:
     1. Balanced Sildur's color — readable dark clothes, natural emerald grass, non-crushed shadows.
     2. Warm natural peach face & palms (never dark muddy palms on shrug).
     3. Clean headroom above 3D hat tip on every close-up / tabletop shot.
     4. Fine-scale realistic water ripples in top-down / wide river shots.
     5. Zero geometry clipping (no trees poking through mob pyramids or structures).
     6. Crisp 1–3 word subtitles with zero HUD overlap.
5. **Final 60fps Render & MP4 Verification:**
   - Render via `npx hyperframes render <dir> -o outputs/<name>.mp4` (`1920×1080`, `60fps`, `CRF 16`, hardware GPU).
   - Verify with `ffprobe` and inspect a 6-frame contact strip extracted directly from the encoded MP4.
