# DEBT OS v2 — Personal AI Debt Copilot & Open Data

ศูนย์บัญชาการปลดหนี้และวางแผนกู้ซื้อรถส่วนบุคคล (Personal Finance Web App) ออกแบบสไตล์ Quiet Luxury พร้อม **2 โหมด (Linen Beige สว่าง / Obsidian Gold มืด)** และสถาปัตยกรรม Local-First ปลอดภัยตามมาตรฐาน PDPA

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/Hachinana5758/debt-os-v2)

## ฟีเจอร์หลัก
- **นำเข้าข้อมูลใบแจ้งยอดจริง (Zero-Friction Onboarding):**
  - อัปโหลดไฟล์จริงได้ทั้ง **PDF** (รองรับ **PDF ติดรหัสผ่าน** ถอดรหัสในเครื่องด้วย PDF.js ไม่ส่งรหัสขึ้นเซิร์ฟเวอร์), **รูปภาพใบแจ้งยอด** (อ่านข้อความในเครื่องด้วย Tesseract.js), **CSV / TXT / JSON** หรือวางข้อความจริงจาก SMS / อีเมลธนาคาร
  - สร้างใบแจ้งยอดสรุป (Live Statement CSV / พิมพ์เป็น PDF) จากข้อมูลจริงในพอร์ตของคุณ
  - สถาปัตยกรรมรองรับนโยบาย **"Your Data" (Open Banking ธปท.)** พร้อมหน้าคำยินยอม PDPA / NDID และเพิกถอนสิทธิ์ได้ทุกเมื่อ
- **AI Debt Rescue Copilot (`โค้ช AI`):**
  - วิเคราะห์พอร์ตหนี้สดๆ และ **สั่งการปรับแผนในคลิกเดียว** (Avalanche + โปะเพิ่ม, คัดหนี้ดอกเบี้ย ≥20% เข้าแผนรวมหนี้เกณฑ์ ธปท. 5 เท่า, ตั้งเป้ายอดหนี้ปลดล็อก DSR ซื้อรถ, เปิดสคริปต์เจรจา Retention, จำลองโปะโบนัส)
- **สูตรคำนวณธนาคารไทยครบชุด:**
  - Bank DSR (บัตรเครดิต 10% / บัตรกดเงินสด 5% / เพดาน 60%), ไฟแนนซ์รถดอกเบี้ยคงที่ (Flat Rate + VAT 7% รถมือสอง), Avalanche vs Snowball vs จ่ายขั้นต่ำ, เปรียบเทียบสินเชื่อรวมหนี้ 6 ธนาคาร
- **คู่มือ & ติดตามสถานะเครดิตบูโร (NCB ครบทั้ง 14 รหัส `10`–`44`):**
  - ติดตามสถานะบูโรรายบัญชี พร้อมคำแนะนำเชิงลึก ผลต่อการกู้ และสคริปต์โทรเจรจาธนาคาร

## โครงสร้างไฟล์
- `index.html` — แอพหลักแบบ Zero-Build Static Web App (รองรับ Tailwind CDN, Google Fonts, PDF.js, Tesseract.js)
- `favicon.svg` — ไอคอนเว็บแอพ
- `vercel.json` — ตั้งค่า Static Hosting & Security Headers สำหรับ Vercel

## การ Deploy ขึ้น Vercel
1. กดปุ่ม **Deploy with Vercel** ด้านบน หรือ Import Repo `Hachinana5758/debt-os-v2` บน [Vercel](https://vercel.com/new)
2. ไม่ต้องตั้ง Build Command (Static HTML พร้อมรันทันที) แล้วกด **Deploy**
