# Asas HTML dan CSS

HTML membentuk struktur dan makna kandungan. CSS mengawal rupa, jarak, susun atur dan respons paparan. Pisahkan kandungan daripada gaya supaya halaman mudah diselenggara.

## 1. Struktur dokumen HTML

~~~html
<!doctype html>
<html lang="ms">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Halaman contoh</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <h1>Tajuk laman</h1>
  </header>
  <main>
    <p>Kandungan utama halaman.</p>
  </main>
</body>
</html>
~~~

Gunakan elemen semantik seperti header, nav, main, article, section dan footer berdasarkan fungsi kandungan. Jangan memilih elemen semata-mata kerana gaya bawaannya.

## 2. Asas CSS

~~~css
:root {
  --space: 1rem;
  --surface: #f4f5f7;
  --text: #18202a;
}

body {
  margin: 0;
  color: var(--text);
  font-family: system-ui, sans-serif;
}

main {
  width: min(100% - 2rem, 72rem);
  margin-inline: auto;
  padding-block: var(--space);
}
~~~

Selector memilih elemen. Property menentukan aspek yang diubah. Value ialah nilai bagi property tersebut. Cascade, specificity dan inheritance menentukan gaya akhir.

## 3. Box model

Setiap elemen kotak mempunyai content, padding, border dan margin. Gunakan border-box supaya pengiraan saiz lebih mudah:

~~~css
*, *::before, *::after {
  box-sizing: border-box;
}
~~~

## 4. Susun atur moden

Flexbox sesuai untuk penjajaran satu dimensi seperti bar navigasi. Grid sesuai untuk susunan row dan column. Elakkan menggunakan position absolute untuk keseluruhan layout apabila Flexbox atau Grid boleh menyelesaikannya.

~~~css
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(15rem, 1fr));
  gap: 1rem;
}
~~~

## 5. Responsive design

Gunakan unit relatif, container fleksibel dan media query apabila layout memerlukan perubahan. Reka bentuk perlu diuji pada lebar kecil, sederhana dan besar. Jangan hanya mengecilkan desktop secara paksa.

## 6. Kesilapan biasa

- Susun atur overflow: semak lebar tetap, min-width dan kandungan panjang.
- Font sukar dibaca: semak saiz, line-height dan kontras.
- CSS bercanggah: periksa specificity, cascade dan style yang diwarisi.
- Halaman tidak mesra telefon: uji viewport dan responsive breakpoints.
- Kandungan tidak bermakna kepada screen reader: pilih elemen semantik dan label yang betul.

## Rujukan rasmi

- [MDN Learn Web Development](https://developer.mozilla.org/en-US/docs/Learn_web_development)
- [WHATWG HTML Standard](https://html.spec.whatwg.org/)
- [MDN CSS Reference](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference)
