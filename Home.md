# วิธีติดตั้ง Jenkins
### 1. เริ่มจากติดตั้ง Java JDK Version 14  <br/>
### 2. ทำการติดตั้ง Jenkins ผ่าน Brew <br/>
### `brew install jenkins` <br/>
### 3. ทำการแก้ไข Config ของ Jenkins ก่อนโดยใช้ Terminal แล้วพิมพ์คำสั่งนี้ลงไป <br/>
### `sudo nano /usr/local/opt/jenkins-lts/homebrew.mxcl.jenkins-lts.plist` <br/>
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

#  เชื่อมต่อ Jenkins กับ Github เพื่อทำงานร่วมกัน
### 1. เปิดหน้าเริ่มต้นขึ้นมาแล้วทำการเลือก Create Job <br/>
![](https://github.com/JaiThanapat/Assignment-1/blob/main/image_jenkins/homepage.png) <br/>
### 2. ทำการสร้าง Project โดยตั้งชื่อตามต้องการ และเลือกเป็น Freestyle project <br/>
![](https://github.com/JaiThanapat/Assignment-1/blob/main/image_jenkins/creategit.png) <br/>
### 3. หลังจากติดตั้งเสร็จกดไปที่ Configure เพื่อเชื่อมต่อกับ Github <br/>
![](https://github.com/JaiThanapat/Assignment-1/blob/main/image_jenkins/gitproject.png) <br/>
