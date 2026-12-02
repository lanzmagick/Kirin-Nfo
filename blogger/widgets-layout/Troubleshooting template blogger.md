# Troubleshooting Template Blogger

Panduan ini membantu mengasingkan masalah XML, widget, data tags, page context, CSS dan JavaScript sebelum mengubah keseluruhan tema.

## 1. Backup dahulu

Sebelum debugging:
- download backup theme XML;
- backup content blog secara berasingan;
- catat theme/version yang sedang aktif;
- simpan screenshot Layout editor;
- jangan overwrite satu-satunya salinan.

## 2. XML tidak dapat disimpan

Periksa:
- tag yang tidak ditutup;
- quote attribute yang tidak sepadan;
- ampersand mentah;
- simbol < dalam attribute;
- CDATA yang tidak ditutup;
- comment XML yang rosak;
- element yang nested secara salah.

Contoh masalah:
~~~xml
<a href='?a=1&b=2'>Link</a>
~~~

Dalam XML, ampersand perlu di-escape:

~~~xml
<a href='?a=1&amp;b=2'>Link</a>
~~~

Gunakan XML parser tempatan untuk mencari baris dan column ralat, tetapi ingat parser biasa tidak mengesahkan sama ada semua Blogger expression atau widget sah ketika runtime.

## 3. Widget hilang atau Layout editor bermasalah

Semak:
- section ID unik dan sah;
- widget ID unik;
- widget type betul;
- locked attribute;
- widget berada dalam section;
- section hanya mengandungi widget;
- widget ID tidak berubah tanpa sengaja.

Jika widget lama dipadam dan dicipta semula, sesetengah konfigurasi widget boleh hilang.

## 4. Data tag kosong

Data tag perlu digunakan dalam konteks widget yang menyediakan data tersebut. Contohnya data:post.title hanya tersedia pada konteks post yang betul. Jangan menganggap data post sentiasa tersedia pada header atau footer.

Semak:
- widget yang menyediakan data;
- includable yang memanggil markup;
- page type yang dirender;
- keadaan data kosong;
- spelling path data tag.

## 5. Condition dan loop tidak berfungsi

Periksa:
- expression yang digunakan benar-benar tersedia;
- jenis nilai yang dibandingkan;
- ejaan pageType;
- b:else dan b:elseif diletakkan pada aras yang betul;
- semua HTML element branch ditutup sebelum separator;
- XML special character di-escape.

Jangan menyalin syntax dari theme pihak ketiga tanpa memahami konteks dan versi Blogger.

## 6. Layout hanya rosak pada jenis halaman tertentu

Uji homepage, item/post, static page, archive, search/label dan error page. Data serta widget state boleh berbeza mengikut page context. Gunakan conditional hanya apabila perlu dan sediakan fallback.

## 7. CSS tidak kelihatan

Periksa:
- selector berubah selepas Blogger render section/widget;
- specificity terlalu rendah;
- CSS override dari theme asal;
- class/ID sebenar pada rendered HTML;
- media query dan viewport;
- CSS ditulis di dalam CDATA atau b:skin dengan betul.

Gunakan browser DevTools untuk melihat rendered DOM dan computed styles.

## 8. JavaScript error atau widget tidak berfungsi

- Periksa Console.
- Pastikan script tidak dijalankan sebelum element tersedia.
- Hindari ID DOM yang duplicate.
- Jangan tambah library yang bertindih.
- Semak event listener yang dipasang berkali-kali.
- Uji dengan script pihak ketiga dimatikan satu demi satu.
- Jangan simpan secret dalam client-side JavaScript.

## 9. Performance dan mobile glitches

Periksa:
- imej terlalu besar;
- layout shift;
- script blocking;
- font external;
- menu yang hanya berfungsi dengan hover;
- horizontal overflow;
- fixed element menutup kandungan;
- tap target terlalu kecil.

## 10. Cara mencari punca tanpa merosakkan tema

1. Reproduce pada blog ujian.
2. Matikan perubahan terbaru satu demi satu.
3. Bandingkan dengan backup atau tema rasmi.
4. Kembalikan satu komponen pada satu masa.
5. Uji semua page type selepas setiap perubahan.
6. Catat punca dan test regression.

Jangan menggantikan keseluruhan XML untuk membetulkan satu widget kecil tanpa membuat salinan dan mengenal pasti dependency.

## Rujukan rasmi

- [Blogger layout tags](https://support.google.com/blogger/answer/46888)
- [Blogger data tags](https://support.google.com/blogger/answer/47270)
- [Blogger change design](https://support.google.com/blogger/answer/176245)
- [Blogger backup/import](https://support.google.com/blogger/answer/41387)
