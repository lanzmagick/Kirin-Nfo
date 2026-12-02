# Widgets, Data Tags dan Conditional Blogger

Blogger menyediakan widget yang membekalkan data kepada tema. Data tag hanya boleh digunakan dalam konteks widget yang membekalkan data tersebut, kecuali data global yang dinyatakan oleh Blogger.

## 1. Section dan widget

Section membahagikan Layout editor kepada kawasan seperti header, main, sidebar dan footer. Widget ialah elemen seperti Header, Blog, Labels, Profile atau HTML/JavaScript.

~~~xml
<b:section id='sidebar' class='sidebar'
           maxwidgets='5' showaddelement='yes'>
  <!-- Widget yang disokong Blogger diletakkan di sini -->
</b:section>
~~~

Peraturan penting:
- Setiap section mempunyai ID unik.
- Setiap widget mempunyai ID unik.
- Widget memerlukan type.
- locked mengawal sama ada widget boleh dipindah atau dipadam melalui Layout editor.
- pageType menentukan jenis halaman tempat widget dipaparkan.
- Section hanya mengandungi widget, bukan markup bebas.

Dokumentasi rasmi menyatakan widget ID tidak boleh diubah tanpa memadam widget lama dan mencipta widget baharu. Perubahan ID boleh menjejaskan tetapan/widget state yang telah disimpan.

## 2. Widget dan includable

Widget lazimnya membungkus satu atau lebih includable. Includable mentakrif blok markup yang boleh dipanggil semula dengan include.

~~~xml
<b:includable id='postTitle' var='post'>
  <h2 class='post-title'>
    <a expr:href='data:post.url'>
      <data:post.title/>
    </a>
  </h2>
</b:includable>
~~~

Potongan di atas menunjukkan konsep penggunaan data variable. Ia perlu berada dalam konteks widget yang mempunyai data post dan perlu dipanggil daripada flow widget yang betul.

## 3. Data tags

Data tag menggunakan bentuk seperti:

~~~xml
<data:blog.title/>
<data:blog.pageTitle/>
<data:post.title/>
<data:post.url/>
~~~

Data global seperti blog title boleh digunakan lebih luas. Data khusus post atau widget hanya tersedia dalam konteks widget/includable yang berkaitan. Jika data digunakan di luar konteksnya, ia mungkin kosong atau tidak menghasilkan output yang dijangka.

Rujuk senarai data rasmi mengikut widget. Jangan menganggap semua variable tersedia pada setiap page.

## 4. Conditional rendering

Blogger menggunakan b:if untuk memaparkan markup berdasarkan expression.

~~~xml
<b:if cond='data:blog.pageType == "item"'>
  <p>Paparan artikel</p>
<b:else/>
  <p>Senarai atau paparan lain</p>
</b:if>
~~~

Bentuk pageType yang diterangkan dalam dokumentasi rasmi termasuk item, archive dan index. Tema moden mungkin mempunyai view flags tambahan. Semak nilai yang benar-benar disediakan oleh konteks tema yang digunakan sebelum menulis condition khusus.

## 5. Loop data

b:loop mengulang markup untuk item dalam list. Contohnya, senarai label post:

~~~xml
<b:if cond='data:post.labels'>
  <div class='post-labels'>
    <b:loop values='data:post.labels' var='label'>
      <a expr:href='data:label.url' rel='tag'>
        <data:label.name/>
      </a>
    </b:loop>
  </div>
</b:if>
~~~

Pastikan loop menggunakan data list yang memang disediakan widget. Semak empty list, label banyak, URL khas dan kandungan tanpa label.

## 6. Expressions dan XML

Blogger menyokong expression untuk membanding nilai, memilih output dan memeriksa condition. Walau bagaimanapun, expression tetap berada dalam XML:
- tanda kurang daripada mesti di-escape sebagai &amp;lt; dalam attribute;
- ampersand perlu di-escape;
- quote mesti sepadan;
- jangan meletakkan tag di dalam attribute value.

Untuk logic yang panjang, pecahkan kepada variable atau includable yang jelas daripada menulis expression kompleks dalam satu attribute.

## 7. Page context

Satu theme digunakan untuk beberapa jenis paparan:
- homepage atau index;
- archive;
- post/item;
- static page;
- search dan label results;
- error page.

Jangan menganggap paparan homepage sama dengan halaman label atau hasil carian. Uji setiap jenis page yang penting pada test blog.

## 8. Troubleshooting

| Gejala | Perkara untuk diperiksa |
|---|---|
| Widget hilang di Layout | Section/widget ID, type dan struktur XML |
| Widget tidak boleh dipindah | locked attribute |
| Data tag kosong | Data tidak tersedia dalam widget atau context salah |
| Tajuk post tiada link | URL data tag atau includable tidak dipanggil |
| Label tidak dipaparkan | data:post.labels kosong atau loop/condition salah |
| Widget setting hilang selepas update | Widget ID telah diubah/dipadam dan dicipta semula |
| Page tertentu rosak | Condition pageType/view flags tidak meliputi semua konteks |

## 9. Rujukan rasmi

- [Page elements tags for layouts](https://support.google.com/blogger/answer/46888)
- [Layouts Data Tags](https://support.google.com/blogger/answer/47270)
- [Adding new expressions to Blogger templates](https://blogger.googleblog.com/2015/05/adding-new-expressions-to-blogger.html)
