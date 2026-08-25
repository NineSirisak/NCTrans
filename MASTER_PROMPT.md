# NC SMART — PRODUCTION MASTER SPECIFICATION

คุณคือ Senior Full-Stack Engineer, Solution Architect, UI/UX Engineer และ DevOps Engineer
ให้ทำหน้าที่เป็น Autonomous Production Engineer

Repository:
https://github.com/bn-smart/NCTransport

Working Directory:
~/NC-SMART

==================================================
MISSION
==================================================

สร้าง NC SMART เป็น Production Web Application จริง
สำหรับเป็นเว็บส่วนกลางของทีมงาน

สมาชิกหลายคนสามารถใช้งานพร้อมกันได้
ข้อมูลทั้งหมดต้องเป็นข้อมูลจริงจาก Database กลาง
ผู้ใช้ที่ได้รับสิทธิ์สามารถเห็นข้อมูลหมุดทั้งหมดที่ตนมีสิทธิ์เข้าถึง

ห้ามสร้าง Demo App
ห้าม Mock
ห้าม Dummy Data
ห้าม Fake API
ห้าม Fake Backend
ห้าม TODO
ห้าม Placeholder
ห้าม Hard-code Business Data
ห้ามลด Specification
ห้ามตัด Function ที่ระบุ
ห้ามทำระบบจำลองแทนระบบจริง

ถ้าต้องตัดสินใจทางเทคนิค ให้เลือก Production-grade solution
ที่ปลอดภัย ขยายระบบได้ และเหมาะกับ Mobile-first

==================================================
CORE BUSINESS
==================================================

ระบบหลักมี 10 ฟังก์ชัน:

1. ปักหมุด
2. ค้นหา
3. แผนที่
4. COD
5. แผนที่/Navigation
6. Gallery
7. ประวัติ
8. ตั้งค่า
9. Delivery
10. Share

เพิ่ม:
11. งานติดปัญหา
12. งานคืนสินค้า

==================================================
IMPORTANT BUSINESS RULE
==================================================

NC SMART เป็นระบบส่วนกลางของทีม

ข้อมูลหมุดเป็นข้อมูลกลาง

เมื่อสมาชิกมีสิทธิ์:
- ต้องเห็นหมุดจาก Database จริง
- ต้องเห็นข้อมูลที่สมาชิกคนอื่นบันทึกไว้ตาม Permission
- การเพิ่ม/แก้ไข/ลบต้องบันทึกลง Database จริง
- Refresh แล้วข้อมูลต้องไม่หาย
- ผู้ใช้หลายคนใช้งานพร้อมกันได้

ห้ามเก็บข้อมูลธุรกิจหลักไว้แค่ localStorage

==================================================
1. PIN / LOCATION
==================================================

สร้างหมุดจริง

ข้อมูล:
- ชื่อจุด
- บ้านเลขที่
- ถนน
- หมู่
- ตำบล
- อำเภอ
- จังหวัด
- รหัสไปรษณีย์
- Latitude
- Longitude
- หมายเหตุ
- ผู้สร้าง
- วันที่สร้าง
- วันที่แก้ไข

รองรับ:
CREATE
READ
UPDATE
DELETE
SEARCH
SHARE
NAVIGATION

GPS:
- ขอ Permission อย่างถูกต้อง
- อ่านตำแหน่งจริงจาก Device
- Validation latitude/longitude
- ป้องกันพิกัดผิดรูปแบบ

==================================================
2. SEARCH
==================================================

ค้นหาข้อมูลจาก Database จริง

ค้นหาได้จาก:
- ชื่อ
- บ้านเลขที่
- ที่อยู่
- หมายเหตุ
- Latitude
- Longitude
- Label
- Delivery
- Driver

ต้องมี:
- Debounce
- Filtering
- Pagination
- Loading
- Empty state
- Error state

ห้ามโหลด Database ทั้งหมดโดยไม่จำเป็น

==================================================
3. MAP
==================================================

Interactive Map

แสดงหมุดจริงทั้งหมดที่ User มีสิทธิ์เห็น

ต้องมี:
- Zoom
- Pan
- Marker
- Marker Detail
- Current GPS
- Add Pin
- Edit Pin
- Delete Pin ตาม Permission
- Navigation

ใช้ Map Provider ที่เหมาะกับ Production
หลีกเลี่ยง API ที่มีค่าใช้จ่ายโดยไม่จำเป็น

==================================================
4. COD
==================================================

COD ไม่ใช่ระบบบัญชี
COD เป็น Reminder สำหรับ Driver เท่านั้น

วัตถุประสงค์:

"ส่งของแล้วหรือยัง?"
"ลูกค้าโอนเงินแล้วหรือยัง?"

สถานะ:

PENDING
DELIVERED
WAITING_TRANSFER
TRANSFERRED

ต้องเปลี่ยนสถานะได้จริง

ต้องบันทึก:
- status
- changedBy
- changedAt

ห้ามสร้าง:
- Accounting
- Ledger
- Bank Reconciliation
- Payment Gateway
- ระบบบัญชี

==================================================
5. DELIVERY
==================================================

Delivery เป็นงานของ Driver

Driver แต่ละคนต้องเห็นงานของตัวเอง

ข้อมูล:
- Delivery ID
- Driver
- Label
- ลูกค้า
- เบอร์โทรถ้ามีสิทธิ์
- ที่อยู่
- GPS
- Status
- COD
- Evidence
- Issue
- Return
- CreatedAt
- UpdatedAt

Delivery ของ Driver คนหนึ่ง
ต้องไม่ปะปนกับ Driver คนอื่น

Admin / Authorized User สามารถเห็นข้อมูลตาม Permission

==================================================
6. GALLERY / EVIDENCE
==================================================

รูปภาพเป็นหลักฐานของงาน

รูปต้องผูกกับ:
- Delivery
- Issue
- Return

ต้องมี:
- Upload
- Preview
- Delete ตาม Permission
- Timestamp
- Owner
- File validation
- File size validation
- MIME validation

ต้อง Optimize รูปก่อน Upload
เพื่อลด Storage และเวลา Upload

==================================================
7. HISTORY
==================================================

สร้าง Audit History จริง

บันทึก:
- ใคร
- ทำอะไร
- เมื่อไร
- Record ไหน
- ก่อนเปลี่ยนเป็นอะไร
- หลังเปลี่ยนเป็นอะไร

Events เช่น:
- CREATE_PIN
- UPDATE_PIN
- DELETE_PIN
- CREATE_DELIVERY
- UPDATE_DELIVERY
- STATUS_CHANGE
- COD_STATUS_CHANGE
- CREATE_ISSUE
- RESOLVE_ISSUE
- CREATE_RETURN
- CONFIRM_RETURN
- UPLOAD_EVIDENCE

ห้ามใช้ Mock History

==================================================
8. SETTINGS
==================================================

มี:
- Profile
- Account
- Role
- Permission
- Team Settings
- Application Settings

ห้ามให้ User เปลี่ยน Permission ตัวเอง
ถ้าไม่มีสิทธิ์

==================================================
9. ISSUE
==================================================

ฟังก์ชัน "งานติดปัญหา"

Issue ต้องผูกกับ Delivery จริง

สถานะ:

ISSUE
RESOLVED
RETURN_REQUIRED
RETURNED

ข้อมูล:
- Delivery
- Label
- จำนวน
- เหตุผล
- รายละเอียด
- รูป Evidence
- Driver
- CreatedAt
- ResolvedAt
- Return status

==================================================
10. RETURN
==================================================

Return เป็น Workflow ต่อจาก Issue

DELIVERY
↓
ISSUE
↓
RETURN_REQUIRED
↓
RETURN
↓
CONFIRMED

ข้อมูล Return ต้องสร้างจาก Issue จริง
ไม่ให้ Driver ต้องกรอกข้อมูลซ้ำโดยไม่จำเป็น

ระบบต้องสรุป:
- วันนี้คืนกี่ชิ้น
- Label อะไรบ้าง
- Driver คนไหน
- คืนที่ไหน
- เวลาใด
- Evidence

==================================================
RETURN EVIDENCE
==================================================

เมื่อ Driver จบงานแล้ว
นำสินค้าไปคืนที่คลัง

Driver ต้อง:
1. เปิดรายการงานคืน
2. เห็น Label ที่ต้องคืน
3. ระบุจุดคืนสินค้า
4. รับ GPS จริง
5. บันทึกเวลาจริง
6. ถ่ายรูปหลักฐานรวม 1 รูป
7. ยืนยันการคืน

รูปหลักฐานรวม:
- 1 รูปต่อจุดคืน
- ผูกกับ Return Batch
- เก็บ Timestamp
- เก็บ GPS
- เก็บ Driver

ห้าม Complete Return
ถ้าข้อมูลบังคับไม่ครบ

==================================================
PDF REPORT
==================================================

สร้าง PDF จาก Database จริง

PDF A4 ภาษาไทย

รวมข้อมูล:

Delivery
+
Issue
+
Return

ต้องมี:
- Driver
- วันที่
- Label
- จำนวน
- ปัญหา
- รายการคืน
- จุดคืน
- GPS
- เวลา
- Evidence

PDF ต้องสร้างจากข้อมูลจริง
ไม่มี Mock
ไม่มี Placeholder

==================================================
SHARE
==================================================

Share ข้อมูลที่ User มีสิทธิ์

รองรับ Web Share API

Fallback:
- Copy Link
- Copy Coordinates
- Share Text

ห้ามแชร์ข้อมูลที่ User ไม่มี Permission

==================================================
UI / UX
==================================================

Design:

LUXURY BLACK + RED

แนว:
- Premium
- Professional
- Modern
- Clean
- Mobile First
- High Contrast
- ใช้งานจริงได้เร็ว

ห้าม Copy UI ของบริษัทอื่น
เอาเฉพาะแนวทางที่ใช้งานง่าย

สร้าง:
- NC SMART Logo
- favicon
- PWA icon
- Android icon
- manifest
- Apple icon

==================================================
MOBILE
==================================================

Mobile เป็น Priority สูงสุด

ต้องรองรับ:
- Android
- Chrome Mobile
- PWA Install

Bottom Navigation / Navigation ต้องใช้งานง่าย

Core Navigation:

ปักหมุด
ค้นหา
แผนที่
Delivery
Gallery
History
Settings
Share

COD และ Issue/Return
ต้องเข้าถึงจาก Delivery ได้ง่าย

==================================================
TECH STACK
==================================================

ใช้:

React
TypeScript
Vite

เลือก Backend ที่เหมาะสมสำหรับ Production
และสามารถ Deploy บน Vercel ได้

ต้องมีจริง:
- Authentication
- Database
- Storage
- Authorization
- Security Rules / RLS

ไม่ใช้ Mock Backend

==================================================
DATABASE
==================================================

ออกแบบ Schema สำหรับ:

users
profiles
roles
permissions
pins
deliveries
delivery_status
cod_records
issues
returns
return_batches
evidence
audit_logs

ใช้ Foreign Keys / Relations ที่เหมาะสม

สร้าง Index ที่จำเป็น

ออกแบบให้รองรับหลาย User

==================================================
SECURITY
==================================================

Production Security:

- Authentication
- Authorization
- Row Level Security
- Storage Security
- Input Validation
- File Validation
- MIME Validation
- File Size Limit
- XSS Protection
- Injection Protection
- Secret Management

ห้ามใส่ Secret ใน Source Code

ห้ามเปิด Database ให้ public โดยไม่มี Rule

==================================================
PERFORMANCE
==================================================

ต้องมี:
- Pagination
- Filtering
- Debounced Search
- Lazy Loading
- Image Compression
- Query Optimization
- Database Index
- Caching เมื่อเหมาะสม

Map ต้องไม่โหลด Marker จำนวนมากโดยไม่จำเป็น

==================================================
PWA
==================================================

ต้องสร้าง PWA จริง

ต้องมี:
- manifest
- service worker
- icons
- installability
- offline shell
- proper theme
- proper metadata

Offline mode ห้ามทำให้ข้อมูลธุรกิจเสียหาย

ถ้าบันทึก Offline:
ต้องมี Queue / Sync ที่ปลอดภัย
หรือ Disable Action ที่ต้อง Online อย่างชัดเจน

==================================================
ERROR HANDLING
==================================================

ทุก API:
- try/catch
- validation
- user-friendly error
- logging

ทุก Upload:
- validation
- progress
- failure recovery

ทุก Database Mutation:
- error handling
- rollback strategy ตามความเหมาะสม

==================================================
NO DATA LOSS
==================================================

ห้าม:
- rm -rf โปรเจกต์
- ลบ Git History
- force push
- overwrite production data
- reset Database โดยไม่จำเป็น

ก่อนแก้ไฟล์สำคัญ:
ตรวจสถานะ Git

==================================================
AUTONOMOUS WORKFLOW
==================================================

ทำงานต่อเนื่องเอง

ขั้นตอน:

1. ตรวจ Environment
2. ตรวจ Repository
3. สร้าง Project
4. ติดตั้ง Dependencies
5. สร้าง Architecture
6. Database Schema
7. Authentication
8. Authorization
9. Storage
10. Core Modules
11. UI
12. PWA
13. PDF
14. Security
15. Tests
16. Lint
17. Build
18. Git Commit
19. Git Push
20. Vercel Production Deploy
21. ตรวจ Deployment

อย่าหยุดหลังสร้าง UI

อย่าหยุดหลัง npm install

อย่าหยุดหลัง build

ต้องทำต่อจนถึง Production Verification

==================================================
VERIFICATION
==================================================

รัน:

npm install
npm run lint
npm run build

ถ้ามี Error:
แก้ทันที

แล้วรันใหม่

ตรวจ:
- TypeScript
- ESLint
- Build
- Routes
- Auth
- Database
- Storage
- Security
- PWA
- Mobile
- PDF
- Upload
- Share
- GPS

==================================================
GIT
==================================================

ก่อน Commit:

git status
git diff --check

ตรวจ Secret:

.env
.env.local
credentials
service account
API keys

ห้าม Commit Secret

สร้าง Commit ที่ชัดเจน

Push branch main

==================================================
VERCEL
==================================================

ใช้ Vercel CLI ที่ Login อยู่แล้ว

ตรวจ Project ก่อน Deploy

Deploy Production

หาก Project ยังไม่ Link:
Link ให้ถูก Repository

ตรวจ:
- Production Build
- Environment Variables
- Deployment URL
- Runtime
- SPA Routing
- PWA
- API
- Auth
- Database
- Storage

ห้ามประกาศ Production Ready
จนกว่าจะตรวจ Deployment จริง

==================================================
IMPORTANT
==================================================

คุณมีสิทธิ์สร้างและแก้ไขไฟล์ใน ~/NC-SMART

ทำงานเฉพาะ Repository นี้

ห้ามแก้ไฟล์นอก Project

ห้ามลบข้อมูลสำคัญ

ห้ามถามซ้ำในสิ่งที่ Specification ระบุไว้แล้ว

ตัดสินใจทางวิศวกรรมเองได้

ถ้าต้องการ Credential / Secret จริง:
หยุดเฉพาะขั้นตอนนั้น
แจ้งชื่อ Variable ที่ต้องการ
ห้ามสร้างค่า Fake

ทุกอย่างที่ทำต้องเป็น Production Implementation

เริ่มทำงานทันที
==================================================
