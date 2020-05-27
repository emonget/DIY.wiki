embedded software:
android phone + cubie device on linux (arch arm)

interaction between all parts
- cubie -> android: adb + common file
- android -> cubie: shared file
- cloud -> phone: sms, file on github regularly polled by phone
- cloud -> cubie: fully through reverse tunnel or emergency through device