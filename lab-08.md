# Espresso
Espresso คือ Android UI Test ซึ่งสร้างโดยทีมพัฒนาของ Google เปิดตัวมาตั้งแต่งาน Google Test Automation Conference 2013 
## ความสามารถ
* มันทำงานอยู่บน Android Instrument Framework
* ใช้งานได้กับ Emulator และ มือถือจริงๆ
* ใช้งาน Hamcrest matcher library ซึ่งเราสามารถ custom ได้ด้วย
* มีความน่าเชื่อถือสูง เพราะว่าการทำงานมันจะ sync กับ UI Thread
## ข้อเสีย
* มันไม่รองรับ Webview นะสิ
* ไม่มี function สำหรับการ capture หน้าจอ
* ต้องการความสามารถด้วย programming พอสมควร
## SET UP ESPRESSO
###  SET UP ESPRESSO LIB
```
dependencies {
    androidTestCompile 'com.android.support.test.espresso:espresso-core:2.2.2'
}
```
###  SET UP INSTRUMENT RUNNER
```
android{
defaultConnfig{
     testInstrumentationRunner "android.support.test.runner.AndroidJUnitRunner"
   }
}
```
