# Workflow Build dan Test VPK L4D2

Gunakan urutan tetap untuk menghasilkan VPK supaya fail akhir boleh dibandingkan dengan source dan masalah path dapat dikesan sebelum diterbitkan.

## 1. Persediaan source folder

~~~text
MyAddon/
  addoninfo.txt
  addonimage.jpg
  materials/
  models/
  sound/
  scripts/
  resource/
~~~

Folder sebenar bergantung pada kandungan. Jangan cipta direktori kosong yang tidak diperlukan. Pastikan addoninfo.txt berada di root addon, bukan di dalam materials atau folder tambahan.

## 2. Semak metadata

Semak:
- App ID untuk game sasaran.
- Title dan author.
- Version yang dikemas kini.
- Description yang menerangkan kandungan.
- Content flags mengikut jenis addon.
- URL jika perlu.

Untuk L4D2, App ID ialah 550. Semak format dan senarai content tag pada rujukan AddonInfo Authoring sebelum menerbitkan.

## 3. Validasi source

Sebelum pack:
- semak path file yang dirujuk script/material;
- semak nama fail dan extension;
- elakkan duplicate path tanpa tujuan;
- buang backup, source sementara dan cache;
- periksa saiz imej/audio;
- pastikan hak penggunaan aset jelas.

Jika asset mempunyai path yang mesti kekal, jangan memindahkan folder untuk menjadikan struktur nampak lebih kemas.

## 4. Hasilkan VPK

Gunakan VPK tool yang datang bersama pemasangan Left 4 Dead 2 atau Authoring Tools yang dipercayai. Tool biasanya menerima folder addon sebagai input; drag-and-drop folder boleh digunakan apabila disokong.

Sebelum pack, jalankan help tool yang terpasang dan rekod versi/laluan tool. Jangan menganggap semua versi vpk.exe mempunyai sintaks CLI yang sama.

Selepas pack:
- semak nama fail output;
- semak saiz;
- pastikan timestamp dan build folder sepadan;
- simpan checksum jika perlu.

## 5. Uji VPK dalam game

1. Backup addon sedia ada dengan nama sama.
2. Letakkan VPK dalam folder addons L4D2.
3. Launch game dan semak senarai addon.
4. Periksa title/description.
5. Aktifkan addon.
6. Masuk map atau mode yang relevan.
7. Semak aset yang diubah.
8. Perhatikan console/log.
9. Uji konflik dengan addon lain yang menggunakan path sama.

Jangan uji hanya dengan melihat addon disenaraikan; itu belum membuktikan semua asset paths berfungsi.

## 6. Uji clean install

Gunakan salinan test yang tidak mempunyai folder source atau VPK lama. Matikan versi addon lain supaya output tidak datang daripada cache atau salinan lama.

Apabila bug berlaku, periksa:
- adakah file source masuk ke archive;
- apakah archive mempunyai folder tambahan di root;
- adakah metadata berada di tempat betul;
- adakah path sama dengan path yang game jangka;
- adakah addon bertembung dengan mod lain.

## 7. Workshop release

Sebelum upload:
- title, thumbnail dan description dikemas kini;
- kategori content betul;
- version berubah apabila kandungan berubah;
- hak guna asset disahkan;
- release notes menjelaskan perubahan dan keperluan;
- fail ujian tidak tercampur dengan bahan penerbitan.

Ikut Workshop workflow semasa yang disediakan Steam/Authoring Tools.

## 8. Template rekod release

~~~text
Addon name:
Addon version:
Game:
App ID:
Source commit:
VPK tool path/version:
VPK filename:
VPK size:
SHA-256:
Test map/mode:
Other addons enabled:
Test result:
Known issue:
Workshop item:
~~~

## 9. Rujukan

- [Valve Developer Community: VPK](https://developer.valvesoftware.com/wiki/VPK)
- [Valve Developer Community: L4D AddonInfo Authoring](https://developer.valvesoftware.com/wiki/L4D_AddonInfo_Authoring)
- [Left 4 Dead 2 Authoring Tools](https://store.steampowered.com/app/563380/Left_4_Dead_2_Authoring_Tools/)
