# Blueprint Tema Blogger untuk Projek Baharu

Dokumen ini ialah rangka perancangan dan serpihan struktur untuk memulakan tema Blogger. Ia bukan fail XML lengkap yang dijamin boleh terus diimport. Template sebenar perlu disesuaikan dengan versi widget, data tags dan keperluan blog, kemudian diuji pada blog ujian.

## 1. Mulakan daripada tema rasmi

Untuk tema yang perlu mengekalkan fungsi post, comment, archive dan layout editor, pendekatan paling selamat biasanya:
1. Backup tema sedia ada.
2. Pilih tema Blogger yang menyediakan struktur hampir dengan reka bentuk sasaran.
3. Edit CSS dan markup secara berperingkat.
4. Kekalkan widget Blog serta includables penting.
5. Uji semua jenis halaman sebelum menggantikan tema production.

Menulis widget blog penuh daripada kosong menambah risiko kehilangan fungsi pagination, comment, label, feed dan data yang telah disediakan Blogger.

## 2. Tetapkan reka bentuk sebelum XML

Sediakan spesifikasi visual dahulu:

| Komponen | Keputusan yang perlu dibuat |
|---|---|
| Header | Logo, tajuk, tagline dan menu utama |
| Navigation | Desktop, mobile, dropdown dan active state |
| Main content | Lebar kandungan, susunan post card dan pagination |
| Sidebar | Widget yang dibenarkan dan urutan |
| Post page | Tajuk, metadata, imej, body, label dan comment |
| Footer | Kredit, pautan penting dan widget |
| Responsive | Breakpoint, grid dan tingkah laku menu |
| Accessibility | Heading, focus, keyboard, alt dan contrast |

Jangan mula menulis CSS sebelum struktur page type dan widget dikenal pasti.

## 3. Rangka dokumen dan namespace

Tema Blogger menggunakan namespace. Contoh bentuk root untuk rujukan:

~~~xml
<?xml version='1.0' encoding='UTF-8'?>
<!DOCTYPE html>
<html
  b:version='2'
  expr:dir='data:blog.languageDirection'
  xmlns='http://www.w3.org/1999/xhtml'
  xmlns:b='http://www.google.com/2005/gml/b'
  xmlns:data='http://www.google.com/2005/gml/data'
  xmlns:expr='http://www.google.com/2005/gml/expr'>
  <head>
    <meta name='viewport' content='width=device-width, initial-scale=1'/>
    <b:include data='blog' name='all-head-content'/>
    <title><data:blog.pageTitle/></title>

    <b:skin><![CDATA[
      /* Theme CSS goes here */
      body {
        margin: 0;
        font-family: system-ui, sans-serif;
      }
    ]]></b:skin>
  </head>
  <body>
    <!-- Layout and widget sections are placed here. -->
  </body>
</html>
~~~

Ini hanya rangka pengenalan kepada namespace/head/skin. Ia belum mengandungi semua section, widget, includable dan aturan yang diperlukan oleh tema lengkap. Jangan upload sebagai template production tanpa melengkapkan dan mengujinya.

## 4. Rangka kawasan layout

Contoh section:

~~~xml
<header>
  <b:section id='header' class='header'
             maxwidgets='1' showaddelement='no'>
    <!-- Header widget -->
  </b:section>
</header>

<main id='main-content'>
  <b:section id='main' class='main'
             showaddelement='no'>
    <!-- Blog widget and required widget markup -->
  </b:section>
</main>

<footer>
  <b:section id='footer' class='footer'
             showaddelement='yes'>
    <!-- Footer widgets -->
  </b:section>
</footer>
~~~

Section hanya mengandungi widget. Markup seperti wrapper, heading atau container tambahan hendaklah diletakkan di luar section, atau section dipecahkan mengikut aturan Blogger.

## 5. Senarai data yang perlu dirancang

Untuk setiap widget, catat:
- data yang digunakan;
- includable yang menyediakan markup;
- page type yang memerlukan output;
- fallback jika data tiada;
- label/URL yang boleh mengandungi aksara khas;
- tingkah laku apabila senarai kosong.

Jangan menggunakan `data:post.*` di luar konteks widget yang membekalkan post. Rujuk data tags Blogger dan sahkan setiap path.

## 6. Struktur CSS

Gunakan custom properties untuk token tema dan komponen yang boleh digunakan semula:

~~~css
:root {
  --page-width: 72rem;
  --content-gap: 1.5rem;
  --surface: #fff;
  --text: #202124;
}

.site-container {
  width: min(100% - 2rem, var(--page-width));
  margin-inline: auto;
}

.post-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(16rem, 1fr));
  gap: var(--content-gap);
}
~~~

CSS ini ialah contoh layout umum, bukan gaya lengkap tema. Elakkan selector yang terlalu bergantung kepada susunan DOM yang dijana widget.

## 7. Pelan page type

Uji sekurang-kurangnya:
- homepage;
- post/item;
- static page;
- archive;
- label/search;
- 404/error page.

Satu tema digunakan untuk semua halaman. Jangan hanya memeriksa homepage kerana data dan widget yang tersedia boleh berbeza mengikut page context.

## 8. Kriteria selesai

- [ ] XML well-formed.
- [ ] Blogger menerima tema tanpa error.
- [ ] Header, main dan footer muncul.
- [ ] Widget boleh dilihat dalam Layout editor.
- [ ] Post list dan single post betul.
- [ ] Static page, archive dan label/search betul.
- [ ] Mobile navigation berfungsi.
- [ ] Tiada horizontal overflow.
- [ ] Tiada JavaScript error penting.
- [ ] Backup asal boleh dipulihkan.

## 9. Rujukan rasmi

- [Blogger: Page elements tags for layouts](https://support.google.com/blogger/answer/46888)
- [Blogger: Layouts data tags](https://support.google.com/blogger/answer/47270)
- [Blogger: Change the design of your blog](https://support.google.com/blogger/answer/176245)
- [Blogger: Back up or import your blog](https://support.google.com/blogger/answer/41387)

> Untuk membina template baharu, utamakan pengubahsuaian tema rasmi yang hampir dengan hasil sasaran. Gunakan rangka ini untuk perancangan, bukan sebagai pengganti ujian Blogger sebenar.
