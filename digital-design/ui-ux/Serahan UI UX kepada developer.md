# Serahan UI UX kepada Developer

## Tujuan handoff

Handoff yang baik mengurangkan tekaan semasa implementasi. Jangan serahkan gambar skrin sahaja; sertakan tingkah laku, state, ukuran, aset dan kriteria penerimaan.

## Bahan handoff wajib

- User flow dan information architecture.
- Screen inventory dan route/deep link.
- Design tokens dan komponen yang digunakan.
- Layout constraints, breakpoint dan responsive rules.
- Spacing, typography, color, radius dan elevation.
- Asset source, format, density dan license.
- Interaction states dan transition.
- Empty/loading/error/offline/disabled states.
- Accessibility labels, focus order dan reduced motion.
- Acceptance criteria dan rujukan prototype.

## Format setiap screen

| Medan | Isi |
|---|---|
| Screen ID | ID stabil seperti `library.home` |
| Purpose | Tujuan skrin |
| Entry/Exit | Route masuk dan destinasi keluar |
| Primary action | Tindakan paling utama |
| Secondary actions | Tindakan sokongan |
| States | Loading, empty, content, error |
| Responsive | Perubahan phone/tablet/desktop |
| A11y | Semantics, focus dan text scaling |
| Analytics | Event yang diperlukan, tanpa data sensitif |

## Review semasa implementasi

1. Bandingkan hasil pada viewport dan density sasaran.
2. Periksa teks panjang, bahasa berbeza dan font scaling.
3. Uji state interaksi, bukan screenshot default sahaja.
4. Pastikan back behavior dan keyboard berfungsi.
5. Sahkan warna, ikon dan aset datang daripada sumber yang dibenarkan.
6. Senaraikan perbezaan daripada design dan sebab teknikalnya.

## Handoff checklist

- [ ] Tiada aset hilang atau link prototype mati.
- [ ] Semua screen mempunyai state penting.
- [ ] Design tokens dinamakan dan didokumenkan.
- [ ] Responsive behavior dinyatakan.
- [ ] Accessibility notes disertakan.
- [ ] Acceptance criteria boleh diuji.
- [ ] Perubahan selepas handoff direkod.
