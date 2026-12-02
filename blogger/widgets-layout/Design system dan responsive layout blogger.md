# Design System dan Responsive Layout Blogger

## Asas tema yang konsisten

Tema Blogger perlu memisahkan token warna, typography, spacing, radius, layout container, komponen post/card/widget/navigation/sidebar dan state interaktif. Page context homepage, post, archive, search dan static page perlu diuji secara berasingan.

## Token CSS

    :root {
      --page-width: 1200px;
      --reading-width: 760px;
      --space-1: 4px;
      --space-2: 8px;
      --space-3: 12px;
      --space-4: 16px;
      --surface: #fff;
      --text: #202124;
      --border: #dadce0;
      --radius-card: 14px;
    }

Nilai ini sekadar starting point. Semak theme color, dark mode dan keserasian dengan markup sedia ada.

## Responsive behavior

- Gunakan content-first breakpoints.
- Tajuk artikel panjang mesti boleh wrap.
- Tukar sidebar kepada drawer atau susunan bawah apabila ruang tidak cukup.
- Kekalkan reading width yang selesa.
- Elakkan fixed width pada card atau widget.
- Pastikan imej mempunyai max-width 100% dan aspect ratio sesuai.
- Uji menu, search dan comment pada touch device.

## Komponen dan accessibility

- Navigation tidak boleh bergantung pada hover sahaja.
- Focus ring tidak boleh dibuang tanpa alternatif.
- Button action gunakan elemen button; navigation gunakan anchor.
- Gambar artikel perlu alt text yang menggambarkan kandungan.
- Label pautan perlu menerangkan destinasi.
- Pastikan kontras dan text resize.

## Regression test

Selepas mengubah theme, bandingkan screenshot homepage, post, archive, search dan mobile. Uji tajuk panjang, imej banyak, video embed, code block, comment thread serta widget kosong.

Rujuk [Blogger Layout Tags](https://support.google.com/blogger/answer/46888) dan [Blogger Data Tags](https://support.google.com/blogger/answer/47270).
