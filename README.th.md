# PlantIDCare

[English](README.md)

PlantIDCare คือโปรโตไทป์ Design Component สำหรับระบุชนิดต้นไม้และวางแผนการดูแล เน้นหน้าจอมือถือ แอปจำลอง flow การสแกนด้วย AI จากนั้นแสดงผลการระบุ วิธีดูแล ตารางรดน้ำ รายการสวนของฉัน การแจ้งเตือน ตั้งค่า และ state ว่างหรือผิดพลาด

โปรโตไทป์นี้เป็นงานส่งต่อสำหรับการพัฒนาต่อเป็น React และ PWA ในอนาคต ยังไม่ได้รันโมเดล vision จริง

## หมายเหตุเกี่ยวกับ AI

แอปปัจจุบันเป็นโปรโตไทป์กดได้จริง กล้อง การระบุชนิดด้วย AI ค่า confidence การแจ้งเตือน โหมดออฟไลน์ และการเทียบฐานข้อมูลพรรณไม้เป็นการจำลองทั้งหมด ชื่อต้นไม้ วิธีดูแล และตารางดูแลเป็นข้อมูลตัวอย่างเพื่อรีวิวผลิตภัณฑ์ ไม่ควรใช้แทนคำแนะนำจากผู้เชี่ยวชาญด้านพืช

## สิ่งที่อยู่ในโปรเจกต์

| ไฟล์ | หน้าที่ |
| --- | --- |
| `PlantIDCare App.dc.html` | โปรโตไทป์ไฟล์เดียวที่เปิดใช้งานได้ มี flow หลักและ local state |
| `PlantIDCare Directions.dc.html` | บอร์ดสำรวจดีไซน์ แสดงสองทิศทางภาพ |
| `assets/plants/` | รูปต้นไม้สำหรับโปรโตไทป์และบอร์ด direction |
| `support.js` | runtime ของ Design Component ที่จำเป็นต่อไฟล์ HTML |
| `screenshots/` | ภาพหน้าจอที่ render ใหม่สำหรับ README และการส่งต่อทีมพัฒนา |

## Flow หลัก

1. เริ่มจาก onboarding
2. เปิดสวนของฉันและดูต้นไม้ที่ถึงกำหนดรดน้ำ
3. เปิดหน้ากล้อง
4. รัน animation ระบุชนิดแบบจำลอง
5. ดูผลลัพธ์ ค่า confidence และคำแนะนำการดูแล
6. เพิ่มต้นไม้เข้าสวนของฉัน
7. รดน้ำ แก้ไข กด favorite หรือลบต้นไม้
8. เปิดตั้งค่า สลับภาษา toggle สถานะ reminder และ offline demo หรือ reset ข้อมูลตัวอย่าง

## ฟีเจอร์ในโปรโตไทป์

- Flow 11 หน้าจอ ครอบคลุม onboarding, auth, garden, camera, identifying, result, detail, add หรือ edit, settings, empty state และ error state
- Copy ไทยและอังกฤษ บันทึกภาษาที่เลือกใน `localStorage` ชื่อ `plantidcare_lang`
- ข้อมูลสวนบันทึกใน `localStorage` ชื่อ `plantidcare_v1`
- Direction B, Soft Care, เป็นทิศทางหลักของแอป
- บอร์ด direction เปรียบเทียบ Botanical Reference และ Soft Care
- รูปตัวอย่างมี monstera, snake plant, spider plant, haworthia, peace lily และ potting soil

## ภาพหน้าจอ

| หน้าแรกของแอป | ภาพรวมดีไซน์ |
| --- | --- |
| ![หน้าแรก PlantIDCare](screenshots/plant-id-care-app-home-th.png) | ![ภาพรวมดีไซน์ PlantIDCare](screenshots/plant-id-care-design-overview-th.png) |

| บอร์ด Direction TH | บอร์ด Direction EN |
| --- | --- |
| ![บอร์ด direction ภาษาไทย](screenshots/plant-id-care-directions-th.png) | ![บอร์ด direction ภาษาอังกฤษ](screenshots/plant-id-care-directions-en.png) |

## วิธีเปิดใช้งาน

เปิด `PlantIDCare App.dc.html` หรือ `PlantIDCare Directions.dc.html` ในเบราว์เซอร์รุ่นใหม่ได้ทันที ไม่ต้องติดตั้งหรือ build

## ข้อมูลและข้อจำกัด

- การระบุชนิดด้วย AI และการเทียบฐานข้อมูลพรรณไม้เป็นการจำลอง
- หน้ากล้องเป็นหน้าจอโปรโตไทป์ที่ใช้ภาพตัวอย่างในโปรเจกต์
- การแจ้งเตือนและโหมดออฟไลน์เป็น state ของ UI ยังไม่ใช่ service ของ PWA จริง
- ยังไม่รวม service worker, push notification, desktop companion, vision model integration และฐานข้อมูลพรรณไม้สำหรับ production
- รูปต้นไม้ที่ bundled มาเป็น prototype assets ควรตรวจสอบสิทธิ์สื่ออีกครั้งก่อนใช้ในผลิตภัณฑ์จริง

## หมายเหตุสำหรับการพัฒนาต่อ

ก่อนใช้งานจริงควรเชื่อมต่อ vision model, ฐานข้อมูลพรรณไม้, flow อัปโหลดภาพ, privacy control, service worker, notification permission, accessibility review และการตรวจสอบคำแนะนำการดูแล
