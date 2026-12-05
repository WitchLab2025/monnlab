# วิธีดูแล MonnLab

## เริ่มอัปโหลด

แตก ZIP ก่อน แล้วเปิดโฟลเดอร์ monnlab-github เลือกไฟล์และโฟลเดอร์ทั้งหมดข้างใน ลากไปหน้าที่กด uploading an existing file ไว้ แล้วกด Commit changes

ต้องเห็น index.html และ _config.yml อยู่ชั้นแรกของ repository พร้อมโฟลเดอร์ _layouts, _posts และ assets อย่าอัปโหลด ZIP ทั้งก้อน และอย่าครอบด้วยโฟลเดอร์ monnlab-github อีกชั้น

จากนั้น Settings > Pages > Source: Deploy from a branch > Branch: main > Folder: / (root) > Save รอ GitHub สร้างเว็บสำเร็จ ตรวจสถานะที่ Actions หากยังไม่ขึ้น

## แก้หน้าเว็บ

เปิดไฟล์ที่ต้องการใน GitHub แล้วกดรูปดินสอ Edit this file แก้ข้อความ และกด Commit changes เว็บจะอัปเดตหลัง GitHub สร้างเสร็จ

- about.md: ประวัติและข้อมูลติดต่อ
- research.md: งานวิจัย
- teaching.md: งานสอน
- publications.md: รายการตีพิมพ์
- index.html: หน้าแรก (มีแท็ก HTML จึงควรแก้เฉพาะข้อความ)
- assets/style.css: สีและรูปแบบ

ส่วนระหว่าง --- สองชุดบนสุดของไฟล์เป็นการตั้งค่า ควรคงไว้

## เพิ่มบทความ

1. เปิด POST-TEMPLATE.txt แล้วคัดลอกข้อความ
2. กลับหน้า Code กด Add file > Create new file
3. ตั้งชื่อ เช่น _posts/2026-12-06-observing-students.md
4. วางข้อความจากแม่แบบ แก้ title, date, category, description และเนื้อหา วันที่ในชื่อไฟล์กับ date ควรตรงกัน
5. กด Commit changes บทความจะขึ้นใน Blog และหน้าแรกอัตโนมัติหลังสร้างเว็บสำเร็จ

วันที่ในอนาคตจะยังไม่เผยแพร่ตามการตั้งค่าเริ่มต้นของ Jekyll และอาจต้องมีการสร้างเว็บใหม่เมื่อถึงวันนั้น

## แทรกรูป

อัปโหลดรูปไว้ใน assets เช่น plant.jpg แล้วใส่ในบทความว่า:

![คำอธิบายรูป]({{ '/assets/plant.jpg' | relative_url }})

## Markdown แบบง่าย

## หัวข้อย่อย

**ตัวหนา** และ *ตัวเอียง*

- รายการข้อแรก
- รายการข้อถัดไป

[ข้อความลิงก์](https://example.com)

## ก่อนเปิดให้คนอ่าน

ตรวจข้อมูลประวัติให้ถูกต้อง แทนข้อความรอข้อมูลใน Publications และตรวจร่างบทความ Welcome to MonnLab ก่อนเผยแพร่ เก็บเฉพาะข้อมูลที่ต้องการเปิดเผย เพราะ repository นี้เป็น Public

ยังไม่มีระบบล็อกอินเขียนแบบ WordPress แต่แก้ไฟล์ Markdown ผ่านหน้า GitHub ได้โดยไม่ต้องติดตั้งโปรแกรม
