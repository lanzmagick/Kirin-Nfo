# Android UI: State, ViewModel dan Navigation

Panduan ini menerangkan cara menyusun UI Android supaya paparan, state dan logik aplikasi tidak bercampur. Contoh menggunakan Kotlin, Jetpack Compose, ViewModel dan StateFlow.

## 1. Bezakan UI dengan state

UI bertanggungjawab memaparkan keadaan aplikasi. ViewModel menyimpan dan mengurus state skrin. Repository pula mengurus sumber data seperti database, API atau fail.

Aliran asas:

```text
User action
    |
    v
Composable -> ViewModel -> Repository -> Data source
    ^              |
    |              v
    +--------- UiState
```

Satu arah aliran ini memudahkan debugging: pengguna membuat tindakan, ViewModel memprosesnya dan UI menerima state baharu.

## 2. Modelkan UiState

Gunakan satu model state yang jelas untuk setiap skrin. Elakkan banyak Boolean yang boleh menghasilkan kombinasi tidak sah.

```kotlin
data class LibraryUiState(
    val isLoading: Boolean = false,
    val items: List<LibraryItem> = emptyList(),
    val errorMessage: String? = null
)
```

Untuk skrin yang mempunyai beberapa keadaan eksklusif, sealed interface boleh digunakan:

```kotlin
sealed interface ScreenState {
    data object Loading : ScreenState
    data class Content(val items: List<LibraryItem>) : ScreenState
    data class Error(val message: String) : ScreenState
}
```

Pilih reka bentuk yang paling mudah difahami oleh skrin tersebut; jangan menambah abstraction tanpa keperluan.

## 3. ViewModel dengan StateFlow

```kotlin
class LibraryViewModel(
    private val repository: LibraryRepository
) : ViewModel() {

    private val _uiState = MutableStateFlow(LibraryUiState(isLoading = true))
    val uiState: StateFlow<LibraryUiState> = _uiState.asStateFlow()

    fun refresh() {
        viewModelScope.launch {
            _uiState.update { it.copy(isLoading = true, errorMessage = null) }

            runCatching { repository.loadItems() }
                .onSuccess { items ->
                    _uiState.update {
                        it.copy(isLoading = false, items = items)
                    }
                }
                .onFailure { error ->
                    _uiState.update {
                        it.copy(
                            isLoading = false,
                            errorMessage = error.message ?: "Ralat tidak diketahui"
                        )
                    }
                }
        }
    }
}
```

Contoh menganggap repository mempunyai fungsi suspend `loadItems()`. Dalam aplikasi sebenar, tentukan juga polisi retry, pembatalan kerja dan pemetaan exception.

## 4. Kumpul state mengikut lifecycle

Dalam Compose, gunakan lifecycle-aware collection:

```kotlin
@Composable
fun LibraryRoute(viewModel: LibraryViewModel) {
    val state by viewModel.uiState.collectAsStateWithLifecycle()

    LibraryScreen(
        state = state,
        onRefresh = viewModel::refresh
    )
}
```

Pastikan dependency lifecycle Compose yang menyediakan fungsi tersebut dimasukkan dalam projek. Elakkan mengumpul Flow secara manual tanpa mengambil kira lifecycle jika skrin boleh masuk ke background.

## 5. Stateless screen

Pisahkan screen yang menerima state dan callback daripada route yang mendapatkan ViewModel:

```kotlin
@Composable
fun LibraryScreen(
    state: LibraryUiState,
    onRefresh: () -> Unit
) {
    when {
        state.isLoading -> LoadingIndicator()
        state.errorMessage != null -> ErrorPanel(
            message = state.errorMessage,
            onRetry = onRefresh
        )
        else -> LibraryList(items = state.items)
    }
}
```

Kelebihan:
- UI lebih mudah diuji menggunakan state contoh.
- Preview tidak memerlukan database atau API.
- Callback boleh diperiksa tanpa menjalankan keseluruhan aplikasi.
- Komponen kecil boleh digunakan semula.

## 6. Navigation

Gunakan navigation route yang jelas dan hantar identifier minimum antara skrin. Jangan menghantar keseluruhan objek besar melalui route jika skrin boleh mendapatkan semula data daripada repository.

Contoh konsep route:

```kotlin
@Serializable
data object LibraryRoute

@Serializable
data class DetailsRoute(val itemId: String)
```

Contoh di atas menunjukkan jenis route; pendaftaran dan pemanggilan route perlu mengikut versi Navigation Compose yang digunakan projek. Pastikan versi plugin dan library sepadan.

## 7. Simpan state pada tempat yang betul

| Jenis data | Tempat sesuai |
|---|---|
| State paparan sementara, contohnya dialog terbuka | Composable atau state holder |
| State skrin yang perlu bertahan semasa perubahan konfigurasi | ViewModel |
| Nilai kecil untuk pemulihan selepas process death | SavedStateHandle / saved state |
| Data pengguna yang perlu kekal selepas app ditutup | Room, DataStore atau storan kekal |
| Data rangkaian yang boleh dimuat semula | Repository / cache |

ViewModel bukan database. Jangan gunakan ViewModel sebagai storan kekal.

## 8. Side effects

Navigasi, Snackbar dan permission request ialah tindakan, bukan state paparan biasa. Hantar event atau callback dengan lifecycle yang terkawal. Elakkan memanggil navigasi terus daripada setiap recomposition kerana UI boleh recomposition berulang kali.

## 9. Troubleshooting

- **UI tidak berubah:** pastikan state yang didedahkan ialah StateFlow/observable dan bukan pemboleh ubah biasa.
- **Data hilang selepas proses dibunuh:** pindahkan data penting ke database/DataStore; gunakan SavedStateHandle hanya untuk state kecil yang boleh disimpan.
- **Job terus berjalan selepas skrin hilang:** semak scope coroutine dan siapa pemilik kerja tersebut.
- **Navigasi berganda:** pastikan event tidak diproses semula pada setiap recomposition.
- **Preview gagal:** asingkan Composable stateless daripada ViewModel dan dependency injection.

## Rujukan rasmi

- [Android app architecture](https://developer.android.com/topic/architecture)
- [UI layer](https://developer.android.com/topic/architecture/ui-layer)
- [State in Jetpack Compose](https://developer.android.com/develop/ui/compose/state)
- [Activity lifecycle](https://developer.android.com/guide/components/activities/activity-lifecycle)
- [Navigation for Compose](https://developer.android.com/develop/ui/compose/navigation)
