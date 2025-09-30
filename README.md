# 📦 ProjectCs-SpringBoot-main - Software Rental Web

ระบบเว็บไซต์ให้เช่าโปรแกรมออนไลน์ พัฒนาด้วย **Java Spring Boot**  
รองรับการสมัครสมาชิก, ซื้อโปรแกรม, เช่าโปรแกรม, อัปโหลดสลิป, ตรวจสอบสลิปด้วย SlipOK API, และระบบหลังบ้านสำหรับผู้ดูแล

---

## 📌 ฟีเจอร์หลัก

- 👥 ระบบสมัครสมาชิก / ล็อกอิน / ล็อกเอาท์
- 🔐 การเข้ารหัสรหัสผ่านแบบ SHA-256
- 💳 เติมเงินผ่านระบบตรวจสอบสลิป (SlipOK API)
- 💼 เช่าและซื้อโปรแกรมแบบมีวันหมดอายุ
- 📁 ดาวน์โหลดไฟล์โปรแกรมเฉพาะคนที่เช่า
- 🧑‍💻 ระบบผู้ดูแลเพิ่ม/ลบ/แก้ไขโปรแกรมและหมวดหมู่
- 📊 แสดงจำนวนผู้ใช้ในระบบ
- 🔎 ระบบค้นหา/กรองโปรแกรมจากสถานะ (Active, Disable)
- 🧾 ระบบตรวจสอบสลิปผ่าน SlipOK API (พร้อมตรวจสอบชื่อบัญชีผู้รับ)
- 📂 อัปโหลดไฟล์สลีปเติมเงิน 300MB

---

## 🛠 เทคโนโลยีที่ใช้

| ด้าน        | รายละเอียด                                                |
|-------------|-------------------------------------------------------------|
| 🔧 Backend  | Java 17, Spring Boot, Spring MVC, Spring Security          |
| 🗄 Database | XAMPP MySQL (JPA / Hibernate)                              |
| 🌐 View     | Thymeleaf + HTML5                                          |
| 🔐 API      | [SlipOK API](https://slipok.com/) สำหรับตรวจสอบสลิป        |
| 🖥 IDE       | IntelliJ IDEA                                               |

---



## 🗄️ การตั้งค่าฐานข้อมูล

1. เปิด **XAMPP Control Panel** แล้วเปิด MySQL
2. เข้า phpMyAdmin
3. สร้างฐานข้อมูลชื่อ projectcs
4. Import ไฟล์ projectcs.sql ที่อยู่ในโฟลเดอร์ database/ ดังนี้:

    - ใช้ **phpMyAdmin**:
      > ไปที่ฐานข้อมูล projectcs → เลือกแท็บ Import → เลือกไฟล์ projectcs.sql → กด Go ✅

---

## ⚙️ การติดตั้งและรันโปรเจกต์

1. Clone โปรเจกต์นี้:
   bash
   git clone https://github.com/0xPunnawit/ProjectCs-SpringBoot.git

# Database
และไปที่ src/main/resources/application.properties ให้ใส่ ชื่อ database และ รหัสผ่านของคุณ
- spring.datasource.username=your_mysql_username
- spring.datasource.password=your_mysql_password

# SlipOK API
และใส่ api ของ slip ok ของคุณ
- slipok.api.url=https://your-slipok-api.com
- slipok.api.key=your_api_key

รันโปรเจกต์ผ่าน IntelliJ IDEA
เปิดไฟล์ TutorialsEomApplication.java
คลิกขวา → เลือก Run

เปิดเว็บผ่านเบราว์เซอร์
http://localhost:8080

# Account users ชื่อผู้ใช้กับแอดมินเหมือนกัน
- person -> username: AA1 password: AA1
- admin -> username: admin01  password: admin01

## Use Case Diagram
![Use Case Diagram](assets/use-case-diagram/use-case.png)
> แสดงภาพรวมของระบบเช่าโปรแกรม โดยผู้ใช้สามารถสมัครสมาชิก, เช่าโปรแกรม, และเติมเงินผ่าน SlipOK API
> ส่วนผู้ดูแลระบบสามารถจัดการข้อมูลโปรแกรมและตรวจสอบธุรกรรมได้

## ER Diagram
![ER Diagram](assets/er-diagram/er-diagram.png)
> แสดงโครงสร้างฐานข้อมูลของระบบเช่าโปรแกรม  
> โดยมีการเชื่อมโยงข้อมูลผู้ใช้ (users), โปรแกรม (products), การสั่งซื้อ (orders), การเช่า (user_products) และธุรกรรมการชำระเงิน (transactions)  
> เพื่อให้ระบบสามารถตรวจสอบสิทธิ์การใช้งานและสถานะการเช่าได้ครบถ้วน

## Sequence Diagrams

แสดงลำดับการทำงานของระบบเช่าโปรแกรมในแต่ละกระบวนการ ตั้งแต่การสมัครสมาชิกจนถึงการตรวจสอบสถานะการเช่า  
ระบบถูกแบ่งเป็น 3 ส่วนหลัก ได้แก่ **Website Interface**, **Backend Server**, และ **Database**  
ในบางกรณีมีการเชื่อมต่อกับ **SlipOK API** เพื่อยืนยันการชำระเงิน

---

### 🧍‍♂️ สมัครสมาชิก (Register)
![Register Sequence](assets/sequence-diagram/register.png)

> ผู้ใช้กรอกข้อมูลสมัครสมาชิกผ่านหน้าเว็บ → เว็บไซต์ส่งข้อมูลไปยัง Backend Server เพื่อตรวจสอบว่ามีบัญชีนี้อยู่แล้วหรือไม่  
> หากยังไม่เคยมีในระบบ → Backend จะบันทึกข้อมูลใหม่ลงฐานข้อมูลและส่งข้อความกลับว่า “สมัครสมาชิกสำเร็จ”

---

### 🔐 เข้าสู่ระบบ (Login)
![Login Sequence](assets/sequence-diagram/login.png)

> ผู้ใช้กรอกชื่อผู้ใช้และรหัสผ่าน → ระบบตรวจสอบข้อมูลในฐานข้อมูล  
> หากถูกต้อง ระบบแจ้ง “เข้าสู่ระบบสำเร็จ” และนำผู้ใช้เข้าสู่หน้า Home  
> หากไม่ถูกต้อง ระบบแจ้งเตือนว่า “ชื่อผู้ใช้หรือรหัสผ่านไม่ถูกต้อง”

---

### 🧾 ดูรายการโปรแกรม (View Program List)
![View Program Sequence](assets/sequence-diagram/view-product.png)

> ผู้ใช้เข้าหน้ารายการโปรแกรม → Website ส่งคำขอไปยัง Backend เพื่อดึงข้อมูลโปรแกรมทั้งหมดจากฐานข้อมูล  
> จากนั้น Backend ส่งข้อมูลกลับมาให้เว็บไซต์แสดงผลให้ผู้ใช้เลือกชมได้

---

### 💰 เติมเงิน (Top-up)
![Top-up Sequence](assets/sequence-diagram/top-up.png)

> ผู้ใช้อัปโหลดสลิปการเติมเงิน → Backend ตรวจสอบรูปแบบไฟล์ → หากถูกต้องจะส่งข้อมูลไปตรวจสอบผ่าน SlipOK API  
> เมื่อ SlipOK ยืนยันผล ระบบจะอัปเดตยอดเงินในฐานข้อมูลและแจ้งว่า “เติมเงินสำเร็จ”  
> หากตรวจสอบไม่ผ่าน ระบบจะแจ้งว่า “ตรวจสอบสลิปไม่สำเร็จ”

---

### 🧑‍💻 เช่าโปรแกรม (Rent Program)
![Rent Program Sequence](assets/sequence-diagram/choose-to-rent.png)

> ผู้ใช้เลือกโปรแกรมที่ต้องการเช่า → Backend ตรวจสอบยอดเงินในกระเป๋า  
> หากมียอดเงินเพียงพอ ระบบจะบันทึกข้อมูลการเช่าและอัปเดตยอดเงิน  
> หากยอดเงินไม่พอ ระบบจะแจ้งว่า “ยอดเงินไม่เพียงพอ”

---

### 📊 ตรวจสอบสถานะการเช่า (Check Rent Status)
![Check Status Sequence](assets/sequence-diagram/check-status.png)

> ผู้ใช้ตรวจสอบสถานะการเช่า → Backend ดึงข้อมูลสถานะจากฐานข้อมูล  
> หากยังไม่หมดอายุ ระบบแจ้งว่าสามารถดาวน์โหลดได้  
> หากหมดอายุ ระบบแจ้งว่า “หมดอายุ ไม่มีสิทธิ์ดาวน์โหลด”
