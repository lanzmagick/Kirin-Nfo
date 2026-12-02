# Gradle: Dependency, Version Catalog dan Resolution

Panduan ini membantu menyusun plugin, repository dan library supaya versi dependency tidak tersebar di banyak fail build.

## 1. Bezakan plugin dengan dependency

- **Plugin** menambah kemampuan kepada sistem build, contohnya Android Gradle Plugin atau Kotlin plugin.
- **Dependency** ialah library atau module yang diperlukan oleh kod aplikasi.
- **Repository** ialah lokasi Gradle mencari plugin atau dependency.
- **Version catalog** menyimpan alias dan versi secara berpusat.

Plugin biasanya ditentukan dalam `plugins {}`; library pula dalam `dependencies {}`.

## 2. Tetapkan repository di settings

Untuk projek yang mahu repository dikawal secara pusat:

```kotlin
// settings.gradle.kts
pluginManagement {
    repositories {
        google()
        mavenCentral()
        gradlePluginPortal()
    }
}

dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
    }
}
```

`FAIL_ON_PROJECT_REPOS` menghalang module menambah repository sendiri. Pilih polisi yang sesuai dengan struktur projek; jangan gunakan mod ini tanpa memahami repository yang diperlukan oleh plugin atau module sedia ada.

## 3. Version catalog

Fail lazim ialah `gradle/libs.versions.toml`:

```toml
[versions]
kotlin = "x.y.z"
compose-bom = "x.y.z"

[libraries]
androidx-core-ktx = { module = "androidx.core:core-ktx", version = "x.y.z" }
compose-bom = { module = "androidx.compose:compose-bom", version.ref = "compose-bom" }
compose-ui = { module = "androidx.compose.ui:ui" }

[plugins]
android-application = { id = "com.android.application", version = "x.y.z" }
kotlin-android = { id = "org.jetbrains.kotlin.android", version.ref = "kotlin" }
```

Nilai `x.y.z` ialah placeholder. Gantikan dengan versi yang serasi berdasarkan jadual compatibility rasmi Android Gradle Plugin, Gradle dan Kotlin.

Penggunaan dalam module:

```kotlin
plugins {
    alias(libs.plugins.android.application)
    alias(libs.plugins.kotlin.android)
}

dependencies {
    implementation(libs.androidx.core.ktx)
    implementation(platform(libs.compose.bom))
    implementation(libs.compose.ui)
}
```

Alias membolehkan nama dependency dikawal dari satu tempat. Version catalog tidak semestinya memaksa versi akhir yang dipilih oleh resolver; dependency transitif dan constraints tetap mempengaruhi hasil resolution.

## 4. Skop dependency

| Configuration | Kegunaan umum |
|---|---|
| `implementation` | Library diperlukan oleh module, tetapi tidak dieksport sebagai API compile kepada consumer |
| `api` | Jenis/API dependency perlu kelihatan kepada consumer module |
| `compileOnly` | Diperlukan semasa compile tetapi tidak dibawa ke runtime oleh configuration ini |
| `runtimeOnly` | Diperlukan semasa runtime |
| `testImplementation` | Library untuk source test |
| `androidTestImplementation` | Library untuk instrumented Android test |
| `debugImplementation` | Library khusus variant debug |

Gunakan `implementation` sebagai pilihan biasa. Tukar kepada `api` hanya apabila consumer benar-benar perlu melihat API dependency itu.

## 5. Dependency constraints

Constraints mengawal versi modul apabila modul itu dibawa masuk ke graph dependency. Ia tidak menambah dependency dengan sendirinya.

```kotlin
dependencies {
    constraints {
        implementation("com.example:shared-library") {
            version {
                strictly("2.4.0")
            }
            because("Versi ini telah diuji bersama modul projek")
        }
    }
}
```

- `strictly` menetapkan syarat versi ketat.
- `prefer` menunjukkan versi pilihan tetapi masih boleh diselesaikan kepada versi lain.
- `reject` menolak versi tertentu.
- Jangan gunakan versi ketat secara meluas tanpa sebab kerana ia boleh menyebabkan konflik resolution.

## 6. BOM dan version alignment

BOM (Bill of Materials) menyediakan set versi yang sepadan untuk sekumpulan library. Gunakan `platform(...)` apabila library tersebut menerbitkan BOM yang sesuai. Jangan tambah versi secara manual kepada setiap library jika BOM memang menguruskannya.

```kotlin
dependencies {
    implementation(platform("group:library-bom:version"))
    implementation("group:library-a")
    implementation("group:library-b")
}
```

Semua koordinat di atas ialah placeholder.

## 7. Cari punca dependency dipilih

Arahan berguna:

```bash
./gradlew :app:dependencies
./gradlew :app:dependencyInsight --dependency kotlin-stdlib --configuration debugRuntimeClasspath
./gradlew buildEnvironment
```

- `dependencies` memaparkan graph dependency untuk configuration.
- `dependencyInsight` menerangkan sebab satu versi dipilih dan siapa yang membawanya.
- `buildEnvironment` membantu menyiasat dependency classpath build.

Nama configuration boleh berbeza mengikut plugin dan variant. Semak nama yang tersedia dalam projek.

## 8. Locking dan verification

Untuk build yang perlu lebih konsisten:
- Aktifkan dependency locking dan commit fail lock yang dihasilkan.
- Gunakan dependency verification untuk mengesahkan checksum atau signature artifact.
- Uji perubahan versi pada semua variant yang disokong.
- Simpan perubahan version catalog, lockfile dan changelog dalam commit yang sama apabila ia sebahagian daripada release.

Jangan anggap cache dependency sebagai jaminan reproducible build.

## 9. Punca masalah biasa

| Ralat | Pemeriksaan |
|---|---|
| Could not resolve dependency | Repository, koordinat group:name:version, network dan credentials |
| No matching variant | Compatibility attribute, target JVM/Android, plugin dan variant |
| Version conflict | Gunakan dependencyInsight; semak BOM dan constraints |
| Plugin not found | pluginManagement repository, plugin ID dan versi |
| Duplicate class | Dua dependency membawa class yang sama; semak graph |
| Build berbeza antara mesin | Wrapper, JDK, lockfile, dependency verification dan konfigurasi environment |

## Rujukan rasmi

- [Gradle dependency management](https://docs.gradle.org/current/userguide/core_dependency_management.html)
- [Version catalogs](https://docs.gradle.org/current/userguide/version_catalogs.html)
- [Dependency constraints](https://docs.gradle.org/current/userguide/dependency_constraints.html)
- [Dependency verification](https://docs.gradle.org/current/userguide/dependency_verification.html)
- [Android Gradle plugin compatibility](https://developer.android.com/build/releases/gradle-plugin)
