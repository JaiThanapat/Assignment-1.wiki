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

