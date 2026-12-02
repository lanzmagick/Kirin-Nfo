# SEO, Responsive dan Prestasi Tema Blogger

Tema yang cantik perlu kekal mudah dibaca, boleh diakses, pantas dan mempunyai metadata yang tidak bercanggah. Jangan menambah script atau plugin pihak ketiga tanpa memahami kesan dan kepercayaannya.

## 1. Struktur SEO

- Sediakan title yang menerangkan halaman.
- Gunakan heading yang mempunyai hierarki.
- Pastikan setiap post mempunyai tajuk dan URL yang jelas.
- Gunakan alt text yang bermakna pada imej kandungan.
- Gunakan pautan dalaman yang deskriptif.
- Semak canonical dan meta tags yang dijana Blogger sebelum menambah tag sendiri.
- Gunakan robots.txt dan sitemap berdasarkan tetapan serta keperluan blog.

Jangan menghasilkan banyak metadata duplicate. Dua canonical tag atau beberapa description tag boleh memberikan signal yang bercanggah.

## 2. Structured data

Structured data membantu enjin carian memahami kandungan, tetapi tidak menjamin rich result. Jika menggunakan JSON-LD:
- pastikan jenis schema sepadan dengan kandungan sebenar;
- gunakan nilai yang kelihatan kepada pembaca;
- jangan reka rating, author atau tarikh;
- pastikan markup tidak bercanggah dengan kandungan halaman;
- semak dengan alat pengesahan semasa.

Untuk artikel, gunakan panduan Google Search Central dan Schema.org sebagai rujukan. Jangan salin schema dari laman lain tanpa mengubah data dan konteks.

## 3. Responsive layout

Gunakan viewport meta, layout fluid, CSS Grid/Flexbox dan breakpoint berdasarkan keperluan content. Uji:
- telefon sempit;
- telefon besar;
- tablet portrait dan landscape;
- desktop;
- zoom teks;
- long title dan image ratio berlainan.

Elakkan fixed width yang menyebabkan horizontal overflow.

## 4. Imej dan media

- Sediakan dimensi imej yang munasabah.
- Gunakan compression dan format moden jika serasi.
- Nyatakan width/height supaya layout tidak melonjak.
- Lazy-load imej yang jauh di bawah fold jika sesuai.
- Jangan lazy-load hero image utama secara membuta tuli.
- Pastikan alt text bukan sekadar nama fail.
- Elakkan background image yang membawa maklumat penting tanpa alternatif.

## 5. JavaScript dan external assets

Skrip pihak ketiga boleh memperlahankan halaman dan menjejaskan privasi. Gunakan hanya skrip yang diperlukan. Semak:
- sumber dan reputasi vendor;
- permission/akses data;
- cara script dimuatkan;
- penggunaan event listener;
- error pada browser console;
- fallback apabila skrip gagal.

Jangan letakkan API secret atau private token dalam template kerana semua code client boleh dilihat pengguna.

## 6. Accessibility

- Gunakan landmark semantik.
- Pastikan navigasi keyboard.
- Focus indicator jelas.
- Kontras teks dan komponen mencukupi.
- Form mempunyai label.
- Link dan button mempunyai nama yang bermakna.
- Menu mobile boleh dikendalikan tanpa hover.
- Hormati prefers-reduced-motion.

## 7. Performance checklist

- [ ] CSS tidak mempunyai selector dan override yang tidak lagi digunakan.
- [ ] JavaScript tidak menyekat render tanpa sebab.
- [ ] Imej tidak terlalu besar untuk paparan.
- [ ] Font dan external script diminimumkan.
- [ ] Layout tidak mengalami shift besar.
- [ ] Halaman archive dan item diuji.
- [ ] Theme tested pada mobile dan desktop.
- [ ] Console tiada error penting.

## 8. Rujukan rasmi

- [Blogger: Change the design of your blog](https://support.google.com/blogger/answer/176245)
- [Google Search Central: SEO Starter Guide](https://developers.google.com/search/docs/fundamentals/seo-starter-guide)
- [Google Search Central: Structured Data](https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data)
- [W3C WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- [web.dev Performance](https://web.dev/learn/performance/)
