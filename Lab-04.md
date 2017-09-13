# สิ่งที่เรียน
## Intent
เป็นสิ่งที่ใช้ในการย้าย และ ส่งข้อมูล ไปยัง Activity อื่น ๆ และ ยังสามารถใช้ส่งข้อมูลไปให้แอพพลิเคชั่นอื่นได้ด้วย
Intent สามารถแบ่งออกได้เป็น 2 ประเภท คือ
### Explicit Intent
เป็น Intent ที่ส่งไปยัง Activity อื่นที่เฉพาะเจาะจง

`Intent intent = new Intent(FirstActivity.this, SecondActivity.class);`
### Implicit Intent
เป็น Intent ที่ระบุคุณลักษณะของข้อมูลที่ส่งไป แล้วให้ Android System เป็นคนจัดการต่อ<br>
`Intent intent = new Intent(Intent.ACTION_SEND);`<br>
`intent.setType("text/plain");`<br>
`startActivity(intent);`

## Extra
เป็นข้อมูลที่เราส่งพร้อมไปกับ Intent ซึ่งสามารถมีได้หลายอย่าง และ หลายประเภท

# การบ้านทำที่ส่ง
## ของสัปดาห์นี้
* แชร์ภาพทั้งหน้าจอโดยใช้ Implicit Intent
* ขอ Permission (Write External Storage) เมื่อกดปุ่ม Share
## เพิ่มเติมจากสัปดาห์ที่แล้ว
* Refactor โค้ด
* เพิ่มการ Undo