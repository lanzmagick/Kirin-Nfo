# Aliran Kerja Backup dan Versioning Tema Blogger

Tema Blogger perlu diurus seperti source code. Simpan salinan asal, buat perubahan kecil dan uji sebelum menggantikan tema production.

## 1. Backup sebelum perubahan

Sebelum mengedit:
1. Buka Blogger dan pilih blog yang betul.
2. Pergi ke Theme.
3. Gunakan menu Backup untuk memuat turun tema.
4. Simpan fail XML dengan tarikh/versi.
5. Backup content blog secara berasingan melalui Settings atau Google Takeout.

Backup tema tidak semestinya meliputi semua content blog. Backup content dan backup theme ialah dua perkara berbeza.

## 2. Struktur kerja lokal

~~~text
blogger-theme/
  theme/
    current.xml
  assets/
    screenshots/
  docs/
    changelog.md
    test-checklist.md
  backups/
    theme-original.xml
~~~

Gunakan salinan kerja; jangan terus mengedit satu-satunya backup.

## 3. Version control

Gunakan Git untuk:
- merekod perubahan;
- melihat diff;
- rollback kepada versi sebelumnya;
- menyimpan nota widget ID;
- mengaitkan screenshot dan bug dengan commit.

Jangan commit credential, private data atau content pembaca yang tidak diperlukan.

## 4. Perubahan berperingkat

1. Catat tujuan perubahan.
2. Backup theme dan content.
3. Buat satu perubahan terhad.
4. Periksa XML well-formed.
5. Cari tag yang sepadan dan pastikan nested tag ditutup.
6. Uji pada blog ujian berasingan jika boleh.
7. Periksa homepage, post, static page, archive dan label/search.
8. Uji Layout editor dan widget penting.
9. Simpan changelog.
10. Baru pasang pada blog sebenar.

Blog ujian membantu mengasingkan bug template daripada kandungan, widget dan konfigurasi blog sebenar.

## 5. XML validation

XML checker boleh mengesan quote, tag dan entity yang rosak. Namun ia tidak boleh membuktikan semua Blogger data tag, widget dan expression sah dalam runtime Blogger.

Gunakan validator XML pada salinan tempatan. Jika gagal, baca lokasi baris/column dan periksa:
- ampersand mentah;
- tag tidak ditutup;
- quote attribute;
- element bersarang salah;
- CDATA tidak ditutup;
- comment yang mengandungi urutan khas.

## 6. Test matrix tema

| Halaman | Semakan |
|---|---|
| Homepage | Header, post list, pagination dan sidebar |
| Post/item | Tajuk, body, author, date, label dan comments |
| Static page | Heading, body, navigation dan footer |
| Archive | Tarikh, list dan pagination |
| Label/search | Filter, empty result dan title |
| Mobile | Navigation, image, text dan overflow |
| Layout editor | Section, widget, add/move/edit |
| Error page | Not found dan pautan kembali |

## 7. Recovery

Jika tema baru mematahkan layout:
- hentikan edit seterusnya;
- gunakan backup XML yang diketahui baik;
- pulihkan theme melalui menu Blogger;
- semak content backup berasingan jika content turut terjejas;
- bandingkan diff untuk mengenal pasti bahagian yang menyebabkan masalah;
- jangan terus memadam widget tanpa mengetahui kesannya.

## 8. Rujukan rasmi

- [Back up or import your blog](https://support.google.com/blogger/answer/41387)
- [Use themes to change how your blog looks](https://support.google.com/blogger/answer/1227173)
- [Change the design of your blog](https://support.google.com/blogger/answer/176245)
- [Page elements tags for layouts](https://support.google.com/blogger/answer/46888)
