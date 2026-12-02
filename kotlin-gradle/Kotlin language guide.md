# Panduan Kotlin untuk Pembangunan Aplikasi

Kotlin ialah bahasa yang digunakan secara meluas untuk Android dan platform JVM. Panduan ini merangkumi asas sintaks yang kerap digunakan dalam projek aplikasi.

## 1. Pemboleh ubah

```kotlin
val appName = "Kirin"
var downloadCount = 0

downloadCount += 1
```

- `val`: rujukan tidak boleh ditukar selepas ditetapkan.
- `var`: nilai boleh ditukar.
- Utamakan `val`; gunakan `var` hanya apabila perubahan memang diperlukan.

## 2. Jenis nullable

Kotlin membezakan jenis yang boleh menyimpan `null` dan yang tidak.

```kotlin
var nickname: String? = null
val displayName = nickname ?: "Pengguna"
```

Operator penting:
- `?.` panggil ahli hanya jika nilai bukan null.
- `?:` sediakan nilai gantian.
- `!!` memaksa nilai dianggap bukan null; elakkan jika tiada jaminan kukuh kerana ia boleh menyebabkan crash.

## 3. Fungsi dan data class

```kotlin
fun formatTitle(title: String, maxLength: Int = 30): String {
    return title.take(maxLength)
}

data class MediaItem(
    val id: String,
    val title: String,
    val url: String
)
```

Gunakan data class untuk model data yang membawa nilai. Jangan simpan objek UI atau Context dalam model domain tanpa sebab yang jelas.

## 4. Koleksi

```kotlin
val names = listOf("Aina", "Budi", "Citra")
val enabled = names.filter { it.isNotBlank() }
val labels = enabled.map { it.uppercase() }
```

- `List`: koleksi berurutan.
- `Set`: koleksi nilai unik.
- `Map`: pasangan kunci dan nilai.
- Pilih koleksi immutable apabila data tidak perlu diubah.

## 5. Sealed class untuk status

```kotlin
sealed interface DownloadState {
    data object Idle : DownloadState
    data object Running : DownloadState
    data class Failed(val reason: String) : DownloadState
    data class Complete(val filePath: String) : DownloadState
}
```

Status yang jelas membantu UI memaparkan keadaan tanpa bergantung pada banyak boolean yang boleh bercanggah.

## 6. Coroutine secara ringkas

Coroutine sesuai untuk kerja asynchronous seperti rangkaian dan pangkalan data. Jangan jalankan operasi berat pada main thread.

```kotlin
viewModelScope.launch {
    val result = repository.loadItems()
    // Kemas kini state selepas operasi selesai.
}
```

Gunakan dispatcher yang sesuai di lapisan repository apabila melakukan kerja blocking atau CPU-intensive. Tangani cancellation dan exception; jangan menelan semua exception secara senyap.

## 7. Amalan baik

- Namakan fungsi berdasarkan tindakan: `loadLibrary()`, `saveSettings()`.
- Elakkan fungsi terlalu panjang dan kelas yang memegang terlalu banyak tanggungjawab.
- Pisahkan UI, domain dan data mengikut skala projek.
- Jangan gunakan `GlobalScope` untuk kerja aplikasi biasa.
- Tambah ujian bagi logik yang mempunyai banyak keadaan.
- Jangan log token, kata laluan atau maklumat sensitif.

## Rujukan

- [Kotlin Documentation](https://kotlinlang.org/docs/home.html)
- [Kotlin Koans](https://kotlinlang.org/docs/koans.html)
- [Kotlin Coroutines Guide](https://kotlinlang.org/docs/coroutines-guide.html)
- [Android Kotlin](https://developer.android.com/kotlin)
