# Heuristik Usability, Accessibility dan Ujian

## Heuristik usability

Gunakan senarai ini sebagai pemeriksaan awal, bukan pengganti ujian pengguna:

1. Status sistem sentiasa jelas.
2. Istilah dan aliran sepadan dengan dunia sebenar.
3. Pengguna boleh undo, cancel atau kembali apabila sesuai.
4. Komponen dan label konsisten.
5. Sistem mencegah kesilapan sebelum berlaku.
6. Pilihan dan arahan mudah dikenali, bukan perlu dihafal.
7. Penggunaan sesuai untuk pengguna baharu dan berpengalaman.
8. Paparan tidak mengandungi maklumat yang tidak perlu.
9. Mesej error menerangkan masalah dan langkah pemulihan.
10. Bantuan tersedia pada tempat yang diperlukan.

## Accessibility baseline

- Kontras teks dan kawalan mencukupi.
- Semua fungsi boleh digunakan dengan keyboard apabila platform menyokongnya.
- Fokus kelihatan dan bergerak dalam urutan logik.
- Imej bermakna mempunyai alternative text; hiasan tidak mengganggu screen reader.
- Nama, role, value dan state kawalan disediakan.
- Jangan gunakan warna sebagai satu-satunya petunjuk.
- Hormati reduced motion dan text scaling.
- Touch target mempunyai saiz dan jarak yang sesuai.
- Form mempunyai label, arahan dan ralat yang jelas.

## Ujian manual

| Ujian | Soalan |
|---|---|
| First-use | Bolehkah pengguna baru memahami tindakan pertama? |
| Task completion | Bolehkah tugas utama selesai tanpa bantuan? |
| Error recovery | Adakah pengguna tahu cara pulih selepas gagal? |
| Keyboard | Bolehkah semua kawalan dicapai? |
| Screen reader | Adakah label dan susunan bacaan masuk akal? |
| Zoom/text size | Adakah kandungan masih boleh digunakan? |
| Slow/offline | Adakah feedback dan retry jelas? |
| Small screen | Adakah kandungan bertindih atau terpotong? |

## Metrik

Catat task success, masa, error rate, abandonment dan bantuan yang diperlukan. Gunakan SUS atau Single Ease Question jika sesuai, tetapi jangan anggap satu skor sebagai bukti bahawa semua isu telah selesai.

## Bug report UI

- Device, OS, viewport dan orientation.
- Versi aplikasi/site.
- Precondition dan langkah reproduksi.
- Expected versus actual.
- Screenshot/video yang tidak mengandungi data sulit.
- Severity, frequency dan accessibility impact.
- Ujian regression selepas fix.

## Rujukan

- [W3C WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- [WAI-ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/)
- [Nielsen Norman Group: 10 Usability Heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/)
