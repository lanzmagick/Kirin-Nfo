# Modularization dan Dependency Boundary Android

## Bila perlu modularize

Modul membantu apabila boundary domain jelas, build time atau ownership menjadi masalah, atau feature perlu diuji dan digunakan secara berasingan. Jangan pecahkan setiap class kepada modul kerana overhead build dan konfigurasi boleh melebihi manfaat.

## Jenis modul contoh

- app: composition root, navigation dan dependency wiring.
- core: komponen asas yang benar-benar dikongsi.
- feature: screen dan aliran fungsi tertentu.
- data: repository implementation dan sumber remote/local.
- domain: business rule yang perlu bebas daripada framework (optional).

Struktur sebenar bergantung pada skala projek; satu modul app yang kemas mungkin cukup untuk projek kecil.

## Boundary rules

- UI bergantung pada kontrak data, bukan terus kepada database implementation.
- Feature tidak mengimport implementation feature lain secara silang tanpa sebab.
- Core tidak boleh bergantung pada feature.
- Dependency graph sebaiknya bergerak ke arah lapisan yang lebih stabil.
- Model database/API tidak semestinya sama dengan UI model.

## Dependency injection

Pilih scope berdasarkan lifetime. Singleton hanya untuk resource yang memang patut hidup sepanjang process. ViewModel tidak boleh menyimpan Activity atau View reference. Elakkan service locator tersembunyi yang menyukarkan ujian.

## Build dan test

- Semak circular dependency.
- Uji modul yang terlibat secara berasingan.
- Gunakan Gradle configuration cache/build cache hanya selepas compatibility diuji.
- Semak dependency graph dan duplicate libraries.
- Dokumentasikan API awam antara modul.
- Rekod sebab modul diwujudkan dan cara ia boleh digabung semula jika overhead terlalu tinggi.

## Checklist

- [ ] Setiap modul mempunyai satu tanggungjawab jelas.
- [ ] Dependency direction konsisten.
- [ ] API yang dieksport kecil.
- [ ] Test boundary tersedia.
- [ ] Build time diukur sebelum dan selepas.
- [ ] Tiada rahsia dalam build config.
