# Panduan Web Accessibility

Web accessibility memastikan halaman boleh digunakan oleh orang dengan keupayaan, peranti dan kaedah interaksi yang berbeza. Aksesibiliti perlu dibina sejak awal, bukan ditampal selepas UI siap.

## 1. Gunakan HTML semantik

- Gunakan heading mengikut struktur kandungan.
- Gunakan button untuk tindakan dan anchor untuk navigasi.
- Sediakan label untuk setiap input.
- Gunakan alt text yang menerangkan fungsi imej; imej hiasan boleh mempunyai alt kosong.
- Gunakan table hanya untuk data tabular dan tandakan header dengan betul.

Elemen native sudah mempunyai tingkah laku keyboard dan maklumat semantik yang sukar dibina semula menggunakan div biasa.

## 2. Keyboard navigation

Uji seluruh fungsi utama tanpa tetikus:
1. Tab untuk bergerak ke kawalan seterusnya.
2. Shift+Tab untuk bergerak ke belakang.
3. Enter atau Space untuk mengaktifkan kawalan yang sesuai.
4. Escape untuk menutup dialog atau menu apabila tingkah laku itu dijangka.
5. Pastikan fokus tidak hilang atau terperangkap.

Jangan buang focus outline tanpa menggantikannya dengan penanda fokus yang jelas.

## 3. Borang dan mesej ralat

Setiap input memerlukan label yang boleh difahami. Kaitkan arahan dan mesej ralat dengan input. Jangan bergantung pada warna sahaja untuk menyatakan kesalahan. Beritahu pengguna bagaimana membetulkan nilai.

## 4. Warna dan gerakan

Pastikan kontras teks dan komponen mencukupi mengikut WCAG. Sediakan cara mengurangkan animasi apabila sistem meminta reduced motion. Jangan gunakan warna sebagai satu-satunya petunjuk status.

## 5. Screen reader

Uji nama, role dan state kawalan menggunakan screen reader. ARIA hanya digunakan apabila HTML semantik native tidak mencukupi. ARIA yang salah boleh menjadikan UI lebih sukar difahami.

## 6. Tahap WCAG

WCAG menyediakan kriteria pada tahap A, AA dan AAA. Banyak projek menetapkan WCAG 2.2 tahap AA sebagai sasaran, tetapi kewajipan undang-undang berbeza mengikut negara dan jenis perkhidmatan. Semak standard yang berkenaan.

## 7. Checklist ujian

- [ ] Struktur heading logik.
- [ ] Semua fungsi boleh dicapai menggunakan keyboard.
- [ ] Fokus jelas dan tidak hilang.
- [ ] Input mempunyai label.
- [ ] Pautan mempunyai teks yang bermakna.
- [ ] Imej penting mempunyai alternatif teks.
- [ ] Kontras disemak.
- [ ] Dialog dan menu mengurus fokus dengan betul.
- [ ] Ujian screen reader dan zoom dilakukan.

## Rujukan rasmi

- [W3C WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- [MDN Accessibility](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Accessibility)
- [WAI Tutorials](https://www.w3.org/WAI/tutorials/)
