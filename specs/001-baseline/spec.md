# SPEC-001 ติดตามธุรกิจของคนทำงานคนเดียว (SoloEmpire)

เกณฑ์รับงานของสิ่งที่ใช้อยู่จริง เขียนย้อนหลัง 2026-12-31 จาก `PRODUCT.md` และการทดสอบที่มี ไม่ได้เพิ่มความต้องการใหม่

ชื่อ repo ไม่ตรงกับแอป ตามที่ `PRODUCT.md` บอกไว้ เกณฑ์นี้เป็นของแอปที่มีอยู่จริง

## เกณฑ์รับงาน (acceptance criteria)

| ข้อ | ต้องเป็นจริง | พิสูจน์ด้วย |
|---|---|---|
| AC-01 | รวมรายได้ ค่าใช้จ่าย และกำไรถูกต้อง | `__tests__/business.test.ts`: "sums revenue, expenses, profit, margin and active count" |
| AC-02 | ไม่รับจำนวนติดลบหรือผิดรูปแบบ | `__tests__/business.test.ts`: "rejects negatives, garbage and absurd values" |
| AC-03 | เป้าหมายที่ยังไม่ถึงไม่แสดง 100% | `__tests__/business.test.ts`: "never shows 100% for an unfinished goal" |
| AC-04 | ทุกหน้าเห็นข้อมูลชุดเดียวกัน | `__tests__/store.test.tsx`: "keeps every mounted screen in sync and clears only app keys" |
| AC-05 | เปิดข้อมูลไม่สำเร็จแล้วไม่เขียนทับของเดิม | `__tests__/store.test.tsx`: "never overwrites stored data after a failed load" |
| AC-06 | ไม่มีข้อมูลก็ยังแสดงหน้าได้ | `__tests__/DashboardScreen.test.tsx`: "shows empty states when nothing is stored" |

## นอกขอบเขต

การซิงก์ระหว่างเครื่อง และการเปลี่ยนชื่อ repo
