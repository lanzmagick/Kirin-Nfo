# Kamus Android

- **AAB (Android App Bundle):** Format penerbitan yang membolehkan Google Play menghasilkan APK sesuai untuk peranti.
- **ADB:** Android Debug Bridge; alat command-line untuk berkomunikasi dengan peranti atau emulator.
- **Activity:** Komponen Android yang mewakili satu skrin atau titik interaksi.
- **APK:** Pakej pemasangan aplikasi Android.
- **ANR:** Application Not Responding; aplikasi tidak memberi respons dalam tempoh dijangka.
- **AndroidManifest.xml:** Fail deklarasi komponen, permission dan konfigurasi aplikasi.
- **App signing:** Proses menandatangani aplikasi menggunakan sijil dan private key.
- **ART:** Android Runtime yang menjalankan aplikasi Android.
- **BroadcastReceiver:** Komponen yang menerima broadcast sistem atau aplikasi.
- **ContentProvider:** Komponen untuk mengurus dan berkongsi data.
- **Context:** Rujukan kepada persekitaran aplikasi atau komponen Android.
- **DEX:** Format bytecode yang digunakan Android Runtime.
- **Emulator:** Peranti Android maya untuk pembangunan dan ujian.
- **Foreground service:** Servis berterusan yang memaparkan notifikasi.
- **Intent:** Mesej untuk meminta tindakan daripada komponen Android.
- **Jetpack:** Koleksi library dan alat pembangunan Android.
- **minSdk:** Versi Android minimum yang disokong aplikasi.
- **Notification channel:** Kategori notifikasi yang boleh dikawal pengguna.
- **Permission:** Kebenaran menggunakan kamera, lokasi, mikrofon dan sumber lain.
- **targetSdk:** Versi API sasaran untuk tingkah laku keserasian platform.
- **ViewModel:** Komponen seni bina untuk mengurus state UI.
- **WorkManager:** API untuk kerja latar belakang yang perlu dijadualkan.

## Istilah UI dan state
- **Composable:** Fungsi Kotlin yang digunakan untuk membina UI Jetpack Compose.
- **Recomposition:** Proses Compose menjalankan semula bahagian UI apabila state yang diperhatikan berubah.
- **State hoisting:** Memindahkan state ke parent supaya beberapa komponen boleh berkongsi dan mengawal state yang sama.
- **Stateless UI:** Composable yang menerima nilai dan callback tanpa menyimpan state aplikasi sendiri.
- **Lifecycle-aware collection:** Pengumpulan Flow yang mengambil kira lifecycle skrin supaya kerja UI tidak berjalan tanpa keperluan.
- **SavedStateHandle:** Mekanisme ViewModel untuk menyimpan state kecil yang boleh dipulihkan selepas process recreation.
- **Navigation route:** Identiti destinasi yang digunakan untuk berpindah antara skrin.

## Istilah seni bina dan data
- **UI layer:** Lapisan yang memaparkan state dan menerima tindakan pengguna.
- **Data layer:** Lapisan yang menyediakan data melalui repository dan data source.
- **Domain layer:** Lapisan pilihan untuk use case atau peraturan perniagaan yang dikongsi.
- **UDF (Unidirectional Data Flow):** Corak data mengalir ke UI dan tindakan dihantar kembali kepada pemilik state.
- **Repository:** Abstraksi yang menggabungkan satu atau lebih data source.
- **Data source:** Sumber seperti database, API, fail atau cache.
- **Offline-first:** Reka bentuk yang membolehkan UI bergantung pada data local dan menyelaras dengan remote.
- **Migration:** Perubahan schema database daripada versi lama kepada versi baharu.
- **Room:** Library Android untuk database SQLite dengan pemeriksaan query ketika compile.
- **DataStore:** Library untuk menyimpan preference atau object kecil secara asynchronous.
- **Dependency injection:** Kaedah membekalkan dependency dari luar kelas yang menggunakannya.

## Istilah testing dan performance
- **Unit test:** Ujian unit logik kecil secara terasing.
- **Instrumented test:** Ujian yang berjalan pada Android device/emulator.
- **UI test:** Ujian interaksi paparan dan navigation.
- **Macrobenchmark:** Ujian prestasi aliran aplikasi yang lebih besar seperti startup dan scrolling.
- **Baseline Profile:** Senarai kod penting untuk membantu runtime mengoptimumkan laluan yang kerap digunakan.
- **Jank:** Frame yang lambat atau tidak konsisten sehingga paparan terasa tersekat.
- **StrictMode:** Alat developer untuk mengesan operasi tertentu yang tidak sesuai seperti disk/network access pada main thread.
