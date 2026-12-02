# Kamus Kotlin dan Gradle

- **Coroutine:** Mekanisme Kotlin untuk kerja asynchronous yang ringan.
- **suspend function:** Fungsi yang boleh digantung dan disambung semula dalam coroutine.
- **Flow:** Aliran nilai asynchronous yang boleh diperhatikan dan diproses.
- **StateFlow:** Flow yang menyimpan state semasa dan memancarkan kemas kini.
- **Data class:** Kelas untuk menyimpan data dengan fungsi standard dijana.
- **Extension function:** Fungsi yang menambah cara pemanggilan pada jenis sedia ada.
- **Null safety:** Sistem Kotlin untuk mengurangkan ralat penggunaan nilai null.
- **Sealed class/interface:** Jenis yang mengehadkan subclass kepada set diketahui.
- **DSL:** Domain-Specific Language; sintaks khusus domain seperti Gradle Kotlin DSL.
- **Gradle:** Build automation tool untuk task, dependency dan proses build.
- **Plugin:** Sambungan Gradle yang menambah task atau konfigurasi.
- **Dependency configuration:** Skop dependency seperti implementation, api dan testImplementation.
- **Build variant:** Gabungan build type dan product flavor.
- **Build type:** Konfigurasi seperti debug atau release.
- **Product flavor:** Variasi aplikasi seperti demo, free atau full.
- **Task:** Unit kerja Gradle seperti assemble, test atau lint.
- **Wrapper:** Skrip dan versi Gradle projek untuk build konsisten.
- **KSP:** Kotlin Symbol Processing untuk memproses simbol Kotlin ketika build.
- **KAPT:** Kotlin Annotation Processing Tool.

## Istilah dependency management
- **Version catalog:** Fail berpusat seperti libs.versions.toml yang menyimpan alias plugin dan library.
- **BOM (Bill of Materials):** Pakej metadata dependency yang menyelaraskan versi beberapa library.
- **Dependency constraint:** Syarat versi untuk modul dependency tanpa menambah dependency itu sendiri.
- **Dependency resolution:** Proses Gradle memilih dan memuat turun versi dependency yang diperlukan.
- **Transitive dependency:** Library yang dibawa masuk oleh dependency lain.
- **Dependency locking:** Mekanisme merekod versi yang telah diselesaikan supaya build lebih konsisten.
- **Repository (Gradle):** Sumber tempat Gradle mencari plugin dan artifact library.
- **Variant-aware resolution:** Pemilihan artifact berdasarkan atribut seperti platform, build type dan target.
