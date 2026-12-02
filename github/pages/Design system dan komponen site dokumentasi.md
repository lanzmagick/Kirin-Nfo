# Design System dan Komponen Site Dokumentasi

## Matlamat

Site dokumentasi perlu mengutamakan kebolehbacaan, carian, navigation dan kemudahan penyelenggaraan. Design system kecil lebih mudah dikekalkan daripada stylesheet yang mempunyai banyak pengecualian.

## Komponen asas

- Header dan primary navigation.
- Sidebar atau table of contents.
- Breadcrumb.
- Search.
- Article content.
- Code block dan copy action.
- Note, warning dan tip.
- Previous/next navigation.
- Footer, version label dan last-updated date.

## Token contoh

    :root {
      --content-width: 72rem;
      --reading-width: 48rem;
      --space-1: .25rem;
      --space-2: .5rem;
      --space-3: .75rem;
      --space-4: 1rem;
      --text-main: #202124;
      --surface: #ffffff;
      --border: #dadce0;
      --focus: #1558d6;
    }

Token contoh perlu disesuaikan dan diperiksa untuk contrast, theme dan dark mode.

## Content layout

- Jadikan kolum bacaan lebih sempit daripada keseluruhan container.
- Pastikan code block panjang boleh discroll sendiri.
- Gunakan table hanya apabila hubungan data benar-benar tabular.
- Pecahkan halaman panjang kepada heading yang bermakna.
- Sediakan anchor link pada heading.
- Letakkan amaran dekat dengan langkah berisiko, bukan jauh di hujung halaman.

## Progressive disclosure

Gunakan elemen HTML details/summary untuk contoh panjang, pilihan advanced atau penjelasan sampingan. Jangan sembunyikan arahan keselamatan, amaran penting, atau langkah asas yang perlu dilihat sebelum pengguna membuat tindakan.

## Checklist

- [ ] Navigation sesuai pada phone dan desktop.
- [ ] Search memberi hasil yang relevan.
- [ ] Article width selesa dibaca.
- [ ] Code block tidak overflow ke seluruh page.
- [ ] Focus dan active link jelas.
- [ ] Dark mode tidak menjejaskan kontras.
- [ ] Print view tidak memotong kandungan penting.
