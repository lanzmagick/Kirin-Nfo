# Build Reproducible dan Release Pipeline Android

Tujuan pipeline release ialah menghasilkan APK/AAB daripada source yang diketahui, menggunakan toolchain yang direkod, kemudian mengesahkan signature, versi, install dan checksum sebelum fail diedarkan.

## 1. Kunci toolchain projek

Rekod dalam repository:
- Gradle Wrapper dan distribution version.
- Android Gradle Plugin version.
- Kotlin plugin version.
- JDK version yang diperlukan.
- compileSdk, minSdk dan targetSdk.
- NDK version jika native code digunakan.
- Dependency catalog dan lockfile jika diaktifkan.

Jangan bergantung pada Gradle global yang dipasang pada runner. Gunakan ./gradlew supaya build menggunakan wrapper projek. Semak compatibility matrix AGP/Gradle/JDK sebelum menaik taraf.

## 2. Elakkan hidden input

Build sepatutnya tidak bergantung pada fail lokal yang tidak commit seperti:
- local.properties yang menyimpan path khusus mesin;
- signing config yang hanya wujud pada komputer tertentu;
- binary native yang tidak direkod;
- dependency snapshot yang berubah;
- nilai environment yang tidak didokumentasikan.

Bezakan konfigurasi awam daripada secrets. Semua nilai yang mempengaruhi output perlu direkod atau dinyatakan sebagai input build.

## 3. Build dan test command

Contoh urutan pemeriksaan:

~~~bash
./gradlew --version
./gradlew clean
./gradlew test
./gradlew lint
./gradlew assembleRelease
~~~

Task sebenar bergantung pada plugin dan variant projek. Semak ./gradlew tasks dan pilih task variant yang tepat. Untuk projek dengan beberapa flavor/ABI, jalankan task untuk semua kombinasi yang diwajibkan.

## 4. Signing di CI

Keystore ialah private signing material. Amalan:
- simpan sebagai GitHub Actions secret atau secret manager;
- tulis ke fail sementara dengan permission terhad;
- jangan echo rahsia;
- jangan upload ke artifact/cache;
- padam fail selepas build;
- hadkan job yang mempunyai access kepada secret.

Contoh konsep decode keystore daripada base64:

~~~bash
umask 077
printf '%s' "$KEYSTORE_BASE64" | base64 --decode > "$RUNNER_TEMP/release.keystore"
~~~

Nama secret di atas hanya placeholder. Pastikan shell step tidak mengaktifkan debug tracing yang boleh mendedahkan input. Fail sementara perlu dipadam melalui cleanup walaupun step gagal.

## 5. Semak output

Selepas build:
- pastikan APK/AAB benar-benar wujud;
- periksa nama dan saiz;
- pastikan applicationId betul;
- periksa versionName dan versionCode;
- sahkan ABI yang dibina;
- pastikan APK bertandatangan dengan sijil yang dijangka.

Tool Android SDK yang berguna:

~~~bash
apksigner verify --verbose --print-certs app-release.apk
aapt dump badging app-release.apk
sha256sum app-release.apk
~~~

Lokasi tool bergantung pada Android SDK Build Tools yang dipasang pada runner. Jangan menggunakan tool yang tidak sepadan tanpa sebab.

## 6. Install dan smoke test

Build release perlu diuji seperti pengguna menerima fail:
1. Pasang pada device/emulator yang bersih.
2. Launch cold start.
3. Uji fungsi utama.
4. Uji permission.
5. Uji data lama/upgrade jika berkenaan.
6. Periksa crash log.
7. Uji peranti atau ABI yang disokong.
8. Sahkan uninstall/install dan upgrade behavior.

Compile success tidak mengesahkan runtime behavior.

## 7. Version dan release notes

Pastikan nilai sepadan:
- source version file;
- Gradle versionName/versionCode;
- Git tag;
- nama APK;
- release title;
- changelog/release notes.

Jangan ubah tag yang sudah diterbitkan secara senyap. Gunakan tag/version baharu atau proses pembetulan release yang direkod.

## 8. Upload dan penyimpanan

Jika APK hendak diedarkan kepada pengguna, letakkan APK sebagai Release asset yang sepadan dengan tag. Actions artifact boleh digunakan untuk debugging atau pertukaran output antara job, tetapi ia bukan pengganti Release asset jika pengguna memerlukan pautan versi kekal.

Simpan checksum bersama fail jika integriti muat turun perlu disahkan.

## 9. Release gate

- [ ] Toolchain dan dependency direkod.
- [ ] Build clean berjaya.
- [ ] Unit test dan lint berjaya.
- [ ] Semua variant wajib dibina.
- [ ] Signature disahkan.
- [ ] APK dipasang dan diuji.
- [ ] Checksum dijana.
- [ ] Version file/tag/release notes sepadan.
- [ ] Tiada secret dalam source, log, cache atau output.
- [ ] Artifact yang diterbitkan ialah fail yang sama dengan build yang diuji.

## Rujukan rasmi

- [Android Build](https://developer.android.com/build)
- [Android Gradle Plugin release notes](https://developer.android.com/build/releases/gradle-plugin)
- [Sign your app](https://developer.android.com/studio/publish/app-signing)
- [Gradle Wrapper](https://docs.gradle.org/current/userguide/gradle_wrapper.html)
