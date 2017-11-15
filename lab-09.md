 ## Shared Preferences
Shared Preferences เป็นคลาสที่ใช้สำหรับเก็บข้อมูลถาวรที่เป็นค่าของตัวแปรธรรมดาๆ อย่างเช่น Boolean Integer หรือ Float เป็นต้น ดังนั้นอยากจะเก็บค่าของตัวแปรก็แนะนำให้ใช้คลาสตัวนี้แทน โดย Shared Preferences จะมีอยู่ด้วยกันสองแบบคือ Shared Preferences กับ Preferences
![](http://3.bp.blogspot.com/-Iqc8X1Hyrk8/VAfVLGAJa9I/AAAAAAAAmtY/11vJEa_wVZs/s1600/001.png)
 Shared Preference จะเป็นการเก็บข้อมูลตัวแปรที่สามารถดึงไปใช้งานที่ไหนก็ได้ภายในแอปพลิเคชันนั้นๆ ดังนั้นถ้าจะส่งข้อมูลระหว่าง Activity ก็ใช้ Shared Preferences ได้เหมือนกันนะ เช่น Activity A เก็บข้อมูลบางอย่าง แล้วให้ Activity B ดึงขึ้นมาใช้งาน เป็นต้น แต่ทว่าส่งผ่าน Extras ของ Intent นั้นง่ายกว่า
Preferences จะเป็นการเก็บข้อมูลตัวแปรที่ใช้งานได้เฉพาะที่ที่เรียกใช้เท่านั้น เช่น Activity A สร้าง Preferences เก็บค่าบางอย่างไว้ เมื่อ Activity B จะดึงค่าที่ Activity A เก็บไว้ก็จะไม่สามารถทำได้
ซึ่งทั้งสองมีความต่างกันแค่คำสั่งที่เรียกใช้ แต่อย่างอื่นนั้นเหมือนกัน
สำหรับ Shared Preferences
```
SharedPreferences sp = getSharedPreferences(name, mode);
```
สำหรับ Preferences
```
SharedPreferences sp = getPreferences(mode);
```
## SQLite
SQLite มันก็คือ Library ตัวนึงที่มีขนาดเล็กมาก คอยจัดการ Database ให้กับเรา โดยใช้ Syntax SQL เหมือนกับ MySQL เลย Data Type ที่ SQLite ซับพอร์ตก็คือ TEXT เหมือนกับ String ใน Java, INTEGER เก็บค่าตัวเลขเหมือนกับ long และ REAL เก็บค่าเหมือนกับ double สำหรับใน SQLite ใน Android นั้นมันติดมากับเครื่อง Android ทุกเครื่อง เวลาเขียนแอพเพื่อเชื่อมต่อกับ SQLite ก็ไม่จำเป็นต้องโหลดหรือทำอะไรเพิ่ม เพราะว่าทาง Android นั้นก็ได้เตรียม Class ต่างๆ อำนวยความสะดวกให้เราแล้ว
สำหรับที่อยู่ เวลาเก็บ Database จะถูกเก็บไว้ที่ data/data/PACKAGE_NAME/databases/DB_NAME

## Room Persistence
Room Persistence Library คือ Library สำหรับ SQLite เพื่อทำการเรียกใช้งานเกี่ยวกับฐานข้อมูล ให้ง่ายขึ้นกว่าเดิม ขณะเดียวกันก็ใช้ความสามารถจาก SQLite ได้อย่างเต็มรูปแบบ ซึ่งแต่เดิมการเรียกใช้งาน SQLite นั้นเป็นเรื่องที่ลำบาก และมันก็อาจจะเป็นกำแพงขนาดใหญ่สำหรับนักพัฒนามือใหม่ รวมถึงเจ้าของบล็อคตอนหัดเขียนแอพใหม่ๆด้วย