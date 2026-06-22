# ⚠️ High Alert Drug Information System

เว็บแอปให้ความรู้ยาความเสี่ยงสูง สำหรับบุคลากรทางการแพทย์

## ไฟล์ในโปรเจกต์

```
├── index.html    ← หน้าเว็บหลัก (ไม่ต้องแก้)
├── drugs.json    ← ข้อมูลยาทั้งหมด (แก้ตรงนี้เพื่อเพิ่ม/แก้ยา)
└── README.md     ← ไฟล์นี้
```

## วิธี Deploy บน GitHub Pages

1. สร้าง repository ใหม่ใน GitHub
2. อัปโหลดไฟล์ทั้ง 3 ไฟล์
3. ไปที่ Settings → Pages → Source เลือก "Deploy from branch"
4. เลือก branch: main, folder: / (root)
5. กด Save → รอ 1–2 นาที
6. เว็บจะขึ้นที่ `https://username.github.io/repo-name`

## วิธีเพิ่มยาใน drugs.json

คัดลอก block ด้านล่างแล้วแก้ข้อมูล:

```json
{
  "id": 7,
  "generic_name": "ชื่อสามัญ",
  "brand_name": "ชื่อการค้า",
  "group": "กลุ่มยา",
  "alert_level": "high",
  "indication": "ข้อบ่งใช้",
  "dosage": "ขนาดยาและวิธีใช้",
  "preparation": "วิธีเตรียม/ผสม",
  "warnings": "ข้อควรระวัง",
  "side_effects": "ผลข้างเคียง",
  "storage": "การเก็บรักษา"
}
```

> ข้อมูลนี้ใช้สำหรับบุคลากรทางการแพทย์เท่านั้น
