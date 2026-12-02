# Panduan Gaya UI Morphism

## Tujuan

Dokumen ini mengumpulkan gaya visual UI yang menggunakan ilusi permukaan, bahan, kedalaman atau bentuk tiga dimensi. Pengguna menyebut kumpulan ini sebagai "PISM2X"; istilah rujukan yang lebih jelas dalam dokumentasi ialah **morphism-style UI** atau **gaya UI berasaskan morphism**.

Nama-nama ini ialah label gaya visual yang digunakan dalam komuniti reka bentuk, bukannya satu standard rasmi yang mempunyai spesifikasi tunggal. Satu produk juga boleh menggabungkan beberapa gaya secara terkawal.

## Ringkasan gaya utama

| Gaya | Ciri visual | Kesan utama | Risiko |
|---|---|---|---|
| Glassmorphism | Permukaan separa telus, blur latar, border nipis dan lapisan terapung | Ringan, berlapis dan moden | Teks hilang pada latar kompleks; blur berat |
| Neumorphism / Soft UI | Elemen timbul atau tenggelam dengan bayang lembut pada warna latar hampir sama | Lembut dan tactile | Kontras rendah; butang sukar dikenal pasti |
| Skeuomorphism | Meniru objek atau bahan fizikal seperti metal, kulit, kaca dan tombol | Familiar dan mempunyai affordance fizikal | Terlalu sarat, berat dan tidak konsisten |
| Claymorphism | Bentuk gebu, radius besar, warna cerah dan bayang berlapis | Mesra, playful dan 3D | Tidak sesuai untuk semua produk; boleh nampak seperti mainan |
| Liquid Glass | Bahan sistem dinamik yang membias/memantulkan cahaya dan bertindak balas terhadap gerakan | Depth dan fluidity | Bukan sinonim tepat bagi glassmorphism; jangan tiru secara berlebihan |

Flat design, Material Design, brutalism, bento layout, aurora/mesh gradients, holographic, chrome dan terminal/FUI ialah gaya visual atau corak lain yang boleh digabungkan dengan morphism secara terancang, tetapi tidak semuanya kategori morphism.

## 1. Glassmorphism

### Ciri

- Latar panel separa telus.
- Background blur/frosted glass.
- Border halus yang memisahkan tepi permukaan.
- Highlight atau refleksi ringan.
- Layering dan elevation yang jelas.
- Latar di belakang panel boleh kelihatan tetapi tidak mengganggu kandungan.

### Contoh CSS asas

    .glass-panel {
      background: rgba(255, 255, 255, 0.16);
      border: 1px solid rgba(255, 255, 255, 0.32);
      border-radius: 20px;
      box-shadow: 0 12px 32px rgba(0, 0, 0, 0.16);
      -webkit-backdrop-filter: blur(18px) saturate(140%);
      backdrop-filter: blur(18px) saturate(140%);
    }

    .glass-panel__content {
      color: #172033;
      background: rgba(255, 255, 255, 0.58);
      border-radius: inherit;
    }

Nilai ini hanya titik permulaan. Uji kombinasi warna, opacity, blur, kontras dan browser fallback. Blur sahaja tidak menjadikan komponen glassmorphic yang baik.

### Penggunaan sesuai

- Top bar atau navigation overlay.
- Floating controls dan contextual panel.
- Dialog/sheet yang perlu kelihatan terasing daripada kandungan.
- Media/player overlay.
- Dashboard hero atau panel ringkasan.

Jangan jadikan semua card, input, row dan seluruh page sebagai kaca. Pilih beberapa surface yang benar-benar memerlukan lapisan visual.

## 2. Neumorphism / Soft UI

### Ciri

Elemen kelihatan timbul atau tenggelam daripada satu permukaan warna yang hampir sama. Ilusi biasanya dibina dengan gabungan bayang cerah dan gelap.

### Contoh CSS asas

    .soft-button {
      color: #283247;
      background: #e8edf4;
      border: 0;
      border-radius: 14px;
      box-shadow:
        7px 7px 14px rgba(31, 45, 61, 0.16),
        -7px -7px 14px rgba(255, 255, 255, 0.92);
    }

    .soft-button:active {
      box-shadow:
        inset 4px 4px 8px rgba(31, 45, 61, 0.16),
        inset -4px -4px 8px rgba(255, 255, 255, 0.85);
    }

### Amaran

Neumorphism mudah menghasilkan contrast dan affordance yang lemah. Gunakan outline/focus ring sebenar, state selected yang jelas, label dan warna aksen. Jangan bergantung pada bayang sahaja untuk menunjukkan sama ada butang boleh ditekan.

## 3. Skeuomorphism

### Ciri

- Mengambil inspirasi daripada objek fizikal.
- Tekstur dan material seperti metal, kayu, kulit, kertas atau kaca.
- Bevel, highlight, dial, switch dan tombol yang menyerupai benda sebenar.
- Visual feedback yang meniru tindakan fizikal.

### Penggunaan sesuai

- Synthesizer, mixer, audio workstation atau alat kawalan.
- Simulator, game UI atau aplikasi yang mempunyai model objek fizikal.
- Satu komponen khas yang memerlukan affordance yang sangat jelas.

### Amaran

Jangan meniru rupa produk/jenama sebenar secara tidak dibenarkan. Pastikan tekstur tidak mengganggu teks dan elakkan skeuomorphism pada setiap bahagian UI jika ia menambah beban visual.

## 4. Claymorphism

### Ciri

- Bentuk bulat dan puffy.
- Permukaan kelihatan seperti tanah liat atau objek lembut.
- Highlight dalaman dan bayang luaran.
- Warna pastel atau cerah yang teratur.
- Dimensi 3D yang jelas.

### Penggunaan sesuai

Onboarding, education, wellness, consumer apps, playful dashboard dan ilustrasi produk.

### Amaran

Jangan jadikan semua ikon dan row terlalu besar atau gebu. Kekalkan hierarchy dan ketumpatan maklumat supaya aplikasi produktiviti atau admin tidak terasa seperti mainan.

## 5. Liquid Glass dan hubungan dengan Glassmorphism

Liquid Glass ialah bahan UI dinamik yang didokumenkan oleh Apple untuk platformnya. Ia menggunakan ciri optik seperti refraction, reflection dan lensing serta motion yang bertindak balas terhadap interaksi. Ia berkaitan dari segi rupa dengan glass-like UI, tetapi bukan sekadar nama lain untuk glassmorphism CSS.

Panduan Apple menyarankan Liquid Glass sebagai lapisan functional bagi controls/navigation, bukan bahan untuk menyelaputi semua content. Gunakan kesan dengan terpilih dan kekalkan kebolehbacaan.

- [Apple Developer: Liquid Glass](https://developer.apple.com/documentation/TechnologyOverviews/liquid-glass)
- [Apple Human Interface Guidelines: Materials](https://developer.apple.com/design/human-interface-guidelines/materials)
- [Apple Developer: Adopting Liquid Glass](https://developer.apple.com/documentation/technologyoverviews/adopting-liquid-glass)

## Membandingkan gaya sebelum memilih

| Soalan | Pilih gaya yang sesuai |
|---|---|
| Perlu panel translucent yang terapung? | Glassmorphism |
| Perlu elemen lembut timbul/tenggelam? | Neumorphism |
| Perlu kawalan menyerupai objek sebenar? | Skeuomorphism |
| Perlu bentuk puffy, playful dan 3D? | Claymorphism |
| Membina app Apple dan mahu bahan sistem sebenar? | Gunakan komponen/material Liquid Glass mengikut HIG |

Jangan pilih berdasarkan trend semata-mata. Pilih berdasarkan fungsi, kandungan, jenama, peranti, prestasi dan aksesibiliti.

## Design rules yang wajib dipatuhi

### Hierarchy dan readability

- Teks utama perlu kekal jelas pada latar paling terang dan paling gelap yang mungkin muncul.
- Surface mesti mempunyai pemisahan yang cukup daripada background.
- Gunakan border, outline atau elevation yang bermakna, bukan shadow dekoratif sahaja.
- Jangan letakkan body text panjang di atas kawasan blur yang berubah-ubah.
- Pastikan selected, disabled, pressed dan focused states mudah dibezakan.

### Accessibility

- Semak contrast selepas opacity dan blur diterapkan.
- Jangan jadikan warna atau bayang satu-satunya petunjuk state.
- Kekalkan focus indicator yang kelihatan.
- Hormati reduced transparency dan reduced motion jika sistem menyediakannya.
- Sediakan fallback tanpa blur bagi peranti/browser yang tidak menyokongnya atau apabila setting accessibility mematikannya.
- Uji screen reader, keyboard navigation, text scaling dan high contrast.

### Performance

- Hadkan kawasan backdrop blur, terutama pada skrin bergerak atau senarai panjang.
- Elakkan blur bersarang pada setiap item.
- Kurangkan animasi layer yang besar.
- Uji pada peranti Android kelas rendah dan GPU/browser yang berbeza.
- Sediakan fallback visual tanpa backdrop filter.
- Ukur frame time, scrolling dan penggunaan memori; jangan meneka prestasi melalui emulator sahaja.

## Integrasi mengikut platform

| Platform | Nota implementation |
|---|---|
| Android Views | Gunakan material/effect yang disokong platform atau library; sediakan fallback dan uji API level sasaran. |
| Jetpack Compose | Bina reusable surface component dengan state, semantics, clipping dan performance limit. |
| Web/GitHub Pages | CSS backdrop-filter dengan fallback, semantic HTML dan focus states. |
| Blogger | Gunakan CSS token dan komponen theme; uji semua pageType serta widget. |
| Godot | Gunakan shader/material hanya apabila perlu; ukur overdraw dan fill-rate. |
| SourceMod | Keterbatasan menu/HUD engine bermaksud gaya fizikal moden lebih sesuai sebagai inspirasi layout, bukan blur sebenar. |

## Checklist design review

- [ ] Style dipilih berdasarkan tujuan produk.
- [ ] Kontras diuji pada semua latar yang mungkin.
- [ ] Kawalan interaktif masih kelihatan sebagai kawalan.
- [ ] Focus, selected, disabled dan pressed state jelas.
- [ ] Blur/shadow tidak mengganggu teks.
- [ ] Motion tidak menghalang tindakan.
- [ ] Fallback tersedia.
- [ ] Prestasi diuji pada peranti sasaran.
- [ ] Komponen dikekalkan konsisten melalui design tokens.
- [ ] Style tidak menjejaskan responsive layout.

## Rujukan tambahan

- [Qt: User Interface Design for Smart Appliances — graphical trends](https://www.qt.io/hubfs/UIUX%20Trends%20%28oven%20demo%29/2021-10-21_Qt_whitepaper_UI_design_for_smart_appliances.pdf)
- [Ping Design: UI Design Styles](https://ping.design/styles/)
- [GoodUI: Materials and UI kits](https://goodui.dev/materials)

Tarikh semakan pautan dan panduan: 3 Disember 2026. Semak semula dokumentasi platform sebelum implementation kerana API visual dan bahan sistem boleh berubah.
