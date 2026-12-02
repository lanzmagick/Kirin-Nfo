# Panduan Progress, Loading dan Logo Animasi

## Tujuan

Dokumen ini menjadi katalog komponen untuk memaparkan keadaan menunggu, memuat turun, memproses, menyegerak, mengimport, mengeksport dan melancarkan aplikasi. Ia juga merangkumi logo loader yang direka sendiri oleh developer.

Prinsip penting: **loading premium bukan sekadar spinner yang cantik.** Ia mesti memberitahu pengguna apa yang sedang berlaku, menunjukkan progress sebenar apabila diketahui, dan tidak melambatkan pengguna dengan animasi yang tidak perlu.

## 1. Dua kategori asas progress

| Kategori | Maksud | Contoh |
|---|---|---|
| Determinate | Progress boleh diukur secara tepat | Download 42%, upload 3/10 fail, export 8/12 langkah |
| Indeterminate | Sistem tahu kerja sedang berlangsung tetapi tidak tahu berapa banyak sudah siap | Login request, refresh data, handshake server |

Jangan paparkan nombor peratus yang direka. Jika backend tidak memberikan bytes, item count atau checkpoint yang boleh dipercayai, gunakan indicator indeterminate dan status teks yang tepat.

## 2. Katalog bentuk progress indicator

| Bentuk | Variasi | Kegunaan |
|---|---|---|
| Linear Progress Bar | Flat, rounded, thin, thick | Download, upload, task panjang |
| Top Loading Bar | Bar nipis di tepi atas | Page navigation atau network route |
| Circular Spinner | Ring berputar | Operasi ringkas tanpa peratus |
| Circular Determinate | Ring mengisi ikut peratus | Download satu fail, install atau sync |
| Progress Ring | Circle dengan angka/label di tengah | Storage, battery, completion |
| Segmented Progress | Bahagian demi bahagian | Step/task list, multi-file |
| Stepper Progress | Step 1, 2, 3, 4 | Setup, onboarding dan wizard |
| Buffered Progress | Progress semasa + kawasan buffer | Media/video streaming |
| Striped/Animated Bar | Jalur bergerak di atas bar | Status aktif jika nilai sebenar tidak tersedia |
| Gradient Progress | Isi bar menggunakan gradient | Premium accent, selagi progress mudah dibaca |
| Wave Progress | Paras atau gelombang bergerak | Download illustration, game atau playful UI |
| Radial/Arc Progress | Lengkung atau arc separa | Timer, dashboard dan statistik |
| Dots Progress | 3 atau lebih titik berpulse | Operasi ringkas, chat typing |
| Pulse Indicator | Titik/ikon bernafas | Live status, connecting |
| Orbit Loader | Objek mengorbit pusat | Brand loader, game/creative app |
| Equalizer / Waveform | Bar audio bergerak | Audio analysis, playback preparation |
| Skeleton | Placeholder mengikut bentuk layout | Content/API loading |
| Shimmer Skeleton | Highlight melintasi skeleton | Content sedang dimuatkan |
| Brand Animation | Logo/mascot bergerak | Launch, loading state khas dan empty state |
| Inline Loader | Spinner kecil di sebelah action | Refresh satu bahagian, submit button |
| Queue Progress | Setiap item ada state/progress | Download manager, uploader, task manager |

## 3. Katalog loading placeholder

### Skeleton loading
Gunakan bentuk yang menyerupai layout sebenar: avatar bulat, title line, subtitle line, thumbnail dan card body. Ini mengurangkan layout shift apabila content tiba.

### Shimmer
Cahaya bergerak merentasi skeleton. Ia sesuai jika loading mengambil masa yang boleh dirasai, tetapi:
- jangan shimmer seluruh skrin tanpa tujuan;
- hadkan bilangan layer;
- hormati reduced motion;
- tukar kepada content sebenar sebaik sahaja tersedia.

### Dots / Typing
Gunakan untuk operasi seperti typing indicator atau tindakan pendek. Jangan jadikan tiga titik sebagai pengganti status muat turun panjang.

### Pulse / Breathing
Sesuai untuk live/connecting state atau logo kecil. Pastikan ia tidak kelihatan seperti status success/failure.

### Content-first
Paparkan sebahagian content, cached data atau placeholder yang tepat secepat mungkin. Jangan tahan seluruh UI hanya kerana satu komponen lambat.

## 4. Logo loading yang direka sendiri

Jenis animasi logo yang boleh dicipta:

| Teknik | Gerakan | Sesuai |
|---|---|---|
| Stroke Draw | Garisan logo dilukis satu demi satu | Logo line-art |
| Mask Reveal | Logo muncul melalui clipping/mask | Logo wordmark atau monogram |
| Scale + Fade | Logo membesar sedikit sambil muncul | Splash/intro pendek |
| Shape Morph | Bentuk asas berubah menjadi logo | Brand mark geometric |
| Rotate / Orbit | Bahagian logo berputar mengelilingi pusat | Tech, music dan game |
| Light Sweep | Highlight melintas di atas logo | Premium/metal/glass surface |
| Particle Assemble | Partikel berkumpul membentuk logo | Game atau intro khas |
| Liquid Morph | Bentuk cair bergabung menjadi simbol | Playful atau futuristic |
| Path Trace | Stroke mengikut bentuk logo | Minimal brand |
| Pulse / Glow | Logo bernafas atau bersinar | Loading state kecil |
| Equalizer Mark | Bar audio membentuk identiti logo | Audio/music player |
| 3D Turn | Logo berputar dengan perspektif | Brand khusus, hanya jika ringan |
| Logo-to-UI | Logo membesar/bertukar menjadi elemen UI pertama | Transition masuk app |

### Peraturan logo loader

1. Logo mesti kekal boleh dikenal pasti semasa dan selepas animasi.
2. Jangan memaksa pengguna menonton intro penuh jika aplikasi sudah siap.
3. Gunakan logo loader hanya semasa kerja sebenar atau waktu cold start yang memang memerlukan masa.
4. Elakkan logo loader berulang ketika pengguna hanya berpindah tab.
5. Sediakan static logo atau fade ringkas untuk reduced-motion.
6. Pastikan animation loop bersambung dengan baik jika operasi mengambil masa lebih lama.
7. Hentikan animasi apabila view tidak lagi visible.
8. Jangan letakkan logo loading palsu untuk menyembunyikan request yang gagal.

## 5. Progress untuk jenis operasi berbeza

| Operasi | UI yang disyorkan | Status tambahan |
|---|---|---|
| Page/API refresh | Inline spinner atau top loading bar | Refreshing / Updated / Failed |
| Initial feed load | Skeleton content | Loading feed / Retry |
| Image loading | Thumbnail placeholder + fade-in | Loading image / Image unavailable |
| File download | Linear progress atau row progress | Saiz diterima, kelajuan, ETA jika tepat, Pause/Cancel |
| Multi-file download | Setiap row + queue summary | Waiting, Downloading, Paused, Complete, Failed |
| Upload | Bar + bytes/percentage | Uploading, Retrying, Cancel |
| Import/Export | Stepper atau progress bar | Reading, Validating, Writing, Complete |
| Database migration | Stepper/log progress | Current phase dan error yang boleh difahami |
| Media buffering | Buffered bar atau spinner dalam player | Buffering / Playing |
| Authentication | Inline button loader | Signing in / Error |
| App launch | Native splash + first frame cepat | Jangan tahan lebih lama daripada perlu |
| Sync | Inline progress atau status icon | Last synced / Syncing / Conflict |

## 6. Progress sebenar dan pengiraan

### Formula asas

- Peratus = completed / total × 100.
- Download progress = bytes received / total bytes × 100.
- Multi-step progress = checkpoint yang selesai / jumlah checkpoint × 100, hanya jika setiap step hampir setara atau weighting didokumenkan.
- ETA = remaining bytes / speed semasa; paparkan hanya apabila data cukup stabil.

### Syarat kualiti
- Jangan turun naikkan determinate progress secara rawak.
- Jika nilai total tidak diketahui, kekalkan indeterminate.
- Jika server menghantar total selepas request bermula, tukar indicator daripada indeterminate ke determinate.
- Paparkan status retry/pause/error secara berasingan daripada progress.
- Jika total berubah, jelaskan perubahan atau gunakan status yang tidak memberi gambaran progress mundur secara mengelirukan.
- Jangan tunjuk 100% sebelum proses benar-benar selesai dan hasil disimpan/disahkan.

## 7. Interaksi pada progress component

- Pause: hentikan kerja apabila operasi menyokong resume.
- Resume: sambung dengan checkpoint yang sah.
- Cancel: hentikan operasi; beritahu jika data separa akan dibuang.
- Retry: ulang bahagian yang gagal jika selamat.
- Details: tunjuk kelajuan, item semasa, jumlah dan log ringkas.
- Background: benarkan pengguna meninggalkan skrin jika proses boleh berjalan di background.
- Notification: gunakan untuk operasi panjang yang masih perlu dimaklumkan.

Jangan paparkan Pause/Cancel jika backend tidak menyokong tindakan tersebut.

## 8. Contoh CSS custom progress bar

~~~css
.progress-track {
  position: relative;
  height: 6px;
  overflow: hidden;
  border-radius: 999px;
  background: color-mix(in srgb, currentColor 14%, transparent);
}

.progress-value {
  width: var(--progress);
  height: 100%;
  border-radius: inherit;
  transform-origin: left center;
  background: linear-gradient(90deg, var(--accent), var(--accent-strong));
  transition: width 180ms ease-out;
}

.progress-indeterminate::after {
  content: "";
  display: block;
  width: 35%;
  height: 100%;
  border-radius: inherit;
  background: currentColor;
  animation: progress-travel 1.2s ease-in-out infinite;
}

@keyframes progress-travel {
  from { transform: translateX(-120%); }
  to { transform: translateX(320%); }
}

@media (prefers-reduced-motion: reduce) {
  .progress-value { transition: none; }
  .progress-indeterminate::after { animation: none; }
}
~~~

Ini contoh web asas sahaja. Untuk nilai determinate, update --progress daripada state sebenar. Jangan guna CSS animation untuk berpura-pura menunjukkan peratus.

## 9. Platform dan teknologi

| Platform/Tool | Pilihan |
|---|---|
| Android 12+ | SplashScreen API dan AnimatedVectorDrawable untuk ikon animasi yang sesuai |
| Jetpack Compose | LinearProgressIndicator, CircularProgressIndicator, custom Canvas jika ada keperluan |
| Android Views | ProgressBar atau custom Drawable/View |
| iOS | ProgressView dan native loading behavior |
| Web | CSS, SVG, ARIA live status, Web Animations API |
| Lottie | Playback vector animation yang dieksport daripada After Effects |
| Rive | Logo/loader interaktif berasaskan state machine dan input |
| Godot | AnimatedTexture, AnimationPlayer, shader atau custom Control |
| Unity/Unreal | UI animation timeline dan state-driven animation |

### Lottie vs Rive

- **Lottie:** sesuai untuk memainkan animasi vector yang telah disediakan. Pilih untuk logo reveal, success animation, empty-state dan illustration loop.
- **Rive:** sesuai apabila motion perlu bertindak balas terhadap input atau state aplikasi, contohnya loader yang berubah apabila download pause/resume atau button yang bertukar state.
- **AnimatedVectorDrawable:** sesuai untuk icon/vector motion native Android dan integrasi splash.
- **CSS/SVG:** sesuai untuk effect web ringkas yang tidak memerlukan runtime grafik tambahan.

Semak saiz asset, runtime support, license, memory, frame time dan behavior reduced-motion sebelum memilih library.

## 10. Splash screen dan launch behavior

- Android 12+ menggunakan SplashScreen API untuk standard launch flow. Animated icon boleh digunakan tetapi perlu boleh dilepasi apabila app siap.
- Android Developers mengesyorkan animasi ikon splash tidak melebihi kira-kira 1,000 ms pada telefon; jangan paksa tempoh penuh jika first frame telah sedia.
- iOS launch screen bertujuan memberi gambaran app boleh dibuka segera dan perlu menyerupai first screen; jangan jadikan launch screen sebagai iklan atau intro panjang.
- Jangan tambah spinner kedua jika sistem splash telah menunggu sehingga interface stabil.
- Paparkan content secepat mungkin dan teruskan kerja bukan kritikal di background.

## 11. Aksesibiliti dan performance

- Hormati reduced-motion.
- Berikan status teks untuk screen reader, contohnya “Memuat turun 3 daripada 8 fail”.
- Jangan sampaikan status hanya melalui warna, bentuk atau animasi.
- Gunakan label progress semantics pada komponen native/custom.
- Elakkan flashing dan loop besar yang tidak boleh dihentikan.
- Gunakan placeholder yang tidak menyebabkan layout shift.
- Hentikan animasi apabila item di luar viewport.
- Periksa penggunaan CPU/GPU dan battery.
- Uji pada peranti sebenar, bukan hanya emulator/desktop browser.

## 12. Checklist review

- [ ] Jenis progress determinate/indeterminate dipilih dengan betul.
- [ ] Nilai progress datang daripada operasi sebenar.
- [ ] Status loading menerangkan kerja yang sedang berlaku.
- [ ] Progress 100% hanya apabila kerja benar-benar selesai.
- [ ] Pause/Resume/Cancel hanya dipaparkan jika disokong.
- [ ] Skeleton sepadan dengan layout akhir.
- [ ] Loader tidak menghalang tindakan lain.
- [ ] Logo loader boleh dilepasi dan tidak berulang tanpa sebab.
- [ ] Reduced-motion/static fallback disediakan.
- [ ] Screen reader menerima status yang sesuai.
- [ ] Animasi berhenti apabila tidak visible.
- [ ] Prestasi diuji pada peranti sasaran.

## Rujukan rasmi dan teknologi

- [Android Developers: Splash Screens](https://developer.android.com/develop/ui/views/launch/splash-screen)
- [Android Developers: Create a Progress Indicator](https://developer.android.com/develop/ui/compose/quick-guides/content/create-progress-indicator)
- [Android Developers: Progress Indicators](https://developer.android.com/develop/ui/compose/components/progress)
- [Apple HIG: Loading](https://developer.apple.com/design/human-interface-guidelines/loading)
- [Apple HIG: Progress Indicators](https://developer.apple.com/design/human-interface-guidelines/progress-indicators)
- [Apple HIG: Launching](https://developer.apple.com/design/human-interface-guidelines/launching)
- [Lottie Documentation](https://lottie.airbnb.tech/)
- [Rive Features](https://rive.app/features)
- [Rive State Machines](https://github.com/rive-app/help-center/blob/master/editor/state-machine.md)
- [Material Design: Progress and Activity](https://m1.material.io/components/progress-activity.html)

Tarikh semakan: 3 Disember 2026. API dan kemampuan runtime boleh berubah mengikut versi library/platform.