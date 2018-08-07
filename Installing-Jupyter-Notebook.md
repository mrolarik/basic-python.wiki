## การติดตั้งโปรแกรม Jupyter Notebook

* การติดตั้งโปรแกรมที่จะใช้งานร่วมกับ Python นั้นจะติดตั้งผ่าน `pip` ซึ่ง pip คือระบบบริหารจัดการแพคเกจ (Package Management System) ที่จะใช้สำหรับติดตั้งและใช้งานใน Python
* การติดตั้ง `jupyter` หรือ `jupyter notebook` สามารถทำได้โดยเปิดโปรแกรม `command prompt` และพิมพ์คำสั่งดังต่อไปนี้
```
> pip install jupyter
```
โดยที่ `>` คือเคอร์เซอร์ (cursor) ใน Windows command prompt
![jupyter notebook](https://github.com/mrolarik/basic-python/blob/master/python-windows-img/python3-jupyter-08.png)
เมื่อติดตั้งเสร็จจะปรากฏหน้าจอดังนี้
![install jupyter](https://github.com/mrolarik/basic-python/blob/master/python-windows-img/python3-jupyter-install-09.png)

## การเรียกใช้โปรแกรม Jupyter Notebook

* การเรียกใช้โปรแกรม Jupyter Notebook เริ่มต้นที่เปิดโปรแกรม `command prompt` 
![cmd](https://github.com/mrolarik/basic-python/blob/master/python-windows-img/python3-workspace-10.png)
* จากนั้นให้ `cd` เข้าไปยังโฟลเดอร์ที่จะทำงาน หรือโฟลเดอร์ที่เก็บไฟล์ Python
* เมื่อ `cd` เข้าไปที่โฟลเดอร์ที่จะทำงานเป็นที่เรียบร้อยให้พิมพ์คำสั่ง 
```
> jupyter notebook
```
![jupyter](https://github.com/mrolarik/basic-python/blob/master/python-windows-img/python3-jupyter-11.png)
* โปรแกรมจะจำลองตัวเองเป็น Web Server และเปิดเว็บบราวเซอร์เพื่อเริ่มใช้งานโปรแกรม `jupyter notebook`
![jupyter web](https://github.com/mrolarik/basic-python/blob/master/python-windows-img/python3-jupyter-web-12.png)
* ดังนั้น หากมีไฟล์อยู่ในในโฟลเดอร์ที่ทำงาน ก็จะปรากฎอยู่ใน `jupyter notebook` เช่นเดียวกัน

## การสร้างไฟล์ Jupyter Notebook
* การสร้างไฟล์นั้นสามารถทำได้โดยคลิกที่เมนู `New > Python3` เพื่อสร้างไฟล์ notebook ขึ้นมาใช้งาน
![new](https://github.com/mrolarik/basic-python/blob/master/python-windows-img/python3-jupyter-web-new-13.png)
* โดยไฟล์ที่เปิดขึ้นมาใหม่จะถูกกำหนดให้ชื่อ `untitled` โดยไฟล์จะมีนามสกุล `.ipynb` ซึ่งมาจาก `iPython Notebook` ซึ่งเป็นชื่อเก่าของโปรแกรม `jupyter notebook`
![jupyter cell](https://github.com/mrolarik/basic-python/blob/master/python-windows-img/python3-jupyter-web-cell-14.png)
* ลักษณะการทำงานของ `notebook` จะมีการแบ่งการทำงานออกเป็น `cell` ดังนั้น ผู้ใช้สามารถพิมพ์คำสั่งลงไปใน `cell` โดยแยก cell ได้อย่างอิสระ
![cell](https://github.com/mrolarik/basic-python/blob/master/python-windows-img/python3-jupyter-web-cell-15.png)