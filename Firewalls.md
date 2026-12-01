# [Ratchatapol Phuangamphan](https://ratchata2548.github.io/Firewalls/)

## Firewalls

> Int'l Computer Security Day — Ratchatapol Phuangamphan

## 1. Keyword

- **Firewalls**

## 2. Definition

- Devices that enforce administrative security policies by filtering incoming traffic based on a set of rules.
- Preventive control designed to enforce policies on traffic entering and exiting a network zone.

## 3. คำแปลด้วย GenAI

- **Claude (Anthropic):** อุปกรณ์หรือระบบรักษาความปลอดภัยเครือข่ายที่ทำหน้าที่ควบคุมและกรองการรับส่งข้อมูล โดยใช้กฎที่กำหนดไว้เพื่ออนุญาตหรือปฏิเสธ Traffic ที่เข้าหรือออกจากเครือข่าย
- **ChatGPT (OpenAI):** ระบบควบคุมความปลอดภัยที่ทำหน้าที่ตรวจสอบและกรอง Traffic ระหว่างเครือข่าย โดยพิจารณาตามนโยบายและกฎที่กำหนดไว้ เพื่อป้องกันการเข้าถึงที่ไม่ได้รับอนุญาตและลดความเสี่ยงจากภัยคุกคามทางเครือข่าย

## 4. ตัวอย่าง

### Blocking Unauthorized Access

ผู้ใช้ภายนอกพยายามเชื่อมต่อเข้ากับระบบภายในของบริษัทผ่าน Port ที่ไม่ได้รับอนุญาต โดย Firewalls ตรวจสอบ Traffic แล้วพบว่า Port ดังกล่าวไม่ได้อยู่ในกฎที่อนุญาต จึง Block การเชื่อมต่อ ทำให้ผู้ใช้รายนั้นไม่สามารถเข้าถึงระบบผ่าน Port นั้นได้

## 5. ภาพรวมการทำงาน

![Firewalls Overview](images/firewalls-overview.svg)

## แหล่งอ้างอิง

- [ISC2 CISSP Student Glossary](https://www.isc2.org/certifications/cissp/cissp-student-glossary)
- [CompTIA Platform — 5.2.4](https://platform.comptia.org/v6_0_751/index.html/productviewer/1417/5.2.4/00000000-0000-0000-0000-000000000000/)
