# Struktur XML Tema Blogger

Tema Blogger bukan sekadar fail HTML. Ia ialah dokumen XML yang mengandungi HTML, CSS, JavaScript dan bahasa template Blogger. Browser menerima HTML hasil render, manakala Blogger memproses tag seperti b:section, b:widget dan data tags sebelum halaman dihantar.

## 1. Perbezaan format

- HTML biasa menggunakan elemen standard browser.
- XML memerlukan dokumen well-formed: tag dibuka/ditutup dengan betul, attribute dipetik dan aksara khas di-escape.
- Blogger template language menyediakan namespace seperti b:, data: dan expr:.
- CSS/JavaScript tetap perlu mematuhi peraturan XML apabila berada dalam fail tema.

Satu fail boleh mengandungi HTML yang sah tetapi tetap gagal disimpan jika sintaks XML atau tag Blogger tidak betul.

## 2. Namespace dan dokumen

Tema perlu mendaftarkan namespace Blogger dan expression. Bentuk deklarasi yang biasa digunakan:

~~~xml
<html
  xmlns='http://www.w3.org/1999/xhtml'
  xmlns:b='http://www.google.com/2005/gml/b'
  xmlns:data='http://www.google.com/2005/gml/data'
  xmlns:expr='http://www.google.com/2005/gml/expr'>
~~~

Namespace menentukan maksud prefix. Jangan membuang deklarasi yang digunakan oleh markup tema.

## 3. Head dan b:skin

Head lazimnya mengandungi charset, viewport, title, built-in head include dan skin CSS. Contoh potongan konsep:

~~~xml
<head>
  <meta charset='UTF-8'/>
  <meta name='viewport' content='width=device-width, initial-scale=1'/>
  <b:include data='blog' name='all-head-content'/>
  <title><data:blog.pageTitle/></title>

  <b:skin><![CDATA[
    body {
      margin: 0;
      font-family: system-ui, sans-serif;
    }
  ]]></b:skin>
</head>
~~~

Contoh ini ialah potongan struktur, bukan tema lengkap yang boleh terus diimport. Built-in include membantu Blogger memasukkan elemen head standard. Jangan menambah canonical, feed atau metadata duplikat tanpa memahami output yang sudah dihasilkan.

## 4. Section dan widget

Blogger menggunakan section sebagai kawasan layout dan widget sebagai elemen yang boleh diurus melalui Layout editor.

~~~xml
<b:section id='header' class='header'
           maxwidgets='1' showaddelement='no'>
  <!-- Widget Blogger ditempatkan di sini -->
</b:section>
~~~

Menurut dokumentasi Blogger:
- id section wajib dan menggunakan huruf/nombor.
- class boleh membantu pemindahan susunan apabila tema ditukar.
- maxwidgets mengehadkan jumlah widget.
- showaddelement mengawal pautan tambah elemen.
- Section hanya boleh mengandungi widget; markup tambahan perlu diletakkan di luar section atau section dipecahkan.

## 5. XML escaping

Dalam attribute XML:
- ampersand biasa ditulis sebagai `&amp;`;
- kurang daripada ditulis sebagai `&lt;`;
- quote perlu dipetik dan di-escape jika berada dalam quote yang sama;
- entity HTML seperti `&nbsp;` boleh menyebabkan XML parse error jika tidak dideklarasikan; gunakan numeric entity seperti `&#160;` jika perlu.

Contoh:

~~~xml
<b:if cond='data:blog.pageType == "item"'>
  <p>Halaman artikel</p>
</b:if>
~~~

Jika expression menggunakan operator kurang daripada, tulis `&lt;` di dalam attribute. Jangan menyalin kod HTML mentah ke dalam attribute Blogger tanpa semakan XML.

## 6. CDATA

CDATA berguna untuk mengekalkan CSS atau JavaScript yang mempunyai aksara XML khas:

~~~xml
<b:skin><![CDATA[
  .card {
    display: grid;
    gap: 1rem;
  }
]]></b:skin>
~~~

Jangan letakkan tag Blogger yang perlu diproses di dalam CDATA kerana ia dianggap teks biasa. Jika CSS perlu berbeza mengikut page type, tutup CDATA pada tempat yang betul dan gunakan conditional tag di luar blok tersebut.

## 7. Cara ubah tema dengan selamat

- Backup tema sebelum mengedit.
- Ubah satu bahagian pada satu masa.
- Simpan salinan source di Git.
- Bandingkan diff sebelum dan selepas.
- Simpan versi asal widget penting.
- Jangan menukar widget ID secara rawak; dokumentasi menyatakan ID widget tidak boleh diubah tanpa memadam widget dan mencipta yang baharu.

## 8. Rujukan rasmi

- [Blogger: Page elements tags for layouts](https://support.google.com/blogger/answer/46888)
- [Blogger: Layouts data tags](https://support.google.com/blogger/answer/47270)
- [Blogger: Change the design of your blog](https://support.google.com/blogger/answer/176245)
- [Blogger: Adding new expressions to templates](https://blogger.googleblog.com/2015/05/adding-new-expressions-to-blogger.html)

> Semak tema contoh Blogger semasa sebelum membina fail import. Potongan XML dalam dokumen ini menerangkan struktur dan tidak mendakwa dirinya sebagai template lengkap yang telah diuji pada semua akaun.
