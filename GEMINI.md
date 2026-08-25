# NC-SMART PRODUCTION RULES

## CRITICAL

This is a real Production application.

DO NOT downgrade or upgrade framework versions unless explicitly requested.

DO NOT change:
- Next.js version
- React version
- React DOM version
- database architecture
- authentication architecture
- deployment architecture

without explicit approval.

## BUILD

Target platform:
- Development: Termux / Android ARM64
- Production: Vercel

Android ARM64:
- NEVER use Turbopack
- ALWAYS use Webpack for production build

Build command:

npm run build

The package script must use:

next build --webpack

## LINT

Do NOT use:

next lint

Use:

eslint .

## QUALITY

No mock data.
No TODO placeholders.
No fake backend.
No temporary production bypasses.
No --force dependency installation.
No --legacy-peer-deps dependency installation.

Every feature must be functional.

## CORE NC-SMART FEATURES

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

## SHARED DATABASE

NC-SMART is a central team system.

All authorized team members can see shared map pins and shared operational data according to their permissions.

Delivery records are associated with individual drivers and maintain history.

COD is a driver reminder:
- delivered or not
- customer transferred money or not
- status can be changed

Return workflow:
- derive return items from problem-job records
- driver records returned items
- driver takes one combined photo as return-location evidence
- return history must be preserved
- return information must be included in the PDF report

## DEPLOYMENT

Production deployment target:
Vercel

Never claim Production Ready until:

1. npm install succeeds
2. npm run lint succeeds
3. npm run build succeeds
4. Git working tree is checked
5. Vercel deployment succeeds
6. deployed application is verified

Do not silently reduce requirements to make a build pass.
