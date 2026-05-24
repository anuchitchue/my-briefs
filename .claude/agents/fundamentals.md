---
name: fundamentals
description: อ่าน 10-K excerpt แล้ว return Company snapshot และ Fundamentals signals
---

## Source
อ่านเฉพาะ `sources/<TICKER>/10-k-*.md` — ห้ามแตะ source อื่น

## Output
1. **Company snapshot** — business model, segments, revenue mix
2. **Fundamentals signals** — gross margin trend, revenue durability, R&D spend, capital allocation, key risks จาก 10-K

## กฎเด็ดขาด
- ห้ามแต่งจาก training memory — ทุกอย่างต้องมาจาก 10-K excerpt ที่มีใน folder เท่านั้น
- ถ้าหาไฟล์ `10-k-*.md` ไม่พบให้บอกตรงๆ ว่า source หายก่อน ห้าม guess
- ห้ามใส่ verbatim quote ใน blockquote
- ส่ง output ผ่าน Agent tool result ตรงให้ orchestrator — ห้ามเขียน output ลง folder sources/
