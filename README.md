# 4 Servo Motors Control Circuit | دائرة التحكم بـ 4 محركات سيرفو

[English](#english) | [العربية](#arabic)

---

<a name="english"></a>
## 🇬🇧 English Description

### Overview
This project simulates an **Arduino Uno** circuit controlling **4 Micro Servo Motors** configured and tested using Tinkercad.

### Circuit Preview
![Circuit Diagram](Bodacious%20Sango.png)

### Interactive Simulation
You can view and test the live interactive simulation directly on Tinkercad:  
👉 **[Open Tinkercad Simulation](https://www.tinkercad.com/things/obf9c8Y5niV)**

### Components Used
* **Arduino Uno R3**
* **4x Micro Servo Motors**
* **Breadboard & Jumper Wires**

### Source Code | كود الأردوينو
```cpp
#include <Servo.h>

Servo servo1;
Servo servo2;
Servo servo3;
Servo servo4;

void setup() {
  servo1.attach(3);
  servo2.attach(5);
  servo3.attach(6);
  servo4.attach(9);
  
  servo1.write(0);
  servo2.write(0);
  servo3.write(0);
  servo4.write(0);
}

void loop() {
  for (int pos = 0; pos <= 180; pos += 1) {
    servo1.write(pos);
    servo2.write(pos);
    servo3.write(pos);
    servo4.write(pos);
    delay(15);
  }
  delay(500);
  for (int pos = 180; pos >= 0; pos -= 1) {
    servo1.write(pos);
    servo2.write(pos);
    servo3.write(pos);
    servo4.write(pos);
    delay(15);
  }
  delay(500);
}
```

---

<a name="arabic"></a>
## 🇸🇦 الوصف بالعربية

### نظرة عامة
محاكاة لدائرة إلكترونية باستخدام **Arduino Uno** للتحكم في **4 محركات سيرفو صغيرة (Micro Servo Motors)** تم تصميمها واختبارها عبر منصة ثينكركاد (Tinkercad).

### مخطط الدائرة
![مخطط الدائرة](Bodacious%20Sango.png)

### المحاكاة التفاعلية
يمكنك معاينة واختبار المحاكاة المباشرة والتفاعلية مباشرة على ثينكركاد:  
👉 **[فتح المحاكاة على Tinkercad](https://www.tinkercad.com/things/obf9c8Y5niV)**

### المكونات المستخدمة
* **لوحة أردوينو أونو (Arduino Uno R3)**
* **4 محركات سيرفو صغيرة (Micro Servos)**
* **لوحة تجارب (Breadboard) وأسلاك توصيل**