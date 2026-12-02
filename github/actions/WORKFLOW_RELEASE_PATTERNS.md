# Corak Workflow GitHub Actions yang Selamat

Dokumen ini menerangkan pola untuk ujian, build dan release. Contoh umum perlu disesuaikan dengan branch, versi action, toolchain dan task sebenar repository.

## 1. Jenis trigger

| Trigger | Kegunaan |
|---|---|
| push | Jalankan kerja apabila commit dihantar ke branch/tag |
| pull_request | Uji perubahan sebelum merge |
| workflow_dispatch | Benarkan pengguna menjalankan workflow secara manual |
| schedule | Jalankan kerja mengikut jadual UTC |
| release | Bertindak apabila objek Release berubah |

Elakkan trigger terlalu luas jika build mahal atau menghasilkan keluaran yang tidak diperlukan.

## 2. Contoh manual dan automatik

%%%yaml
name: Build

on:
  push:
    branches: [main]
  workflow_dispatch:
    inputs:
      build_type:
        description: Jenis binaan
        required: true
        type: choice
        options: [debug, release]

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Jalankan ujian
        run: ./gradlew test
%%%

Contoh hanya menunjukkan bentuk asas. Sahkan versi action, JDK, Gradle Wrapper dan task yang wujud dalam projek.

## 3. Input workflow_dispatch

Jenis input yang lazim:
- choice: satu pilihan daripada senarai.
- boolean: suis aktif atau tidak aktif.
- string: teks bebas.
- environment: environment GitHub yang telah ditakrifkan.

Validasi input sebelum digunakan dalam command. Jangan gabungkan teks pengguna terus ke shell tanpa kawalan.

## 4. Permissions minimum

Mulakan dengan baca sahaja:

%%%yaml
permissions:
  contents: read
%%%

Job yang mencipta Release mungkin memerlukan contents: write. Hadkan permission itu kepada job penerbitan. Elakkan write-all jika hanya satu job memerlukan akses tulis.

## 5. Pisahkan ujian dan penerbitan

Aliran yang mudah diaudit:
1. Checkout kod dan tetapkan toolchain.
2. Jalankan lint, unit test dan pemeriksaan konfigurasi.
3. Bina fail keluaran.
4. Sahkan fail wujud, saiz munasabah dan nama versi betul.
5. Publish hanya selepas semua pemeriksaan berjaya.
6. Semak halaman Release dan muat turun fail yang diterbitkan.

Artifact sesuai untuk pemindahan antara job atau simpanan sementara. GitHub Release sesuai untuk fail keluaran yang mahu diedarkan kepada pengguna. Jangan jadikan Artifact sebagai pengganti Release apabila pengguna memerlukan pautan muat turun kekal.

## 6. Prerelease dan stable

Tag seperti v1.4.0-rc.1 atau v1.4.0-dev.2 boleh menandakan keluaran ujian. Nyatakan status pada release notes. Stable patut diterbitkan selepas ujian manual dan automatik selesai.

Catat nombor build, commit, checksum dan keputusan ujian. Menukar label prerelease kepada stable sahaja tidak membuktikan APK telah diuji.

## 7. Matrix build

%%%yaml
strategy:
  fail-fast: false
  matrix:
    abi: [arm64-v8a, armeabi-v7a, x86_64]
%%%

Pastikan nama output setiap kombinasi unik supaya fail tidak saling menimpa. Jangan bina ABI yang aplikasi atau dependency tidak sokong.

## 8. Cache dan concurrency

Cache mempercepatkan kerja tetapi bukan tempat menyimpan credential atau output release yang perlu kekal. Gunakan key berdasarkan fail lock, wrapper atau versi toolchain.

Concurrency boleh mengelakkan run bertindih. Berhati-hati dengan pembatalan run automatik pada workflow penerbitan kerana run yang sedang publish mungkin terhenti apabila run baharu bermula.

## 9. Checklist sebelum merge

- [ ] YAML sah dan trigger menghala ke branch/tag yang betul.
- [ ] Permission setiap job minimum.
- [ ] Secret tidak dicetak ke log.
- [ ] Versi action dan toolchain disemak.
- [ ] Ujian gagal akan menghentikan publish.
- [ ] Nama fail dan version tag sepadan.
- [ ] Release notes menyatakan perubahan dan batasan.
- [ ] Tiada workflow pendua yang menjalankan proses sama tanpa sebab.

## Dokumentasi rasmi

- [Workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)
- [Manually running a workflow](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/manually-run-a-workflow)
- [GITHUB_TOKEN permissions](https://docs.github.com/en/actions/security-for-github-actions/security-guides/automatic-token-authentication)
