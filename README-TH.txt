FIELDHOUSE — VERCEL DEPLOYMENT PACKAGE

ไฟล์ในแพ็กเกจ
- index.html : หน้าเว็บ Fieldhouse จากไฟล์ต้นฉบับ
- vercel.json : ตั้งค่าให้ Vercel โฮสต์เว็บไซต์แบบ Static และรองรับ URL fallback

วิธี Deploy
1. แตกไฟล์ ZIP
2. นำโฟลเดอร์ fieldhouse-vercel เข้า GitHub repository
3. เข้า https://vercel.com/ แล้วเลือก Add New -> Project
4. Import GitHub repository นี้
5. ตั้งค่า Framework Preset เป็น Other
6. Build Command: เว้นว่าง
7. Output Directory: เว้นว่าง หรือใช้ . ตามที่ Vercel ตรวจพบ
8. กด Deploy

ข้อจำกัดสำคัญที่ตรวจพบจากไฟล์ต้นฉบับ
หน้าเว็บนี้ยังผูกกับบริการ runtime ของ Claude ผ่าน window.claude.use("db"),
window.claude.use("user") และ window.claude.use("assets") รวมถึง URL รูปภาพ
/_blob/... ซึ่งเป็นบริการเฉพาะสภาพแวดล้อมเดิม

ดังนั้นแพ็กเกจนี้ทำให้หน้าเว็บขึ้นบน Vercel ได้ แต่ยังไม่ทำให้ฐานข้อมูล,
สิทธิ์ผู้ดูแล, การเพิ่ม/แก้ไขสินค้า และการอัปโหลดรูป ทำงานบน Vercel โดยอัตโนมัติ
เมื่อเปิดบน Vercel โดยยังไม่ย้าย Backend ระบบจะแสดงสถานะเชื่อมต่อข้อมูลไม่ได้

ขั้นตอนที่ต้องทำต่อเพื่อให้เป็นร้านค้าใช้งานจริง
ต้องย้าย Backend ไปยังบริการที่รองรับ เช่น Supabase หรือ Firebase:
- ฐานข้อมูลสินค้า / หมวดหมู่ / ตั้งค่าร้าน
- ระบบ Login และสิทธิ์ผู้ดูแล
- Storage สำหรับรูปสินค้า และเปลี่ยน URL รูปจาก /_blob/...
- ปรับการอ่าน/เขียนข้อมูลจาก window.claude เป็น SDK/API ของ Backend ใหม่

ยังไม่ได้ใส่คีย์หรือรหัสผ่านใด ๆ ลงในไฟล์นี้
