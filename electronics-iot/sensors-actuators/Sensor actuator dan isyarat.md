# Sensor, Actuator dan Isyarat

Sensor menukar keadaan fizikal kepada isyarat yang boleh dibaca. Actuator menukar arahan elektrik kepada tindakan fizikal seperti gerakan, cahaya atau bunyi.

## 1. Jenis sensor

- Temperature: mengukur suhu.
- Light: mengukur intensiti cahaya.
- Humidity: mengukur kelembapan.
- Pressure: mengukur tekanan.
- Motion: mengesan gerakan atau pecutan.
- Distance: mengukur jarak menggunakan kaedah seperti ultrasonic atau time-of-flight.

Semak range, accuracy, response time, calibration dan environmental rating sebelum memilih sensor.

## 2. Analog dan digital

Sensor analog menghasilkan voltan atau arus yang berubah. ADC menukarkan isyarat analog kepada nombor digital. Sensor digital menghantar nilai melalui protokol seperti I2C, SPI atau UART.

Resolusi ADC menentukan bilangan tahap diskret; ia tidak menjamin accuracy. Noise, reference voltage dan circuit design turut mempengaruhi bacaan.

## 3. Penapisan bacaan

Bacaan sensor boleh berubah akibat noise. Pilihan penapisan termasuk moving average, median filter atau low-pass filter. Pilih kaedah berdasarkan jenis noise dan latency yang dibenarkan.

## 4. Actuator

- LED untuk indikator.
- Buzzer untuk bunyi.
- Servo untuk kedudukan sudut.
- DC motor untuk putaran.
- Relay untuk menukar litar beban melalui kawalan.

Motor dan relay memerlukan driver yang sesuai. Jangan sambung beban induktif terus kepada GPIO; gunakan perlindungan flyback atau driver yang direka untuknya.

## 5. Calibration

Bandingkan bacaan sensor dengan reference instrument yang diketahui. Rekod offset, scale, suhu persekitaran dan tarikh calibration. Jangan menyimpan satu nilai correction untuk semua unit jika toleransi komponen berbeza.

## 6. Rujukan

- [Arduino Sensor Tutorials](https://docs.arduino.cc/tutorials/)
- [Raspberry Pi Pico Documentation](https://www.raspberrypi.com/documentation/microcontrollers/)
- [Adafruit Learning System](https://learn.adafruit.com/)
