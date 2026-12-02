# Android Build dan Release: Signing, Variant dan ABI

Panduan ini menerangkan bagaimana Android menghasilkan build debug/release, APK berasingan mengikut ABI dan APK yang ditandatangani.

## 1. Build type dan product flavor

- **Build type** menentukan konfigurasi seperti `debug` atau `release`.
- **Product flavor** membezakan edisi aplikasi seperti `free`, `full`, `demo` atau variasi fungsi.
- **Build variant** ialah gabungan build type dengan flavor.

Contoh nama task boleh berupa `assembleDebug`, `assembleRelease` atau task variant khusus. Nama sebenar bergantung pada konfigurasi projek.

## 2. Android ABI

ABI menentukan jenis native instruction set yang digunakan binary native:

| ABI | Kegunaan umum |
|---|---|
| `arm64-v8a` | ARM 64-bit, lazim pada telefon Android moden |
| `armeabi-v7a` | ARM 32-bit untuk peranti yang masih menyokongnya |
| `x86_64` | Peranti/emulator x86 64-bit |

Sokongan ABI bergantung pada native libraries yang disertakan. Menambah ABI ke konfigurasi tidak mencipta binary native yang tiada.

## 3. Split APK mengikut ABI

Contoh Kotlin DSL dalam module `build.gradle.kts`:

```kotlin
android {
    splits {
        abi {
            isEnable = true
            reset()
            include("arm64-v8a", "armeabi-v7a", "x86_64")
            isUniversalApk = true
        }
    }
}
```

- `isEnable` mengaktifkan split ABI.
- `include` menyenaraikan ABI yang ingin dibina.
- `isUniversalApk` boleh meminta APK universal tambahan.
- APK universal biasanya lebih besar kerana mengandungi lebih daripada satu ABI.

Pilihan output bergantung pada Android Gradle Plugin dan konfigurasi projek. Semak output folder build sebelum menulis skrip upload.

## 4. Signing config

Release APK perlu ditandatangani. Contoh konsep konfigurasi Gradle:

```kotlin
android {
    signingConfigs {
        create("release") {
            storeFile = file(providers.gradleProperty("KEYSTORE_FILE").get())
            storePassword = providers.gradleProperty("KEYSTORE_PASSWORD").get()
            keyAlias = providers.gradleProperty("KEY_ALIAS").get()
            keyPassword = providers.gradleProperty("KEY_PASSWORD").get()
        }
    }

    buildTypes {
        getByName("release") {
            signingConfig = signingConfigs.getByName("release")
            isMinifyEnabled = true
        }
    }
}
```

Contoh menggunakan Gradle properties untuk menunjukkan struktur sahaja. Dalam CI, masukkan secret melalui environment atau secret store dan sediakan fail keystore secara sementara. Jangan commit:
- fail keystore;
- store password;
- key password;
- private signing key;
- fail properties yang mengandungi rahsia.

Pastikan nilai rahsia tidak dipaparkan dalam log.

## 5. Build dan semakan

```bash
./gradlew tasks
./gradlew assembleDebug
./gradlew assembleRelease
./gradlew signingReport
```

Periksa:
- task yang benar-benar wujud;
- lokasi output APK;
- variant/ABI yang dihasilkan;
- application ID dan version;
- status signature;
- pemasangan pada peranti/emulator sasaran.

## 6. Periksa APK

Gunakan Android SDK Build Tools:

```bash
apksigner verify --verbose --print-certs app-release.apk
aapt dump badging app-release.apk
```

Nama tool dan path bergantung pada pemasangan Android SDK. Untuk semakan package, version dan manifest, gunakan tool Android yang sesuai dengan versi SDK.

## 7. Versioning

Nilai penting:
- `versionName`: versi yang dipaparkan kepada pengguna.
- `versionCode`: integer dalaman yang mesti meningkat untuk keluaran Play Store.
- `applicationId`: identiti package aplikasi yang dipasang.

Jangan menaikkan `versionName` tetapi membiarkan `versionCode` tidak konsisten apabila projek memerlukannya. Pastikan release notes, version source file dan nama APK sepadan.

## 8. Checklist release

- [ ] Semua ABI yang diminta mempunyai native dependency.
- [ ] Build variant yang betul.
- [ ] APK release ditandatangani dengan keystore yang betul.
- [ ] Keystore dan password tidak berada dalam Git.
- [ ] Signature disahkan.
- [ ] APK diuji install/launch.
- [ ] Saiz APK dan nama aset diperiksa.
- [ ] Version name/code dan release notes sepadan.

## Rujukan rasmi

- [Configure APK splits](https://developer.android.com/build/configure-apk-splits)
- [Sign your app](https://developer.android.com/studio/publish/app-signing)
- [Build variants](https://developer.android.com/build/build-variants)
- [Android Gradle Plugin](https://developer.android.com/build)
