# คู่มือวิธีทำคลิปแนวนอน 16:9 — Minecraft Shader (Sildur's Vibrant v2.03 · ตอนไก่ไล่)

คู่มือฉบับสมบูรณ์สำหรับเรียกใช้งานซ้ำได้ทันที เพื่อสร้างคลิปวิดีโอ **แนวนอน 16:9 (`1920×1080`, `60fps`)** สไตล์ Minecraft Shader ระดับเดียวกับ `final_1225_sildurs_v2.mp4` (84.2 วินาที) โดยคุมจังหวะกล้อง Transition แสงเงา Sildur's Vibrant และระบบฝูงสัตว์ InstancedMesh เป๊ะทุกเฟรม

---

## คำสั่งพร้อม Copy ไปสั่ง AI Agent ทันที (Quick Trigger Prompt)

```text
ใช้สกิล minecraft-horizontal-16x9 สร้างคลิป Minecraft Shader แนวนอน 16:9 (1920x1080, 60fps)
- อ้างอิงจังหวะกล้อง/Transition จาก: <พาธไฟล์วิดีโอต้นฉบับ หรือ บรีฟเรื่องใหม่>
- หัวข้อเรื่อง: "<ใส่หัวข้อคลิป>"
- ตัวละคร: สกิน streetwear_king (ผมสั้นผู้ชาย) + หูฟัง 3D + หมวก <christmas_hat หรือ royal_crown> + ผ้าคลุม iron_golem
- แสงเงา: Sildur's Vibrant v2.03 Extreme-VL WebGL2 Port
- ฟอนต์: JUNGLE SMP 3D (LINESeedSansTH + MonaDisplay) ซับพูดไม่เกิน 1-3 คำต่อจังหวะ
- กฎเหล็ก: แตกเฟรมและเขียน storyboard.md ก่อนเขียนโค้ด และส่งภาพเช็กเฟรม (Snapshot) ตรวจแสง/บาลานซ์สี/เฟรมมิ่งก่อนเรนเดอร์ MP4 จริงเสมอ
```

---

## ขั้นตอนการทำงาน 7 ขั้น (Production Pipeline)

### ขั้นที่ 1 — วิเคราะห์คลิปต้นฉบับ (ห้ามข้ามเด็ดขาด!)
ดึงค่า `duration`, `fps`, `resolution` และแตกเฟรมทุก `0.5 วินาที` เพื่อถอดมุมกล้องและจุดตัด Transition ให้ตรง 100%:

```bash
ffprobe -v error -show_entries format=duration -show_entries stream=width,height,r_frame_rate <ref.mp4>
mkdir -p ref/
ffmpeg -y -i <ref.mp4> -vf "fps=2,scale=640:-1" ref/frame_%04d.jpg
# ถอดเสียงพูดเพื่อซิงก์ซับและจังหวะภาพ
ffmpeg -y -i <ref.mp4> -vn -ac 1 -ar 16000 assets/audio/ref_16k.wav
whisper assets/audio/ref_16k.wav --model small --language th --output_format json --output_dir assets/audio/
```

### ขั้นที่ 2 — เขียน `storyboard.md` แยกทุกช็อตก่อนเขียนโค้ด
บันทึกตารางทุกช็อตให้ครบ: `เวลาเริ่ม-จบ`, `มุมกล้อง (Orbit / Dolly / FPV / Top-Down / Close-Up)`, `Action ของตัวละครและม็อบ`, `Transition (Hard Cut / Whip Pan / Flash / Map Zoom)`, และ `ข้อความซับ 1–3 คำ`

### ขั้นที่ 3 — โครงสร้างโปรเจกต์ 16:9 (`minecraft-shader-1225/`)
```text
minecraft-shader-1225/
├── index.html                  # Root HyperFrames 1920x1080 60fps + audio track + GSAP timeline
├── storyboard.md               # สตอรีบอร์ดละเอียดทุกช็อต
├── src/
│   ├── shader/mcShaders.js     # Sildur's Vibrant v2.03 Extreme-VL WebGL2 Port (Sky/Water/Bloom/Godrays/AgX-Uncharted2)
│   ├── engine/cameraRig.js     # ระบบเคลื่อนกล้องหลายสเตจ (Dolly / Orbit / FPV / Hand-held Shake)
│   ├── actors/mcActors.js      # สกิน streetwear_king (ผมสั้น) + หูฟัง 3D + สต๊อกหมวก + ผ้าคลุม 5 ลาย + ฝูงไก่ InstancedMesh + FPV ViewModel
│   ├── world/mcWorld.js        # โลก Minecraft Voxel (ทุ่งหญ้า, หมู่บ้าน, แม่น้ำคลื่นละเอียด, เนินเขาป่า, พีระมิดไก่, ประตูมิติ)
│   ├── overlay/hudOverlay.js   # ฟอนต์ 3D JUNGLE SMP, แถบโปรเกรสภารกิจ #1/#2/#3, ป้ายเวลา 07:00, แผนที่ 94 ก้อน
│   └── timeline.js             # ตารางซีน 0.00–84.20s ซิงก์เสียงเป๊ะทุกจังหวะ
└── assets/
    ├── vendor/                 # three.module.min.js + gsap.min.js
    ├── fonts/                  # LINESeedSansTH_Bd/He.ttf + MonaSansDisplay-Black.otf
    ├── tex/                    # Mojang 16x16 Nearest-Neighbor block textures
    ├── ui/                     # Mojang item/HUD icons
    ├── audio/                  # เสียงพากย์หลัก 48kHz stereo WAV
    └── sfx/                    # คลังเสียง Minecraft แท้ (ไก่, เดิน, ทุบ, ประตูมิติ, ยิง)
```

### ขั้นที่ 4 — สูตรพอร์ต Sildur's Vibrant v2.03 Extreme-VL (`mcShaders.js`)
เรนเดอร์ 2-Pass HDR ด้วย `THREE.WebGLRenderTarget(1920, 1080, { type: THREE.HalfFloatType })`:
- **ท้องฟ้า & เมฆ (`deferred`):** Rayleigh + Mie scattering + ก้อนเมฆ Voxel 3D นุ่มมีมิติ
- **ผิวน้ำ (`gbuffers_water`):** ริ้วคลื่นน้ำ 3 ชั้นละเอียด (fine-scale animated normal ripples — ไม่ใช่คลื่นดวงใหญ่!) + แสงสะท้อน Fresnel + Caustics ใต้น้ำ
- **Post-Processing (`composite` + `final`):** 7-Tap Gaussian Bloom + Radial Sun Godrays ตามตำแหน่งดวงอาทิตย์บนจอ + `Uncharted2Tonemap` (`A=0.28..F=0.35`)
- **กฎจูนสีสำคัญ (แก้ครบแล้วใน V2):**
  - ลิฟต์โทนเสื้อสเวตเตอร์/กางเกงคาร์โก้สีเทาเข้ม (`#2E303A` / `#3E414E`) เพื่อไม่ให้เงาจมดำมืดเป็นปื้น
  - กำหนดสีฝ่ามือด้านล่างแขน (`palmBottomMat = 0xfbc696`) เพื่อไม่ให้ฝ่ามือมืดเวลาชูมือ/ยักไหล่
  - คุมสีหญ้าให้เขียวมรกตสดธรรมชาติ ไม่ติดเหลืองนีออน และลดโทนฟ้าจัดในเงาไก่

### ขั้นที่ 5 — เทคนิคซีนไฮไลต์ของตอนไก่ไล่ (`mcWorld.js` + `mcActors.js`)
1. **ฝูงไก่ล้นจอ 3,000+ ตัว (`ChickenSwarm3D`):** ใช้ `THREE.InstancedMesh` แยกชิ้นส่วน (ตัว/หัว/จงอย/เหนียง/ปีก/ขา) อัปเดตเมทริกซ์ตามเวลา `t` แบบ Deterministic (`mulberry32` ห้ามใช้ `Math.random()`) — ลื่น 60fps แม้จะมีไก่เต็มจอในวินาทีที่ 26!
2. **ช็อต 07:00 เมื่อเช้า (`13.2s`):** จัดมุมกล้องเผื่อระยะเหนือยอดหมวกคริสต์มาสไม่ให้โดนตัด + วางจานไข่เจียวพิกเซล (ขอบกรอบ + ต้นหอม + ซอสพริก) บนโต๊ะคราฟต์ + ไก่แอบมองข้างกองฟาง
3. **ช็อต FPV เล็งยิง (`27.0s`):** Mount `FPVViewModel` เข้ากับ `world.camera` ตรงๆ พร้อมแอนิเมชันรีคอยล์และ Muzzle Flash ซิงก์จังหวะเสียง
4. **ช็อตไก่วิ่งไล่ (`32.0s` — `#2 สร้างที่หลบ`):** ตัวละครสปรินต์หนีผ้าคลุมสะบัด + ฝูงไก่วิ่งกรูไล่ตามเป็นคลื่น + แถบไอคอนความคืบหน้าด้านล่าง
5. **ช็อตแผนที่มุมสูง (`51.0s` — `94 ก้อน`):** กล้อง Top-Down เห็นแม่น้ำริ้วคลื่นละเอียด เส้นประระยะทาง และประตูมิติ Nether Portal
6. **ช็อตภูเขาไก่ (`63.5s` — `986,045 ตัว`):** เคลียร์รัศมีต้นไม้รอบฐานภูเขาไก่เพื่อไม่ให้ต้นไม้แทงทะลุฝูงไก่ + เติมเนินเขาและป่า Voxel ไกลรับขอบฟ้าเต็มเฟรม

### ขั้นที่ 6 — ตรวจภาพก่อนเรนเดอร์จริง (Pre-Render Visual Gate)
ก่อนเรนเดอร์เต็ม 5,052 เฟรม ต้องแตก Snapshot ช็อตสำคัญมาตรวจตาเปล่าก่อนเสมอ:

```bash
npx hyperframes check /Users/dovyqwe/minecraft-shader-1225 --json
npx hyperframes snapshot /Users/dovyqwe/minecraft-shader-1225 \
  --at 1.8,9.8,13.2,26.5,32.0,51.0,63.5,83.95 \
  -o /Users/dovyqwe/minecraft-shader-1225/review_sildurs_v2 --json
```

**Checklist 6 ข้อที่ต้องผ่าน 100%:**
- [ ] เสื้อผ้าสีเข้มเห็นลายและรอยพับชัดเจน ไม่จมดำ
- [ ] ผิวหน้าและฝ่ามือเป็นสีพีชธรรมชาติ ไม่มีหน้าจอมืด
- [ ] ยอดหมวก (ซานต้า/มงกุฎ) ไม่โดนขอบจอหรือข้อความทับ
- [ ] ริ้วคลื่นน้ำในช็อตมุมสูงละเอียดสมจริง ไม่เป็นลายจุด/ดวงใหญ่
- [ ] ไม่มีต้นไม้หรือบล็อกทะลุซ้อนกันในฉากภูเขา/ม็อบ
- [ ] ซับพูดไม่เกิน 1–3 คำต่อจังหวะ อ่านชัดด้วยฟอนต์ 3D JUNGLE SMP

### ขั้นที่ 7 — เรนเดอร์ MP4 60fps และตรวจยืนยันจากไฟล์จริง
```bash
npx hyperframes render /Users/dovyqwe/minecraft-shader-1225 \
  -o /Users/dovyqwe/minecraft-shader-1225/outputs/final_1225_sildurs_v2.mp4

# ตรวจสเปกและแตกเฟรมยืนยันจากไฟล์ MP4 ที่เข้ารหัสจริง
ffprobe -v error -show_entries format=duration,size -show_entries stream=codec_name,width,height,r_frame_rate \
  /Users/dovyqwe/minecraft-shader-1225/outputs/final_1225_sildurs_v2.mp4
```

---

## เวอร์ชันที่เรนเดอร์ผ่านและใช้งานจริง
- **Master File (เครื่อง):** `minecraft-shader-1225/outputs/final_1225_sildurs_v2.mp4` (`1920×1080`, `60fps`, `84.20s`, `455 MB`)
- **Web Streaming MP4 (บนเว็บนี้):** `videos/chicken_chase_shader_16x9.mp4` (`1920×1080`, `60fps`, Fast-Start)
- **ตารางสตอรีบอร์ดทุกช็อต:** ดูควบคู่ได้ที่ `docs/CHICKEN_CHASE_1225_STORYBOARD.md`
