# MWA 60th Digital Pledge Microsite

เว็บ Static สำหรับ Deploy บน GitHub Pages และใช้ Firebase Firestore

## โครงสร้างไฟล์
- `index.html` หน้าเว็บทั้งหมด (HTML/CSS/JavaScript)
- `firestore.rules` กฎความปลอดภัยของ Firestore

## 1) ตั้งค่า Firebase
1. เข้า https://console.firebase.google.com/ แล้วสร้างโปรเจกต์
2. เพิ่ม Web App ใน Project settings > General > Your apps
3. คัดลอก Firebase config
4. เปิด `index.html` แล้วแทนค่าตัวอย่างใน `const firebaseConfig = { ... }`
5. ใน Firebase Console ไปที่ Build > Firestore Database > Create database
6. เลือก Production mode แล้วสร้างฐานข้อมูล
7. ไปที่ Firestore > Rules แล้ววางเนื้อหาจาก `firestore.rules` จากนั้นกด Publish

## 2) วิธีเก็บรูป
เวอร์ชันนี้บีบอัดรูปเป็น JPEG แล้วเก็บเป็น Base64 ในเอกสาร Firestore โดยตรง
จึงไม่ต้องเปิด Firebase Storage และไม่ต้องใช้ Cloud Storage สำหรับรูปโปรไฟล์
ข้อจำกัด: รูปหลังบีบอัดประมาณไม่เกิน 400 KB และเอกสาร Firestore ต้องไม่เกิน 1 MiB
หากมีพนักงานจำนวนมากหรือมีรูปจำนวนมาก แนะนำเปลี่ยนไปใช้ Cloud Storage และตรวจสอบแพ็กเกจ/เงื่อนไขการเรียกเก็บเงินก่อนเปิดใช้งาน

## 3) Deploy ผ่าน GitHub Pages
1. สร้าง GitHub repository เช่น `mwa60-pledge`
2. อัปโหลด `index.html` และ `firestore.rules` ไปไว้ที่ root ของ repository
3. เข้า Settings > Pages
4. ที่ Build and deployment เลือก Deploy from a branch
5. เลือก branch `main` และ folder `/ (root)` แล้วกด Save
6. รอ GitHub สร้าง URL ให้ เช่น `https://YOUR-USERNAME.github.io/mwa60-pledge/`

## 4) ข้อควรทำก่อนเปิดให้พนักงานใช้จริง
- ตรวจสอบ/อนุมัติข้อความ Privacy Notice และฐานกฎหมาย/วัตถุประสงค์การใช้ข้อมูลส่วนบุคคลกับผู้รับผิดชอบ PDPA ของหน่วยงาน
- Rules ชุดตัวอย่างนี้เปิดอ่านข้อมูล Pledge Wall เป็นสาธารณะ และเปิดให้ทุกคนส่งรายการใหม่ได้ แต่ปิดการแก้ไข/ลบ
- เว็บตัวอย่างยังไม่มีระบบผู้ดูแลอนุมัติ/ซ่อน/ลบข้อมูล หากต้องการควบคุมการเผยแพร่ ควรเพิ่ม Admin workflow และไม่ควรใช้กฎสาธารณะชุดนี้ตรง ๆ
- ตั้งค่า Firebase App Check และตรวจสอบโควตา/การใช้งานเป็นระยะ
- อย่าใส่ service account key หรือ private key ในไฟล์หน้าเว็บเด็ดขาด

## หมายเหตุ
Firebase Web API key เป็นค่าระบุโปรเจกต์ที่ฝั่งเว็บใช้ได้ แต่ความปลอดภัยต้องอาศัย Firestore Rules, App Check และการออกแบบสิทธิ์ที่เหมาะสม ไม่ใช่การซ่อน API key
