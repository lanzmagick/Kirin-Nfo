# Panduan README, Markdown, Wiki dan GitHub Pages

Dokumentasi yang jelas memudahkan pengguna memasang projek dan membantu pembangun mengingati keputusan teknikal.

## README.md

README biasanya menjadi halaman pengenalan repository. Kandungan yang berguna:
1. Nama dan tujuan projek.
2. Ciri utama.
3. Screenshot atau demo.
4. Keperluan sistem.
5. Arahan pemasangan dan penggunaan.
6. Cara membina dari source.
7. Cara melaporkan bug atau menyumbang.
8. Lesen dan penghargaan.

Pastikan arahan yang ditulis benar-benar sepadan dengan keadaan projek.

## Markdown

Markdown menyokong:
- Tajuk menggunakan `#`.
- Senarai menggunakan `-` atau nombor.
- Teks tebal dan condong.
- Pautan dan imej.
- Jadual.
- Blok kod dengan tiga backtick.
- Senarai semak menggunakan `- [ ]`.
- Petikan menggunakan `>`.

Contoh:

```markdown
# Tajuk
Penerangan ringkas.

## Langkah
1. Muat turun projek.
2. Buka folder projek.
3. Jalankan arahan binaan.
```

## Wiki

Wiki boleh digunakan untuk panduan panjang yang berasingan daripada source code. Untuk dokumentasi yang perlu melalui pull request dan version control bersama kod, fail Markdown dalam repository selalunya lebih sesuai.

## GitHub Pages

GitHub Pages boleh menerbitkan laman web statik daripada repository. Ia sesuai untuk:
- Dokumentasi projek.
- Panduan pemasangan.
- Halaman changelog.
- Laman projek ringkas.

Pages bukan hosting backend server biasa. Untuk API dinamik atau pangkalan data, gunakan perkhidmatan backend yang sesuai. Had penggunaan dan pilihan penerbitan bergantung pada tetapan repository dan pelan GitHub.

## Jekyll dan penjana laman

GitHub Pages menyokong Jekyll secara terbina dalam pada aliran tertentu. Penjana laman lain boleh digunakan melalui proses build dan deployment yang disediakan sendiri, tertakluk pada konfigurasi Pages.

## Mermaid

Mermaid membolehkan carta ditulis sebagai teks dalam Markdown. Contoh:

```mermaid
flowchart TD
    A[Mulakan] --> B[Semak kod]
    B --> C{Ujian lulus?}
    C -->|Ya| D[Bina aplikasi]
    C -->|Tidak| E[Baiki masalah]
    E --> B
    D --> F[Sedia untuk release]
```

## Gambar dan fail

- Gunakan gambar yang relevan dan saiz munasabah.
- Jangan masukkan fail APK besar dalam source jika Release assets lebih sesuai.
- Jangan masukkan secrets, data pengguna atau fail peribadi.
- Pastikan pautan relatif betul apabila dokumentasi dipindahkan ke folder lain.

## Dokumentasi rasmi

- [Tentang README](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes)
- [Sintaks Markdown GitHub](https://docs.github.com/en/get-started/writing-on-github)
- [GitHub Pages](https://docs.github.com/en/pages)
- [Mermaid](https://mermaid.js.org/)
