# Simpanan Data dan Networking Android

Dokumen ini membantu memilih storage yang betul dan membina aliran data yang tahan terhadap network failure, process death dan perubahan schema.

## 1. Pilih storan mengikut data

| Keperluan | Pilihan lazim |
|---|---|
| Rekod berstruktur, carian, hubungan dan transaksi | Room di atas SQLite |
| Tetapan kecil dan key-value | DataStore |
| Fail media atau dokumen pengguna | App-specific storage / Storage Access Framework |
| Cache sementara | Cache directory atau cache database |
| Kerja latar yang perlu dijadualkan dan dipastikan berjalan | WorkManager |
| Data rahsia seperti token | Android Keystore bersama penyimpanan token yang sesuai |

Jangan menyimpan semua data dalam SharedPreferences atau satu fail JSON apabila data telah menjadi kompleks dan memerlukan query/transaksi.

## 2. Room dan migration

Entity mewakili jadual, DAO mengandungi query dan RoomDatabase menyatukan komponen. Setiap schema change perlu mempunyai migration yang diuji.

~~~kotlin
@Entity(tableName = "notes")
data class NoteEntity(
    @PrimaryKey val id: String,
    val title: String,
    val updatedAt: Long
)

@Dao
interface NoteDao {
    @Query("SELECT * FROM notes ORDER BY updatedAt DESC")
    fun observeNotes(): Flow<List<NoteEntity>>
}
~~~

Contoh ini hanya menunjukkan struktur. Tambahkan database class, converter dan migration sebenar mengikut schema projek.

Jangan gunakan destructive migration pada data pengguna tanpa keputusan produk yang jelas. Migration test perlu memastikan data lama kekal dan schema baharu boleh digunakan.

## 3. DataStore

DataStore sesuai untuk preference atau object kecil. Ia bukan pengganti database relational. Gunakan API asynchronous dan elakkan blocking disk IO pada main thread.

Simpan preference bertipe dan gunakan default yang jelas apabila key tiada. Untuk data sensitif, fahami bahawa DataStore biasa tidak secara automatik memberikan encryption.

## 4. Networking

Gunakan satu lapisan API client yang:
- menetapkan connect/read/write timeout;
- mengurus serialization;
- memeriksa HTTP status;
- mengendalikan cancellation;
- menyokong TLS;
- mengawal log supaya token tidak dicetak;
- menyediakan error model yang konsisten.

Jangan membuat request terus daripada composable. Repository atau data source patut menyelaraskan network dengan local cache.

## 5. Offline-first

Corak lazim:
1. UI membaca data daripada local database.
2. Refresh meminta data remote.
3. Repository memvalidasi response.
4. Data remote ditulis ke local database.
5. Flow local mengemas kini UI.
6. Jika request gagal, UI masih boleh memaparkan data terakhir dan status stale.

Jangan menggantikan data baik dengan empty response apabila network failure berlaku.

## 6. Retry dan timeout

Retry hanya untuk operasi yang sesuai. GET biasanya lebih selamat diulang berbanding operasi yang menghasilkan transaksi baharu. Untuk operasi write, gunakan idempotency key atau reka bentuk server yang dapat mengesan duplicate request apabila diperlukan.

Gunakan exponential backoff dengan had cubaan, jitter dan cancellation. Jangan mengulang authentication/validation error seolah-olah ia masalah rangkaian sementara.

## 7. Permission dan akses fail

Minta permission hanya ketika fungsi memerlukannya. Gunakan Storage Access Framework untuk fail yang dipilih pengguna apabila sesuai. Jangan meminta broad storage access jika app hanya memerlukan satu dokumen atau media yang pengguna pilih.

## 8. Background work

WorkManager sesuai untuk kerja tertunda yang perlu dijalankan apabila constraints dipenuhi. Ia bukan pemasa tepat untuk playback masa nyata atau operasi yang perlu bertindak serta-merta. Gunakan foreground service hanya untuk kerja yang benar-benar memerlukan notifikasi dan memenuhi polisi platform.

## 9. Keselamatan data

- Jangan hardcode API secret dalam APK.
- Jangan simpan password plaintext.
- Lindungi token dan rotate/revoke apabila perlu.
- Jangan log Authorization header atau personal data.
- Encrypt data sensitif mengikut threat model.
- Semak backup rules supaya data yang tidak patut dieksport tidak disalin ke backup.

## 10. Checklist data layer

- [ ] Schema dan migration mempunyai ujian.
- [ ] Network timeout dan error model ditentukan.
- [ ] Cancellation tidak meninggalkan coroutine atau callback.
- [ ] Offline data tidak dipadam ketika request gagal.
- [ ] Retry mempunyai had dan backoff.
- [ ] Storage permission minimum.
- [ ] Token tidak muncul dalam log.
- [ ] Backup/restore dipertimbangkan.

## Rujukan rasmi

- [Room](https://developer.android.com/training/data-storage/room)
- [DataStore](https://developer.android.com/topic/libraries/architecture/datastore)
- [WorkManager](https://developer.android.com/topic/libraries/architecture/workmanager)
- [Storage Access Framework](https://developer.android.com/guide/topics/providers/document-provider)
- [Android Security Best Practices](https://developer.android.com/privacy-and-security/security-best-practices)
