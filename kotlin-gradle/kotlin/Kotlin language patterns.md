# Kotlin: Corak Bahasa dan Amalan Kod

Panduan ini merangkum ciri Kotlin yang kerap digunakan dalam aplikasi Android, backend, library dan projek Gradle.

## 1. Null safety

Jenis biasa tidak menerima `null`; jenis nullable menggunakan `?`.

```kotlin
val title: String = "Kirin"
val subtitle: String? = null

val length = subtitle?.length ?: 0
```

- `?.` menjalankan akses jika nilai bukan null.
- `?:` (Elvis operator) memberi nilai fallback.
- `!!` memaksa nilai dianggap bukan null dan boleh menyebabkan NullPointerException. Elakkan kecuali anda benar-benar pasti.

## 2. Data class

Gunakan data class untuk model data yang tidak memerlukan identiti mutable yang kompleks:

```kotlin
data class User(
    val id: String,
    val displayName: String,
    val isActive: Boolean
)
```

Kotlin menjana fungsi seperti `equals()`, `hashCode()`, `toString()` dan `copy()` mengikut peraturan data class.

Gunakan `val` untuk property immutable sebagai pilihan biasa. Mutable state hanya apabila ada sebab yang jelas.

## 3. Sealed class dan sealed interface

Sesuai untuk set keadaan yang diketahui:

```kotlin
sealed interface DownloadState {
    data object Idle : DownloadState
    data object Running : DownloadState
    data class Completed(val filePath: String) : DownloadState
    data class Failed(val reason: String) : DownloadState
}

fun message(state: DownloadState): String = when (state) {
    DownloadState.Idle -> "Belum bermula"
    DownloadState.Running -> "Sedang berjalan"
    is DownloadState.Completed -> "Selesai: ${state.filePath}"
    is DownloadState.Failed -> "Gagal: ${state.reason}"
}
```

Compiler boleh membantu memastikan semua keadaan dikendalikan dalam `when` apabila jenis diketahui sepenuhnya.

## 4. Extension function

Extension function menambah cara pemanggilan pada jenis sedia ada tanpa mengubah class asal:

```kotlin
fun String?.orUnknown(): String = this ?: "Tidak diketahui"

val sourceName = nullableName.orUnknown()
```

Gunakan extension untuk fungsi kecil yang semantik dan skopnya jelas. Elakkan membina extension yang menyembunyikan side effect besar.

## 5. Scope functions

| Fungsi | Rujukan objek | Nilai pulangan | Kegunaan biasa |
|---|---|---|---|
| `let` | `it` | Hasil lambda | Transformasi nullable atau chaining |
| `run` | `this` | Hasil lambda | Mengira hasil dalam konteks objek |
| `with` | `this` | Hasil lambda | Beberapa operasi pada objek |
| `apply` | `this` | Objek asal | Konfigurasi objek |
| `also` | `it` | Objek asal | Logging atau side task ringkas |

Contoh:

```kotlin
val request = Request().apply {
    timeoutMillis = 5_000
    followRedirects = true
}
```

Jangan menggabungkan scope functions secara berlapis sehingga pembaca tidak tahu objek mana yang dirujuk oleh `this` atau `it`.

## 6. Collection operations

```kotlin
val activeNames = users
    .filter { it.isActive }
    .map { it.displayName }
    .sorted()
```

Fungsi biasa:
- `map`: menukar setiap elemen.
- `filter`: memilih elemen yang memenuhi syarat.
- `associateBy`: membina map mengikut key.
- `groupBy`: mengelompokkan elemen.
- `distinctBy`: membuang item berulang berdasarkan key.

Untuk koleksi besar atau aliran yang berterusan, pertimbangkan Sequence atau Flow jika ia memberi manfaat yang terbukti.

## 7. Coroutine ringkas

```kotlin
suspend fun loadProfile(): Profile {
    return withContext(Dispatchers.IO) {
        repository.fetchProfile()
    }
}
```

Gunakan dispatcher mengikut jenis kerja:
- Main untuk interaksi UI.
- IO untuk operasi blocking seperti file/network lama.
- Default untuk pengiraan CPU-intensive.

API suspend yang sudah non-blocking tidak semestinya perlu dibungkus ke IO secara automatik. Jangan guna `GlobalScope` untuk kerja aplikasi biasa; pilih scope yang mempunyai lifecycle.

## 8. Immutability dan visibility

- Pilih `val` berbanding `var` jika nilai tidak perlu diubah.
- Hadkan visibility kepada `private` atau `internal` jika API tidak perlu dieksport.
- Elakkan mutable collection dikongsi tanpa kawalan.
- Dedahkan read-only interface seperti `List` atau `StateFlow` apabila caller hanya perlu membaca.

## 9. Masalah lazim

| Masalah | Punca / penyelesaian |
|---|---|
| NPE walaupun Kotlin null-safe | Platform type dari Java, penggunaan `!!` atau interop |
| when tidak exhaustive | Tambah semua branch sealed type atau else yang sesuai |
| Coroutine terus hidup | Scope tidak terikat dengan pemilik kerja |
| Collection menghasilkan salinan besar | Semak operasi eager; gunakan Sequence/Flow bila sesuai |
| Extension mengelirukan | Kurangkan overload dan jelaskan nama/fungsi |

## Rujukan rasmi

- [Kotlin Null Safety](https://kotlinlang.org/docs/null-safety.html)
- [Sealed Classes and Interfaces](https://kotlinlang.org/docs/sealed-classes.html)
- [Scope Functions](https://kotlinlang.org/docs/scope-functions.html)
- [Data Classes](https://kotlinlang.org/docs/data-classes.html)
- [Coroutines Guide](https://kotlinlang.org/docs/coroutines-guide.html)
