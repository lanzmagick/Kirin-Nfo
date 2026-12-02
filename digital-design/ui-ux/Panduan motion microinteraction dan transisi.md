# Panduan Motion, Microinteraction dan Transisi UI

## Tujuan

Dokumen ini mengumpulkan teknik gerakan yang menjadikan aplikasi terasa responsif, kemas dan digilap. Ia sesuai untuk developer yang membina interaksi sendiri melalui Kotlin/Compose, Android Views, CSS/JavaScript, SVG, Canvas, Rive, Lottie atau game engine.

**Motion design bukan bermaksud setiap elemen wajib bergerak.** Animasi terbaik menerangkan apa yang berubah, dari mana ia datang, ke mana ia pergi dan bagaimana pengguna boleh mengawal tindakan tersebut.

## 1. Lapisan motion dalam aplikasi

| Lapisan | Contoh | Tujuan |
|---|---|---|
| Feedback motion | Button press, ripple, toggle | Sahkan input pengguna diterima |
| State transition | Loading menjadi success, icon berubah | Terangkan perubahan state |
| Navigation transition | Screen slide, fade-through | Tunjukkan hubungan antara skrin |
| Shared-element motion | Poster kecil menjadi poster besar | Kekalkan kesinambungan objek |
| Scroll-linked motion | Header collapse, parallax | Menjelaskan hubungan scroll dengan kandungan |
| Ambient motion | Gradient drift, subtle background | Membina mood tanpa menarik fokus berlebihan |
| Celebration motion | Confetti, burst, success check | Menandakan pencapaian yang penting |

## 2. Transisi antara skrin, halaman dan slide

### Jenis transisi

| Nama | Gerakan | Sesuai untuk |
|---|---|---|
| Slide Horizontal | Skrin masuk dari kiri/kanan | Navigasi hierarki atau tab yang mempunyai arah |
| Slide Vertical | Skrin masuk dari atas/bawah | Sheet, detail modal atau aliran bertingkat |
| Fade | Kandungan hilang dan muncul | Perubahan kecil atau route tanpa hubungan spatial |
| Fade Through | Skrin lama fade out, skrin baharu fade in | Destinasi utama yang berbeza |
| Scale In / Out | Kandungan membesar/mengecil | Dialog, popup dan focus transition |
| Shared Axis | Elemen bergerak sepanjang paksi bersama | Proses berturutan atau navigasi parent-child |
| Shared Element | Objek yang sama bergerak/berubah antara skrin | Thumbnail ke detail, avatar ke profile |
| Container Transform | Kad berkembang menjadi halaman/modal | Senarai ke detail |
| Reveal / Mask | Skrin baharu dibuka melalui clipping atau mask | Onboarding dan hero content |
| Parallax Transition | Background dan foreground bergerak berlainan kadar | Galeri, cerita visual dan game |
| Crossfade + Move | Fade digabungkan dengan sedikit translasi | Perubahan content dalam panel yang sama |

### Prinsip pilih arah

- Parent ke child boleh bergerak ke hadapan mengikut arah yang konsisten.
- Back navigation perlu terasa kembali ke konteks asal.
- Bottom sheet patut muncul dari kawasan ia dibuka.
- Dialog tidak patut kelihatan seperti navigasi seluruh halaman.
- Tab utama yang tiada hubungan hierarki lazimnya lebih sesuai menggunakan fade/fade-through daripada slide dramatik.
- Jangan paksa setiap page menggunakan arah berbeza sehingga pengguna hilang orientasi.
- Kekalkan native predictive back apabila platform menyediakannya.

### Contoh aliran slide

1. Pengguna menekan card.
2. Card memberi pressed feedback.
3. Detail screen muncul dengan transisi yang menghubungkan card dan kandungan.
4. Back gesture mengembalikan pengguna ke posisi senarai yang sama.
5. Scroll position dan state terdahulu dikekalkan.

Transisi ini jauh lebih bermakna daripada sekadar menggerakkan semua komponen dari bawah.

## 3. Microinteraction untuk kawalan

### Button
- Press compression: scale sedikit mengecil ketika ditekan.
- Ripple: gelombang dari titik sentuhan.
- Magnetic hover: butang desktop bergerak sedikit ke arah pointer; matikan pada touch.
- Loading button: label kekal atau berubah kepada status, ikon/spinner kecil muncul.
- Success morph: ikon loading berubah menjadi check apabila operasi benar-benar berjaya.
- Disabled feedback: perubahan visual yang jelas tanpa animasi yang mengelirukan.

### Toggle, checkbox dan radio
- Thumb bergerak dengan easing lembut.
- Track berubah warna mengikut state.
- Checkmark dilukis masuk.
- Radio selection menunjukkan titik atau ring.
- Perubahan state perlu berlaku segera; animasi tidak boleh menangguhkan input.

### Icon
- Morph: search menjadi close, play menjadi pause, menu menjadi close.
- Rotate: chevron berpusing apabila accordion dibuka.
- Draw-on: stroke icon dilukis ketika muncul.
- Bounce kecil: digunakan untuk feedback penting sahaja.
- Badge count: nombor bertukar dengan short slide/crossfade.

### Input dan form
- Label floating.
- Focus ring atau underline transition.
- Error shake yang sangat kecil, diikuti mesej ralat teks.
- Success check atau validation indicator.
- Password visibility icon transition.
- Autocomplete suggestion masuk secara fade/slide.

### Navigation
- Active indicator bergerak di antara tab.
- Icon selected boleh morph atau mengubah fill.
- Bottom bar boleh mengecil atau auto-hide ketika scroll jika tidak memutuskan akses kepada navigation.
- Drawer dan navigation rail perlu mengekalkan focus dan gesture yang betul.

## 4. Scroll dan gesture effects

| Effect | Cara | Risiko |
|---|---|---|
| Parallax | Background bergerak lebih perlahan daripada foreground | Motion sickness dan jank |
| Scroll Reveal | Kad muncul ketika memasuki viewport | Jangan sembunyikan content penting sebelum ia masuk |
| Staggered List | Item muncul satu demi satu | Senarai panjang jadi lambat |
| Collapsing Header | Toolbar mengecil ketika scroll | Pastikan title/navigation masih mudah dicapai |
| Sticky Element | Header/tab kekal di tempat | Jangan mengambil terlalu banyak ruang |
| Scroll Progress | Bar/ring menunjukkan kedudukan bacaan | Jangan kelirukan dengan download progress |
| Pull-to-Refresh | Tarikan menggerakkan indicator dan memulakan refresh | Sediakan status dan elakkan refresh berganda |
| Swipe-to-Dismiss | Item bergerak keluar dan menunjukkan tindakan | Sediakan undo untuk tindakan berisiko |
| Swipe Carousel | Kad bergerak dengan snap | Sokong butang/gesture alternatif |
| Drag and Drop | Item mengikuti jari/pointer | Berikan preview, target dan cancel state |
| 3D Tilt | Kad condong sedikit mengikut input | Hadkan amplitude dan disable pada reduced motion |

## 5. Modal, sheet, popup dan menu

- Bottom sheet: naik dari bawah dengan dimming scrim.
- Side sheet: masuk dari tepi yang konsisten.
- Dialog: scale/fade pendek.
- Context menu: muncul berhampiran elemen yang dipilih.
- Card stack: kad bergerak mengikut drag dan snap-back.
- Tooltip: fade/scale kecil selepas delay yang munasabah.
- Snackbar/toast: masuk dari edge yang konsisten, boleh dibaca dan tidak menutup control penting.
- Dropdown: height/opacity reveal dengan anchor yang jelas.

Jangan gunakan bounce besar pada dialog kritikal atau tindakan destruktif. Utamakan kebolehramalan.

## 6. Motion timing dan easing

Nilai di bawah ialah titik mula untuk diuji, bukan hukum universal:

| Kegunaan | Anggaran tempoh | Perasaan |
|---|---:|---|
| Press feedback | 80–140 ms | Segera |
| Icon/state change | 120–200 ms | Responsif |
| Tooltip/snackbar masuk | 150–240 ms | Ringkas |
| Small popup | 160–240 ms | Lembut |
| Screen transition | 220–360 ms | Jelas tanpa melambatkan |
| Shared-element | 250–450 ms | Ada kesinambungan |
| Ambient/hero motion | Mengikut konteks | Perlahan dan tidak mendesak |

### Easing

- Ease out: untuk elemen yang masuk dan berhenti.
- Ease in: untuk elemen yang keluar.
- Ease in-out: untuk transformasi seimbang.
- Spring: untuk interaksi yang mengikuti gesture atau objek fizikal.
- Linear: untuk loading loop yang perlu kelajuan konsisten, bukan kebanyakan page transitions.

Elakkan menggunakan satu easing yang sama untuk semua interaksi. Pilih berdasarkan jarak, saiz, jisim visual dan input.

## 7. Haptic, audio dan visual feedback

- Haptic ringan boleh mengesahkan toggle, selection, snap atau action selesai.
- Haptic kuat sesuai untuk event yang benar-benar penting, bukan setiap tap.
- Bunyi UI perlu optional dan tidak mengganggu.
- Visual feedback mesti kekal walaupun haptic/audio dimatikan.
- Jangan mainkan bunyi atau getaran berulang untuk ambient animation.

## 8. Cara membina kesan custom

| Teknologi | Sesuai untuk | Catatan |
|---|---|---|
| CSS transition/keyframes | Hover, button, gradient, shimmer, reveal | Utamakan transform dan opacity |
| Web Animations API | Gerakan web yang dikawal melalui JavaScript | Sesuai untuk timeline dan cancel |
| SVG animation | Logo, icon, path drawing | Vector dan ringan jika sederhana |
| Canvas 2D | Particles, waveform, custom charts | Perlu kawal redraw dan pixel ratio |
| WebGL / shaders | 3D, liquid, distortion, advanced visual | Kos GPU, fallback dan testing |
| Jetpack Compose animation | State, transition, animated visibility dan gestures | Ikat motion pada state sebenar |
| Android AnimatedVectorDrawable | Icon/vector motion di Android | Baik untuk logo/icon ringkas |
| Rive | Interactive vector graphics dan state machine | Sesuai bila animasi bertindak balas kepada state/app inputs |
| Lottie | Animasi vector eksport daripada After Effects | Sesuai untuk animation playback; periksa asset complexity |
| Game engine shader/animation | Parallax, particles, shader dan 3D motion | Ukur frame time dan overdraw |

### Contoh CSS ringkas

~~~css
.button {
  transform: translateY(0) scale(1);
  transition: transform 140ms ease-out, opacity 140ms ease-out;
}

.button:active {
  transform: translateY(1px) scale(0.98);
}

@media (prefers-reduced-motion: reduce) {
  .button {
    transition: none;
  }
}
~~~

Jangan animate width, height, top atau left jika transform boleh mencapai hasil sama dengan lebih lancar. Elakkan transition: all kerana ia boleh menggerakkan property yang tidak dijangka.

## 9. Reduced motion dan aksesibiliti

- Hormati prefers-reduced-motion pada web dan tetapan sistem pada native app.
- Sediakan versi tanpa parallax, scale besar, continuous loop dan scroll-linked motion.
- Jangan sembunyikan kandungan penting sehingga animasi selesai.
- Jangan gunakan motion sebagai satu-satunya petunjuk status.
- Pastikan pengguna boleh pause/stop motion berterusan yang tidak penting.
- Elakkan flashing atau perubahan pantas yang boleh mencetuskan ketidakselesaan.
- Kekalkan keyboard focus dan screen-reader semantics selepas transition.
- Uji dengan font scaling dan screen reader.

## 10. Performance dan engineering

- Animate opacity dan transform dahulu; ukur sebelum menggunakan filter berat.
- Elakkan terlalu banyak layer blur, shadow besar atau particle serentak.
- Reuse animation/controller; hentikan loop bila view tidak kelihatan.
- Batalkan animation lama apabila state berubah atau pengguna navigasi keluar.
- Jangan biar animation menyekat input.
- Gunakan state machine untuk aliran berbilang keadaan yang rumit.
- Elakkan timer palsu untuk meniru progress sebenar.
- Uji pada peranti kelas rendah, refresh rate rendah dan mod battery saver.
- Sediakan screenshot/recording untuk review visual tetapi jangan anggap video menggantikan ujian accessibility.

## 11. Motion specification untuk handoff

Setiap komponen/transition yang penting patut ada catatan:

| Medan | Contoh kandungan |
|---|---|
| Trigger | User tap / scroll / success event |
| From state | Card collapsed |
| To state | Detail expanded |
| Duration | 280 ms |
| Easing | Ease out / spring |
| Direction | From card origin |
| Interruptible | Yes |
| Reduced motion | Crossfade ringkas |
| Haptic | Light tick, optional |
| Failure/cancel | Kembali ke state asal |
| Platform notes | Android / iOS / web differences |

## 12. Rujukan rasmi

- [Android Developers: Predictive Back](https://developer.android.com/design/ui/mobile/guides/patterns/predictive-back)
- [Android Developers: Predictive Back Setup](https://developer.android.com/develop/ui/compose/system/predictive-back-setup)
- [Apple HIG: Motion](https://developer.apple.com/design/human-interface-guidelines/motion)
- [W3C WAI: Animation from Interactions](https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions)
- [Primer: Motion and Animation Accessibility](https://primer.style/accessibility/design-guidance/motion-and-animation/)
- [Vercel Web Interface Guidelines](https://github.com/vercel-labs/web-interface-guidelines)

Tarikh semakan: 3 Disember 2026. Semak API dan behavior mengikut versi platform yang digunakan.