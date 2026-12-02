# GitHub Actions: Matrix, Cache dan Concurrency

Panduan ini menerangkan tiga alat untuk menjadikan workflow lebih cekap: matrix build, dependency cache dan concurrency control. Ia sesuai untuk projek Android, Kotlin, CLI dan library.

## 1. Matrix build

Matrix membolehkan satu job dijalankan dengan beberapa kombinasi nilai. Contohnya, bina APK untuk beberapa ABI tanpa menyalin job yang sama berkali-kali.

```yaml
jobs:
  build:
    strategy:
      fail-fast: false
      max-parallel: 3
      matrix:
        abi: [arm64-v8a, armeabi-v7a, x86_64]
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@<SHA-yang-disemak>

      - name: Build variant
        run: ./gradlew assembleRelease -Pabi=${{ matrix.abi }}
```

- `matrix.abi` ialah nilai yang berubah bagi setiap job.
- `max-parallel` mengehadkan job serentak supaya runner dan had penggunaan tidak dibebankan.
- `fail-fast: false` membolehkan kombinasi lain terus diuji walaupun satu kombinasi gagal.
- Gunakan `include` untuk menambah kombinasi khas dan `exclude` untuk membuang kombinasi yang tidak sah.

Matrix tidak secara automatik membuat output yang betul. Gradle atau skrip projek masih perlu menerima nilai ABI dan menghasilkan nama fail yang berbeza.

## 2. Cache dependency

Cache menyimpan fail yang boleh digunakan semula antara workflow run. Contoh untuk Gradle:

```yaml
- name: Cache Gradle
  uses: actions/cache@<SHA-yang-disemak>
  with:
    path: |
      ~/.gradle/caches
      ~/.gradle/wrapper
    key: gradle-${{ runner.os }}-${{ hashFiles('**/*.gradle*', '**/gradle-wrapper.properties', 'gradle/libs.versions.toml') }}
    restore-keys: |
      gradle-${{ runner.os }}-
```

**Perkara penting:**
- Key perlu berubah apabila input build yang penting berubah.
- `restore-keys` ialah fallback; cache yang dipulihkan mungkin tidak sepadan sepenuhnya dengan konfigurasi terkini.
- Jangan simpan token, keystore, fail konfigurasi rahsia atau data peribadi dalam cache.
- Cache ialah optimasi, bukan storan kekal dan bukan pengganti GitHub Release.
- Untuk Gradle, semak juga pilihan cache terbina dalam Gradle sebelum menambah cache luaran yang bertindih.

## 3. Concurrency control

Concurrency mengelakkan beberapa run untuk branch atau pull request yang sama bertindih.

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
```

Apabila run baharu bagi group yang sama bermula, run lama boleh dibatalkan. Pilihan ini sesuai untuk pemeriksaan CI biasa, tetapi tidak semestinya sesuai untuk proses release yang sedang memuat naik aset.

Untuk release, pertimbangkan group khusus tanpa pembatalan automatik:

```yaml
concurrency:
  group: release-${{ github.ref }}
  cancel-in-progress: false
```

Jangan jalankan dua proses yang menulis tag atau release sama pada masa yang sama.

## 4. Had permission

Tetapkan permission minimum pada workflow atau job:

```yaml
permissions:
  contents: read
```

Job yang benar-benar perlu menerbitkan release boleh diberikan `contents: write` pada job itu sahaja. Elakkan memberi semua job akses tulis jika mereka hanya membina dan menguji kod.

Untuk pull request daripada fork:
- Anggap kod PR sebagai kod tidak dipercayai.
- Jangan dedahkan secrets kepada workflow yang menjalankan kod tersebut.
- Elakkan `pull_request_target` untuk menjalankan skrip daripada branch PR.
- Semak permission token dan tindakan pihak ketiga sebelum menggunakannya.

## 5. Corak untuk build APK

Aliran yang disyorkan:

1. Checkout kod.
2. Sediakan JDK dan Android SDK.
3. Pulihkan cache dependency.
4. Jalankan lint/test.
5. Bina setiap ABI melalui matrix.
6. Semak kewujudan dan saiz APK.
7. Gabungkan hasil build sebagai aset release jika semua kombinasi wajib berjaya.
8. Terbitkan prerelease untuk ujian; promosi kepada stable dibuat selepas pengesahan.

Jangan campurkan dua tujuan: artifact sementara untuk debugging dan aset APK pada GitHub Release. Pilih saluran keluaran yang jelas mengikut keperluan projek.

## 6. Troubleshooting

| Gejala | Perkara untuk diperiksa |
|---|---|
| Matrix job gagal hanya untuk satu ABI | NDK filters, ABI yang disokong dependency dan parameter Gradle |
| Cache tidak pernah hit | Key berubah setiap run, path salah atau hash input terlalu luas |
| Cache hit tetapi build masih gagal | Cache lama, Gradle wrapper atau konfigurasi SDK tidak sepadan |
| Run release terbatal | Semak concurrency group dan `cancel-in-progress` |
| Upload release mendapat 403 | Permission job, token, tag dan akses repository |
| Build PR fork tiada secret | Ini perlindungan keselamatan; jangan cuba mendedahkan secret kepada kod PR |

## Rujukan rasmi

- [GitHub Actions: Running variations of jobs](https://docs.github.com/actions/using-jobs/using-a-matrix-for-your-jobs)
- [GitHub Actions: Dependency caching](https://docs.github.com/actions/using-workflows/caching-dependencies-to-speed-up-workflows)
- [GitHub Actions: Concurrency](https://docs.github.com/actions/using-jobs/using-concurrency)
- [GitHub Actions: Workflow permissions](https://docs.github.com/actions/security-for-github-actions/security-guides/automatic-token-authentication)

> Semak dokumentasi rasmi untuk versi action terkini. Untuk workflow kritikal, pin action kepada commit SHA yang telah disemak dan bukannya bergantung secara membuta tuli pada tag yang boleh berubah.
