# Komponen Android dan Kitar Hayat Aplikasi

Dokumen ini menerangkan komponen Android yang kerap ditemui dan cara mengurus kitar hayatnya.

## 1. Komponen utama

| Komponen | Tanggungjawab | Contoh |
|---|---|---|
| Activity | UI yang berinteraksi dengan pengguna | Skrin utama, tetapan |
| Service | Kerja yang tidak mempunyai UI secara langsung | Playback atau operasi yang memenuhi syarat platform |
| BroadcastReceiver | Bertindak terhadap broadcast | Event sistem atau aplikasi |
| ContentProvider | Menyediakan data melalui URI | Perkongsian data antara aplikasi |
| Application | Inisialisasi pada peringkat proses | Setup library atau dependency container |

Komponen bukan pengganti antara satu sama lain. Pilih mengikut keperluan platform dan tempoh kerja.

## 2. Activity lifecycle

- onCreate(): bina struktur awal UI dan pulihkan state yang disimpan.
- onStart(): Activity mula kelihatan.
- onResume(): Activity berada di hadapan dan boleh menerima interaksi.
- onPause(): kehilangan fokus; jeda kerja UI yang sensitif.
- onStop(): Activity tidak lagi kelihatan.
- onDestroy(): Activity sedang dimusnahkan; jangan anggap callback ini sentiasa dipanggil sebelum proses mati.

Pairkan pendaftaran listener, receiver atau resource dengan callback yang sesuai supaya tidak berlaku kebocoran atau pemprosesan berganda.

## 3. Simpan state dengan betul

1. UI state sementara — tab dipilih, teks carian atau dialog terbuka.
2. State semasa konfigurasi — gunakan ViewModel atau mekanisme state-saving yang sesuai.
3. Data jangka panjang — tetapan, bookmark atau rekod muat turun; simpan dalam DataStore, Room atau storage sesuai.
4. State selepas process death — jangan bergantung pada memori proses; simpan data penting secara berterusan dan pulihkan state minimum.

ViewModel mengekalkan state bagi skop UI tertentu merentasi perubahan konfigurasi, tetapi bukan pangkalan data dan bukan jaminan data kekal selepas proses ditamatkan.

## 4. Permission dan AndroidManifest

Permission yang diminta dalam manifest tidak semestinya terus memberi akses. Untuk runtime permission, aplikasi perlu meminta kebenaran pada masa yang sesuai dan mengendalikan keadaan ditolak.

%%%xml
<uses-permission android:name="android.permission.INTERNET" />
%%%

Komponen yang dieksport kepada aplikasi lain perlu ditandakan dengan jelas:

%%%xml
<activity
    android:name=".MainActivity"
    android:exported="true">
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LAUNCHER" />
    </intent-filter>
</activity>
%%%

android:exported="true" membenarkan komponen dipanggil dari luar aplikasi melalui mekanisme yang dibenarkan. Jangan eksport komponen dalaman tanpa keperluan; semak permission dan input yang diterima.

## 5. Kerja latar belakang

- Coroutine: kerja asynchronous yang terikat kepada lifecycle pemanggil.
- WorkManager: kerja tertangguh yang perlu dijadualkan dengan constraints.
- Foreground service: kerja berlangsung yang memenuhi syarat foreground-service dan keperluan notifikasi.
- AlarmManager: kerja berasaskan masa yang memerlukan semantik alarm tertentu.

Jangan gunakan thread biasa atau service sebagai jalan pintas untuk mengelak batasan background execution Android.

## 6. Corak ViewModel dan UI state

%%%kotlin
data class ScreenUiState(
    val loading: Boolean = false,
    val title: String = "",
    val error: String? = null
)

class ScreenViewModel : ViewModel() {
    private val _uiState = MutableStateFlow(ScreenUiState())
    val uiState: StateFlow<ScreenUiState> = _uiState.asStateFlow()

    fun load() = viewModelScope.launch {
        _uiState.update { it.copy(loading = true, error = null) }
        // Panggil repository dan kemas kini state di sini.
    }
}
%%%

UI patut memaparkan state yang didedahkan ViewModel dan menghantar tindakan pengguna kembali kepadanya. Elakkan menyimpan Activity, Fragment atau View dalam ViewModel.

## 7. Kesilapan lazim

| Masalah | Punca yang mungkin | Tindakan |
|---|---|---|
| Crash selepas kembali ke skrin | Reference UI lama atau state tidak dipulihkan | Semak lifecycle dan pemilikan state |
| Kerja berjalan dua kali | Listener/observer didaftarkan berulang | Semak pasangan register/unregister |
| Data hilang selepas app ditutup | Data hanya dalam memori | Simpan ke storage berterusan |
| Permission ditolak | Aplikasi menganggap permission sentiasa diberi | Periksa status dan sediakan aliran alternatif |
| Kerja latar tidak selesai | Salah pilih API atau syarat OS | Gunakan API yang sesuai dengan jenis kerja |

## Dokumentasi rasmi

- [Android app components](https://developer.android.com/guide/components/fundamentals)
- [Activity lifecycle](https://developer.android.com/guide/components/activities/activity-lifecycle)
- [App architecture](https://developer.android.com/topic/architecture)
- [Background tasks](https://developer.android.com/develop/background-work)
- [Runtime permissions](https://developer.android.com/training/permissions/requesting)
