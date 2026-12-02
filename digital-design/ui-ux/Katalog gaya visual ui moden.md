# Katalog Gaya Visual UI Moden

## Tujuan

Dokumen ini ialah katalog gaya visual untuk aplikasi, dashboard, laman web, game UI dan produk digital. Ia melengkapkan [Panduan Gaya UI Morphism](Panduan%20gaya%20ui%20morphism.md), yang memberi fokus khusus kepada Glassmorphism, Neumorphism, Skeuomorphism, Claymorphism dan Liquid Glass.

Penting untuk membezakan empat perkara:

1. **Gaya visual** menentukan identiti rupa keseluruhan produk.
2. **Layout pattern** menentukan cara kandungan disusun, contohnya bento grid atau split screen.
3. **Material/effect** menentukan rupa permukaan, cahaya, bayang, blur dan tekstur.
4. **Motion/interaction** menentukan bagaimana UI bergerak dan bertindak balas apabila pengguna menyentuh, scroll atau berpindah skrin.

Satu UI premium biasanya menggabungkan beberapa lapisan secara konsisten, bukan menggunakan semua trend sekali gus.

## 1. Katalog gaya visual

| Gaya | Ciri rupa | Sesuai untuk | Perkara yang perlu dijaga |
|---|---|---|---|
| Minimal / Minimalist | Elemen sedikit, ruang kosong, hierarchy bersih | Utility, productivity, media, settings | Jangan buang label atau petunjuk penting |
| Flat Design | Permukaan rata, warna solid, ilustrasi ringkas | App ringan, dashboard dan web | State interaktif mesti jelas |
| Material Design / Material 3 | Surface bertingkat, shape, typography, warna dinamik dan motion | Android dan cross-platform | Gunakan token dan komponen konsisten |
| Material 3 Expressive | Shape, warna, typography dan motion lebih ekspresif | Consumer app, media dan produk moden | Jangan sampai ekspresi mengganggu tugas |
| iOS-inspired / Native Platform | Hierarchy, blur/material dan gesture yang mengikuti platform Apple | App ekosistem Apple | Jangan tiru rupa sahaja; hormati behavior platform |
| Glassmorphism | Kaca translucent, blur, highlight dan border halus | Overlay, player, floating panel | Kontras dan kos backdrop blur |
| Liquid Glass | Material sistem yang bergerak dan bertindak balas terhadap konteks | UI Apple yang menyokongnya | Gunakan implementasi native yang betul |
| Neumorphism / Soft UI | Bayang cerah/gelap, permukaan timbul atau ditekan | Widget kecil, panel dekoratif | Kontras dan affordance sering lemah |
| Skeuomorphism | Rupa objek/material fizikal | Audio mixer, simulator, alat kawalan | Elakkan tekstur berlebihan |
| Claymorphism | Bentuk gebu, bulat, berlapis dan 3D | Onboarding, pendidikan, app playful | Ketumpatan maklumat |
| Neobrutalism | Border tebal, warna kontras, typography kuat, bayang keras | Portfolio, creator tools, eksperimen | Jangan ganggu readability |
| Bento UI / Bento Grid | Kad pelbagai saiz dalam grid teratur | Dashboard, product landing, portfolio | Grid mesti ada hierarchy, bukan sekadar kotak |
| Editorial / Swiss | Grid ketat, typography dominan, alignment kemas | News, reading, portfolio | Konsistensi baseline dan spacing |
| Neo-minimal / Premium Minimal | Warna terkawal, typography teliti, micro-detail dan ruang | Finance, productivity, premium utility | Jangan samakan minimal dengan kosong |
| Dark UI / OLED Dark | Permukaan gelap, contrast layer dan aksen terpilih | Media, developer tools, night use | Jangan gunakan hitam mutlak untuk semua lapisan |
| Aurora / Mesh Gradient | Gradient berbilang warna yang lembut dan organik | Hero, background, onboarding | Pastikan teks kekal jelas; kurangkan animasi latar |
| Gradient / Duotone | Peralihan warna atau dua warna utama | Cards, artwork dan brand surfaces | Pastikan warna tidak menjejaskan contrast |
| Holographic / Iridescent | Pantulan warna berubah mengikut sudut/cahaya | Premium badges, cover art, accent | Gunakan sebagai aksen, bukan semua panel |
| Chrome / Metallic | Refleksi logam, specular highlight dan bevel | Audio, gaming, logo atau special status | Kesan logam boleh nampak berat dan cepat lapuk |
| Y2K / Futuristic Retro | Metallic, gradient, bubble, typography futuristik | Music, creator, fashion dan game | Pastikan masih mudah digunakan |
| Retro / Pixel UI | Palet terhad, pixel grid, bitmap font | Indie game dan nostalgia | Scaling dan legibility |
| Terminal / FUI | Monospace, data stream, grid, status indicator | Developer tools, monitoring, sci-fi game | Jangan buat app biasa nampak seperti terminal palsu |
| Organic / Nature-inspired | Bentuk lembut, warna bumi, tekstur organik | Wellness, environment, lifestyle | Kontras dan konsistensi bentuk |

### Cara memilih

- Utility app: minimal, native platform atau Material 3.
- Media/player: dark UI dengan artwork, gradient atau glass overlay yang terhad.
- Dashboard: bento grid atau editorial dengan komponen Material.
- Finance: minimal, high-trust, hierarchy kuat dan motion terkawal.
- Game: art direction khusus, 3D depth, particle dan feedback lebih bebas.
- Developer tool: dense layout, terminal/FUI sebagai bahasa visual jika benar-benar membantu membaca data.
- Portfolio/landing page: editorial, bento, brutalism atau immersive visual boleh digunakan dengan lebih ekspresif.

## 2. Layout pattern yang sering disalah anggap sebagai gaya visual

| Pattern | Maksud | Bila sesuai |
|---|---|---|
| Bento Grid | Kad modular dengan ukuran berbeza | Dashboard dan overview |
| Split Screen | Dua kawasan utama bersebelahan | Login, editor dan master-detail |
| Card Stack | Kad bertindih atau boleh diswipe | Media, onboarding, task queue |
| Masonry | Kandungan disusun mengikut ketinggian | Galeri dan feed visual |
| Full-screen Canvas | Satu kandungan utama memenuhi skrin | Map, drawing, media dan game |
| Floating Action Layer | Kawalan terapung di atas kandungan | Tool utama yang perlu cepat dicapai |
| Bottom Navigation | Destinasi utama di bahagian bawah | App dengan beberapa tab utama |
| Rail / Sidebar | Navigation sisi | Tablet, desktop dan dashboard |

Pattern boleh digabungkan dengan mana-mana gaya visual. Contohnya, bento grid boleh menggunakan Material 3, glassmorphism atau brutalism.

## 3. Katalog material dan visual effects

| Effect | Apa yang dibuat | Kegunaan |
|---|---|---|
| Soft Shadow / Elevation | Bayang lembut untuk depth | Kad, menu dan modal |
| Inner Shadow | Bayang di bahagian dalam | Input, pressed surface dan inset |
| Glow / Neon | Cahaya di tepi atau belakang elemen | Status aktif, game dan accent |
| Gradient Border | Border dengan warna berubah | Kad featured dan premium badge |
| Animated Gradient | Gradient bergerak perlahan | Hero surface atau loading scene |
| Noise / Grain | Tekstur halus untuk kurangkan rasa terlalu licin | Background dan poster |
| Glass Blur | Blur pada kandungan di belakang panel | Overlay dan floating controls |
| Light Sweep | Highlight bergerak melintasi permukaan | Logo, badge atau success highlight |
| Shimmer | Jalur cahaya bergerak di placeholder | Skeleton loading |
| Mask Reveal | Kandungan muncul melalui bentuk atau clipping | Hero image dan screen transition |
| Particle | Titik/objek kecil bergerak | Success, game, celebratory event |
| Depth / Layering | Beberapa layer dengan kedudukan dan elevation | Parallax, modal dan hero section |
| Parallax | Layer bergerak pada kadar berbeza | Background atau artwork |
| 3D Tilt | Kad condong mengikut pointer/gyroscope | Product card atau media artwork |
| Liquid / Morph Shape | Bentuk berubah secara berterusan | Brand accent dan playful controls |
| Kinetic Typography | Huruf bergerak atau berubah sebagai sebahagian mesej | Hero, onboarding dan campaign |
| Chromatic / RGB Split | Pisahan warna di tepi objek | Glitch/futuristic accent |
| Scanline / CRT | Garisan imbasan dan noise skrin | Retro game/FUI |
| Blur-to-sharp | Kandungan bermula kabur kemudian jelas | Image reveal dan transition |
| Scroll-linked Motion | Animasi bergantung kepada kedudukan scroll | Header collapse dan storytelling |

Effect ialah alat, bukan matlamat. Gunakan hanya apabila ia menyokong hierarchy, feedback atau identiti produk.

## 4. Formula gabungan gaya

Contoh komposisi yang boleh dijadikan inspirasi:

### Premium productivity
- Foundation: Minimal / Material 3.
- Surface: neutral, elevation halus.
- Accent: satu warna brand.
- Motion: fade-through dan spring kecil.
- Feedback: state jelas, haptic jika platform menyokong.

### Premium media player
- Foundation: dark UI.
- Background: artwork blur atau gradient yang diambil daripada artwork.
- Controls: native-looking controls dengan pressed state.
- Motion: artwork transition, waveform/equalizer dan mini-player expansion.
- Loading: skeleton artwork dan status playback yang tepat.

### Futuristic developer dashboard
- Foundation: dark / terminal-inspired.
- Layout: bento atau dense grid.
- Accent: gradient atau neon hanya pada status aktif.
- Motion: live data pulse, chart update dan subtle reveal.
- Feedback: toast, progress queue dan status log.

### Playful consumer app
- Foundation: Material expressive atau clay-inspired.
- Shape: rounded card dan avatar.
- Motion: spring, icon morph dan celebratory confirmation.
- Loading: custom logo animation yang pendek.
- Aksesibiliti: reduced motion dan static fallback.

## 5. Design token untuk kawal konsistensi

Simpan keputusan visual dalam token, bukan salin nilai raw secara rawak pada setiap komponen.

Contoh kumpulan token:

- Color: primary, secondary, accent, background, surface, elevated surface, outline, success, warning, danger.
- Typography: display, headline, title, body, label, monospace.
- Spacing: 2, 4, 8, 12, 16, 24, 32, 48 dan nilai khusus yang didokumenkan.
- Shape: small, medium, large, extra-large, pill.
- Elevation: level 0 hingga tahap yang diperlukan.
- Border: hairline, standard, focus, strong.
- Motion: fast, standard, emphasized, spring, easing.
- Blur: subtle, medium, strong; gunakan hanya apabila diperlukan.
- Opacity: disabled, overlay, glass surface dan scrim.

Angka sebenar mesti disesuaikan dengan density, platform dan design system projek.

## 6. Checklist sebelum meluluskan gaya

- [ ] Gaya visual menyokong jenis produk dan pengguna.
- [ ] Layout pattern tidak mengelirukan navigation.
- [ ] Teks kekal terbaca dalam light/dark mode.
- [ ] Focus, hover, pressed, selected dan disabled state jelas.
- [ ] Effect tidak mengganggu prestasi scroll.
- [ ] Motion mempunyai tujuan dan reduced-motion alternative.
- [ ] Responsive layout diuji untuk telefon, tablet dan desktop yang disokong.
- [ ] Komponen menggunakan design token.
- [ ] Aset mempunyai saiz/resolusi yang sesuai.
- [ ] Gaya tidak meniru identiti jenama lain secara mengelirukan.

## Rujukan

- [Material Design 3](https://m3.material.io/)
- [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/)
- [Figma Resource Library](https://www.figma.com/resource-library/)
- [Awwwards](https://www.awwwards.com/) — inspirasi laman web; bukan standard usability.
- [Mobbin](https://mobbin.com/) — contoh corak UI aplikasi; semak lesen dan akses.
- [Godly](https://godly.website/) — inspirasi laman web dan interaksi; bukan bukti bahawa semua effect sesuai untuk produk sebenar.

Tarikh semakan: 3 Disember 2026. Contoh dan trend boleh berubah; semak sumber platform sebelum implementation.