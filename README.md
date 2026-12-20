# TRICIFIX — Zero-Trust API Gateway & Reverse Proxy

โครงงานรายวิชาการเขียนโปรแกรมเชิงวัตถุ (Object-Oriented Programming)

TRICIFIX เป็นระบบ **API Gateway แบบ Zero-Trust** ที่ทำหน้าที่เป็น Reverse Proxy
คั่นกลางระหว่างผู้เรียกใช้บริการ (Client) กับเซิร์ฟเวอร์ปลายทาง (Upstream Origin)
ทุกคำขอจะต้องผ่านสายพานการตรวจสอบนโยบายความปลอดภัยฝั่งเซิร์ฟเวอร์ก่อนเสมอ
ไม่มีคำขอใดได้รับความไว้วางใจโดยปริยาย

---

## 1. วัตถุประสงค์ของโครงงาน

1. ประยุกต์หลักการเชิงวัตถุ (Abstraction, Encapsulation, Inheritance, Polymorphism)
   กับงานด้านความมั่นคงปลอดภัยของระบบเครือข่ายจริง
2. ออกแบบสายพานประมวลผลคำขอ (Request Pipeline) ที่ขยายนโยบายใหม่ได้โดยไม่แก้โค้ดเดิม
   ตามหลัก Open/Closed Principle
3. พิสูจน์การทำงานด้วยการทดสอบอัตโนมัติและการยิงคำขอจริงผ่านเครือข่าย

## 2. ขอบเขตของระบบ

- ตรวจจับและปิดกั้นการโจมตีระดับ Application Layer (Layer 7): SQL Injection,
  Cross-Site Scripting, Path Traversal, OS Command Injection
- จำกัดอัตราการเรียกใช้ (Rate Limiting) และกักกันผู้บุกรุกอัตโนมัติ (Auto-Quarantine)
- ควบคุมสิทธิ์การเข้าถึงตามบทบาท (Role-Based Access Control): Admin / Auditor / User
- ตัดวงจรอัตโนมัติเมื่อปลายทางล่ม (Circuit Breaker) และลงนามคำขอด้วย HMAC-SHA256
- บันทึกหลักฐานการเข้าถึงทั้งหมดลงฐานข้อมูลถาวร (Audit Trail)

---

## 3. สถาปัตยกรรมเชิงวัตถุ

```text
        Client Request
              |
              v
     +------------------+
     |   GatewayProxy   |  extends NetworkComponent
     +------------------+
              |
              v   (Strategy Pattern : Polymorphic evaluate())
   +--------------------------------------------------+
   |            SecurityPolicy  (abstract)             |
   +--------------------------------------------------+
   | IpBlacklistPolicy | RateLimitingPolicy            |
   | RoleAccessPolicy  | WafInspectionPolicy           |
   +--------------------------------------------------+
              |
              v
      SecurityVerdict  ->  ALLOW / DENY / THROTTLE
              |
       +------+-------------------------+
       |                                |
       v                                v
   TrafficLog (persist)        ThreatQuarantine / CircuitBreaker
       |
       v
  Upstream Origin (signed with HMAC-SHA256)
```

### หลักการ OOP ที่ใช้

| หลักการ | การนำไปใช้ในโครงงาน |
| --- | --- |
| Abstraction | `SecurityPolicy` กำหนดสัญญา `evaluate(request)` โดยไม่ผูกกับวิธีตรวจสอบใด ๆ |
| Inheritance | `GatewayProxy` สืบทอดคุณสมบัติร่วมจาก `NetworkComponent` |
| Polymorphism | Gateway วนเรียก `evaluate()` ผ่านตัวแปรชนิดแม่ แต่ละนโยบายตอบสนองต่างกัน |
| Encapsulation | `CircuitBreaker`, `ThreatQuarantine`, `TrafficLog` ซ่อนสถานะภายในไว้ทั้งหมด |
| Composition | Gateway ประกอบนโยบายเป็นรายการ จึงเพิ่ม/ถอดนโยบายได้โดยไม่แก้แกนกลาง |

---

## 4. โครงสร้างซอร์สโค้ด

```text
src/
  domain/                      แกนกลางเชิงวัตถุ (ไม่ผูกกับ UI หรือฐานข้อมูล)
    network-component.ts       คลาสฐานของอุปกรณ์เครือข่าย
    gateway-proxy.ts           สายพานประมวลผลคำขอหลัก
    security-policy.ts         คลาสนามธรรมของนโยบายความปลอดภัย
    policies/                  นโยบายรูปธรรมทั้งสี่ชนิด
    circuit-breaker.ts         สถานะ Closed / Open / Half-Open
    threat-quarantine.ts       กลไกกักกันผู้บุกรุกแบบ Fail2ban
    traffic-log.ts             บันทึกการจราจรและคำตัดสิน
    gateway.test.ts            ชุดทดสอบแกนกลาง
  lib/gateway/                 ชั้นบริการ สัญญาข้อมูล และคลังข้อมูลถาวร
  routes/                      หน้าเว็บและปลายทาง HTTP ของ Reverse Proxy
  components/gateway/          แดชบอร์ดศูนย์ปฏิบัติการความปลอดภัย
```

---

## 5. วิธีติดตั้งและใช้งาน

ต้องมี Node.js เวอร์ชัน 20 ขึ้นไป

```sh
npm install        # ติดตั้งไลบรารีที่จำเป็น
npm run dev        # เปิดระบบในโหมดพัฒนา (http://localhost:8080)
npm test           # รันชุดทดสอบอัตโนมัติทั้งหมด
npm run build      # สร้างไฟล์สำหรับนำขึ้นใช้งานจริง
```

ไฟล์ตั้งค่าการเชื่อมต่อฐานข้อมูลอยู่ในไฟล์ `.env`
(ไม่ได้แนบมากับไฟล์ส่งงานด้วยเหตุผลด้านความปลอดภัย)

---

## 6. การทดสอบและผลลัพธ์

ชุดทดสอบอัตโนมัติครอบคลุมนโยบายความปลอดภัยทุกชนิด กลไกกักกัน และการตัดวงจร

การทดสอบยิงคำขอจริงผ่าน Reverse Proxy:

| กรณีทดสอบ | ผลลัพธ์ที่ได้ | คำตัดสิน |
| --- | --- | --- |
| คำขอปกติ | HTTP 200 | ALLOW |
| SQL Injection | HTTP 403 | DENY |
| Cross-Site Scripting | HTTP 403 | DENY |
| Path Traversal | HTTP 403 | DENY |
| ยิงถี่เกินเพดาน | HTTP 429 | THROTTLE |

---

## 7. ข้อจำกัดและข้อเสนอแนะในการพัฒนาต่อ

- สถานะการจำกัดอัตราและการตัดวงจรเก็บในหน่วยความจำของเซิร์ฟเวอร์เดียว
  หากขยายเป็นหลายโหนดควรย้ายไปใช้หน่วยความจำร่วม เช่น Redis
- ระบบป้องกันการโจมตีระดับแอปพลิเคชัน (Layer 7)
  ส่วนการโจมตีแบบถล่มปริมาณข้อมูล (Layer 3/4) ต้องอาศัยการป้องกันที่ชั้นผู้ให้บริการเครือข่าย
- เซิร์ฟเวอร์ปลายทางควรรับเฉพาะคำขอที่มีลายเซ็น HMAC ของเกตเวย์
  เพื่อป้องกันการเรียกข้ามเกตเวย์โดยตรง

---

## 8. เทคโนโลยีที่ใช้

TypeScript · React · TanStack Start · Tailwind CSS · PostgreSQL · Vitest
