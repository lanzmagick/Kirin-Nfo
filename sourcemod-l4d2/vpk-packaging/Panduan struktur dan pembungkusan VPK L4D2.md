# Panduan Struktur dan Pembungkusan VPK L4D2

VPK (Valve Pak) ialah format arkib yang digunakan Source Engine untuk membungkus kandungan permainan seperti materials, models, sounds, scripts dan fail addon. VPK aset bukan plugin SourceMod: plugin SourceMod lazimnya .smx, manakala VPK membawa kandungan addon permainan.

## 1. Bezakan jenis output

| Jenis | Kandungan |
|---|---|
| .sp | SourcePawn source code |
| .smx | Plugin SourceMod yang telah dikompil |
| .inc | Deklarasi include untuk SourcePawn |
| .vpk | Arkib addon/kandungan Source Engine |
| addoninfo.txt | Metadata addon yang dibaca oleh game |
| addonimage.jpg | Imej preview addon; jika disokong oleh workflow/versi game |

Jangan cuba meletakkan plugin .smx dalam VPK dengan anggapan game akan memuatkannya sebagai plugin SourceMod. Server plugin dan game content ialah dua pipeline berbeza.

## 2. Struktur folder addon

Contoh struktur umum:

~~~text
MyAddon/
  addoninfo.txt
  addonimage.jpg
  materials/
    ...
  models/
    ...
  sound/
    ...
  scripts/
    ...
  resource/
    ...
~~~

Masukkan hanya direktori yang diperlukan oleh mod. Kekalkan relative path yang dijangka oleh Source Engine. Jangan membungkus satu folder luar tambahan secara tidak sengaja sehingga game melihat MyAddon/MyAddon/materials.

Untuk mod yang hanya menggantikan satu jenis aset, folder boleh jauh lebih kecil. Contoh ini bukan senarai wajib bagi setiap addon.

## 3. addoninfo.txt

Fail metadata ini diletakkan di root addon sebelum folder dibungkus. Contoh asas L4D2:

~~~text
"AddonInfo"
{
    "addonSteamAppID" "550"
    "addontitle" "Contoh Addon"
    "addonversion" "1"
    "addonauthor" "Nama Penulis"
    "addonDescription" "Penerangan ringkas addon."
    "addonContent_Script" "0"
    "addonContent_Sound" "0"
}
~~~

App ID 550 ialah Left 4 Dead 2. Nilai content tag perlu menggambarkan kandungan sebenar. Semak senarai field dan kategori terkini pada dokumentasi addon authoring; contoh field komuniti boleh berbeza dari segi casing atau format. Jangan menyalin semua tag sebagai 1 jika addon tidak menyediakannya.

## 4. Tool VPK

VPK tool yang berkaitan biasanya tersedia bersama pemasangan game/Authoring Tools, contohnya dalam folder bin Left 4 Dead 2. Semak tool yang betul untuk game dan versi pemasangan. Jangan memuat turun executable rawak dari laman tidak dikenali.

Cara mudah yang digunakan oleh tool Source:
- Sediakan folder addon yang mengandungi addoninfo.txt di root.
- Jalankan vpk.exe terhadap folder tersebut atau gunakan kaedah drag-and-drop jika disokong oleh tool.
- Semak output .vpk yang terhasil.
- Letakkan salinan ujian ke folder addons game.

Sintaks dan pilihan command mungkin berbeza antara versi VPK tool. Periksa output help tool yang dipasang sebelum menggunakan arahan automatik dalam CI.

## 5. Lokasi ujian

Untuk pemasangan tempatan Left 4 Dead 2, addon VPK lazimnya diletakkan dalam:

~~~text
Left 4 Dead 2/left4dead2/addons/
~~~

Pastikan game melihat addon, metadata dipaparkan dengan betul dan aset boleh dimuatkan. Uji pada profil/map yang diperlukan, bukan hanya melihat bahawa fail muncul dalam folder.

## 6. Periksa kandungan arkib

Sebelum release:
1. Senaraikan fail sumber addon.
2. Pastikan addoninfo.txt berada pada root arkib.
3. Periksa relative path dan huruf besar/kecil secara konsisten.
4. Pastikan tiada fail sementara, backup, editor cache atau source yang tidak dimaksudkan.
5. Extract ke folder sementara menggunakan tool yang dipercayai.
6. Bandingkan kandungan hasil extract dengan source.
7. Uji di dalam game.

Jangan mengubah nama fail atau direktori yang dirujuk oleh manifest/script tanpa mengemas kini semua reference.

## 7. Addon conflict dan priority

Beberapa addon boleh menggantikan path aset yang sama. Hasil akhir boleh bergantung kepada aturan mount/load game dan jenis addon. Apabila konflik berlaku:
- semak addon lain yang mengandungi path sama;
- uji dengan hanya satu addon aktif;
- periksa log game;
- elakkan mengubah asset path secara rawak.

## 8. Workshop dan pengedaran

Gunakan Authoring Tools/Workshop workflow yang disediakan oleh Steam untuk mengedarkan addon. Semak thumbnail, title, description, content tags, version dan hak penggunaan aset. Jangan memasukkan bahan pihak ketiga tanpa lesen atau kebenaran.

## 9. Troubleshooting

| Gejala | Pemeriksaan |
|---|---|
| Addon tidak muncul | addoninfo.txt, App ID, VPK root dan lokasi addons |
| Nama dipaparkan None Specified | Field metadata, quote, KeyValues braces dan encoding |
| Addon muncul tetapi aset tiada | Relative path, path spelling dan asset type |
| Addon tidak dapat dipasang | VPK rosak, metadata tidak sah atau tool yang salah |
| Aset lama masih muncul | Cache, addon konflik atau salinan VPK lama |
| Mod berfungsi local tetapi tidak pada server | Addon perlu dipasang pada pihak yang menggunakan kandungan itu; server/client requirements bergantung pada jenis addon |

## Rujukan

- [Valve Developer Community: VPK](https://developer.valvesoftware.com/wiki/VPK)
- [Valve Developer Community: L4D AddonInfo Authoring](https://developer.valvesoftware.com/wiki/L4D_AddonInfo_Authoring)
- [Left 4 Dead 2 Authoring Tools](https://store.steampowered.com/app/563380/Left_4_Dead_2_Authoring_Tools/)
- [Contoh addoninfo L4D2](https://github.com/ryz/horde-l4d2/blob/master/vpk/addoninfo.txt)

> Spesifikasi VPK dan metadata bergantung pada game/tool. Contoh ini perlu disahkan dengan Authoring Tools dan game build yang menjadi sasaran.
