# Panduan GitHub Actions

GitHub Actions ialah sistem automasi yang boleh menjalankan tugas apabila sesuatu peristiwa berlaku dalam repository. Contohnya, menguji kod apabila ada push, membina APK apabila workflow dijalankan, atau menyediakan release selepas semakan berjaya.

## Istilah asas

| Istilah | Maksud |
|---|---|
| Workflow | Fail automasi YAML dalam `.github/workflows/` |
| Event / Trigger | Peristiwa yang memulakan workflow |
| Job | Kumpulan langkah yang dijalankan pada runner |
| Step | Satu tindakan atau arahan dalam job |
| Runner | Mesin yang menjalankan job, contohnya GitHub-hosted runner |
| Action | Komponen boleh guna semula untuk sesuatu tugas |
| Artifact | Fail sementara yang dimuat naik daripada run |
| Cache | Data yang disimpan untuk mempercepatkan run seterusnya |
| Matrix | Jalankan job untuk beberapa kombinasi konfigurasi |
| Environment | Ruang deployment dengan secrets dan perlindungan pilihan |

## Lokasi fail

Workflow biasanya disimpan di:

```text
.github/
└── workflows/
    ├── build.yml
    └── release.yml
```

Setiap workflow ialah fail YAML. Nama fail boleh dipilih, tetapi sambungan lazim ialah `.yml` atau `.yaml`.

## Trigger yang biasa digunakan

- `push`: apabila commit dihantar ke branch atau tag yang ditetapkan.
- `pull_request`: apabila pull request dibuka atau dikemas kini.
- `workflow_dispatch`: pengguna memulakan workflow secara manual; boleh memaparkan input.
- `schedule`: jalankan mengikut jadual cron.
- `workflow_call`: workflow dipanggil oleh workflow lain.
- `release`: bertindak balas kepada peristiwa release.
- `issues`: bertindak balas kepada perubahan issue.

Trigger perlu dipilih dengan teliti. Jangan biarkan trigger push dan manual menghasilkan release berganda tanpa kawalan.

## Contoh workflow ringkas

```yaml
name: Semakan Asas

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read

jobs:
  semak:
    runs-on: ubuntu-latest
    steps:
      - name: Ambil kod
        uses: actions/checkout@v4

      - name: Papar mesej
        run: echo "Workflow berjaya dimulakan"
```

Semak versi action yang digunakan dan polisi keselamatan projek. Versi dalam contoh ialah contoh sintaks, bukan jaminan ia versi terkini.

## Job, susunan dan syarat

- Job berlainan boleh berjalan serentak secara lalai.
- Gunakan `needs: job_lain` jika satu job mesti menunggu job lain.
- Gunakan `if:` untuk syarat seperti hanya menjalankan release pada tag tertentu.
- Gunakan `continue-on-error` hanya apabila kegagalan memang boleh diterima; jangan gunakannya untuk menyembunyikan ujian yang gagal.
- Gunakan `concurrency` untuk mengelakkan run yang sama bertindih atau menerbitkan keluaran berganda.

## Matrix build

Matrix sesuai untuk binaan banyak ABI, versi Java atau sistem operasi. Contohnya, satu job boleh menguji beberapa ABI. Pastikan hasil setiap kombinasi mempunyai nama fail unik supaya tidak saling menimpa.

## Cache dan artifact

**Cache** digunakan untuk mempercepatkan kerja seterusnya, contohnya menyimpan dependency Gradle. Cache bukan tempat menyimpan APK sebagai keluaran kekal.

**Artifact** ialah fail yang dimuat naik daripada workflow run untuk dimuat turun kemudian. Ia berbeza daripada GitHub Release. Jika polisi projek menetapkan APK mesti berada dalam Release, jangan jadikan artifact sebagai satu-satunya destinasi.

## Permissions dan keselamatan

Tetapkan `permissions` sekecil mungkin. Contohnya, workflow yang hanya menguji kod mungkin cukup dengan `contents: read`. Job yang menerbitkan release mungkin memerlukan `contents: write`. Jangan beri kebenaran tulis kepada semua workflow tanpa sebab.

- Jangan cetak token atau secrets dalam log.
- Jangan jalankan kod pull request luar dengan secrets berkuasa tinggi tanpa memahami risikonya.
- Pin action pihak ketiga kepada versi/rujukan yang disemak dan pantau kemas kini keselamatan.
- Gunakan Environment dengan kelulusan manual untuk deployment sensitif jika sesuai.

## Amalan baik untuk binaan Android

1. Jalankan pemeriksaan kod atau ujian sebelum binaan release.
2. Pastikan versi aplikasi dan nota keluaran disemak.
3. Bina APK mengikut ABI yang diminta.
4. Namakan fail keluaran secara konsisten dan elakkan nama bertindih.
5. Pastikan workflow hijau sebelum menerbitkan release.
6. Asingkan prakeluaran daripada stable dan elakkan trigger yang menerbitkan kedua-duanya secara tidak sengaja.
7. Simpan keystore dan kata laluan dalam GitHub Secrets.

## Dokumentasi rasmi

- [GitHub Actions](https://docs.github.com/en/actions)
- [Sintaks workflow](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions)
- [Menggunakan secrets](https://docs.github.com/en/actions/security-for-github-actions/security-guides/using-secrets-in-github-actions)
