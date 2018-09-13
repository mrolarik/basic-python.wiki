* การติดตั้งโปรแกรมที่จะใช้งานร่วมกับ Python จะติดตั้งผ่าน `pip` ซึ่ง pip คือระบบบริหารจัดการแพคเกจ (Package Management System) ที่จะใช้สำหรับติดตั้งและใช้งานใน Python
* ตัวอย่างเช่น หากต้องการติดโปรแกรม `jupyter notebook` สามารถติดตั้งได้โดยเปิดโปรแกรม `command prompt` พิมพ์คำสั่งดังต่อไปนี้
```
> pip install jupyter
```

## ตัวอย่างการติดตั้งไลบรารี่ (Library) เพื่อใช้ในงานด้าน Machine Learning ผ่าน pip

* scikit-learn เป็นไลบรารี่ (Library) หรือโปรแกรมที่เกี่ยวข้องกับงานทางด้าน Machine Learning สามารถติดตั้งผ่าน pip โดยพิมพ์คำสั่ง ดังนี้
```
> pip install -U scikit-learn
```
![pip scikit-learn](https://github.com/mrolarik/basic-python/blob/master/python-windows-img/pip-scikit-learn-01.png)
* เมื่อติดตั้งเสร็จเรียบร้อย ระบบอาจจะมีข้อความเตือน เช่น `pip` ที่ใช้อยู่อาจจะเป็นเวอร์ชันเก่า ดังนั้นหากจะอัพเดท (Update) สามารถทำได้โดยพิมพ์คำสั่ง
```
> python -m pip install --upgrade pip
```
* เมื่อติดตั้ง scikit-learn เรียบร้อย สามารถทดสอบโดยการ `import` scikit-learn เข้ามาเพื่อใช้งาน ดังนี้
```
> python
>>> import sklearn
```
![import](https://github.com/mrolarik/basic-python/blob/master/python-windows-img/pip-scikit-learn-02.png)
* จากตัวอย่างข้างต้น เกิดข้อผิดพลาด (Error) ในการ import โดยมี error ดังนี้
```
ModuleNotFoundError: No module named 'numpy'
```
* นั่นแสดงว่าโปรแกรม Python ไม่พบ Module ที่ชื่อ `numpy` ดังนั้นหากต้องการที่จะใช้งาน `scikit-learn` จะต้องติดตั้ง `numpy` เพิ่มเติม สามารถติดตั้ง ดังนี้
```
> pip install numpy
```
![numpy](https://github.com/mrolarik/basic-python/blob/master/python-windows-img/pip-scikit-numpy-04.png)
* จากนั้นให้ติดตั้งโปรแกรม `scipy` 
```
> pip install scipy
```
![scipy](https://github.com/mrolarik/basic-python/blob/master/python-windows-img/pip-scikit-scipy-05.png)
* เมื่อติดตั้งครบทั้ง scipy, numpy, scikit-learn สามารถทดสอบการ `import` ไลบรารี่เข้ามาใช้งานได้ดังนี้
```
> python
>>> import sklearn
```
![sklearn](https://github.com/mrolarik/basic-python/blob/master/python-windows-img/pip-scikit-scikit-learn-06.png)
* จากการ `import sklearn` จะไม่พบ error ใด ๆ นั่นแสดงว่าการติดตั้งไลบรารี่สมบูรณ์ สามารถใช้งาน `scikit-learn` ได้
* หากต้องการทดสอบการ `import` numpy และ scipy สามารถทำได้โดย
```
> python
>>> import numpy as np
>>> import scipy
```
* หากไม่พบ error ใด ๆ นั่นแสดงว่าติดตั้งโปรแกรม numpy และ scipy สมบูรณ์ เช่นกัน

* ใน Windows หากต้องการออกจากโปรแกรม Python ให้กดปุ่ม `<ctrl> + z` และตามด้วยกด `<enter>`
* หากเป็นใน Linux และ MacOs ให้กดปุ่ม `<ctrl> + d`
![macos](https://github.com/mrolarik/basic-python/blob/master/python-windows-img/python-macos.png)



## กรณีไม่สามารถพิมพ์คำสั่ง `pip` ลงไปใน command prompt (cmd)

* โดยปกติแล้วโปรแกรม `pip` จะถูกติดตั้งมาพร้อมกับการติดตั้ง `python` เนื่องจากเป็นตัวจัดการ `package` ของโปรแกรม `python`  แต่ในบางกรณีที่ติดตั้ง `python` ไปแล้วไม่สามารถที่จะเรียกใช้คำสั่ง `pip` ได้ อาจเนื่องจากระบบยังไม่รู้จักคำสั่ง ดังนั้น จึงต้องเพิ่มที่อยู่ของโปรแกรม (`add path`) ของคำสั่ง `pip` ลงไปใน `Environment Variables` เพื่อทำให้ระบบรู้จักกับคำสั่ง `pip` เสียก่อน
* ซึ่งในกรณีที่ยังไม่สามารถใช้งานคำสั่ง `pip` ระบบจะแสดงข้อความดังต่อไปนี้
```
'pip' is not recognized as an internal or external command,
operable program or batch file
```

* ในกรณีนี้ หากต้องการเพิ่มที่อยู่ของคำสั่ง `pip` ลงไปใน `Environment Variables` จะต้องค้นหาที่อยู่ของคำสั่ง `pip` เสียก่อน ซึ่ง `path` ของคำสั่ง `pip` อยู่ที่ตำแหน่งดังต่อไปนี้
```
c:\Users\Advice\AppData\Local\Programs\Python\Python37-32\Scripts
```
* จากตัวอย่าง `Advice` หมายถึงชื่อเครื่อง ดังนั้นให้ตรวจสอบชื่อของเครื่องให้ถูกต้อง 
* หากเพิ่ม `path` เรียบร้อยสามารถทดสอบด้วยการพิมพ์คำสั่ง `pip` ลงใน command prompt จากนั้นโปรแกรมจะแสดงตัวเลือก (option) ของคำสั่ง `pip` ที่สามารถใช้งานได้บนหน้าจอ ดังตัวอย่างต่อไปนี้

![pip install](https://github.com/mrolarik/basic-python/blob/master/python-windows-img/python-pip-install.png)

* แต่ทั้งนี้ หากทำตามขั้นตอนข้างต้นแล้วยังไม่สามารถใช้งานคำสั่ง `pip` อาจเนื่องจากยังไม่ได้ติดตั้ง `pip` ลงไปในระบบ ดังนั้นสามารถทำการติดตั้ง `pip` ได้ดังนี้
* ให้ดาวน์โหลดไฟล์ get-pip.py จากลิงก์ดังต่อไปนี้ ([get-pip.py](https://bootstrap.pypa.io/get-pip.py)) 
* เมื่อดาวน์โหลดไฟล์ get-pip.py เสร็จเรียบร้อย จากนั้นให้เปิดโปรแกรม command prompt และให้ `cd` ไปยังตำแหน่งที่เก็บไฟล์ `get-pip.py` จากนั้นให้พิมพ์คำสั่ง ดังนี้
```
> python get-pip.py
```
![install get-pip](https://github.com/mrolarik/basic-python/blob/master/python-windows-img/python-get-pip.png)

* เมื่อพิมพ์คำสั่ง `python get-pip.py` และกดปุ่ม `enter` ระบบจะติดตั้งโปรแกรม `pip` ดังตัวอย่างข้างต้น โดยที่ระบบจะแสดงข้อความ ดังนี้
```
  The script wheel.exe is installed in 'C:\Users\Advice\AppData/Local\Programs\Python\Python37-32\Scripts Which is not on PATH.
  Consider adding this directory to PATH or, if you prefer to suppress this warning, use --no-warn-script-location.
Successfully installed pip-18.0 whello-0.31.1
```
* จากนั้นให้เพิ่ม `path` ซึ่งก็คือ `C:\Users\Advice\AppData/Local\Programs\Python\Python37-32\Scripts` ลงไปยัง `Environment Variable` ให้เรียบร้อย และทำการทดสอบด้วยการพิมพ์คำสั่ง `> pip` หากระบบแสดงตัวเลือกของคำสั่ง `pip` แสดงว่าสามารถใช้งานได้เป็นปกติ


## รายละเอียดเพิ่มเติม
* https://stackoverflow.com/questions/4750806/how-do-i-install-pip-on-windows
