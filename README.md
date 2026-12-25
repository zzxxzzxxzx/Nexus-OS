# NEXUS OS — Spatial Liquid Glass Super-App (v5.5)

> เปิดใช้งานได้ทันทีด้วยไฟล์เดียว (`nexus_os_spatial_liquid_glass_super_app.html`) ผ่านการดับเบิลคลิก (`file://`) ไม่ต้องติดตั้ง Server หรือ Node.js ทำงานออฟไลน์ 100% รองรับ PWA Manifest และข้อมูลเดิมทั้งหมดโดยอัตโนมัติ

## วิธีใช้งานทันที (Standalone Single-File)
1. ดับเบิลคลิกเปิดไฟล์ `nexus_os_spatial_liquid_glass_super_app.html` บนเบราว์เซอร์ใดก็ได้ (Chrome, Edge, Safari, Firefox)
2. ใช้งานได้ทันทีโดยไม่ต้องรันเซิร์ฟเวอร์ ข้อมูลบันทึกอัตโนมัติใน `localStorage` + ประวัติ Snapshot และไฟล์รูปขนาดใหญ่ใน `IndexedDB`

## สถาปัตยกรรมและฟีเจอร์เด่นใน v5.5
- **Unified Source of Truth & CSS `@layer` Cascade**:
  - รวมฟีเจอร์ v5.5 และ v5.1 ทั้งหมดกลับเข้าสู่ `src/` อย่างสมบูรณ์ (19 ไฟล์ CSS, 80 ไฟล์ JS, 2 Embedded HTML Apps)
  - จัดระเบียบ CSS ด้วย `@layer tokens, base, layout, components, features, theme, overhaul;` พร้อมลด `!important` ลงกว่า 97% (เหลือเฉพาะ accessibility, `[hidden]`, `:focus-visible`, `prefers-reduced-motion`, `prefers-reduced-transparency`)
  - เชื่อมค่าความโปร่งแสงกระจก (`--nexus-surface-alpha`, `--nexus-specular-alpha`) กับสไลเดอร์ Control Center ครบทุกพื้นผิว
- **Modular Floating Window Apps (`src/features/window-apps/`)**:
  - แยกจากไฟล์ monolith เดิมเป็นโมดูลย่อย: `devSwiss.js`, `miniSheet.js`, `snippetVault.js`, `fileViewer.js`, `multiTimer.js`, `googleWorkspace.js`
  - ย้ายเครื่องมือจาก `src/apps/studio/` ที่ยังไม่ซ้ำเข้าเป็น Floating Apps ใน Launchpad (`studioTools.js`: **Contrast Studio**, **Unit & Base Converter**, **Liquid Glass CSS Studio**, **Visual Moodboard** ที่เก็บรูปลง IndexedDB)
- **AI Copilot (`ai_copilot` / `/ai`)**:
  - รองรับ 3 โหมด: **Offline Smart Mode** (ค่าเริ่มต้น ออฟไลน์ 100%), **Gemini API (BYOK)**, และ **Local Ollama**
  - ส่งผลลัพธ์เข้า **To-Do**, **Kanban**, **Flashcards**, **Time-Block**, หรือ **Notes** ได้ในคลิกเดียว
- **Encrypted GitHub Gist Sync + Conflict Merge**:
  - เข้ารหัส AES-GCM-256 ก่อนส่งขึ้น Private GitHub Gist พร้อมปุ่ม **ตรวจความต่าง (Diff)** และเลือก **Pull & Merge** (ผสานรายการไม่ทับข้อมูลใหม่) หรือ **เขียนทับ**
- **Local Music Player, Spatial Widgets & 3D Flashcards SM-2**:
  - เครื่องเล่นเพลงออฟไลน์พร้อม Visualizer (รวม WebGL 3D), Mini Lyrics Pill, A-B Loop และ StandBy Mode (`Alt+S`)
  - วิดเจ็ตสเปเชียล (`Alt+X`), Modular Home Widgets เสริม (**งบประมาณ**, **กำหนดการถัดไป**, **Local Music**) พร้อมปุ่มจัดลำดับใน Customizer
- **Global Search & Extended `[[...]]` Knowledge Links**:
  - Command Palette (`Ctrl+K`) ค้นหาข้าม Notes (สูงสุด 4,000 ตัวอักษร/แท็บ), Snippet Vault, Flashcards, To-Do, Kanban และ Journals
  - ลิงก์ `[[...]]` ใน Notes กระโดดข้ามไปยังแท็บโน้ต, Kanban, To-Do หรือ Snippet Vault ได้ทันที
- **Complete Backup / Restore & IndexedDB Media Blobs**:
  - สำรอง/กู้คืนครอบคลุม `customizer`, `workspaceLayouts`, `spatialWidgets`, Floating App data และ `localMusic` playlists
  - ย้ายภาพ Custom Wallpaper และ Moodboard ไปเก็บใน `IndexedDB` เพื่อลดการใช้พื้นที่ `localStorage`

## คำสั่ง Build & Test (ต้องมี Node.js)
```bash
node scripts/build.mjs                  # คอมไพล์ src/ -> nexus_os_spatial_liquid_glass_super_app.html
node scripts/build.mjs --minify         # คอมไพล์แบบลดขนาดไฟล์ (Zero-Dependency Minifier)
node scripts/build.mjs --check          # ตรวจสอบ CSS/JS/Standalone โดยไม่เขียนทับไฟล์
node scripts/build.mjs --verify-sync    # ตรวจสอบว่าไฟล์ HTML บนดิสก์ตรงกับ src/ 100%
node scripts/build.mjs --watch          # เฝ้าดูการเปลี่ยนแปลงใน src/ และคอมไพล์อัตโนมัติ
node scripts/test.mjs                   # รัน Unit Tests + Build/Sync/Minify Check + Headless Browser E2E Test
```
