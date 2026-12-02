# Information Architecture, Wireframe dan Prototaip

## Susun maklumat sebelum susun skrin

Information Architecture (IA) menentukan bagaimana kandungan, fungsi dan navigasi dikelompokkan supaya pengguna dapat menjangka lokasi sesuatu perkara.

Mulakan dengan:
- Inventori fungsi dan kandungan.
- Label yang menggunakan bahasa pengguna.
- Hubungan parent-child dan kategori.
- Tugas utama yang perlu diselesaikan.
- Keutamaan berdasarkan kekerapan, risiko dan kepentingan.

## Navigation model

Pilih corak berdasarkan bilangan destinasi dan hubungan antara kandungan:
- Bottom navigation untuk beberapa destinasi utama yang setara.
- Navigation rail/drawer untuk ruang yang lebih luas atau banyak destinasi.
- Tabs untuk bahagian setara dalam konteks yang sama.
- Breadcrumb untuk struktur bertingkat.
- Search untuk kandungan besar yang sukar dilayari secara manual.

Jangan campurkan semua fungsi dalam menu utama. Fungsi utama, tindakan konteks dan tetapan global mempunyai tahap keutamaan berbeza.

## Wireframe levels

| Jenis | Digunakan untuk |
|---|---|
| Low fidelity | Menguji hierarki, layout dan aliran tanpa terikat pada warna |
| Mid fidelity | Menilai spacing, komponen dan interaksi |
| High fidelity | Menguji rupa hampir sebenar, content dan prototype interaktif |

## Screen inventory

Sediakan senarai skrin sebelum implementasi:

| Screen | Entry point | Primary action | Empty state | Error state |
|---|---|---|---|---|
| Library | Tab utama | Buka item | Belum ada item | Gagal load |
| Search | Icon carian | Jalankan carian | Tiada query | Rangkaian gagal |
| Detail | Pilih item | Main/tambah/simpan | Data tiada | Item tidak tersedia |
| Settings | Menu More | Tukar setting | Default | Setting tidak boleh disimpan |

Jadual ini ialah contoh; tukar mengikut produk sebenar.

## Flow dan state

Untuk setiap aliran, catat:
- Titik mula dan destinasi.
- Back behavior dan deep link.
- Loading, empty, success, partial success dan error.
- Pengesahan untuk tindakan destruktif.
- Offline behavior dan pemulihan selepas app ditutup.
- Fokus keyboard, screen reader dan touch target.

## Prototype testing

Uji tugasan, bukan hanya klik pada prototype:
1. Berikan objektif tanpa menyebut lokasi butang.
2. Perhatikan sama ada pengguna memahami label dan feedback.
3. Catat masa, kesilapan dan bantuan yang diperlukan.
4. Minta peserta menerangkan apa yang dijangka berlaku.
5. Ulang selepas perubahan utama.

## Kriteria penerimaan

- Pengguna boleh mencari fungsi utama tanpa penjelasan lisan.
- Hierarki visual menggambarkan kepentingan sebenar.
- Setiap tindakan penting mempunyai feedback.
- Back, cancel dan navigation konsisten.
- Tiada dead-end screen atau pautan mati.

