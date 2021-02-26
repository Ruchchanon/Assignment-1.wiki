ข้อ 5.1

1.ไป Download ไฟล์สำหรับเริ่ม Service Jenkins

2.จากนั้นไปยัง directory ที่เก็บไฟล์และ run cmd ที่ directory นั้น และใส่คำสั่ง $ java -jar jenkins.war

3.จากนั้นนำ password จากหน้า console มาใส่ และกรอกข้อมูลต่างๆของผู้ใช้ และ กดติดตั้ง

![](https://github.com/Ruchchanon/Assignment-1/blob/main/image_jenkins/5.1_1-3.png)

4.จากนั้นสร้างงานจาก jerkin ใส่ชื่อและเลือกลักษณะงาน
![](https://github.com/Ruchchanon/Assignment-1/blob/main/image_jenkins/5.1_4.png)


5.ในส่วน Source Code Management นี้จะนำ Repository URL จาก github มาใส่

6.และในที่ build triggers ในส่วน Poll SCM จะใส่ * * * * * และกด Save
![](https://github.com/Ruchchanon/Assignment-1/blob/main/image_jenkins/5.1_5-6.png)


7.จานั้นกด Build now และเช็คตรง Build History ว่ามี update หรือไม่ 
![](https://github.com/Ruchchanon/Assignment-1/blob/main/image_jenkins/5.1_7.png)


8.กดที่ workspace เพื่อตรวจสอบว่า Job นี้ได้ pull code ลงมาหรือไม่ ในที่นี้เป็นอันถูกต้อง
![](https://github.com/Ruchchanon/Assignment-1/blob/main/image_jenkins/5.1_8.png )

ข้อ 5.2

1.ทำการเขียน script ที่จะใช้ test ในที่นี้จะใช้ไฟล์ที่ชื่อ test.py
![](https://github.com/Ruchchanon/Assignment-1/blob/main/image_jenkins/5.2_1.png)

2.นำไฟล์อัพขึ้น repository 
![](https://github.com/Ruchchanon/Assignment-1/blob/main/image_jenkins/5.2_2.png)

3.ทำการ config ต่างๆเพื่อให้ทำการ complie code ให้ ซึ่งในจะใส่ช่อง Execute Windows batch command ว่า python test.py เพื่อให้ทำการ run ไฟล์
![](https://github.com/Ruchchanon/Assignment-1/blob/main/image_jenkins/5.2_3.png )

4.จากนั้นทำการ save และ กด Build now จะเห็นว่ามีไฟล์ test.py มาอยู่ใน workspace เรียบร้อย
![](https://github.com/Ruchchanon/Assignment-1/blob/main/image_jenkins/5.2_4.png )

5.ที่หน้า Build History เมื่อ click ดู build ล่าสุดและกด console output จะแสดงผลลัพธ์
![](https://github.com/Ruchchanon/Assignment-1/blob/main/image_jenkins/5.2_5.png)


ข้อ 5.3 และ 5.4


1.ทำการเขียน script ที่จะใช้ทดสอบ robot framework ในที่นี้จะใช้ไฟล์ที่ชื่อ test_robot.robot
![](https://github.com/Ruchchanon/Assignment-1/blob/main/image_jenkins/5.3-5.4_1.png)

2.สร้าง folder robotframework เพื่อเก็บ test_robot.robot  และอัพ folder ขึ้น repository 
![](https://github.com/Ruchchanon/Assignment-1/blob/main/image_jenkins/5.3-5.4_2.png)

![](https://github.com/Ruchchanon/Assignment-1/blob/main/image_jenkins/5.3-5.4_2_1.png)

3.ทำการ config ต่างๆเพื่อให้ทำการ complie code ให้ ซึ่งในจะใส่ช่อง Execute Windows batch command ว่า 
cd robotframework เพื่ออ้าง path
และrobot test_robot.robot เพื่อให้ทำการ run ไฟล์

![](https://github.com/Ruchchanon/Assignment-1/blob/main/image_jenkins/5.3-5.4_3.png )


4.จากนั้นทำการ save และ กด Build now จะเห็นว่ามี folder robotframework มาอยู่ใน workspace เรียบร้อย
![](https://github.com/Ruchchanon/Assignment-1/blob/main/image_jenkins/5.3-5.4_4.png)


5.ที่หน้า Build History เมื่อ click ดู build ล่าสุดและกด console output จะแสดงผลลัพธ์
![](https://github.com/Ruchchanon/Assignment-1/blob/main/image_jenkins/5.3-5.4_5.png )


