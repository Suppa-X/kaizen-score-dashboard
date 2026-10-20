# Kaizen Score Dashboard 2026

Dashboard คะแนน Kaizen ของแต่ละคลัง PCG Logistics แยกตามภาค พร้อม Ranking และตัวกรอง Year / Month

## ไฟล์ในโฟลเดอร์นี้

| ไฟล์ | ใช้ทำอะไร | อัปโหลดขึ้น GitHub |
|---|---|---|
| `index.html` | หน้า Dashboard | ใช่ |
| `data.js` | ข้อมูลคะแนนที่ดึงมาจาก `Kaizen Score Data.xlsx` | ใช่ |
| `README.md` | คำอธิบายนี้ | ใช่ |
| `update-data.ps1` | สคริปต์สร้าง `data.js` ใหม่จากไฟล์ Excel | ไม่ต้อง |

ไม่ต้องอัปโหลดไฟล์ Excel ขึ้น GitHub

## ขึ้นเว็บด้วย GitHub Pages ครั้งแรก

1. เข้า https://github.com แล้วกด **New repository**
2. ตั้งชื่อ repository เช่น `kaizen-score-dashboard` แล้วกด **Create repository**
3. ในหน้า repository ที่สร้าง กด **uploading an existing file**
4. ลากไฟล์ `index.html`, `data.js` และ `README.md` ไปวาง แล้วกด **Commit changes**
5. ไปที่ **Settings → Pages**
6. ที่ **Source** เลือก **Deploy from a branch** เลือก branch `main` และโฟลเดอร์ `/ (root)` แล้วกด **Save**
7. รอประมาณ 1–2 นาที เว็บจะอยู่ที่ `https://<ชื่อผู้ใช้ GitHub>.github.io/kaizen-score-dashboard/`

บัญชี GitHub ฟรีใช้ Pages ได้เฉพาะ repository แบบ Public ซึ่งทุกคนบนอินเทอร์เน็ตจะเปิดดูข้อมูลได้

## อัปเดตคะแนน

1. แก้ไฟล์ `Kaizen Score Data.xlsx` ตามปกติ
2. คลิกขวาที่ `update-data.ps1` แล้วเลือก **Run with PowerShell** หรือรันคำสั่ง:
   ```
   powershell -ExecutionPolicy Bypass -File update-data.ps1
   ```
3. เข้า repository บน GitHub กด **Add file → Upload files** อัปโหลด `data.js` ไฟล์ใหม่ทับไฟล์เดิม แล้วกด **Commit changes**
4. รอประมาณ 1 นาที แล้วรีเฟรชหน้าเว็บ

## คะแนนคำนวณอย่างไร

- ทุกอย่างยึดตามชีต **ประเมินคะแนน**: คะแนนของแต่ละหัวข้อมาจากคอลัมน์ "ผลลัพท์" (หัวข้อที่ได้เสียงเห็นชอบอย่างน้อย 5 จาก 8 เสียงจะได้คะแนนตามหมวดหมู่) และรายชื่อคลังกับภาคก็มาจากชีตนี้
- หน้าเว็บเปิดมาที่เดือนล่าสุด เลือกเดือนอื่นหรือ "All (สะสม)" ได้จากตัวกรอง Month
- ตาราง "คะแนนรายเดือนแต่ละคลัง" แสดงคะแนนทุกเดือนและคะแนนรวม
- ไม่เผยแพร่ชื่อกรรมการรายคน แสดงเฉพาะจำนวนเสียงรวม
