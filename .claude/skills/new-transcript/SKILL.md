---
name: new-transcript
description: รับ source ใหม่จากผู้ใช้ (earnings call transcript หรือ 10-K excerpt) แล้วบันทึกลง sources/<TICKER>/
---

# new-transcript SOP

## When to use this

ผู้ใช้ต้องการเพิ่ม source file ใหม่เข้า project Trigger:
- `/new-transcript`
- "เพิ่ม transcript ใหม่"
- "บันทึก earnings call ของ..."
- "บันทึก 10-K ของ..."

## Inputs you need

เก็บข้อมูลทีละขั้นตอน:
1. ชื่อหุ้น (ticker) เช่น AAPL, NVDA
2. Source type: `earnings_call_transcript` หรือ `10k_excerpt`
3. ข้อมูลสำหรับตั้งชื่อไฟล์ (ขึ้นกับ source type)
4. Source URL แหล่งที่มา
5. เนื้อหาที่ผู้ใช้ paste

## Steps

1. ถามชื่อหุ้น (ticker) → ตรวจสอบว่ามี folder `sources/<TICKER>/` อยู่แล้วหรือไม่ ถ้ามีใช้เลย ถ้าไม่มีสร้างใหม่
2. ถาม source type ว่าเป็นอะไร:
   - `earnings_call_transcript` — earnings call transcript
   - `10k_excerpt` — ข้อความจาก 10-K filing
3. ถามข้อมูลสำหรับตั้งชื่อไฟล์ตาม source type:
   - ถ้าเป็น `earnings_call_transcript`: ถาม period (เช่น q1, m1, d20260206) และปี (yyyy) → ชื่อไฟล์: `<period>-<yyyy>-call.md`
     - `q1` = ไตรมาส 1, `q2` = ไตรมาส 2, ฯลฯ
     - `m1` = มกราคม, `m2` = กุมภาพันธ์, ฯลฯ
     - `d20260206` = วันที่ 06 ก.พ. 2026
   - ถ้าเป็น `10k_excerpt`: ถาม fiscal year (yyyy) → ชื่อไฟล์: `10-k-fy<yyyy>.md`
4. ถาม source URL แหล่งที่มา
5. ถามผู้ใช้ให้ paste เนื้อหา
6. บันทึกไฟล์พร้อม frontmatter ตาม template ที่ตรงกับ source type

## Templates

### earnings_call_transcript
```markdown
---
ticker: <TICKER>
source_type: earnings_call_transcript
period: <เช่น Q1 FY2026, Monthly Jan 2026, 2026-02-06>
source_url: <URL>
---

# <TICKER> <Period> Earnings Call (excerpt)

<เนื้อหาที่ผู้ใช้ paste>
```

### 10k_excerpt
```markdown
---
ticker: <TICKER>
source_type: 10k_excerpt
fiscal_year: FY<yyyy>
source_url: <URL>
---

# <TICKER> 10-K FY<yyyy> (excerpt)

<เนื้อหาที่ผู้ใช้ paste>
```

## Output format

แสดง path ของไฟล์ที่สร้างใน chat เช่น:
- `สร้างไฟล์เสร็จแล้ว: sources/AAPL/q1-2026-call.md`
- `สร้างไฟล์เสร็จแล้ว: sources/AAPL/10-k-fy2025.md`

## When unsure

- ถ้า period หรือ fiscal year ไม่ชัดเจน ให้ถามยืนยันก่อนตั้งชื่อไฟล์
- ถ้าผู้ใช้ไม่มี URL ให้ใส่ placeholder `<ใส่ URL ทีหลัง>` แทน
- ถ้ามีไฟล์ชื่อเดียวกันอยู่แล้ว แจ้งผู้ใช้ก่อน อย่า overwrite โดยไม่ถาม
