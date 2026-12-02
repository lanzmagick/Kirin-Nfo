# Strategi Ujian dan Bug Android

Ujian Android perlu mengesan masalah pada logik, database, navigation, lifecycle, permission, saiz skrin dan prestasi. Satu build yang berjaya compile belum membuktikan aplikasi stabil.

## 1. Lapisan ujian

| Jenis | Apa yang diuji |
|---|---|
| Unit test | Fungsi, ViewModel, use case dan mapping |
| Integration test | Repository bersama database/API fake |
| Instrumented test | Komponen yang memerlukan Android runtime |
| UI test | Interaksi, navigation, semantics dan paparan |
| Performance test | Startup, scrolling, frame time dan memory |
| Manual exploratory | Aliran luar biasa dan peranti fizikal |

Mulakan dengan ujian unit pantas; tambah ujian mahal pada aliran yang berisiko tinggi.

## 2. Uji ViewModel dan Flow

Uji:
- nilai awal state;
- loading dan success;
- empty result;
- error dan retry;
- cancellation;
- perubahan state selepas beberapa event;
- state yang tidak sepatutnya berubah.

Gunakan fake repository bagi menguji business logic tanpa bergantung pada network sebenar.

## 3. UI dan navigation regression

Sediakan test untuk aliran kritikal seperti first launch, login, import/export, download, playback atau proses yang menjadi fungsi utama aplikasi. Periksa loading, empty, error, permission denied dan state selepas kembali ke screen.

## 4. Device matrix

Uji sekurang-kurangnya:
- API level minimum dan sasaran;
- satu emulator standard;
- peranti fizikal kelas rendah/mid-range;
- skrin kecil dan besar/tablet jika disokong;
- portrait/landscape jika fungsi membenarkan;
- dark/light theme;
- rangkaian perlahan/offline;
- proses app dibunuh dan dibuka semula.

Tidak semua kombinasi perlu diuji dalam setiap commit. Susun smoke test, regression penuh dan ujian release.

## 5. Diagnosis crash dan ANR

- Semak stack trace dan first meaningful app frame.
- Catat device model, Android version dan build version.
- Cari main-thread blocking.
- Periksa deadlock, lock contention dan I/O pada main thread.
- Bezakan crash, ANR, process kill dan network timeout.
- Jangan menyembunyikan exception dengan catch kosong.

## 6. Prestasi dan jank

Ukur startup, frame time, memory, battery serta penggunaan CPU/GPU. Gunakan Macrobenchmark untuk mengukur aliran UI sebenar dan Baseline Profiles apabila sesuai. Jangan menilai prestasi hanya melalui FPS pada satu emulator.

## 7. Release smoke test

Selepas menghasilkan APK release:
1. Sahkan signature.
2. Pasang pada peranti bersih.
3. Launch dari cold start.
4. Uji fungsi utama.
5. Cuba data lama jika upgrade.
6. Uji permission dan notification.
7. Periksa log crash.
8. Semak saiz APK dan ABI.
9. Simpan build ID dan hasil test bersama release record.

## 8. Format laporan bug

~~~text
Tajuk:
Versi aplikasi:
Peranti dan Android:
Keadaan sebelum bug:
Langkah menghasilkan semula:
Hasil dijangka:
Hasil sebenar:
Kekerapan:
Log/stack trace:
Screenshot atau rakaman:
Perubahan terakhir yang diketahui:
~~~

Jangan sertakan token, data akaun atau maklumat peribadi dalam laporan.

## 9. Checklist sebelum merge

- [ ] Build debug berjaya.
- [ ] Unit test berjaya.
- [ ] Integration test berkaitan berjaya.
- [ ] UI regression utama berjaya.
- [ ] Lint/static check berjaya.
- [ ] Tiada log sensitif.
- [ ] Tiada StrictMode atau warning baharu yang tidak difahami.
- [ ] Build release diuji sebelum diterbitkan.

## Rujukan rasmi

- [Testing fundamentals](https://developer.android.com/training/testing/fundamentals)
- [Test apps on Android](https://developer.android.com/training/testing)
- [Macrobenchmark](https://developer.android.com/topic/performance/benchmarking/macrobenchmark-overview)
- [Baseline Profiles](https://developer.android.com/topic/performance/baselineprofiles/overview)
- [Android architecture recommendations](https://developer.android.com/topic/architecture/recommendations)
