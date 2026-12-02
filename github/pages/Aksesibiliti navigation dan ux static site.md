# Accessibility, Navigation dan UX GitHub Pages

## Struktur kandungan

Dokumentasi yang mudah dibaca perlu mempunyai:
- Halaman utama yang menerangkan tujuan site.
- Navigation yang konsisten dan tidak terlalu dalam.
- Tajuk halaman yang unik dan bermakna.
- Breadcrumb atau pautan kembali untuk struktur bertingkat.
- Search atau indeks untuk koleksi besar.
- Pautan berkaitan pada hujung artikel.

## Navigation behavior

- Logo atau nama site kembali ke halaman utama.
- Pautan aktif ditandakan secara visual dan semantik.
- Menu mobile boleh dibuka/ditutup dengan keyboard.
- Escape menutup menu jika corak komponen menyokongnya.
- Anchor heading tidak tertutup di bawah sticky header.
- Link luar dan muat turun mempunyai label yang jelas.

## Accessibility baseline

- Gunakan landmark HTML seperti header, nav, main dan footer.
- Pastikan setiap page mempunyai satu heading utama yang jelas.
- Jangan langkau aras heading tanpa sebab.
- Pastikan focus indicator kelihatan.
- Kontras teks, icon dan controls mencukupi.
- Image mempunyai alt yang sesuai.
- Form mempunyai label dan error text.
- Jangan gunakan warna sahaja untuk menandakan status.
- Uji zoom dan reflow pada skrin sempit.

## Performance dan responsive

- Elakkan JavaScript jika HTML/CSS sudah mencukupi.
- Muatkan imej pada saiz yang sesuai dan nyatakan width/height.
- Elakkan layout shift daripada font atau media.
- Pastikan code block boleh discroll mendatar tanpa merosakkan seluruh halaman.
- Semak paparan 320 CSS px dan viewport lebar.
- Pastikan pautan relative berfungsi apabila site menggunakan base path.

## Checklist publish

- [ ] Semua link dalaman diuji.
- [ ] 404 page mempunyai jalan pulang.
- [ ] Keyboard-only navigation berjaya.
- [ ] Contrast dan alt text disemak.
- [ ] Mobile navigation diuji.
- [ ] Page title, description dan canonical diperiksa.
- [ ] JavaScript error dan mixed content tiada.
- [ ] Site build diuji sebelum deployment.

## Rujukan

- [W3C WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- [web.dev Accessibility](https://web.dev/learn/accessibility/)
- [GitHub Pages documentation](https://docs.github.com/pages)
