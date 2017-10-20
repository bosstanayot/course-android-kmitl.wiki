# Fragment
คือสิ่งที่เข้ามาช่วยเรื่องหน้าจอ Fragment จะอยู่บน viewgroup ของ activity และสามารถนำ fragment มาซ้อนๆกันได้fragmentสร้างได้2แบบคือ
* Declaratively – Fragments สามารถประกาศไว้ใน .xml files โดยใช้ tag
* Programmatically – Fragments สามารถประกาศเป็น instance ได้โดยการใช้ FragmentManager

Fragment มี 2 แบบ คือ
* FRAGMENT : REPLACE เปนการทงานโดยการสราง fragment ใหมไปแทนทตวเกา
mode นใน 1 Activity จะม 1 Fragment จะไมมการเกบ
ประวตของ fragment กอนหนาไวเลย
* FRAGMENT : BACKSTACT การซอน Fragment ตามลดบการเปด เมอเวลาเรากด
back จะคอยๆเจอตวกอนหนาไปเรอยๆและคอยๆทลายตว
บนไปเรอยๆ จนถงชนสดทาย Activity แลวกด back อกครง
จะเปนการออกจาก Application
FRAGMENT TRANSACTION
```
getSupportFragmentManager()
 .beginTransaction()
 .add(R.id.fragmentContainer, new MainFragment())
 .commit();
```
