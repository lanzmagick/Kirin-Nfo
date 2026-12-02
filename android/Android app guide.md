# Panduan Asas Pembangunan Aplikasi Android

Dokumen ini menerangkan aliran kerja membina aplikasi Android daripada struktur projek sehingga pemasangan dan pengedaran APK.

## 1. Struktur projek

Struktur lazim projek Android:

```text
Project/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── AndroidManifest.xml
│   │   │   ├── java/ atau kotlin/
│   │   │   └── res/
│   │   ├── test/
│   │   └── androidTest/
│   └── build.gradle.kts
├── gradle/
│   └── wrapper/
├── build.gradle.kts
├── settings.gradle.kts
└── gradlew
```

- `AndroidManifest.xml`: identiti aplikasi, komponen, permission dan konfigurasi.
- `src/main`: kod dan aset utama.
- `src/test`: ujian unit yang boleh dijalankan pada JVM.
- `src/androidTest`: ujian yang memerlukan peranti atau emulator.
- `build.gradle.kts`: konfigurasi modul.
- `gradlew`: Gradle Wrapper supaya projek menggunakan versi Gradle yang ditetapkan.

Nama folder sebenar boleh berbeza mengikut projek. Semak struktur projek sebelum memindahkan fail.

## 2. Persediaan persekitaran

1. Pasang Android Studio atau Android SDK command-line tools.
2. Pasang JDK yang serasi dengan versi Gradle dan Android Gradle Plugin (AGP) projek.
3. Pasang Android SDK Platform dan Build Tools yang diperlukan.
4. Semak `local.properties`; fail ini biasanya menyimpan laluan SDK tempatan dan tidak patut mengandungi rahsia.
5. Gunakan Gradle Wrapper projek, bukan versi Gradle global secara rawak.

Semak Java:

```bash
java -version
```

Semak task Gradle:

```bash
./gradlew tasks
```

Pada Windows gunakan `gradlew.bat`.

## 3. Manifest dan permission

Contoh permission Internet:

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

Permission biasa tidak semestinya memerlukan dialog runtime. Permission berbahaya seperti kamera, lokasi atau mikrofon memerlukan penerangan dan permintaan pada masa yang sesuai. Minta permission hanya apabila ciri itu diperlukan.

Jangan menganggap deklarasi dalam Manifest sudah memberikan kebenaran runtime. Periksa juga status permission dan keserasian versi Android.

## 4. Build, test dan pemasangan

```bash
# Jalankan ujian unit
./gradlew test

# Semak kod dan konfigurasi
./gradlew lint

# Bina APK debug
./gradlew assembleDebug

# Bina APK release
./gradlew assembleRelease

# Pasang APK debug ke peranti yang disambungkan
./gradlew installDebug
```

Lokasi output lazim ialah `app/build/outputs/apk/`, tetapi modul dan variant boleh mengubah lokasinya.

## 5. APK berbanding AAB

- **APK** ialah pakej yang boleh dipasang terus pada peranti Android.
- **AAB** ialah format penerbitan; Google Play menjana APK yang sesuai untuk konfigurasi peranti pengguna.
- Untuk ujian manual atau perkongsian terus, APK biasanya lebih mudah.
- Untuk penerbitan Play Store, semak keperluan App Bundle dan proses signing semasa.

```bash
./gradlew bundleRelease
```

## 6. Signing release

Simpan keystore dan kata laluan di luar Git. Gunakan GitHub Actions Secrets atau secret manager yang sesuai. Jangan letakkan nilai rahsia dalam fail Kotlin, XML, log, atau commit.

Sebelum mengedarkan release:
- pastikan signing config menunjuk ke fail dan alias yang betul;
- pastikan keystore disimpan dalam backup yang selamat;
- jangan kehilangan kunci yang digunakan untuk kemas kini aplikasi;
- hadkan siapa yang boleh membaca secrets CI.

## 7. Masalah lazim

| Gejala | Perkara yang perlu diperiksa |
|---|---|
| Gradle gagal sync | JDK, Gradle Wrapper, AGP dan sambungan rangkaian |
| SDK tidak dijumpai | SDK Manager dan laluan `local.properties` |
| Manifest merger failed | Permission atau komponen yang bertindih antara modul |
| APK tidak boleh dipasang | ABI, minimum SDK, signature dan ruang storan |
| App crash ketika dibuka | Logcat, stack trace dan konfigurasi komponen |

Ambil log yang berkaitan sahaja. Jangan kongsi token, kata laluan atau data peribadi dalam log.

## Rujukan rasmi

- [Android Developers](https://developer.android.com/)
- [Struktur build Android](https://developer.android.com/build/android-build-structure)
- [Bina aplikasi melalui command line](https://developer.android.com/build/building-cmdline)
- [Gradle build overview](https://developer.android.com/build/gradle-build-overview)
