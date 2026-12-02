# Asas UI UX dan Usability

Pusat rujukan pengalaman pengguna dari penyelidikan awal sehingga handoff kepada developer. Gunakan pendekatan platform-neutral dahulu, kemudian semak panduan platform khusus.

<details>
<summary>Panduan UI/UX</summary>

- [Asas UI UX dan Usability](Asas%20ui%20ux%20dan%20usability.md) — prinsip asas dan istilah.
- [Proses User Research dan Design Thinking](Proses%20user%20research%20dan%20design%20thinking.md) — bukti pengguna, problem statement dan aliran design thinking.
- [Information Architecture, Wireframe dan Prototaip](Information%20architecture%20wireframe%20dan%20prototaip.md) — navigation, flow, screen inventory dan ujian prototype.
- [Sistem Design Tokens dan Component Library](Sistem%20design%20tokens%20dan%20component%20library.md) — foundation, semantic tokens, component contract dan governance.
- [Panduan Gaya UI Morphism](Panduan%20gaya%20ui%20morphism.md) — Glassmorphism, Neumorphism, Skeuomorphism, Claymorphism dan Liquid Glass.
- [Katalog Gaya Visual UI Moden](Katalog%20gaya%20visual%20ui%20moden.md) — minimal, Material 3, bento, brutalism, editorial, dark UI, aurora, holographic dan gabungan gaya.
- [Panduan Motion, Microinteraction dan Transisi UI](Panduan%20motion%20microinteraction%20dan%20transisi.md) — page/slide transition, shared element, button effects, scroll motion, haptic, easing dan custom animation.
- [Panduan Progress, Loading dan Logo Animasi](Panduan%20progress%20loading%20dan%20logo%20animasi.md) — pelbagai progress bar, spinner, skeleton, shimmer, queue, logo loader dan Lottie/Rive.
- [Heuristik Usability, Accessibility dan Ujian](Heuristik%20usability%20accessibility%20dan%20ujian.md) — heuristik, WCAG, accessibility baseline dan metrik.
- [Serahan UI UX kepada Developer](Serahan%20ui%20ux%20kepada%20developer.md) — screen specification, responsive rules, assets dan acceptance criteria.

</details>

## Cara menggunakan

1. Kenal pasti pengguna, masalah dan platform.
2. Tentukan architecture maklumat, screen list dan flow.
3. Pilih gaya visual dan layout pattern yang sesuai.
4. Tetapkan design token untuk warna, typography, shape, spacing, surface dan motion.
5. Reka komponen dan semua state: default, hover, focus, pressed, loading, success, empty, error dan disabled.
6. Rancang transisi dan feedback hanya pada titik yang membantu pemahaman.
7. Uji usability, accessibility, responsiveness dan prestasi.
8. Serahkan spesifikasi serta acceptance criteria kepada developer.
9. Semak hasil implementation pada peranti sebenar.

## Peta topik

| Keperluan | Mulakan dengan |
|---|---|
| Mahu tentukan rupa dan tema app | [Katalog Gaya Visual](Katalog%20gaya%20visual%20ui%20moden.md) dan [Panduan Morphism](Panduan%20gaya%20ui%20morphism.md) |
| Mahu setiap page/slide ada transition yang kemas | [Motion dan Microinteraction](Panduan%20motion%20microinteraction%20dan%20transisi.md) |
| Mahu custom progress bar, shimmer atau logo loader | [Progress, Loading dan Logo Animasi](Panduan%20progress%20loading%20dan%20logo%20animasi.md) |
| Mahu component konsisten | [Design Tokens dan Component Library](Sistem%20design%20tokens%20dan%20component%20library.md) |
| Mahu semak kebolehgunaan dan aksesibiliti | [Usability, Accessibility dan Ujian](Heuristik%20usability%20accessibility%20dan%20ujian.md) |

## Prinsip "premium UI"

UI premium datang daripada konsistensi, hierarchy yang baik, feedback pantas, typography, spacing, state lengkap, transisi yang masuk akal dan prestasi lancar. Ia bukan bermaksud setiap elemen mesti bercahaya atau bergerak.

Motion boleh digunakan pada hampir setiap perubahan penting, tetapi tidak setiap tap atau setiap screen perlu mempunyai animasi besar. Kekalkan gerakan singkat, boleh dijangka, boleh dihentikan apabila perlu dan hormati reduced motion. Jangan gunakan peratus loading palsu atau animasi untuk menyembunyikan proses yang lambat.

Untuk gabungan AI dalam proses design dan pembangunan, rujuk [Panduan Pembangunan Produk Digital dengan AI](../../project-engineering/ai-handoff/Panduan%20pembangunan%20produk%20digital%20dengan%20AI.md).

Kamus bidang: [Glossary](../Glossary.md). Indeks kategori: [Kembali ke Digital Design](../README.md).
