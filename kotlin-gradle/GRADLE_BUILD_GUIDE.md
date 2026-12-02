# Panduan Gradle dan Android Gradle Plugin

Gradle ialah build system berasaskan task. Android Gradle Plugin (AGP) menambah task dan konfigurasi khusus Android seperti membina APK dan AAB.

## 1. Fail konfigurasi utama

| Fail | Kegunaan |
|---|---|
| `settings.gradle.kts` | Nama projek, modul dan repository plugin |
| `build.gradle.kts` root | Versi plugin dan konfigurasi bersama |
| `app/build.gradle.kts` | Konfigurasi modul aplikasi |
| `gradle/libs.versions.toml` | Version catalog jika digunakan |
| `gradle/wrapper/gradle-wrapper.properties` | Versi Gradle Wrapper |

## 2. Contoh settings

```kotlin
pluginManagement {
    repositories {
        google()
        mavenCentral()
        gradlePluginPortal()
    }
}

dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
    }
}

rootProject.name = "SampleApp"
include(":app")
```

Sesuaikan repository dengan keperluan projek. Jangan menambah repository tidak dikenali tanpa sebab.

## 3. Contoh modul Android

```kotlin
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
}

android {
    namespace = "com.example.sample"
    compileSdk = 35

    defaultConfig {
        applicationId = "com.example.sample"
        minSdk = 23
        targetSdk = 35
        versionCode = 1
        versionName = "1.0"
    }
}
```

Nilai SDK di atas hanyalah contoh. Pilih nilai yang disokong oleh versi AGP dan keperluan aplikasi. Jangan menyalin nombor versi secara membuta tuli.

## 4. Build variants

Build type membezakan konfigurasi seperti `debug` dan `release`. Product flavor membezakan edisi aplikasi seperti `free`, `full`, atau ABI tertentu.

Variant terbentuk daripada gabungan build type dan flavor. Pastikan nama variant yang digunakan dalam workflow benar-benar wujud dalam konfigurasi projek.

## 5. Task yang berguna

```bash
./gradlew tasks
./gradlew projects
./gradlew :app:dependencies
./gradlew test
./gradlew lint
./gradlew assembleDebug
./gradlew assembleRelease
./gradlew bundleRelease
```

Untuk mengetahui sebab task gagal:

```bash
./gradlew assembleDebug --stacktrace
./gradlew assembleDebug --info
```

Jangan gunakan `--debug` secara rutin dalam CI awam kerana log terperinci berpotensi mendedahkan maklumat konfigurasi.

## 6. Dependency

Gunakan version catalog atau pengurusan versi berpusat supaya versi dependency tidak bercampur. Elakkan menambah dua library yang menjalankan fungsi sama tanpa keperluan.

Semak:
- versi library dan minimum Android;
- lesen penggunaan;
- aktiviti penyelenggaraan;
- transitive dependencies;
- perubahan API ketika menaik taraf.

## 7. Troubleshooting

- **Unsupported class file major version**: semak JDK yang menjalankan Gradle.
- **Plugin not found**: semak plugin ID, versi dan `pluginManagement.repositories`.
- **Could not resolve dependency**: semak repository, rangkaian dan koordinat dependency.
- **Duplicate class**: semak dependency bertindih atau versi transitive.
- **Task not found**: semak nama modul, variant dan ejaan task.

## Rujukan rasmi

- [Android Gradle build overview](https://developer.android.com/build/gradle-build-overview)
- [Android build configuration](https://developer.android.com/build)
- [Gradle User Manual](https://docs.gradle.org/current/userguide/userguide.html)
