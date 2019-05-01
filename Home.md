 # Project Introduction
สวัสดีครับ พวกเรากลุ่ม 4 Yod Kuman ขอเสนอโปรเจค "Weather Today" โดยเป็นโปรเจค Microcontroller Arduino เกี่ยวกับ การพยากรณ์อุณหภูมิ สภาพฝนฟ้าอากาศในแต่ละวัน โดยมีการแจ้งเตือนผ่านระบบLine หลักการทำงาน มาจากระบบSensor ตรวจจับอุณหภูมิ ความชื้น และปริมาณน้ำฝน ในขณะนั้นซึ่งตัว
ผลิตภัณฑ์ในโปรเจคของเรานั้นมีชื่อว่า "Intelligent Weather Box" สิ่งนี้เป็นสิ่งที่เป็นประโยชน์ต่อผู้ใช้งานเป็นอย่างมาก ทำให้ผู้ใช้งานสามารถรู้อุณหภูมิ ความชื้น 
ในทุกๆเวลาตามที่เรากำหนดจะให้แจ้งเตือนแล้ว ยังสามรถรู้ได้ว่าฝนกำลังจะตกหรือไม่ และแจ้งเตือนผู้ใช้งานเมื่อฝนตกผ่านระบบLine ซึ่งสะดวกต่อผู้ใช้งานในปัจจุบัน
![](https://66.media.tumblr.com/d0ff910289719eeedc58f78b988bd0d0/tumblr_pqu19tZ9eR1yo55ppo1_1280.jpg)
***
# Installation ขั้นตอนการติดตั้งสำหรับผู้ใช้งาน
`กรณีที่ผู้ใช้งานต้องการจะติดตั้งตั้งค่าต่างๆเอง`
สำหรับการใช้งานนั้น ผู้ใช้จะต้องทำการโหลดโปรแกรม Arduino และ Library ต่างๆมาติดตั้งบนคอมพิวเตอร์ของคุณ 
* วิธีติดตั้งโปรแกรม[Click!!](https://www.youtube.com/watch?v=dMujuIKpWdM)
* วิธีติดตั้งไลบรารี่ต่างๆ[Click!!](https://www.youtube.com/watch?v=tO4FLMQ0MHY)
### เมื่อทำการติดตั้งProgram เสร็จให้ทำการโหลดไฟล์ Project arduino และLibrary ต่างๆ ด้านล่างนี้
* Arduino File ไฟล์ที่ใช้ในการรันโปรแรม [Click!!](https://drive.google.com/file/d/1-7p4GFSoRbYO7HelgWzeTUQVKmlyy83L/view?usp=sharing)
* Library ที่ใช้ในโปรเจค กลุ่มเราได้ทำการรวมไว้ให้แล้วเรียบร้อย สามารถDowloadได้ [Click!!](https://drive.google.com/file/d/1Ra2NMGnvzmOFBeh0aJQixoQ4B3FlYeci/view?usp=sharing)
`ปล.แตกไฟล์ libraries.rar แล้วนำไปแทนโฟลเดอร์ libraries ที่อยู่ในDocument/arduino ได้เลยครับ`
***
# Setting การตั้งค่าเพื่อเริ่มต้นการใช้งาน
เริ่มต้นให้ผู้ใช้ทำการเปิดไฟล์`Weatherbox.ino`ในโปรแกรม Arduino จะแสดงหน้าต่างและโค้ด ดังรูปข้างล่าง
![](https://66.media.tumblr.com/cefe7de90b1c3c17fd0862d25b33ef50/tumblr_pqu6x9HBt91yo55ppo1_1280.png)
ในส่วนของ `#define DHTTYPE DHT22 ,DHTPIN D2` ไม่ต้องทำการเปลี่ยนหากผู้ใช้ต้องการตั้งค่าสายต่อช่องเดิม
## สิ่งที่ผู้ใช้งานจะต้องตั้งค่ามีดังนี้
1. `#define LINE_TOKEN_TMP1` และ `#define LINE_TOKEN_TMP2` ให้ทำการเปลี่ยนTOKEN Lineของผู้ใช้เอง โดยวิธีการรับTokenLine 
สามารถทำตามคลิปนี้ได้เลย[Watch tutorial click!!](https://www.youtube.com/watch?v=kiIDyb82eAg) หรือขั้นตอนด้านล่างดังนี้
      ### Login Linenotify
      ก่อนที่จะใช้งานเครื่อง Intelligent Weather Box ลูกค้าจำเป็นต้องเข้าไปที่หน้าเว็บไซต์ของ Line notify เพื่อทำการเข้าสู่ระบบของ Line
      1. ให้กด Log in ที่มุมขวาบน
      2. เข้าสู่ระบบของ Line ให้เรียบร้อย
      3. จากนั้นเลือก My page
![](https://66.media.tumblr.com/d63ab8717356564404fa729211e422cc/tumblr_pqu9qtEctc1yo55ppo2_1280.jpg)
      ### Token access Linenotify
      ต่อไปจะเป็นการขอ Token ที่ใช้สำหรับรับการแจ้งเตือนผ่าน Line notify
      1. กดเลือก Generate token
      2. ตั้งชื่อที่ผู้ส่งในกรอบสี่เหลี่ยมแรก
      3. เลือกผู้รับจากรายชื่อที่ให้เลือก (สามารถเลือก 1 ต่อ 1 หรือเลือกส่งเป็นกลุ่มได้)
      4. จากนั้นกดที่ Generate token ปุ่มสีเขียว
![](https://66.media.tumblr.com/1f13397f960132ce5b5cac51fa5c8f60/tumblr_pqu9qtEctc1yo55ppo1_1280.jpg)
      5. จากนั้นจะได้รับ Token ไปใส่ไว้ในโค้ดเพื่อระบุเป้าหมายที่เราจะส่งไป
![](https://66.media.tumblr.com/684369a12be609263f6987c3b11155c6/tumblr_pqu9qtEctc1yo55ppo3_1280.jpg)
2. นำToken ที่ได้จากข้างต้น มาใส่ ใน `#define LINE_TOKEN_TMP1` และ `#define LINE_TOKEN_TMP2` ด้านในเครื่องหมาย "" ตามที่วงไป
![](https://66.media.tumblr.com/e5c4fc5e40e2a20d138a2b53b53b5fff/tumblr_pqu86sns6V1yo55ppo3_1280.jpg)
3. เปลี่ยนการเชื่อมต่อระบบ internet Wifi ด้วยการเปลี่ยนชื่อไวไฟ หรือ `ssid` และ รหัสผ่านไวไฟ หรือ `password` ตามที่ผู้ใช้ต้องการให้ ESP82660
เชื่อมต่อกับไวไฟตัวไหนของผู้ใช้งาน
![](https://66.media.tumblr.com/93a6dbfcab6a4759c2c3415b8343baff/tumblr_pqu86sns6V1yo55ppo2_1280.jpg)
4. ในส่วนนี้ จะเป็นส่วนที่จะใช้ตั้งค่าเวลาว่าผู้ใช้งานอยากให้ข้อมูลแจ้งเตือนต่างๆผ่านระบบLinenotify ทุกๆกี่ชั่วโมง
### 
`1 วินาที = delay(1000)` `1 นาที = delay(60000)` `1 ชั่วโมง = delay(3600000)`
![](https://66.media.tumblr.com/1c192445257297fa50e05188c93e1877/tumblr_pqu86sns6V1yo55ppo1_1280.jpg)
5. ส่วนสุดท้ายผู้ใช้งาน สามารถเปลี่ยนข้อความในการส่งเข้าระบบLineได้ โดยแก้ไขข้อความตรงคำสั่ง`Linenotify()` แต่ทางกลุ่มผู้จัดทำไม่แนะนำให้แก้ไข
เนื่องจากได้มีการตั้งค่าให้ส่งข้อความนั้นๆ ตามเงื่อนไขต่างๆที่เซนเซอร์ตรวจจับไว้แล้ว หากผู้ใช้งานต้องการเปลี่ยนโปรดศึกษาและเปรียบเทียบก่อนทำการเปลี่ยน
เพื่อป้องกันการคลาดเคลื่อนหรือความหมายเปลี่ยนของการแจ้งเตือนเข้าสู่ระบบLine
![](https://66.media.tumblr.com/044b50c1bb86899cf5666122055f9415/tumblr_pqu86sns6V1yo55ppo4_1280.jpg)
6. หลังจากนั้นให้เราเชื่อต่อ Arduino ด้วยสาย USB แล้วกด upload ลง NodeMCU
***

