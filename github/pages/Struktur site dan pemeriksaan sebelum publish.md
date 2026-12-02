# Struktur Site dan Pemeriksaan Sebelum Publish

Site yang berfungsi pada komputer sendiri belum tentu betul selepas diterbitkan di GitHub Pages. Project site biasanya menggunakan subpath, cache browser dan URL asset yang perlu diuji.

## 1. Struktur projek statik

~~~text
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
  robots.txt
  sitemap.xml
  README.md
~~~

Struktur ini contoh umum. Generator seperti Jekyll mempunyai direktori dan front matter tersendiri.

## 2. User site dan project site

User/organization site biasanya diterbitkan pada root domain pengguna GitHub. Project site lazimnya diterbitkan di bawah nama repository. Oleh itu, link seperti `/assets/style.css` mungkin menunjuk ke domain root dan gagal bagi project site.

Untuk Jekyll, gunakan `site.url` dan `site.baseurl` mengikut konfigurasi. Untuk HTML biasa, bina URL asset relatif atau gunakan satu base path yang dikawal. Jangan campur absolute root path dan relative path tanpa memahami lokasi deploy.

## 3. Page requirements

Pastikan:
- `index.html` berada pada root artifact atau root folder yang ditetapkan.
- `404.html` tersedia jika site memerlukan halaman ralat tersuai.
- URL dan casing fail konsisten.
- Semua asset wujud pada output deploy.
- Tiada source map atau config development yang mengandungi rahsia.

## 4. SEO asas

- Set title dan meta description yang unik untuk halaman utama/halaman penting.
- Gunakan heading yang mempunyai hierarchy.
- Sediakan canonical URL yang betul jika ada salinan content.
- Tambah Open Graph metadata jika site dikongsi.
- Gunakan sitemap dan robots.txt apabila sesuai.
- Pastikan URL tidak mengandungi parameter yang tidak perlu.
- Jangan sekat semua crawler jika site memang mahu diindeks.

Metadata tidak menjamin ranking enjin carian; ia hanya membantu pemahaman dan pengedaran kandungan.

## 5. Custom domain dan DNS

Prosedur am:
1. Tambah custom domain dalam Settings > Pages.
2. Ikut rekod DNS yang GitHub minta untuk apex atau subdomain.
3. Pastikan tiada rekod lama yang bercanggah.
4. Tunggu DNS propagation dan semak status domain.
5. Aktifkan Enforce HTTPS apabila tersedia.
6. Periksa apex, www dan redirect yang digunakan.

Untuk subdomain seperti `www.example.com`, GitHub docs menerangkan konfigurasi CNAME kepada host Pages yang ditetapkan. Jangan meneka IP atau target DNS; gunakan nilai terkini yang dipaparkan dalam GitHub docs/settings.

Bagi custom Actions workflow, GitHub menyatakan CNAME file tidak diperlukan untuk deployment source tersebut; domain masih perlu dikonfigurasi melalui Settings/API dan DNS provider.

## 6. Accessibility dan responsive check

- Gunakan landmark HTML semantik.
- Semak keyboard focus dan label.
- Pastikan contrast teks mencukupi.
- Uji pada viewport telefon, tablet dan desktop.
- Semak zoom 200%.
- Elakkan layout yang overflow secara horizontal.

## 7. Pemeriksaan automatik

CI boleh menjalankan:
- HTML validation;
- link checker;
- CSS lint;
- JavaScript lint/test;
- spelling check;
- image size check;
- accessibility scan;
- generator build.

Automated scan bukan bukti penuh accessibility atau keselamatan. Semak juga secara manual.

## 8. Troubleshooting

| Gejala | Punca |
|---|---|
| Asset 404 | Base path, huruf besar/kecil atau fail tiada dalam artifact |
| Halaman refresh jadi 404 | Laluan client-side SPA tidak disediakan sebagai static route |
| Domain tidak verified | DNS record salah/bertindih atau propagation belum selesai |
| CSS lama kekal | Browser/CDN cache dan nama asset tidak versioned |
| Site build berjaya tetapi kosong | Build output directory salah |
| Link hanya berfungsi di localhost | Path root, port atau dev server rewrite tidak sesuai |

## 9. Rujukan rasmi

- [GitHub Pages Documentation](https://docs.github.com/en/pages)
- [Custom domain](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site)
- [Jekyll configuration](https://jekyllrb.com/docs/configuration/)
- [W3C WCAG 2.2](https://www.w3.org/TR/WCAG22/)
