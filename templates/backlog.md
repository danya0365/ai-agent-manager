# Template: Backlog (อุมัร / manager)

> แหล่งความจริงเดียวของ **โครงสร้าง backlog** — `backlog.json` และ `plan.md` ต้องตรงกับที่นี่
> หลักคิด: 1 module (จาก data.json) → 1 epic · 1 useCase → 1+ story · ทุก story ตามรอยกลับได้

---

## 1. วิธีแตกงาน (presales → backlog)

```
data.json.modules[]   → epics[]      (epic key = module code เช่น M-03)
data.json.useCases[]  → stories[]    (1 use case อาจได้หลาย story)
data.json.actors[]    → "As a <actor>..." + matrix สิทธิ์
data.json.scope.out[] → non-goals (กันงานบาน)
data.json.nonFunctional[] → Definition of Done ระดับโปรเจกต์ (ผูกทุก story)
```

**ขนาด story ที่ดี:** dev หยิบทำเสร็จได้ใน ~1–5 วัน · มี acceptance criteria ชัด · ไม่พึ่ง story อื่น
เกินจำเป็น · ถ้าใหญ่กว่านั้นให้แตกย่อย

**budgetGuard:** ผลรวม `estMdLow/High` ของทุก story ต้องไม่หลุดกรอบ `budgetGuard` ใน handoff.json
(= man-day ที่เคาะดีญะฮ์ขายไป) ถ้าหลุด → บอกพี่ + อธิบายเหตุผลใน plan.md

---

## 2. Schema: `backlog.json`

```json
{
  "schemaVersion": "1.0",
  "kind": "backlog",
  "quotationId": "<uuid เดียวกับ data.json>",
  "projectName": "<ชื่อโปรเจกต์>",
  "preparedBy": "อุมัร (Project Manager)",
  "buildScope": "<เช่น phase1 / all — copy จาก handoff.buildScope>",
  "workspace": "",                         // ใส่ path workspaces/<product> เมื่อ dev เริ่ม (slice 2)
  "budgetGuard": { "manDayLow": 0, "manDayHigh": 0 },   // copy จาก handoff เพื่อเช็กในตัว
  "definitionOfDone": [
    "<NFR ที่ผูกทุก story เช่น Multi-tenant ปลอดภัย, ผ่าน QA, มีเทสต์>"
  ],
  "sprints": [
    { "id": "S1", "goal": "<sprint goal สั้น ๆ>", "storyIds": ["S-B-01", "S-B-02"] }
  ],
  "epics": [
    {
      "id": "E-B",
      "fromGroup": "B",
      "fromModules": ["M-03", "M-04"],
      "title": "<ชื่อ epic>",
      "priority": "P0",
      "stories": [
        {
          "id": "S-B-01",
          "fromModule": "M-03",
          "fromUseCase": "<title ของ use case ที่มา>",
          "title": "<ชื่อ story>",
          "asA": "<actor>",
          "iWant": "<สิ่งที่อยากได้>",
          "soThat": "<คุณค่า/เหตุผล>",
          "acceptanceCriteria": [
            "Given <บริบท>, When <การกระทำ>, Then <ผลที่คาด>"
          ],
          "dependsOn": [],
          "nfApplies": ["<NFR ที่เกี่ยวเช่น กันใช้ซ้ำ, Multi-tenant>"],
          "techNotes": "<stack/วิธีที่ commit ถ้ามี>",
          "priority": "P0",
          "estMdLow": 0,
          "estMdHigh": 0,
          "sprint": "S1",
          "status": "todo",
          "reworkCount": 0,
          "qaFindings": []
        }
      ]
    }
  ],
  "carriedRisks": ["<risk จาก data.json ที่กระทบ build>"],
  "openQuestionsBlocking": ["<openQuestion ที่ต้องเคลียร์ก่อนเริ่ม story ไหน>"]
}
```

### ฟิลด์สำคัญ (อย่าลืม)
- **trace กลับ:** `fromModule` / `fromUseCase` / `fromGroup` — ทุก story ต้องชี้กลับใบเสนอได้
- **เกณฑ์ผ่าน:** `acceptanceCriteria[]` แบบ Given/When/Then — ต้องมีก่อน dev เริ่มเขียน
- **board:** `status` ∈ `todo | in-dev | in-qa | passed | escalated | blocked`
- **วงจรแก้บั๊ก:** `reworkCount` (0–3), `qaFindings[]` (append-only)

---

## 3. Story status — ค่าและความหมาย (Scrum board)

| status | ความหมาย | ใครเซ็ต |
|---|---|---|
| `todo` | อยู่ใน sprint แล้ว รอ dev หยิบ | manager |
| `in-dev` | dev กำลังทำ | dev |
| `in-qa` | dev ส่งงาน → qa กำลังเทส | dev (ตอนส่ง) |
| `passed` | qa ผ่าน | qa |
| `escalated` | ตีกลับครบ 3 ครั้ง → รอพี่ตัดสิน | (auto จากกฎ 3-strike) |
| `blocked` | ติด dependency / openQuestion ยังไม่เคลียร์ | manager/dev |

---

## 4. ⛔ กฎ 3-strike (เพดานการ rework)

```
in-dev → in-qa ──pass──→ passed
   ↑         │
   └──fail───┘  qa เจอบั๊ก: append qaFindings[], status→in-dev, reworkCount++
   reworkCount ≥ 3 → status: escalated (หยุด loop) → รอพี่ตัดสิน
```

**บันทึก qaFindings[] ทุกครั้งที่ตีกลับ:**
```json
{ "round": 1, "by": "qa", "finding": "<บั๊กที่เจอ>", "at": "<ISO8601>" }
```

- ครบ 3 รอบ AI **ห้ามแก้ต่อ** → `escalated` → เข้า "รายการรอพี่ดู"
- พี่เลือก: แก้เอง / สั่งทำต่อ (reset เคาน์เตอร์โดยเจตนา) / ตัด scope / เลื่อน sprint
- เหตุผล: กันวนแก้บั๊กตัวเดียวไม่จบจนเสีย sprint (เสียเวลา/เปลืองงบ)

---

## 5. `plan.md` (human-readable — ให้พี่อ่านง่าย)
ควรมี: sprint goal · ตาราง epic/story + priority + est · ลำดับการทำ (dependency) ·
**ผลรวม est เทียบ budgetGuard** (โชว์ตัวเลข) · ความเสี่ยง + สิ่งที่ต้องเคลียร์ก่อนเริ่ม ·
non-goals (จาก scope.out) — เขียนให้พี่กวาดตาเข้าใจภาพรวมได้ใน 1 หน้า
