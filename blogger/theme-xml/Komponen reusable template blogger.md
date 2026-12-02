# Komponen Reusable Template Blogger

## Prinsip

Blogger XML mempunyai struktur widget dan includable sendiri. Komponen reusable perlu mengekalkan kontrak Blogger dan tidak sekadar menyalin HTML ke beberapa tempat.

## Katalog komponen

| Komponen | Tanggungjawab |
|---|---|
| Site header | Branding dan pautan utama |
| Primary navigation | Menu utama dan mobile state |
| Post card | Thumbnail, title, summary dan metadata |
| Post body | Kandungan artikel dan media |
| Sidebar widget | Label, profile, popular posts |
| Pagination | Navigasi halaman |
| Footer | Maklumat dan pautan sokongan |

## Kaedah bina

1. Kenal pasti data tag yang tersedia pada page context.
2. Pilih widget atau includable yang sesuai.
3. Pastikan ID widget unik.
4. Asingkan styling daripada logic template.
5. Sediakan fallback jika data tiada.
6. Uji semua page type.
7. Simpan backup sebelum import tema.

## Fallback

- Thumbnail tiada: placeholder atau layout tanpa gambar.
- Ringkasan kosong: jangan hasilkan ruang kosong besar.
- Label terlalu panjang: wrap, bukan potong tanpa konteks.
- Widget tidak tersedia: pastikan layout lain tidak pecah.
- JavaScript gagal: kandungan asas masih boleh dibaca jika boleh.

## Jangan lakukan

- Jangan duplicate widget ID.
- Jangan panggil data tag di luar context yang menyokongnya.
- Jangan gunakan JavaScript untuk kandungan yang boleh dirender oleh Blogger.
- Jangan memadam includable sedia ada tanpa memahami penggunaannya.
- Jangan menganggap blueprint generik sebagai tema import-ready tanpa ujian.

## Regression matrix

Uji homepage, post, page, archive, search, mobile, dark theme, widget kosong dan artikel dengan content panjang.
