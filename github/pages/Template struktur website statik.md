# Template Struktur Website Statik

Dokumen ini memberi struktur asas untuk site portfolio, documentation site, project landing page atau portal maklumat yang diterbitkan melalui GitHub Pages.

## 1. Struktur repository

~~~text
my-site/
  site/
    index.html
    404.html
    assets/
      css/
        style.css
      js/
        app.js
      images/
    pages/
      about.html
      contact.html
    robots.txt
    sitemap.xml
  .github/
    workflows/
      pages.yml
  README.md
~~~

Folder site/ sahaja diterbitkan oleh workflow contoh. Fail source, nota pembangunan dan config lain kekal di luar output public.

## 2. HTML asas

~~~html
<!doctype html>
<html lang="ms">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Nama Site</title>
  <meta name="description" content="Penerangan ringkas laman ini.">
  <link rel="stylesheet" href="./assets/css/style.css">
</head>
<body>
  <header class="site-header">
    <a href="./">Nama Site</a>
    <nav aria-label="Navigasi utama">
      <a href="./pages/about.html">Tentang</a>
    </nav>
  </header>

  <main id="main">
    <h1>Tajuk utama</h1>
    <p>Penerangan kandungan site.</p>
  </main>

  <footer>
    <p>Hak cipta dan maklumat site.</p>
  </footer>
</body>
</html>
~~~

Ini ialah contoh untuk struktur static site. Link perlu disesuaikan dengan lokasi sebenar selepas deployment, terutama apabila site berada di bawah subpath repository.

## 3. CSS asas responsive

~~~css
:root {
  color-scheme: light dark;
  font-family: system-ui, sans-serif;
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  line-height: 1.6;
}

.site-header,
main,
footer {
  width: min(100% - 2rem, 70rem);
  margin-inline: auto;
}

main {
  min-height: 60vh;
  padding-block: 2rem;
}

img {
  max-width: 100%;
  height: auto;
}
~~~

Gunakan warna, theme dan typography mengikut keperluan produk. Jangan memaksa color-scheme jika theme site hanya menyokong satu mode.

## 4. 404 dan navigation

GitHub Pages boleh menggunakan 404.html sebagai halaman not found. Sediakan pautan kembali ke homepage dan elakkan pautan relatif yang salah. Jika site ialah SPA, routing perlu dirancang kerana Pages ialah static hosting dan tidak menyediakan server rewrite umum seperti backend framework.

## 5. Asset path dan project site

Project site boleh berada di subpath nama repository. Oleh itu:
- uji URL asset selepas deploy;
- jangan anggap root path bermula pada domain;
- gunakan base path yang konsisten;
- semak relative link dari subpage;
- pastikan trailing slash behavior tidak merosakkan path.

Untuk Jekyll, gunakan konfigurasi url/baseurl dan filter yang disediakan Jekyll. Untuk plain HTML, pilih sama ada relative path atau base path yang dijana semasa build.

## 6. SEO dan accessibility

Sediakan:
- title dan meta description yang berbeza untuk halaman penting;
- semantik header/nav/main/footer;
- heading hierarchy;
- link yang mempunyai nama bermakna;
- alt text bagi imej kandungan;
- focus state dan keyboard navigation;
- sitemap apabila sesuai;
- metadata sosial hanya jika data tepat.

## 7. Checklist sebelum Pages deploy

- [ ] site/index.html tersedia.
- [ ] semua asset yang diperlukan berada di dalam site/.
- [ ] internal link dan image path diuji.
- [ ] tiada secret atau private source dalam output.
- [ ] 404.html mempunyai navigasi kembali.
- [ ] mobile dan desktop layout diperiksa.
- [ ] workflow upload folder site yang betul.
- [ ] Pages URL diuji selepas deploy.

## Rujukan

- [GitHub Pages Documentation](https://docs.github.com/en/pages)
- [MDN HTML](https://developer.mozilla.org/en-US/docs/Web/HTML)
- [MDN CSS](https://developer.mozilla.org/en-US/docs/Web/CSS)
- [W3C WCAG 2.2](https://www.w3.org/TR/WCAG22/)
