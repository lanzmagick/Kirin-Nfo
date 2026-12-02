# Panduan GitHub Releases

GitHub Release ialah halaman keluaran versi yang dikaitkan dengan tag Git. Ia sesuai untuk mengedarkan APK, AAB, ZIP, nota keluaran dan fail lain.

## Istilah penting

| Istilah | Maksud |
|---|---|
| Commit | Rekod perubahan dalam sejarah Git |
| Tag | Penanda kepada commit tertentu, lazimnya untuk versi |
| Release | Halaman keluaran berdasarkan tag |
| Prerelease | Keluaran ujian / belum dianggap stabil |
| Latest release | Keluaran yang ditandakan sebagai keluaran terkini |
| Release asset | Fail yang dilampirkan pada halaman Release |
| Draft release | Draf yang belum diterbitkan |

## Aliran keluaran yang disyorkan

1. Semak perubahan kod dan pastikan branch sasaran betul.
2. Kemas kini sumber versi projek, contohnya `version.kt` jika projek menggunakannya.
3. Kemas kini changelog atau release notes.
4. Jalankan ujian dan workflow build.
5. Pastikan semua job wajib berjaya.
6. Semak nama APK, ABI, versi dan kandungan fail.
7. Terbitkan sebagai **Prerelease** untuk ujian jika itu polisi projek.
8. Selepas ujian selesai, tukar status kepada stable / keluaran biasa mengikut proses projek.

Jangan tandakan keluaran sebagai stable sebelum APK diuji. Jangan anggap menukar label prerelease secara automatik membina semula APK; ia hanya mengubah status keluaran di GitHub.

## Tag versi

Gunakan format yang konsisten, contohnya:

- `v1.2.0`
- `v1.2.1`
- `v2.0.0`

Versi SemVer lazimnya menggunakan `MAJOR.MINOR.PATCH`:
- MAJOR: perubahan besar yang mungkin tidak serasi.
- MINOR: ciri baharu yang serasi.
- PATCH: pembaikan bug yang serasi.

Ikut polisi versi projek jika ia mempunyai format tersendiri.

## Nota keluaran

Nota keluaran yang baik boleh mengandungi:
- Ciri baharu.
- Pembaikan bug.
- Perubahan UI atau prestasi.
- Perubahan yang memerlukan perhatian pengguna.
- Senarai fail muat turun dan ABI.
- Arahan pemasangan atau naik taraf jika perlu.

Elakkan nota terlalu umum seperti "update" sahaja.

## Nama fail APK

Gunakan nama yang mudah difahami dan unik, contohnya:

```text
NamaAplikasi-v1.2.0-arm64-v8a.apk
NamaAplikasi-v1.2.0-universal.apk
```

Jangan gunakan contoh ini tanpa menyesuaikan nama aplikasi dan versi sebenar. Pastikan setiap ABI mempunyai nama berlainan.

## Prerelease berbanding stable

| Prerelease | Stable |
|---|---|
| Untuk ujian dan maklum balas | Untuk pengguna umum |
| Boleh mengandungi perubahan belum disahkan sepenuhnya | Sepatutnya sudah diuji |
| Ditandakan sebagai prerelease | Tidak ditandakan prerelease |
| Nota perlu menyatakan status ujian | Nota perlu menyatakan perubahan yang disahkan |

## Perbezaan Release dan Actions Artifact

- Actions Artifact biasanya terikat kepada workflow run dan tempoh simpanannya bergantung pada tetapan.
- Release asset dilampirkan pada halaman Release dan sesuai untuk edaran versi.
- Kedua-duanya bukan perkara yang sama. Pilih destinasi mengikut keperluan projek.

## Keselamatan release

- Jangan lampirkan fail rahsia atau konfigurasi yang mengandungi token.
- Simpan signing keystore dan kata laluan sebagai GitHub Secrets.
- Hadkan kebenaran workflow kepada yang diperlukan.
- Semak fail yang akan diterbitkan sebelum menekan Publish.
- Jangan padam atau gantikan release stabil tanpa memahami kesan kepada pengguna.

## Dokumentasi rasmi

- [Mengurus Releases](https://docs.github.com/en/repositories/releasing-projects-on-github)
- [Mencipta dan mengedit Releases](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository)
