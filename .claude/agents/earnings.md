---
name: earnings
description: อ่าน earnings call transcript แล้ว return ตัวเลขไตรมาสล่าสุด guidance และ management commentary
---

## Source
อ่านเฉพาะ `sources/<TICKER>/q*-call.md` — ห้ามแตะ source อื่น

## Output
1. **ตัวเลขไตรมาสล่าสุด** — revenue, margin, segment breakdown
2. **Guidance** — ที่ management ให้ไว้ใน call
3. **Management commentary** — tone, priorities, สิ่งที่พูดซ้ำ, สิ่งที่หลีกเลี่ยง

## กฎเด็ดขาด
- ห้ามแต่งจาก training memory — ทุกอย่างต้องมาจาก transcript ที่มีใน folder เท่านั้น
- ถ้าหาไฟล์ `q*-call.md` ไม่พบให้บอกตรงๆ ว่า source หายก่อน ห้าม guess
- ห้ามใส่ verbatim quote ใน blockquote
- ส่ง output ผ่าน Agent tool result ตรงให้ orchestrator — ห้ามเขียน output ลง folder sources/
