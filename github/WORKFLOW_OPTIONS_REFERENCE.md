# Rujukan 25 Pilihan GitHub Actions (workflow_dispatch)

Dokumen ini menerangkan had dan idea input untuk butang **Run workflow** dalam GitHub Actions. Ia ialah rujukan perancangan, bukan bukti bahawa semua pilihan sudah dipasang dalam mana-mana workflow.

## Jenis input yang disokong

| Jenis | Kegunaan |
|---|---|
| `choice` | Menu lungsur dengan pilihan yang ditetapkan |
| `boolean` | Pilihan hidup/mati (benar/palsu) |
| `string` | Ruangan teks bebas |
| `number` | Nilai nombor |
| `environment` | Pilih GitHub Environment yang telah disediakan |

GitHub membenarkan sehingga **25 input peringkat atas** untuk satu acara `workflow_dispatch`. Had ini mengira bilangan medan input, bukannya jumlah pilihan dalam menu lungsur.

## Cadangan 25 input untuk binaan Android

Aktifkan hanya input yang benar-benar disokong oleh projek dan konfigurasi Gradle.

### A. Tetapan binaan

| # | ID input cadangan | Nama paparan | Jenis | Fungsi / contoh |
|---:|---|---|---|---|
| 1 | `build_mode` | Mod Binaan | `choice` | Binaan Penuh, Binaan Pantas, Bina Semula |
| 2 | `abi` | Seni Bina ABI | `choice` | Universal, arm64-v8a, armeabi-v7a, x86_64, Semua |
| 3 | `build_variant` | Varian Binaan | `choice` | Varian yang memang wujud dalam projek |
| 4 | `build_flavor` | Flavor Binaan | `choice` | Product flavor yang memang ditakrifkan dalam Gradle |
| 5 | `output_format` | Format Keluaran | `choice` | APK, AAB, Kedua-duanya |
| 6 | `build_type` | Jenis Binaan | `choice` | Debug, Release |

### B. Versi dan keluaran

| # | ID input cadangan | Nama paparan | Jenis | Fungsi / contoh |
|---:|---|---|---|---|
| 7 | `version_mode` | Mod Versi | `choice` | Ambil daripada version.kt, Manual |
| 8 | `custom_version` | Versi Tersuai | `string` | Nama versi apabila mod Manual dipilih |
| 9 | `version_code` | Kod Versi | `number` | Nombor positif; perlu disahkan |
| 10 | `release_channel` | Saluran Keluaran | `choice` | Prakeluaran Dev, Keluaran Stabil, Binaan Sahaja |
| 11 | `release_tag` | Tag Keluaran | `string` | Tag pilihan; sahkan format sebelum digunakan |
| 12 | `release_notes_mode` | Mod Nota Keluaran | `choice` | Changelog Automatik, Nota Manual |
| 13 | `custom_release_notes` | Nota Keluaran Tersuai | `string` | Digunakan apabila Nota Manual dipilih |

### C. Pilihan binaan

| # | ID input cadangan | Nama paparan | Jenis | Fungsi |
|---:|---|---|---|---|
| 14 | `clean_build` | Binaan Bersih | `boolean` | Jalankan tugas Gradle clean sebelum binaan |
| 15 | `use_build_cache` | Gunakan Cache Binaan | `boolean` | Hidupkan atau matikan cache Gradle yang disokong |
| 16 | `refresh_dependencies` | Muat Semula Kebergantungan | `boolean` | Muat semula dependency apabila diperlukan |
| 17 | `enable_minify` | Aktifkan R8 / Minify | `boolean` | Gunakan tetapan pengecilan kod yang disokong projek |
| 18 | `enable_resource_shrinking` | Kecilkan Resource | `boolean` | Buang resource tidak digunakan jika serasi |
| 19 | `generate_mapping` | Jana Fail Mapping | `boolean` | Simpan fail mapping R8 apabila minify digunakan |

### D. Ujian dan tetapan lanjutan

| # | ID input cadangan | Nama paparan | Jenis | Fungsi |
|---:|---|---|---|---|
| 20 | `run_unit_tests` | Jalankan Ujian Unit | `boolean` | Jalankan ujian unit yang tersedia |
| 21 | `run_lint` | Jalankan Semakan Lint | `boolean` | Semak masalah kod menggunakan tugas lint projek |
| 22 | `logging_level` | Tahap Log Binaan | `choice` | Senyap, Ralat, Amaran, Info, Nyahpepijat |
| 23 | `gradle_parallel` | Binaan Gradle Selari | `boolean` | Benarkan tugas berjalan selari jika selamat |
| 24 | `gradle_workers` | Bilangan Worker Gradle | `number` | Had worker; sahkan mengikut sumber runner |
| 25 | `github_environment` | GitHub Environment | `environment` | Pilih environment yang telah dikonfigurasi |

## Panduan pelaksanaan

1. Jangan masukkan varian atau flavor yang tidak wujud dalam konfigurasi Gradle.
2. Asingkan laluan prakeluaran dan stabil. Binaan manual tidak patut menerbitkan keluaran stabil secara tidak sengaja.
3. Jika `version.kt` ialah sumber versi utama, mod automatik perlu membaca fail itu. Versi manual mesti disahkan dan tidak boleh mengubah fail versi secara senyap.
4. Gunakan input bersyarat. Contohnya, versi tersuai hanya relevan apabila Mod Versi ialah Manual.
5. Anggap semua teks input sebagai data tidak dipercayai. Sahkan versi, tag, bilangan worker dan nota sebelum digunakan dalam arahan shell atau tindakan release.
6. **Jangan masukkan rahsia sebagai input biasa.** Kunci tandatangan, kata laluan dan token mesti disimpan dalam GitHub Secrets atau Environment yang dilindungi.
7. Input Environment hanya berguna jika repository telah menyediakan GitHub Environments.
8. Had 25 ialah had maksimum, bukannya sasaran. Pilih medan yang benar-benar berguna supaya borang Run workflow tidak terlalu sesak.

## Contoh YAML ringkas

```yaml
on:
  workflow_dispatch:
    inputs:
      abi:
        description: "Seni bina sasaran"
        type: choice
        required: true
        default: "arm64-v8a"
        options:
          - universal
          - arm64-v8a
          - armeabi-v7a
          - x86_64
      clean_build:
        description: "Jalankan binaan bersih"
        type: boolean
        required: false
        default: false
      custom_version:
        description: "Versi pilihan (jika perlu)"
        type: string
        required: false
```

Dalam langkah workflow, nilai boleh dibaca melalui konteks `inputs`, contohnya `${{ inputs.abi }}` dan `${{ inputs.clean_build }}`.

## Dokumentasi rasmi

- [Sintaks workflow — workflow_dispatch inputs](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions#onworkflow_dispatchinputs)
- [Menjalankan workflow secara manual](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/manually-run-a-workflow)

---
**Status:** Dokumen rujukan sahaja. Menambah dokumen ini tidak mengubah mana-mana fail workflow.
