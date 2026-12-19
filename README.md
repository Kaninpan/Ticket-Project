# 🎫 Ticket Project

[![Java 17](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)](https://www.java.com/)
[![Spring Boot 3.3.3](https://img.shields.io/badge/Spring_Boot-3.3.3-6DB33F?logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Spring Web MVC](https://img.shields.io/badge/Spring-Web_MVC-6DB33F?logo=spring&logoColor=white)](https://spring.io/)
[![Spring Data JPA](https://img.shields.io/badge/Spring-Data_JPA-6DB33F?logo=spring&logoColor=white)](https://spring.io/projects/spring-data-jpa)
[![Spring Security](https://img.shields.io/badge/Spring-Security-6DB33F?logo=springsecurity&logoColor=white)](https://spring.io/projects/spring-security)
[![Thymeleaf](https://img.shields.io/badge/Thymeleaf-3.1-005F0F?logo=thymeleaf&logoColor=white)](https://www.thymeleaf.org/)

**Database, Frontend & Export**

[![MariaDB](https://img.shields.io/badge/MariaDB-JDBC-003545?logo=mariadb&logoColor=white)](https://mariadb.org/)
[![HTML5](https://img.shields.io/badge/HTML5-Templates-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-Styles-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-Frontend-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![Apache POI](https://img.shields.io/badge/Apache_POI-5.2.3-1B6AC6)](https://poi.apache.org/)

**Build, Development & Testing**

[![Maven](https://img.shields.io/badge/Apache_Maven-Build-C71A36?logo=apachemaven&logoColor=white)](https://maven.apache.org/)
[![Maven Wrapper](https://img.shields.io/badge/Maven-Wrapper-C71A36?logo=apachemaven&logoColor=white)](https://maven.apache.org/wrapper/)
[![Spring Boot DevTools](https://img.shields.io/badge/Spring_Boot-DevTools-6DB33F?logo=springboot&logoColor=white)](https://docs.spring.io/spring-boot/reference/using/devtools.html)
[![Spring Boot Test](https://img.shields.io/badge/Spring_Boot-Test-6DB33F?logo=springboot&logoColor=white)](https://docs.spring.io/spring-boot/reference/testing/index.html)
[![Spring Security Test](https://img.shields.io/badge/Spring_Security-Test-6DB33F?logo=springsecurity&logoColor=white)](https://docs.spring.io/spring-security/reference/servlet/test/index.html)

โปรเจกต์นี้คือระบบแจ้งปัญหาการใช้งานสำหรับฝ่าย IT พัฒนาด้วย Java และ Spring Boot โดยผู้ใช้สามารถสมัครสมาชิก, ล็อกอิน, แจ้งปัญหา, แนบรูปภาพ, และติดตามสถานะงานได้ ส่วนผู้ดูแลระบบสามารถจัดการรายการแจ้งปัญหา, จัดการผู้ใช้, ดูสรุปบน Dashboard และส่งออกข้อมูลเป็นไฟล์ Excel ได้

## 🛠️ เทคโนโลยีที่ใช้

- `Java 17`
- `Spring Boot 3.3.3`
- `Spring Web` สำหรับทำเว็บแอปแบบ MVC
- `Spring Data JPA` สำหรับเชื่อมต่อและจัดการฐานข้อมูล
- `Spring Security` สำหรับระบบล็อกอินและกำหนดสิทธิ์ผู้ใช้
- `Thymeleaf` สำหรับแสดงผลหน้าเว็บฝั่ง Server
- `MariaDB` สำหรับฐานข้อมูลหลัก
- `Apache POI` สำหรับ Export ข้อมูลออกเป็นไฟล์ Excel
- `Maven` สำหรับจัดการ dependency และ build project
- `HTML / CSS / JavaScript` สำหรับหน้าบ้าน

## 🚀 ความสามารถหลักของระบบ

### 🧑‍💻 ฝั่งผู้ใช้งาน
- สมัครสมาชิกและเข้าสู่ระบบ
- แก้ไขข้อมูลโปรไฟล์
- แจ้งปัญหาการใช้งานผ่านฟอร์ม
- แนบรูปภาพประกอบปัญหาได้
- ดูประวัติการแจ้งปัญหาของตัวเอง
- ยกเลิกรายการแจ้งปัญหาได้ในบางสถานะ
- ดูหน้าสรุปสถานะงานและหน้าเนื้อหาเพิ่มเติม เช่น `Guide`, `FAQ`, `Use AI in Work`

### 🛡️ ฝั่งผู้ดูแลระบบ
- เข้าหน้า `Dashboard` เพื่อดูจำนวนงานตามสถานะ
- ดูรายการปัญหาทั้งหมด
- เปลี่ยนสถานะงานแจ้งปัญหา
- เพิ่มผู้ใช้งานจากหลังบ้าน
- ดูรายชื่อผู้ใช้ทั้งหมด
- แก้ไขข้อมูลผู้ใช้
- Export รายการปัญหาเป็น Excel
- Export รายชื่อผู้ใช้เป็น Excel

## 🔐 การกำหนดสิทธิ์ผู้ใช้

ระบบใช้ `Spring Security` แยกสิทธิ์หลักออกเป็น 2 ระดับ

- `Admin` เข้าถึงหน้า dashboard, จัดการผู้ใช้, จัดการปัญหา, และ export ข้อมูล
- `User` เข้าถึงหน้าหลัก, แจ้งปัญหา, ดูประวัติรายการของตัวเอง, และแก้ไขโปรไฟล์

รหัสผ่านถูกเข้ารหัสด้วย `BCrypt` ก่อนบันทึกลงฐานข้อมูล

## 📂 โครงสร้างการทำงานของโปรเจกต์

โปรเจกต์นี้เป็นรูปแบบ `Spring MVC`

- `controller` รับ request จากหน้าเว็บและจัดการ flow ของระบบ
- `service` รวม business logic เช่น สมัครสมาชิก, export excel, อัปเดตสถานะ
- `repository` ติดต่อฐานข้อมูลผ่าน JPA
- `entity` เป็น model ที่ mapping กับตารางในฐานข้อมูล
- `templates` เป็นหน้าเว็บ `Thymeleaf`
- `static` เก็บไฟล์ `CSS`, `JavaScript`, และรูปภาพ
- `uploads` ใช้เก็บไฟล์รูปที่ผู้ใช้แนบตอนแจ้งปัญหา

มีไฟล์ SQL ตัวอย่างอยู่ในโฟลเดอร์ [`filedb`](./filedb) สำหรับใช้ประกอบการสร้างฐานข้อมูล

## 🔑 บัญชีสำหรับทดสอบ

บัญชีสำหรับผู้ดูแลระบบ 
- Username: `admin`
- Password: `Ticket@rep0rt`

ผู้ใช้งานทั่วไปสามารถสมัครสมาชิกใหม่จากหน้า `register` ของระบบได้


