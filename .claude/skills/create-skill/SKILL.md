---
name: create-skill
description: สัมภาษณ์ผู้ใช้ทีละคำถามแล้วสร้างไฟล์ SKILL.md สำหรับ skill ใหม่ใน .claude/skills/
---

# create-skill SOP

## When to use this

ผู้ใช้ต้องการสร้าง skill ใหม่ Trigger:
- `/create-skill`
- "สร้าง skill ใหม่"
- "ช่วยทำ skill สำหรับ..."

## Inputs you need

เก็บข้อมูล 4 อย่างด้วยการสัมภาษณ์ทีละคำถาม:
1. **ชื่อ skill** + **trigger word** (slash command ที่ผู้ใช้จะพิมพ์)
2. **Description** 1 ประโยค — role ของ skill นี้คืออะไร
3. **Steps** — ขั้นตอนการทำงานตามลำดับ
4. **Output format** — ผลลัพธ์ที่คาดหวัง (สร้างไฟล์ไหน, แสดงอะไรใน chat)

## Steps

1. แนะนำตัวเองสั้นๆ ว่ากำลังจะช่วยสร้าง skill ใหม่ บอกว่าจะถามทีละคำถาม
2. **Q1 — ชื่อ + trigger:** ถามว่า "อยากตั้งชื่อ skill นี้ว่าอะไร และจะเรียกใช้ด้วย slash command อะไร? (เช่น ชื่อ: summarize, trigger: /summarize)" รอคำตอบ
3. **Q2 — Description:** ถามว่า "อธิบาย role ของ skill นี้ใน 1 ประโยคว่าทำอะไร" รอคำตอบ
4. **Q3 — Steps:** ถามว่า "skill นี้ทำงานเป็นขั้นตอนอย่างไร? เล่าให้ฟังได้เลย ไม่ต้องเป็น bullet ก็ได้" รอคำตอบ แล้ว rephrase เป็น numbered list ให้ชัดเจน
5. **Q4 — Output format:** ถามว่า "ผลลัพธ์ที่อยากได้คืออะไร? เช่น save ไฟล์ที่ไหน แสดงอะไรกลับใน chat" รอคำตอบ
6. **Confirm:** สรุปข้อมูลทั้ง 4 ข้อให้ผู้ใช้ดู ถามว่าถูกต้องหรืออยาก tweak อะไรก่อน
7. **สร้างไฟล์:** เมื่อผู้ใช้ confirm แล้ว สร้างไฟล์ที่ `.claude/skills/<name>/SKILL.md` ตาม template ด้านล่าง
8. แจ้งผู้ใช้ว่าสร้างเสร็จแล้ว บอก path ของไฟล์

## Template สำหรับ SKILL.md ที่จะสร้าง

```markdown
---
name: <ชื่อ skill>
description: <description 1 ประโยค>
---

# <ชื่อ skill> SOP

## When to use this

<อธิบาย trigger และ use case>

## Inputs you need

<อะไรที่ต้องรู้ก่อนเริ่มทำ>

## Steps

<numbered list ของขั้นตอน>

## Output format

<รูปแบบ output ที่คาดหวัง>

## When unsure

<สิ่งที่ควรทำเมื่อข้อมูลไม่พอ>
```

## กฎเด็ดขาด

- ถามทีละคำถาม ห้าม batch หลายคำถามพร้อมกัน
- ต้อง confirm กับผู้ใช้ก่อนเขียนไฟล์ทุกครั้ง
- ถ้าผู้ใช้ให้ Steps มาคลุมเครือ ให้ rephrase และถามยืนยันก่อน
- ชื่อ folder และชื่อ skill ต้องตรงกัน ใช้ kebab-case (เช่น `my-skill`)
