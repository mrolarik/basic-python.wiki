## Download - ดาวน์โหลด
* โปรแกรมภาษา Python สามารถดาวน์โหลดได้จากเว็บ https://www.python.org ซึ่ง Python สามารถติดตั้งได้บน MacOs และ Windows 
* สำหรับ Linux นั้น เมื่อติดตั้ง Linux จะสามารถใช้โปรแกรม Python เวอร์ชัน 2 ได้เลย แต่หากต้องการใช้งานเวอร์ชัน 3 จะต้องติดตั้งเพิ่มเติม
* ในตัวอย่างนี้จะติดตั้ง Python3 บน Windows ดังนั้นให้เลือกที่ เมนู **Download > Windows** และเลือกที่ Python 3.7.0
![python3](https://github.com/mrolarik/basic-python/blob/master/python-windows-img/python3-download-01.png)

## Install - ติดตั้ง
* เมื่อโหลดไฟล์ .exe เสร็จเรียบร้อยให้ดับเบิ้ลคลิกที่ไฟล์จากนั้นจะปรากฎหน้าจอดังต่อไปนี้
![python-install](https://github.com/mrolarik/basic-python/blob/master/python-windows-img/python3-install-02.png)
1. ให้คลิกเลือก option **Add Python 3.7 to PATH** 
2. จากนั้นให้คลิกที่ **Install Now** เพื่อติดตั้งโปรแกรม

* โปรแกรมจะติดตั้ง Python3 รอจนกระทั่งติดตั้งเสร็จสมบูรณ์
![install-success](https://github.com/mrolarik/basic-python/blob/master/python-windows-img/python3-install-03.png)

## การเรียกใช้ Python
* เมื่อติดตั้งโปรแกรมเสร็จสมบูรณ์สามารถเรียกใช้โปรแกรม Python IDLE เพื่อทดสอบการเขียน script ภาษา Python สามารถเปิดโปรแกรมโดยกดที่ปุ่มไอคอน **Windows** และเลื่อนไปหาโปรแกรม Python
![IDLE](https://github.com/mrolarik/basic-python/blob/master/python-windows-img/python3-ide-04.png)
* จากหน้าจอโปรแกรม Python IDLE นี้สามารถที่จะเปิดไฟล์ใหม่เพื่อใช้เขียนโปรแกรม ทำการ Debug โปรแกรม หรือทดสอบการเขียน script แบบ Interactive mode
* สามารถเลือกที่ Python 3.7 เพื่อเปิดโปรแกรม Python เพื่อเขียน script สั้น ๆ เพื่อทดสอบโปรแกรม โดยในหน้าจอนี้จะไม่สามารถ Debug โปรแกรม หรือเปิดไฟล์เพื่อเขียน script ได้
![Python 3.7](https://github.com/mrolarik/basic-python/blob/master/python-windows-img/python3-program-05.png)
* สามารถทดสอบการเขียนโปรแกรมภาษา Python จากหน้าจอทั้ง **Python IDLE** และ **Python 3.7**
![python-program](https://github.com/mrolarik/basic-python/blob/master/python-windows-img/python3-program-06.png)

## การเปิด command prompt (cmd) เพื่อรัน Python
* ให้คลิกที่ปุ่มไอคอน **Windows** และพิมพ์ `cmd` จากนั้นจะมีตัวเลือก **command prompt** ปรากฏ ให้คลิกที่ **command prompt** เพื่อเปิดหน้าจอ command prompt
![cmd](https://github.com/mrolarik/basic-python/blob/master/python-windows-img/python3-cmd-07.png)
* จากหน้าจอ command prompt หากต้องการที่จะรันโปรแกรม Python จะต้องเข้าไปยังโฟลเดอร์ที่จัดเก็บไฟล์ Python (.py) เสียก่อน 
![cmd](https://github.com/mrolarik/basic-python/blob/master/python-windows-img/python3-workspace-10.png)
```
> cd Desktop\olarik_ws
> dir
> python test.py
```
จากรูปภาพข้างต้น
* คำสั่ง `cd Desktop\olarik_ws` คือคำสั่งเพื่อเข้าไปยังโฟลเดอร์ที่ใช้เก็บไฟล์โปรแกรม Python
* คำสั่ง `dir` คือสั่งให้แสดงไฟล์ทั้งหมดที่อยู่ในโฟลเดอร์ `olarik_ws`
* คำสั่ง `python test.py` คือสั่งให้โปรแกรม Python รันไฟล์ที่ชื่อ test.py (ในโฟลเดอร์จะต้องมีไฟล์ `test.py` โปรแกรมภาษา Python จึงจะสามารถรันโปรแกรมได้ ดังนั้น หากไม่มีไฟล์ก็จะปรากฏข้อความ error เกิดขึ้น)

## กรณีไม่สามารถพิมพ์คำสั่ง `python` ลงไปใน command prompt (cmd)

* ในบางกรณี เมื่อติดตั้งโปรแกรม `python` ลงไปจนเสร็จสิ้น เมื่อเปิด `cmd` และพิมพ์คำสั่ง `> ptyhon` ก็อาจไม่สามารถใช้งานโปรแกรม `python` ได้ โดยระบบจะแสดงข้อผิดพลาด แสดงดังตัวอย่างต่อไปนี้
```
'python' is not recognized as an internal or external command, 
operable program or batch file.
```

![not recognized](https://github.com/mrolarik/basic-python/blob/master/python-windows-img/python-not-recognized.png)

* จากตัวอย่าง แสดงให้เห็นว่าไม่สามารถพิมพ์คำสั่ง `python` ได้เนื่องจากระบบไม่รู้จักโปรแกรม `python` หรืออาจไม่พบ `batch file` ที่จะใช้งาน ในกรณีนี้ สามารถแก้ไขปัญหาโดยทำการเพิ่มที่อยู่ (`add path`) ของโปรแกรมลงไปใน `Environment Variables` เพื่อทำให้ระบบรู้จักกับโปรแกรม `python` เสียก่อน
* โดย `path` ที่จะทำการเพิ่มลงไปใน `Environment Variables` ก็คือที่อยู่ของคำสั่ง ซึ่งในกรณีนี้คือ
```
C:\Users\Advice\AppData\Local\Programs\Python\Python37-32
```

![add path](https://github.com/mrolarik/basic-python/blob/master/python-windows-img/python-add-path.png)

* หาก `add path` เป็นที่เรียบร้อยก็สามารถใช้งานคำสั่ง `python` บนหน้าจอ command prompt ได้

### รายละเอียดเพิ่มเติม
* http://www.mindphp.com/บทเรียนออนไลน์/83-python/6464-add-path-python-windows.html