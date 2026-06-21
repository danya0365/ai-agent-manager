# แผนงาน (Backlog) — ระบบคูปอง Multi-tenant · เฟส 1

> จัดทำโดย: อุมัร (PM) · จากใบเสนอ `019ee3bd-2766-79e4-bd01-1832c6459eda` · buildScope: **phase1 (group B — Coupon Engine)**
> สถานะดีล: `planned` · ฉบับเครื่องอ่าน: [backlog.json](backlog.json)

## งบประมาณ (เทียบ budgetGuard)
| | man-day |
|---|---|
| งบที่ขายไป (group B dev) | **38 – 62** |
| ผลรวม estimate ของ backlog | **38 – 62** ✅ ไม่หลุดงบ |

13 stories · 4 epics (= 4 module: M-03/04/05/06) · 2 sprint

---

## Sprint 1 — ลูปคูปองส่วนลดครบวง (30–49 md · 10 stories)
**Goal:** สร้างคูปอง → ลูกค้ารับผ่าน QR (device session) → พนักงานใช้หน้าร้านได้จริง กันใช้ซ้ำ

| Story | Epic | จาก | Pri | est | depends |
|---|---|---|---|---|---|
| S-M05-01 ออก QR → device-bound session | QR/Session | M-05 | P0 | 4–6 | — |
| S-M05-02 ทะเบียนลูกค้า + consent PDPA | QR/Session | M-05 | P0 | 3–4 | M05-01 |
| S-M05-03 ลูกค้าดูคูปองตัวเอง | QR/Session | M-05 | P0 | 2–3 | M05-02, M03-01 |
| S-M05-04 เปลี่ยนเครื่อง: ค้น+ผูกใหม่+log | QR/Session | M-05 | P0 | 2–4 | M05-02 |
| S-M03-01 สร้างคูปองส่วนลด (%, บาท, 1แถม1) | Coupon | M-03 | P0 | 4–6 | — |
| S-M03-02 เงื่อนไข/หมดอายุ/ลิมิตต่อคน | Coupon | M-03 | P0 | 3–5 | M03-01 |
| S-M03-03 ดู/แก้/ปิดคูปอง | Coupon | M-03 | P1 | 3–5 | M03-01 |
| S-M03-04 บังคับ tenant isolation + validation | Coupon | M-03 | P0 | 2–4 | M03-01 |
| S-M06-01 สแกน/ยืนยันใช้คูปอง (server-side) | Redemption | M-06 | P0 | 3–5 | M03-02, M05-01 |
| S-M06-02 idempotent + signed token + log | Redemption | M-06 | P0 | 4–7 | M06-01 |

**ลำดับแนะนำ:** ฐานก่อน → `S-M05-01` (session) + `S-M03-01` (คูปอง) ทำขนานได้ → แล้วค่อย session อื่น ๆ + redemption (M-06 ต้องรอคูปอง+session)

## Sprint 2 — ของรางวัล + คลังสต็อก (8–13 md · 3 stories)
**Goal:** นิยามของรางวัล แลก ตัดสต็อก atomic ดูคงเหลือ

| Story | จาก | Pri | est | depends |
|---|---|---|---|---|
| S-M04-01 นิยามของรางวัล + สต็อก (CRUD) | M-04 | P1 | 3–4 | — |
| S-M04-02 แลก + ตัดสต็อก atomic + ประวัติ | M-04 | P1 | 4–6 | M04-01, M05-02 |
| S-M04-03 staff ดูของรางวัลคงเหลือ | M-04 | P2 | 1–3 | M04-01 |

---

## Definition of Done (ผูกทุก story)
- ทุก query บังคับ tenant scoping — ข้อมูลข้ามร้านไม่รั่ว + มีเทสต์ยืนยัน
- Redemption idempotent + signed token (กันปลอม QR / ใช้ซ้ำ)
- Token ผูกเครื่อง · ใช้ลื่นบนมือถือ · UI ภาษาไทย
- เก็บข้อมูลลูกค้าขั้นต่ำ + consent PDPA
- ทุก story ผ่าน QA (AC ครบ) ก่อนขึ้น `passed`

## ความเสี่ยงที่ยกมาจากใบเสนอ
- 🔴 **ข้อมูลข้ามร้านรั่ว** (สูง) → คุมด้วย S-M03-04 + DoD tenant scoping + เทสต์ cross-tenant
- 🔴 **ปลอม QR / ใช้คูปองซ้ำ** (สูง) → คุมด้วย S-M06-02
- 🟡 **ผูกลูกค้าผิดคนตอนเปลี่ยนเครื่อง** (กลาง) → คุมด้วย S-M05-04 (ยืนยันตัวตน + log)

## ⚠️ ต้องเคลียร์ก่อนเริ่ม (blocking)
1. **เฟส 1 สมมติว่ามี merchant auth + tenant context ขั้นต่ำจาก group A อยู่แล้ว** — แต่ group A
   (Platform & Tenant) ยังไม่อยู่ใน scope เฟส 1 · ต้องตัดสินก่อน `S-M03-01`: ทำ auth/tenant
   ขั้นต่ำในเฟส 1 หรือดึง group A บางส่วนเข้ามาก่อน?
2. **scale "กลาง" ยังไม่มีตัวเลข** — กระทบ concurrency ของ S-M04-02 / S-M06-02
3. **วาง consent PDPA หน้าร้านอย่างไร** — กระทบ S-M05-02

## Non-goals (จาก scope.out — ไม่ทำในงานนี้)
reconcile PromptPay อัตโนมัติ · ระบบสมาชิก/login เต็ม · ใช้คูปองออนไลน์/e-commerce ·
เชื่อม POS/ERP/CRM · เนื้อหา/รูปคูปอง · ค่า hosting/ธรรมเนียม/ดูแลหลังส่งมอบ
