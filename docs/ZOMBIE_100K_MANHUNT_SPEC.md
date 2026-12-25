# 100,000 Zombie Manhunt — Widescreen 16:9 Production Spec

- **Format:** Widescreen `16:9` (`1920×1080`, `60fps`, `48.0s`)
- **Style:** Grox-Style High-Energy Minecraft 3D Survival Comedy
- **Engine:** Three.js + HyperFrames + GSAP + Authentic Mojang 16×16 Textures & Mob SFX

---

## Visual & UI Architecture

1. **Swappable 64×64 Skin Pipeline:** Loads any standard Minecraft skin (`assets/player_skin.png`) directly onto articulated 3D voxel geometry.
2. **Authentic 16:9 Minecraft HUD:**
   - Center crosshair (`32×32` crisp pixel cross)
   - Bottom 9-slot hotbar (`730×82`) with Hearts & Hunger drumsticks above
   - Top-right Nausea status effect badge + Grox-style Pop-Zoom overlay
3. **Signature Comedy Overlays:**
   - **Split-Screen VS Intro Card (`05.2–08.0s`):** Diagonal split clash comparing the player vs. 100,000 Zombies
   - **Full-Screen Minecraft Chest UI Zoom:** Classic gray stone beveled 27-slot chest highlighting key survival items (Milk Bucket, Wooden Sword)
   - **Mob Dialogue Subtitles:** Bold `Kanit Black` subtitles positioned cleanly above the hotbar strictly when zombies speak
   - **Classic Red Death Screen:** Authentic translucent crimson overlay with `You Died!` typography and stone Respawn button
4. **Audio Design:**
   - `bgm_grox_drops.wav` (`48.0s` energetic drop-driven soundtrack)
   - Real Mojang SFX: `zombie_say1/2/3`, `zombie_hurt`, `zombie_death`, `door_open/close/break`, `chest_open`, `drink`, `burp`, `punch1/2`, `vine_boom`, `explode`, `classic_hurt`, `levelup`
