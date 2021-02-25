# 1. วิธีติดตั้ง Jenkins
### 1. เริ่มจากติดตั้ง Java JDK Version 14  <br/>
### 2. ทำการติดตั้ง Jenkins ผ่าน Brew <br/>
### `brew install jenkins-lts` <br/>
### 3. ทำการแก้ไข Config ของ Jenkins ก่อนโดยใช้ Terminal แล้วพิมพ์คำสั่งนี้ลงไป <br/>
### `sudo nano /usr/local/opt/jenkins-lts/homebrew.mxcl.jenkins-lts.plist` <br/>
![](https://github.com/JaiThanapat/Assignment-1/blob/main/image_jenkins/editadd.png) <br/>
### แล้วทำการเปลี่ยน Port ให้เป็น 0.0.0.0 เพื่อให้สามารถเปิดใน localhost ได้ <br/>
### 4. ทำการเปิดใช้งาน Jenkins โดยใช้คำสั่งผ่าน Terminal <br/> 
### `brew services start jenkins-lts`
### 5. เปิด Browser แล้วใส่ URL เป็น **http://localhost:8080**
![](https://github.com/JaiThanapat/Assignment-1/blob/main/image_jenkins/Unlock.PNG) <br/>
### 6.เข้าไปยังโฟลเดอร์ initialAdminPassword เพื่อดูรหัสที่ใช้ในการปลดล็อค Jenkins <br/>
### 7.ทำการเลือก Install suggested plugins และรอจนกว่าจะติดตั้งเสร็จสิ้น <br/>
![](https://github.com/JaiThanapat/Assignment-1/blob/main/image_jenkins/install.png)<br/>
### 8. ทำการสร้าง User เพื่อให้เป็น Admin ในการใช้งานและจัดการต่างๆภายใน Jenkins<br/>
![](https://github.com/JaiThanapat/Assignment-1/blob/main/image_jenkins/user.png)<br/>
### 9. กดยืนยันและสามารถเริ่มใช้งาน Jenkins ได้<br/>
![](https://github.com/JaiThanapat/Assignment-1/blob/main/image_jenkins/start.png)

***

# 2. Jenkins สามารถ Pull code จาก GitHub ได้
### 1. เปิดหน้าเริ่มต้นขึ้นมาแล้วทำการเลือก Create Job <br/>
![](https://github.com/JaiThanapat/Assignment-1/blob/main/image_jenkins/homepage.png) <br/>
### 2. ทำการสร้าง Project โดยตั้งชื่อตามต้องการ และเลือกเป็น Freestyle project <br/>
![](https://github.com/JaiThanapat/Assignment-1/blob/main/image_jenkins/creategit.png) <br/>
### 3. หลังจากติดตั้งเสร็จกดไปที่ Configure เพื่อเชื่อมต่อกับ Github <br/>
![](https://github.com/JaiThanapat/Assignment-1/blob/main/image_jenkins/gitproject.png) <br/>
### 4. เลือกหัวข้อ Source Code Management และเลือก Git หลังจากนั้นก็ทำการใส่ลิ้ง Repository ของ Github ที่เราต้องการ <br/>
![](https://github.com/JaiThanapat/Assignment-1/blob/main/image_jenkins/robotgit.png) <br/>
### 5. ทำการเพิ่ม User โดยที่เป็นอันเดียวกับที่เป็นเจ้าของ ของ Github ที่ได้ทำการดึงมาใช้งาน <br/>
![](https://github.com/JaiThanapat/Assignment-1/blob/main/image_jenkins/adduser.png) <br/>
### 6. เมื่อทำการตั้งค่าเสร็จแล้ว กลับมาที่หน้าเริ่มต้นและกดคำสั่ง Build Now เพื่อทำการเริ่มทำงาน <br/>
![](https://github.com/JaiThanapat/Assignment-1/blob/main/image_jenkins/gitproject.png) <br/>
### สามารถเข้าไปดูการทำงานได้ตรง Console Output  <br/>
![](https://github.com/JaiThanapat/Assignment-1/blob/main/image_jenkins/gitconsole.png)  <br/>
### 7. เมื่อลองเข้ามาดูใน Workspace ก็จะเห็นไฟล์ที่อยู่ภายใน Github ที่เราได้ใส่ไปในตอนแรก   <br/>
![](https://github.com/JaiThanapat/Assignment-1/blob/main/image_jenkins/gitworkspace.png)  <br/>

***

# 3. Jenkins สามารถ Compile code ที่เขียนด้วยภาษาต่างๆ เช่น ภาษา Python ได้โดยอัตโนมัติ <br/>
### 1. ทำการเลือก Plug-in Manager แล้วทำการค้นหา Python เพื่อทำการติดตั้งลงใน Jenkins <br/> 
![](https://github.com/JaiThanapat/Assignment-1/blob/main/image_jenkins/pluginpython.png)<br/> 
### สามารถตรวจสอบได้ว่าติดตั้งสำเร็จแล้วจากหน้า Update Center <br/>
![](https://github.com/JaiThanapat/Assignment-1/blob/main/image_jenkins/installplugin.png)<br/> 
### 2. ทำการสร้าง Project โดยเลือกเป็น Freestyle project <br/> 
![](https://github.com/JaiThanapat/Assignment-1/blob/main/image_jenkins/pythonproject.png)<br/> 
### 3. ทำการสร้างไฟล์ .py ไว้ภายในเครื่องและเขียนคำสั่งง่ายๆลงไปเพื่อใช้ในการทดสอบ <br/> 
![](https://github.com/JaiThanapat/Assignment-1/blob/main/image_jenkins/pyfile.png) <br/> 
### 4. ทำการเข้า Configure แล้วมาที่หัวข้อ Build ทำการสร้าง Execute Python script ขึ้นมาและ Execute Shell <br/> 
![](https://github.com/JaiThanapat/Assignment-1/blob/main/image_jenkins/buildpython.png) <br/> 
### 5. ทำการใส่คำสั่งทดสอบแบบง่ายๆดังนี้ <br/>
### ภายใน Execute Shell <br/> `#!/bin/sh` <br/> `python ที่อยู่ของไฟล์ .py` <br/>
### ภายใน Execute Python script <br/> `print("Hello From Jenkins")` <br/>
![](https://github.com/JaiThanapat/Assignment-1/blob/main/image_jenkins/codepython.png)
### 6. ทำการกด Build Now และเข้ามาดูภายใน Console Output <br/>
![](https://github.com/JaiThanapat/Assignment-1/blob/main/image_jenkins/consolepython.png) <br/>
### จะเห็นได้ว่ามีการแสดงคำสั่งทั้งทีมาจากตัวเครื่องโดยผ่าน Shell Command และ ผ่านโดยตัว Coding ภายใน Jenkins <br/>

***
# 4. Jenkins สามารถทำงานร่วมกับ Robotframework เพื่อทำการทดสอบระดับ UAT บน Web application ได้
## 4.1 การติดตั้ง Robot framework plugin ให้สามารถดูผลลัพธ์การทดสอบของ Robot framework ได้
### 1. ทำการเข้าไปใน Plug-in Manager แล้วทำการค้นหาคำว่า Robot และทำการติดตั้ง <br/>
![](https://github.com/JaiThanapat/Assignment-1/blob/main/image_jenkins/installplugrobot.png) <br/>
### 2.ตรวจสอบว่าติดตั้งเสร็จสิ้นแล้ว <br/>
![](https://github.com/JaiThanapat/Assignment-1/blob/main/image_jenkins/pluginrobot.png) <br/>
## 4.2 ขั้นตอนการทำให้ Jenkins สามารถทำงานร่วมกับ Robotframework และตั้งค่าเพื่อให้แสดงผลลัพธ์การทดสอบได้ <br/>
### 1. ทำการสร้าง Project โดยเลือกเป็น Freestyle project <br/>
![](https://github.com/JaiThanapat/Assignment-1/blob/main/image_jenkins/projectrobot.png) <br/>
### 2. ทำการเชื่อมต่อกับ Github ที่มีโค้ดของ Robotframework อยู่เพื่อดึงมาใช้งาน <br/>
![](https://github.com/JaiThanapat/Assignment-1/blob/main/image_jenkins/robotgit.png) <br/>
### 3. ทำการตั้งค่าผลลัพธ์ที่ออกมาจาก Robotframework  <br/>
![](https://github.com/JaiThanapat/Assignment-1/blob/main/image_jenkins/robotoutput.png) <br/>
### 4. ทำการกด Build now เพื่อเริ่มทำงานและสามารถดูการทำงานได้จาก Console Output <br/>
![](https://github.com/JaiThanapat/Assignment-1/blob/main/image_jenkins/robotconsole.png) <br/>
### 5. หากต้องการดูในรูปแบบของกราฟให้กดเลือก Robot Result <br/>
![](https://github.com/JaiThanapat/Assignment-1/blob/main/image_jenkins/robotresult.png) <br/>
![](https://github.com/JaiThanapat/Assignment-1/blob/main/image_jenkins/robotresult2.png) <br/>

***
# ภาพสรุปการทำงานโดย Jenkins ทั้ง 3 วิธีการ <br/>
![](https://github.com/JaiThanapat/Assignment-1/blob/main/image_jenkins/totaljob.png)
