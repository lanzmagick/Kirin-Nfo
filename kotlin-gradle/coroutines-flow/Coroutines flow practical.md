# Kotlin Coroutines dan Flow Secara Praktikal

Coroutines membantu menjalankan kerja asynchronous tanpa menyekat thread secara tidak perlu. Flow pula mewakili aliran nilai yang boleh dikumpul oleh pemanggil.

## 1. Fungsi suspend

Fungsi suspend boleh menggantung dan menyambung kerja tanpa menyekat thread semasa. Ia bukan bermaksud fungsi itu automatik berjalan pada background thread.

%%%kotlin
suspend fun loadProfile(userId: String): Profile {
    return api.getProfile(userId)
}
%%%

Penukaran dispatcher atau kerja I/O perlu dibuat dengan sengaja pada lapisan yang bertanggungjawab.

## 2. Scope dan structured concurrency

Coroutine patut dilancarkan dalam scope yang mempunyai pemilik lifecycle. Struktur parent-child membolehkan pembatalan dan kegagalan diurus secara tersusun.

- viewModelScope: kerja yang terikat kepada ViewModel.
- lifecycleScope: kerja yang terikat kepada LifecycleOwner.
- coroutineScope: bina scope anak di dalam suspend function.
- supervisorScope: kegagalan satu anak tidak semestinya membatalkan anak lain.

Elakkan GlobalScope untuk kerja aplikasi biasa kerana ia tiada pemilik lifecycle yang jelas.

## 3. launch berbanding async

| Builder | Hasil | Kegunaan |
|---|---|---|
| launch | Job | Jalankan kerja tanpa hasil nilai |
| async | Deferred<T> | Jalankan kerja yang menghasilkan nilai dan diambil dengan await() |

%%%kotlin
viewModelScope.launch {
    val profile = async { repository.profile() }
    val settings = async { repository.settings() }
    show(profile.await(), settings.await())
}
%%%

Gunakan async hanya apabila kerja memang perlu menghasilkan nilai, dan pastikan exception daripada await() dikendalikan.

## 4. Dispatcher

- Dispatchers.Main: operasi UI pada Android.
- Dispatchers.IO: operasi blocking seperti fail atau rangkaian daripada API blocking.
- Dispatchers.Default: pengiraan CPU yang berat.
- Dispatchers.Unconfined: penggunaan khusus; bukan pilihan lalai untuk aplikasi.

Jika library sudah asynchronous dan tidak blocking, jangan menukar dispatcher secara automatik tanpa sebab. Untuk repository yang menjalankan operasi blocking, pindahkan kerja itu ke dispatcher yang sesuai.

## 5. Pembatalan dan exception

Jangan telan CancellationException:

%%%kotlin
suspend fun refresh() {
    try {
        repository.refresh()
    } catch (e: CancellationException) {
        throw e
    } catch (e: Exception) {
        // Tukar kepada ralat domain atau UI state.
    }
}
%%%

Jangan gunakan CoroutineExceptionHandler sebagai pengganti pengendalian exception biasa. async menyimpan kegagalan dalam Deferred dan ia lazimnya diperhatikan melalui await().

## 6. Flow, StateFlow dan SharedFlow

| Jenis | Ciri | Kegunaan |
|---|---|---|
| Flow<T> | Lazimnya cold; kod bermula apabila dikumpul | Query atau pipeline data |
| StateFlow<T> | Hot; sentiasa mempunyai nilai semasa | State UI |
| SharedFlow<T> | Hot; berkongsi nilai kepada beberapa collector | Siaran dalam memori |

%%%kotlin
val uiState: StateFlow<UiState> =
    repository.observeItems()
        .map { items -> UiState.Content(items) }
        .catch { error -> emit(UiState.Error(error.message)) }
        .stateIn(
            scope = viewModelScope,
            started = SharingStarted.WhileSubscribed(5_000),
            initialValue = UiState.Loading
        )
%%%

Jangan tukar semua kegagalan menjadi senarai kosong jika UI perlu membezakan keadaan kosong daripada keadaan gagal.

## 7. Kumpul Flow mengikut lifecycle

Untuk aplikasi Android, gunakan pengumpulan yang sedar lifecycle seperti repeatOnLifecycle atau collectAsStateWithLifecycle mengikut UI toolkit. Ini mengelakkan collector UI terus aktif apabila skrin tidak berada dalam keadaan sesuai.

## 8. Operator penting

- map: tukar setiap nilai.
- filter: tapis nilai.
- combine: gabungkan beberapa aliran terkini.
- flatMapLatest: tukar kepada aliran baharu dan batalkan aliran sebelumnya apabila input berubah.
- debounce: tunggu tempoh senyap sebelum meneruskan nilai.
- distinctUntilChanged: abaikan nilai berturut-turut yang sama.
- flowOn: tetapkan context untuk operasi upstream.

## 9. Kesilapan lazim

- Menggunakan GlobalScope untuk kerja UI.
- Menjalankan operasi blocking pada Main thread.
- Mengabaikan CancellationException.
- Menganggap suspend semestinya bermaksud background thread.
- Mengumpul Flow berkali-kali tanpa memahami sama ada ia cold atau hot.
- Menggunakan SharedFlow untuk state semasa sedangkan StateFlow lebih sesuai.
- Menukar error kepada nilai kosong sehingga punca masalah tersembunyi.

## Dokumentasi rasmi

- [Coroutines basics](https://kotlinlang.org/docs/coroutines-basics.html)
- [Coroutine exception handling](https://kotlinlang.org/docs/exception-handling.html)
- [Coroutines guide](https://kotlinlang.org/docs/coroutines-guide.html)
- [Android architecture recommendations](https://developer.android.com/topic/architecture/recommendations)
