# บล็อกเพลิน (Block Ploen) — โปรเจกต์ Android สำหรับ Honor X9b 5G

ชุดไฟล์นี้ปรับแต่งเกม **บล็อกเพลิน** ให้เล่นได้ดีที่สุดบน **Honor X9b 5G** (จอ AMOLED 6.78" 1200×2652, 120Hz, ขอบโค้ง 3D, MagicOS):
- **พื้นดำสนิท True AMOLED (`#000000`)** คมชัดและประหยัดแบตเตอรี่
- **120Hz Delta-Time Animation** + บังคับเลือก Refresh Rate สูงสุดของหน้าจอใน `MainActivity.kt`
- **เว้นขอบจอโค้งอัตโนมัติ (Curved-Edge Safe Padding)** ป้องกันนิ้วลั่นขอบจอ และรองรับรอยเจาะกล้องหน้า (`shortEdges`)
- **ระบบสั่น Native Haptics (`AndroidHaptics`)** แยกจังหวะหยิบ วาง ทำลายแถว คอมโบ และจบเกม (เปิด/ปิดได้ในแอป)
- **ออฟไลน์ 100%** ไม่มีลิงก์ภายนอก ไม่ต้องต่อเน็ตเล่น

## วิธีแปลงเป็นไฟล์ติดตั้ง `.apk`

### วิธีที่ 1: ให้ GitHub Actions สร้าง `.apk` ให้อัตโนมัติ (ไม่ต้องลง Android Studio)
1. แตกไฟล์ ZIP นี้แล้วอัปโหลดทั้งหมด (รวมโฟลเดอร์ `.github/`) ขึ้น Repository ใหม่บน GitHub
2. เข้าแท็บ **Actions** บน GitHub → เลือก **Build BlockPloen APK** → กด **Run workflow**
3. รอประมาณ 2–3 นาที แล้วดาวน์โหลดไฟล์ **`BlockPloen-HonorX9b-Debug-APK`** ไปติดตั้งใน Honor X9b 5G ได้ทันที

### วิธีที่ 2: เปิดด้วย Android Studio บนคอมพิวเตอร์
1. เปิดโปรแกรม **Android Studio** → เลือก **Open** → เลือกโฟลเดอร์ `android/`
2. รอ Gradle Sync เสร็จ แล้วไปที่เมนู **Build → Build Bundle(s) / APK(s) → Build APK(s)**
3. นำไฟล์ `app/build/outputs/apk/debug/app-debug.apk` ส่งเข้ามือถือแล้วกดติดตั้งได้เลย

### วิธีที่ 3: ติดตั้งแบบแอป PWA (เร็วที่สุด ไม่ต้อง Build APK)
- อัปโหลดโฟลเดอร์ `www/` ขึ้นโฮสติ้ง HTTPS ฟรี (เช่น GitHub Pages หรือ Netlify)
- เปิดลิงก์ด้วย Chrome บน Honor X9b 5G → กดเมนู `⋮` → เลือก **เพิ่มลงในหน้าจอหลัก / ติดตั้งแอป**
- เล่นเต็มจอและเล่นออฟไลน์ได้ทันทีด้วย Service Worker (`sw.js`)
