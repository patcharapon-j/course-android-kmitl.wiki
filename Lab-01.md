# คำสั่งที่ควรรู้ใน Terminal

`pwd` ดู path ปุัจจุบัน

`cd <path>` ไปยัง path นั้น

`ls` ดูไฟล์ทั้งหมดใน path ปัจจุบัน

`mkdir <name>` สร้าง Folder

`touch <name>` สร้างไฟล์

# การใช้งาน Git พื้นฐาน
การ Clone Repo หรือการดึงข้อมูลจาก Remote repository มาลงในเครื่องเรา

`git clone <html ของ repo>`

การเพิ่มไฟล์เข้าไปใน git ทั้งหมด

`git add .`
หมายเหตุ: ถ้ามีไฟล์ที่ไม่ต้องการให้แก้ไข .gitignore ก่อน

การยืนยันการทำงาน (Commit)

`git commit -m "หัวข้อ" -m "รายละเอียด"`

การส่ง Commit ขึ้นไปยัง remote repository

`git push`
