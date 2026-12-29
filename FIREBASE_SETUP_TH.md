# ตั้งค่า Firebase สำหรับ DEAD RUN

โค้ดเกมเชื่อม Firebase Authentication + Cloud Firestore แล้ว แต่ต้องสร้าง Firebase Project และใส่ Web App config ก่อนเปิดใช้งานบัญชีจริง

## 1) สร้าง Firebase Project
1. เปิด https://console.firebase.google.com/ แล้วสร้าง Project ใหม่
2. เข้า Project settings > General > Your apps
3. กด Add app > Web (ไอคอน </>)
4. ตั้งชื่อ DEAD RUN แล้วลงทะเบียนแอป
5. คัดลอกค่า config ทั้ง 6 ค่าไปใส่ในไฟล์ `firebase-config.js` (apiKey, authDomain, projectId, storageBucket, messagingSenderId, appId)

ค่า Firebase Web config เป็น client config ที่ออกแบบให้ใช้ในเว็บได้ ไม่ใช่ Service Account key ห้ามใส่ private key หรือ service-account JSON ในเว็บ

## 2) เปิดวิธีเข้าสู่ระบบ
1. ไปที่ Build > Authentication > Get started
2. เปิด Sign-in method > Email/Password > Enable
3. เปิด Google > Enable และเลือกอีเมลสนับสนุนโครงการ
4. ใน Authentication > Settings > Authorized domains ให้เพิ่มโดเมนที่ใช้จริง เช่น `siam-pixel-online.vercel.app` และโดเมน Production ที่ Vercel แสดงให้

## 3) เปิด Cloud Firestore
1. ไปที่ Build > Firestore Database > Create database
2. เลือก Production mode และเลือก Region ที่ใกล้ผู้เล่น เช่น asia-southeast1 หากมีให้เลือก
3. เปิดแท็บ Rules แล้ววางเนื้อหาจากไฟล์ `firestore.rules`
4. กด Publish

## 4) ทดสอบ
1. Deploy ไฟล์ `firebase-config.js` ที่ใส่ค่าจริงแล้ว
2. เปิดเกม กด สมัคร / เข้าสู่ระบบ
3. ทดลองสมัครด้วยอีเมลและรหัสผ่าน หรือ Google
4. ตรวจ Firestore ว่ามีเอกสาร `player_saves/{Firebase Auth UID}`
5. เล่นให้ Progress เปลี่ยน แล้วรอการบันทึกอัตโนมัติประมาณ 1–2 วินาที
6. เข้าสู่ระบบบัญชีเดิมจากอุปกรณ์อื่นเพื่อตรวจว่าดึง Progress กลับมาได้

## การทำงานของเซฟ
- ผู้เล่น Guest: เซฟใน localStorage ของอุปกรณ์เดิม
- สมัคร/เข้าสู่ระบบครั้งแรกที่ยังไม่มี Cloud Save: ย้ายเซฟ Guest ในอุปกรณ์นั้นขึ้น Cloud
- บัญชีที่มี Cloud Save แล้ว: โหลด Cloud Save มาเป็นข้อมูลหลัก
- หลังล็อกอิน: บันทึกอัตโนมัติเมื่อเกมมีการเปลี่ยน Progress และมีรอบสำรองทุก 5 วินาที
- Firestore Rules จำกัดให้ UID อ่าน/เขียนได้เฉพาะเอกสารของตัวเอง

ข้อควรระวัง: การย้าย Guest Save ครั้งแรกใช้ข้อมูลจากอุปกรณ์ที่สมัคร หากมีเซฟ Guest แยกกันหลายอุปกรณ์ ให้เลือกอุปกรณ์ที่มี Progress ที่ต้องการเก็บเป็นบัญชีหลักก่อนสมัคร
