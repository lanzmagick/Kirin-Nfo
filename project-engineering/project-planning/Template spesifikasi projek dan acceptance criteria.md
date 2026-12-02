# Template Spesifikasi Projek dan Acceptance Criteria

Gunakan template ini sebelum membina aplikasi, plugin, VPK, GitHub Pages atau tema Blogger. Isi perkara yang diketahui dan tandakan perkara yang belum disahkan. Jangan meneka versi, endpoint, permission atau tingkah laku sistem.

## 1. Ringkasan projek

~~~text
Nama projek:
Repository:
Branch asas:
Tujuan:
Pengguna sasaran:
Platform sasaran:
Jenis output:
Pemilik/penjaga:
Tarikh semakan:
~~~

## 2. Skop

### Termasuk
- [ ] Fungsi 1:
- [ ] Fungsi 2:
- [ ] Fungsi 3:

### Tidak termasuk
- [ ] Perkara yang sengaja tidak dibuat:
- [ ] Integrasi yang ditangguhkan:
- [ ] Platform yang belum disokong:

Had skop mengelakkan perubahan sampingan yang tidak diminta.

## 3. Keperluan fungsi

Setiap requirement perlu mempunyai ID dan hasil yang boleh diuji.

| ID | Keperluan | Keutamaan | Acceptance criteria |
|---|---|---|---|
| FR-001 | Pengguna boleh membuka halaman utama | Must | Halaman dimuatkan dan navigation utama berfungsi |
| FR-002 | Data boleh disimpan | Must | Data kekal selepas aplikasi/site/server dimulakan semula |
| FR-003 | Ralat dipaparkan dengan jelas | Should | Pengguna menerima mesej berguna dan boleh pulih |

Tukar contoh kepada tingkah laku sebenar projek.

## 4. Keperluan bukan fungsi

- **Compatibility:** OS/game/browser/server version dan architecture yang disokong.
- **Performance:** Startup, loading, frame rate, latency atau saiz output.
- **Reliability:** Apa yang berlaku semasa offline, timeout, restart dan crash.
- **Security:** Authentication, authorization, permission dan secret handling.
- **Accessibility:** Keyboard, screen reader, contrast dan responsive behavior.
- **Maintainability:** Struktur source, modularity, configuration dan logging.
- **Privacy:** Data yang dikumpul, retention dan tempat penyimpanan.

## 5. Peta keserasian

| Komponen | Versi/model | Sumber bukti | Status |
|---|---|---|---|
| OS / Android / game | Belum ditentukan | Dokumentasi rasmi | Pending |
| Compiler / SDK / runtime | Belum ditentukan | Release notes | Pending |
| Dependency / extension | Belum ditentukan | Changelog dan API docs | Pending |
| Device / browser / server | Belum ditentukan | Ujian sebenar | Pending |

Jangan menandakan compatible sebelum build atau test pada sasaran berkaitan dilakukan.

## 6. Struktur dan keputusan teknikal

Rekod:
- struktur direktori;
- modul dan sempadan tanggungjawab;
- sumber data dan format fail;
- API/extension/widget yang digunakan;
- dependency wajib dan optional;
- cara konfigurasi;
- keputusan yang ditolak dan sebabnya.

Gunakan Architecture Decision Record (ADR) untuk pilihan yang sukar diubah seperti database, framework atau format penyimpanan.

## 7. Data, konfigurasi dan migrasi

Nyatakan:
- data kekal dan data sementara;
- schema/version;
- tempat menyimpan config;
- cara migration;
- backup dan restore;
- perilaku apabila data lama tidak sah;
- secret yang diperlukan dan cara menyimpannya.

## 8. Risiko dan andaian

| Risiko/andaian | Kesan | Cara mengesahkan | Pemilik |
|---|---|---|---|
| Dependency mungkin tidak serasi | Build gagal | Compile dengan versi sasaran | |
| API berubah | Fungsi rosak | Semak changelog dan integration test | |
| Data lama tidak sepadan | Kehilangan data | Migration test dan backup | |

## 9. Acceptance criteria akhir

Kerja hanya dianggap selesai apabila:
- [ ] Semua requirement Must mempunyai test evidence.
- [ ] Build/release menghasilkan output yang dijangka.
- [ ] Compatibility matrix dikemas kini.
- [ ] Tiada blocker atau regression yang belum dijelaskan.
- [ ] Dokumentasi build/install/config tersedia.
- [ ] Backup/rollback disediakan untuk perubahan berisiko.
- [ ] Known issue disenaraikan.
- [ ] Hasil ujian dilaporkan dengan jujur.

## 10. Sempadan dakwaan

Jangan gunakan ayat "bebas bug" atau "100% stabil". Gunakan laporan khusus seperti:

> Build berjaya pada commit tertentu. Ujian unit, install, smoke test dan device matrix yang disenaraikan telah lulus. Perkara yang belum diuji dan known issue dinyatakan di bawah.

Ini menjadikan status projek boleh disemak semula dan tidak bergantung pada keyakinan semata-mata.
