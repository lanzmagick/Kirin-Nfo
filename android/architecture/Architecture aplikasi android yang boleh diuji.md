# Seni Bina Aplikasi Android yang Boleh Diuji

Dokumen ini ialah blueprint untuk projek Android baharu atau refactor aplikasi sedia ada. Matlamatnya memisahkan UI, peraturan aplikasi dan sumber data supaya setiap bahagian boleh diuji tanpa menjalankan keseluruhan aplikasi.

## 1. Prinsip seni bina

Gunakan prinsip berikut sebagai asas:

- Separation of concerns: setiap kelas atau module mempunyai tanggungjawab yang jelas.
- Unidirectional Data Flow (UDF): UI menghantar action; state bergerak ke UI.
- Single source of truth: satu lapisan bertanggungjawab bagi data tertentu.
- Dependency inversion: lapisan atas bergantung pada kontrak, bukan implementation storage atau network.
- Lifecycle-aware work: kerja UI mengikut lifecycle; kerja yang perlu diteruskan diurus secara berasingan.
- Testability: dependency luar boleh diganti dengan fake dalam ujian.

Android Developers mencadangkan sekurang-kurangnya UI layer dan data layer; domain layer boleh ditambah apabila logik perlu dikongsi atau dipermudahkan.

## 2. Struktur package/module asas

Untuk aplikasi sederhana, struktur satu Android module boleh memadai:

~~~text
app/
  src/main/
    java/com/example/app/
      app/
      core/
      data/
        local/
        remote/
        repository/
      domain/
        model/
        usecase/
      feature/
        home/
          HomeRoute.kt
          HomeScreen.kt
          HomeViewModel.kt
          HomeUiState.kt
        settings/
      navigation/
    res/
    AndroidManifest.xml
  src/test/
  src/androidTest/
~~~

Folder ialah sempadan organisasi, bukan kewajipan Gradle module. Untuk projek besar, pindahkan feature atau library yang mempunyai API dan lifecycle jelas kepada Gradle module berasingan.

## 3. Tanggungjawab lapisan

| Lapisan | Tanggungjawab | Elakkan |
|---|---|---|
| UI | Papar state, input dan accessibility | Query database secara terus |
| ViewModel/state holder | State skrin dan koordinasi action | Menjadi tempat simpan semua data kekal |
| Domain | Model dan use case yang berkongsi business rule | Mengandungi Android UI dependency tanpa sebab |
| Repository | Menyediakan data dan menyatukan sumber | Mendedahkan butiran HTTP/SQL kepada UI |
| Data source | Room, DataStore, API, file atau service | Mengandungi logik paparan |

Domain layer bersifat pilihan. Jangan cipta use case untuk setiap operasi satu baris jika ia hanya menambah lapisan tanpa manfaat.

## 4. UI State

Modelkan keadaan skrin dengan satu state yang boleh dijangka:

~~~kotlin
data class HomeUiState(
    val isLoading: Boolean = false,
    val items: List<ItemUiModel> = emptyList(),
    val message: String? = null
)
~~~

Untuk keadaan eksklusif seperti Loading, Content dan Error, sealed interface boleh mengelakkan kombinasi Boolean yang tidak sah.

ViewModel mendedahkan StateFlow read-only. UI menghantar event melalui fungsi callback seperti refresh(), retry() atau onItemSelected().

## 5. Repository contract

Letakkan kontrak yang mudah diuji:

~~~kotlin
interface ItemsRepository {
    fun observeItems(): Flow<List<Item>>
    suspend fun refresh(): Result<Unit>
}
~~~

Implementation repository boleh menggunakan Room sebagai sumber local dan API sebagai sumber remote. UI tidak perlu tahu bagaimana data diselaraskan.

Pastikan Result atau error model mempunyai makna jelas. Jangan menyembunyikan semua kegagalan sebagai empty list kerana UI tidak dapat membezakan keadaan kosong dengan kegagalan rangkaian.

## 6. Dependency injection

Pilih manual dependency injection untuk aplikasi kecil atau Hilt/Dagger apabila graph dependency semakin besar. Elakkan singleton global yang mutable tanpa ownership. Tentukan scope berdasarkan lifecycle sebenar: application, feature, navigation graph atau screen.

Jangan menyimpan Activity, View atau Context yang mempunyai lifecycle pendek dalam singleton.

## 7. Navigation dan feature boundaries

- Hantar ID atau parameter kecil melalui route.
- Ambil data lengkap daripada repository di screen destinasi.
- Jangan menjadikan global navigation controller sebagai tempat semua business logic.
- Letakkan deep link validation pada boundary yang sesuai.
- Pastikan back stack dan process recreation diuji.

## 8. Error model

Bezakan sekurang-kurangnya:
- validation error;
- network unavailable/timeout;
- server rejected request;
- authentication expired;
- local storage failure;
- unexpected internal error.

Mesej kepada pengguna perlu sesuai dan tidak membocorkan stack trace atau secret. Log dalaman perlu mempunyai request ID atau konteks yang berguna tanpa data sensitif.

## 9. Checklist seni bina sebelum coding

- [ ] Apakah screen dan user flow utama?
- [ ] Apakah data yang kekal selepas app ditutup?
- [ ] Apakah API, database atau sumber local yang terlibat?
- [ ] Siapa pemilik state setiap skrin?
- [ ] Bagaimana offline mode dan retry berfungsi?
- [ ] Apakah permission yang benar-benar diperlukan?
- [ ] Bagaimana dependency boleh diganti dalam test?
- [ ] Apakah minimum Android API dan peranti sasaran?
- [ ] Bagaimana migration dan backup data dikendalikan?

## 10. Rujukan rasmi

- [Guide to app architecture](https://developer.android.com/topic/architecture)
- [Recommendations for Android architecture](https://developer.android.com/topic/architecture/recommendations)
- [UI layer](https://developer.android.com/topic/architecture/ui-layer)
- [Data layer](https://developer.android.com/topic/architecture/data-layer)

> Semak cadangan rasmi dan compatibility library pada masa projek dibina. Seni bina ialah garis panduan, bukan templat wajib untuk semua aplikasi.
