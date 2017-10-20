# INTENT
Intent เป็นคำสั่งเปิดจากหน้านึงไปอีกหน้า หรือจากแอพนึงไปอีกแอพ โดยแยกเป็น
* EXPLICIT INTENT คือ อยู่ในappเดียวกัน
* IMPLICIT INTENT คือ จะส่งไปที่ android system ก่อนหลังจากนั้นจะเช็คเงื่อนไข เช่นถ้าตรงกับ youtube จะลิงค์ไปที่ youtube แต่ถ้ามีตรงมากกว่า 1 แอป ระบบจะให้เลือกว่าจะไปแอพไหน

Extra คือค่าที่จะส่งข้ามแอพโดยจะเก็บเป็น key and value และแอพที่รับก็จะรับตาม key

# FILTER
* SERIALIZABLE คือการ copy เป็น object แล้วใส่ Extra แล้วส่งไปที่ secondActivity จากนั้น secondActivity จะรับเป็น SERIALIZABLE แล้วก็จะ cast ค่าเป็น object ที่ส่งมา
* PARCELABLE คล้ายๆ SERIALIZABLE แต่ทำงานเร็วกว่า SERIALIZABLE โดยPARCELABLEจะเอาแค่ค่า value มาโดยเรียงตามลำดับ แล้วส่งลง Extra แล้วเวลารับก็จะเอาทีละตัวๆมาใช้งานตามลำดับ

> PARCELABLE เหมาะกับ android กว่า SERIALIZABLE และ PARCELABLE ไม่เปลือง memory และทั้งคู่เป็นการส่งทางเดียวส่งแล้วจบ แต่ถ้าอยากจะส่งกลับจะต้องเขียนเอง
