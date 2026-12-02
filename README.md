# Kirin-Nfo

**Kirin-Nfo** ialah pusat maklumat dan rujukan teknikal peribadi. Kandungan utama ditulis dalam **Bahasa Melayu** supaya mudah dicari dan dirujuk semula.

## Kamus istilah

- [Kamus Istilah Teknologi](Glossary.md) — istilah umum daripada A hingga Z.

## Kategori di root

| Folder | Panduan utama | Skop |
|---|---|---|
| [github/](github/README.md) | [Penyelenggaraan repository](github/Github%20repository%20maintenance.md) | GitHub, Actions, workflow, release dan keselamatan |
| [android/](android/README.md) | [Panduan aplikasi Android](android/Android%20app%20guide.md) | Struktur aplikasi, manifest, permission, APK/AAB dan signing |
| [kotlin-gradle/](kotlin-gradle/README.md) | [Kotlin](kotlin-gradle/Kotlin%20language%20guide.md) · [Gradle](kotlin-gradle/Gradle%20build%20guide.md) | Bahasa Kotlin, coroutine, dependencies dan build |
| [discord/](discord/README.md) | [Discord Developer Guide](discord/Discord%20developer%20guide.md) | API, bot, Gateway, interactions dan voice |
| [media-tools/](media-tools/README.md) | [Media Toolchain](media-tools/Media%20toolchain%20guide.md) | FFmpeg, yt-dlp, aria2 dan Gallery-dl |
| [cloudflare/](cloudflare/README.md) | [Cloudflare Workers](cloudflare/Cloudflare%20workers%20guide.md) | Workers, Wrangler, D1, R2, CORS dan backend |
| [linux/](linux/README.md) | [Linux Commands](linux/Linux%20commands%20guide.md) | Terminal, fail, permission, servis dan rangkaian |
| [game-development/](game-development/README.md) | [Godot Game Development](game-development/Godot%20game%20dev%20guide.md) | Scene, node, GDScript, 3D, UI dan export |
| [sourcemod-l4d2/](sourcemod-l4d2/README.md) | [SourceMod & SourcePawn](sourcemod-l4d2/Sourcemod%20sourcepawn%20guide.md) | Plugin L4D2, event, hook, timer dan debugging |
| [web-development/](web-development/README.md) | [Web Development](web-development/README.md) | HTML, CSS, JavaScript dan aksesibiliti web |
| [python/](python/README.md) | [Python](python/README.md) | Bahasa Python, automasi dan ujian kod |
| [databases/](databases/README.md) | [Databases](databases/README.md) | SQL, PostgreSQL, transaksi dan pemodelan data |
| [cybersecurity/](cybersecurity/README.md) | [Cybersecurity](cybersecurity/README.md) | Keselamatan digital, OWASP, privasi dan pertahanan |
| [networking/](networking/README.md) | [Networking](networking/README.md) | TCP/IP, DNS, protokol dan diagnosis rangkaian |
| [data-science/](data-science/README.md) | [Data Science](data-science/README.md) | Analisis data, machine learning dan visualisasi |
| [digital-design/](digital-design/README.md) | [Digital Design](digital-design/README.md) | UI/UX, grafik, tipografi dan warna |
| [electronics-iot/](electronics-iot/README.md) | [Electronics dan IoT](electronics-iot/README.md) | Elektronik, microcontroller dan sensor |
| [mathematics/](mathematics/README.md) | [Mathematics](mathematics/README.md) | Algebra, statistik, probability dan matematik diskret |
| [productivity/](productivity/README.md) | [Productivity](productivity/README.md) | Dokumen, spreadsheet dan pengurusan pengetahuan |
| [natural-sciences/](natural-sciences/README.md) | [Natural Sciences](natural-sciences/README.md) | Fizik, kimia dan biologi |
| [geography/](geography/README.md) | [Geography](geography/README.md) | Geografi fizikal, manusia, peta dan GIS |
| [history-culture/](history-culture/README.md) | [History dan Culture](history-culture/README.md) | Sejarah dunia, Asia Tenggara dan warisan budaya |
| [economics-finance/](economics-finance/README.md) | [Economics dan Finance](economics-finance/README.md) | Ekonomi, kewangan peribadi dan literasi pelaburan |
| [languages-writing/](languages-writing/README.md) | [Languages dan Writing](languages-writing/README.md) | Bahasa, penulisan akademik dan penterjemahan |
| [environment-agriculture/](environment-agriculture/README.md) | [Environment dan Agriculture](environment-agriculture/README.md) | Ekologi, iklim, tanah dan pertanian |
| [blogger/](blogger/README.md) | [Blogger Theme Development](blogger/README.md) | Template XML, widget, layout, SEO dan prestasi Blogger |
| [project-engineering/](project-engineering/README.md) | [Project Engineering](project-engineering/README.md) | Spesifikasi, ujian, bug report, release dan rollback |

## Panduan projek yang boleh dibina semula

Bahagian khusus untuk kerja praktikal seperti aplikasi Android, plugin SourceMod, addon VPK, GitHub Pages dan tema Blogger disusun bersama seni bina, struktur fail, konfigurasi, ujian, troubleshooting serta proses release. Gunakan panduan ini sebagai checklist sebelum membina atau mengubah repository.

## Bidang rujukan umum

Repo ini turut merangkumi ilmu umum dan bidang bukan pengaturcaraan. Setiap kategori disusun dengan kamus, subfolder dan panduan praktikal.

## Panduan GitHub tambahan

- [Rujukan 25 pilihan Run workflow](github/Workflow%20options%20reference.md)
- [Indeks semua panduan GitHub](github/README.md)

## Cara mencari panduan
1. Pilih bidang melalui jadual kategori di atas.
2. Buka README kategori untuk melihat topik dan subfolder.
3. Buka README subfolder untuk senarai panduan terperinci.
4. Gunakan kamus kategori untuk memahami istilah teknikal yang digunakan.
5. Semak pautan dokumentasi rasmi dalam panduan sebelum menggunakan arahan atau API yang bergantung pada versi.

## Peraturan penyusunan

1. Letakkan setiap maklumat dalam folder mengikut bidang tugasnya.
2. Gunakan fail README.md sebagai indeks bagi setiap kategori.
3. Pecahkan topik besar kepada fail Markdown berasingan supaya mudah dicari.
4. Tulis penerangan dalam Bahasa Melayu; kekalkan istilah teknikal asal apabila perlu.
5. Sertakan sumber rasmi, contoh dan nota versi apabila sesuai.
6. Jangan campurkan rahsia, token, kata laluan atau data peribadi dalam dokumentasi.
7. Dokumen rujukan tidak bermaksud sesuatu konfigurasi telah diaktifkan dalam projek.
## Susunan subfolder

Setiap folder utama boleh mempunyai subfolder mengikut topik. Semua subfolder mesti kekal di dalam kategori root yang berkaitan — contohnya `android/ui/`, bukannya diwujudkan sebagai folder root baharu. Setiap subfolder menggunakan `README.md` sebagai indeks dan boleh mempunyai kamus atau panduan khusus.

