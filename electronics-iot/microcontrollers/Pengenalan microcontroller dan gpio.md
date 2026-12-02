# Pengenalan Microcontroller dan GPIO

Microcontroller ialah komputer kecil yang menjalankan firmware dan mengawal input/output. Ia biasa digunakan untuk sensor, robotik, automasi dan projek IoT.

## 1. Board dan firmware

Board lazim termasuk Arduino dan Raspberry Pi Pico. Semak model board, pinout, logic voltage, memory dan toolchain sebelum menyambung komponen. Firmware biasanya bermula selepas board dihidupkan dan menjalankan loop atau event handler.

## 2. GPIO

GPIO boleh dikonfigurasi sebagai input atau output. Sesetengah pin menyokong fungsi alternatif seperti PWM, UART, I2C dan SPI. Pinout berbeza mengikut board.

Contoh konsep Arduino:

~~~cpp
const int ledPin =  LED_BUILTIN;

void setup() {
  pinMode(ledPin, OUTPUT);
}

void loop() {
  digitalWrite(ledPin, HIGH);
  delay(500);
  digitalWrite(ledPin, LOW);
  delay(500);
}
~~~

Contoh ini menggunakan LED terbina dalam jika board menyediakannya. Pin sebenar perlu dirujuk pada dokumentasi board.

## 3. Pull-up dan pull-down

Input digital yang tidak disambungkan boleh terapung dan menghasilkan bacaan rawak. Resistor pull-up atau pull-down menetapkan keadaan default. Banyak microcontroller menyediakan internal pull-up yang boleh diaktifkan melalui firmware.

## 4. Serial dan bus

UART menghantar data secara serial tanpa clock bersama. I2C menggunakan SDA dan SCL serta alamat peranti. SPI menggunakan clock dan talian data serta biasanya chip select berasingan. Semak voltage logic dan wiring.

## 5. Power dan pin limit

Jangan bekalkan motor atau relay terus daripada GPIO. Gunakan transistor, MOSFET atau driver module yang sesuai, bekalan kuasa berasingan jika diperlukan dan common ground mengikut reka bentuk. Jangan melebihi current atau voltage rating pin.

Sesetengah board seperti Raspberry Pi Pico menggunakan logic 3.3 V; input 5 V boleh merosakkan pin jika tidak disokong. Semak dokumentasi model tepat.

## 6. Debug

- Semak port serial dan baud rate.
- Periksa wiring dan pin mapping.
- Uji satu komponen pada satu masa.
- Gunakan multimeter untuk semak supply dan ground.
- Catat board model dan firmware version apabila meminta bantuan.

## 7. Rujukan rasmi

- [Arduino Documentation](https://docs.arduino.cc/)
- [Raspberry Pi Pico Documentation](https://www.raspberrypi.com/documentation/microcontrollers/)
- [Raspberry Pi Pico C/C++ SDK](https://www.raspberrypi.com/documentation/microcontrollers/c_sdk.html)
