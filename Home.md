ข้อ 5.1

1.ไป Download ไฟล์สำหรับเริ่ม Service Jenkins

2.จากนั้นไปยัง directory ที่เก็บไฟล์และ run cmd ที่ directory นั้น และใส่คำสั่ง $ java -jar jenkins.war

3.จากนั้นนำ password จากหน้า console มาใส่ และกรอกข้อมูลต่างๆของผู้ใช้ และ กดติดตั้ง

![](https://github.com/Ruchchanon/Assignment-1/blob/main/image_jenkins/5.1_1-3.png)

4.จากนั้นสร้างงานจาก jerkin ใส่ชื่อและเลือกลักษณะงาน


5.ในส่วน Source Code Management นี้จะนำ Repository URL จาก github มาใส่
6.และในที่ build triggers ในส่วน Poll SCM จะใส่ * * * * * และกด Save


7.จานั้นกด Build now และเช็คตรง Build History ว่ามี update หรือไม่ 


8.กดที่ workspace เพื่อตรวจสอบว่า Job นี้ได้ pull code ลงมาหรือไม่ ในที่นี้เป็นอันถูกต้อง
