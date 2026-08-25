# NC-SMART — PRODUCTION SPECIFICATION

## 1. PURPOSE

NC-SMART เป็น Web Application / PWA ส่วนกลางสำหรับทีมงาน Driver

สมาชิกในทีมสามารถเห็นข้อมูลร่วมกัน โดยเฉพาะข้อมูลหมุดทั้งหมดที่มีอยู่ในฐานข้อมูล

ระบบต้องเป็น Production จริง

ห้ามสร้าง Mockup
ห้ามสร้าง Dummy Data
ห้ามสร้าง TODO
ห้ามสร้าง Placeholder
ห้ามลด Specification
ห้ามใช้ Backend ปลอม

---

# 2. CORE FUNCTIONS

ระบบหลักต้องมี:

1. ปักหมุด
2. ค้นหา
3. แผนที่
4. COD
5. แกลลอรี่
6. ประวัติ
7. ตั้งค่า
8. Delivery
9. Share
10. งานติดปัญหา
11. งานคืน

---

# 3. SHARED MAP / PIN

ข้อมูลหมุดเป็นข้อมูลส่วนกลาง

สมาชิกที่มีสิทธิ์สามารถเห็นหมุดที่อยู่ในฐานข้อมูลตาม Permission

หมุดต้องรองรับ:

- latitude
- longitude
- address
- label
- customer / recipient
- phone ถ้ามี
- delivery information
- status
- driver
- notes
- createdAt
- updatedAt
- gallery
- history

ต้องสามารถ:

- Create
- Read
- Update
- Delete
- Search
- Filter
- Open map
- Share

ห้ามเก็บข้อมูลสำคัญไว้เฉพาะ localStorage

---

# 4. DRIVER / DELIVERY

Delivery เป็นของ Driver แต่ละคน

Driver ต้องเห็น:

- งานของตัวเอง
- สถานะงาน
- ประวัติงานของตัวเอง
- COD ที่เกี่ยวข้อง
- งานติดปัญหา
- งานคืน

Admin / ผู้มีสิทธิ์ต้องสามารถดูข้อมูลของ Driver ทุกคนได้

ประวัติต้องแยกตาม Driver อย่างชัดเจน

---

# 5. COD

COD ไม่ใช่ระบบบัญชีเต็มรูปแบบ

หน้าที่ของ COD คือเป็น Reminder สำหรับ Driver

ข้อมูลหลัก:

- delivery
- customer
- amount
- delivered status
- payment status
- note
- timestamp

Payment status อย่างน้อย:

- รอโอน
- โอนแล้ว

Driver สามารถกดเปลี่ยนสถานะได้

ต้องมีประวัติการเปลี่ยนสถานะ

ห้ามคำนวณยอดเงินแบบ unsafe floating point

ใช้ decimal-safe approach

---

# 6. DELIVERY STATUS

ต้องรองรับสถานะที่เหมาะสมกับงานจริง เช่น:

- รอดำเนินการ
- กำลังนำส่ง
- ส่งสำเร็จ
- รอลูกค้าโอน
- ปัญหา
- งานคืน
- ปิดงาน

ห้ามบังคับใช้สถานะที่ไม่เกี่ยวข้อง

---

# 7. งานติดปัญหา

Driver สามารถสร้างรายการงานติดปัญหา

ข้อมูล:

- delivery
- driver
- problem type
- description
- photos
- location
- timestamp
- status

ต้องมีประวัติ

สามารถค้นหาและกรองได้

---

# 8. งานคืน

งานคืนเป็นข้อมูลต่อเนื่องจาก "งานติดปัญหา"

ไม่สร้างระบบซ้ำซ้อนแยกออกจากกันโดยไม่จำเป็น

เมื่อ Driver จบงานและนำสินค้าไปคืนคลัง:

Driver ต้องสามารถบันทึก:

- รายการสินค้าที่คืน
- จำนวน
- จุดคืนสินค้า
- วันเวลา
- รูปหลักฐาน

## รูปหลักฐานจุดคืนสินค้า

ต้องรองรับการถ่ายรูป/อัปโหลดรูป

หลักฐานจุดคืนสินค้าใช้รูปหลัก 1 รูป

รูปนี้ใช้ยืนยันว่า Driver นำของไปคืน ณ จุดคืนสินค้าแล้ว

---

# 9. RETURN REPORT PDF

ระบบต้องสามารถนำข้อมูลจาก:

งานติดปัญหา
+
รายการงานคืน
+
ข้อมูล Driver
+
ข้อมูล Delivery
+
รูปหลักฐาน

มาสรุปเป็น PDF รายงาน

PDF ต้องเป็นข้อมูลจริงจากฐานข้อมูล

ไม่ใช้ mock data

ต้องรองรับภาษาไทย

ต้องมี:

- วันที่
- Driver
- Delivery
- สาเหตุ
- รายการสินค้า
- จำนวน
- จุดคืน
- เวลา
- รูปหลักฐาน
- สถานะ

---

# 10. GALLERY

Gallery เชื่อมกับข้อมูลจริง

ต้องรองรับ:

- upload
- preview
- delete ตาม permission
- metadata
- reference ไปยัง delivery / pin / problem / return

ห้ามเก็บไฟล์จริงใน database

ต้องใช้ object/file storage ที่เหมาะสม

---

# 11. SEARCH

ค้นหาได้จากข้อมูลจริง

อย่างน้อย:

- ชื่อลูกค้า
- เบอร์โทร
- เลขพัสดุ
- Driver
- หมุด
- Delivery
- COD
- สถานะ

ต้องมี debounce สำหรับ search

---

# 12. SHARE

Share ต้องใช้ Web Share API เมื่อ browser รองรับ

Fallback ต้องคัดลอกข้อมูล/ลิงก์ที่ปลอดภัย

ห้ามเปิดเผยข้อมูลที่ user ไม่มี permission

---

# 13. AUTHENTICATION / AUTHORIZATION

ต้องมี Authentication จริง

ต้องแยกสิทธิ์อย่างน้อย:

- Admin
- Driver
- Member

ห้ามเชื่อ role จาก client อย่างเดียว

Security ต้องบังคับจาก backend/database rules

---

# 14. DATA SECURITY

ห้ามเปิด public database โดยไม่จำเป็น

ห้ามใส่ secret/API key ใน frontend

Validation ต้องมีทั้ง client และ server/backend layer ตามความเหมาะสม

ต้องป้องกัน:

- unauthorized read
- unauthorized write
- unauthorized delete
- privilege escalation
- malformed input

---

# 15. UI / UX

Mobile-first

Reference ภาพที่ผู้ใช้ให้:

ใช้เฉพาะแนวคิดเรื่อง layout / information density

ห้าม clone application อื่น

Theme:

LUXURY BLACK / RED

ต้องดูเป็นระบบ Production

ใช้:

- Black background / surfaces
- Red accent
- White primary text
- Gray secondary text
- high contrast
- premium spacing
- clean cards
- mobile touch targets

ต้องมี:

- Bottom navigation
- responsive layout
- loading states
- empty states
- error states
- confirmation dialogs
- toast feedback

---

# 16. PWA

ต้องเป็น PWA จริง

ต้องมี:

- manifest
- icons
- favicon
- service worker
- installable mobile app
- responsive viewport
- app name
- theme color

---

# 17. LOGO / ICONS

NC-SMART branding

Luxury Black / Red

สร้าง logo และ PWA icons จริง

ต้องมี favicon และ mobile app icons

ห้ามใช้ placeholder icon

---

# 18. PRODUCTION QUALITY

ต้องผ่าน:

npm install
npm run lint
npm run build

ถ้ามี test suite ต้องรันด้วย

แก้ TypeScript errors

แก้ runtime errors

แก้ lint errors

แก้ build errors

ห้ามจบงานด้วย "TODO"

---

# 19. VERCEL

ต้องเตรียม Production deployment

ตรวจ:

- Vercel project
- environment variables
- build command
- output
- deployment

ห้ามเปิดเผย secrets

ห้าม hardcode secret

---

# 20. GIT

ก่อน commit:

git status
git diff
git diff --check

ห้าม commit:

.env
credentials
API secrets
private keys

Commit ต้องสื่อความหมาย

Push ไปยัง remote ที่ project ใช้อยู่เท่านั้น

---

# 21. IMPORTANT

ห้าม:

- ลบ repository
- force push
- reset --hard
- checkout ทับงาน
- ลบ source files โดยไม่ตรวจ
- เปลี่ยน remote โดยไม่ได้รับอนุญาต
- ใช้ mock backend
- สร้าง dummy records
- ลดฟังก์ชัน
- ตัด feature เพื่อให้ build ผ่าน

ถ้าพบ code เดิม ให้ตรวจและต่อยอด

ถ้าพบ architecture เดิม ให้รักษาส่วนที่ดีและ refactor อย่างปลอดภัย

ถ้าพบข้อขัดแย้ง ให้เลือกแนวทางที่ปลอดภัยต่อข้อมูลจริงก่อน

---

# DEFINITION OF DONE

ระบบถือว่าเสร็จเมื่อ:

1. Source code อยู่ใน repository
2. Database/backend จริง
3. Authentication จริง
4. Authorization จริง
5. Shared map/pins ทำงานจริง
6. Delivery ทำงานจริง
7. COD reminder ทำงานจริง
8. Problem workflow ทำงานจริง
9. Return workflow ทำงานจริง
10. Return PDF ทำงานจริง
11. Gallery ทำงานจริง
12. Search ทำงานจริง
13. Share ทำงานจริง
14. History ทำงานจริง
15. PWA install ได้
16. Mobile UI พร้อมใช้งาน
17. npm run lint ผ่าน
18. npm run build ผ่าน
19. ไม่มี Mock
20. ไม่มี TODO
21. ไม่มี Placeholder
22. ไม่มี hardcoded secrets
23. Git working tree ตรวจสอบแล้ว
24. Vercel Production deploy ได้
