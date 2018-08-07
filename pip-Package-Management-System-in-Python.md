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