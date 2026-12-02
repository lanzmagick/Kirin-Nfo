# Android UI UX dan Adaptive Layouts

## Prinsip pengalaman Android

Reka UI berdasarkan tugas pengguna, saiz tingkap, input dan lifecycle Android. Jangan menganggap semua peranti mempunyai skrin telefon dengan satu orientation.

## Adaptive UI

Pertimbangkan:
- Window size class dan ruang sebenar yang tersedia.
- Phone, foldable, tablet, desktop window dan multi-window.
- Portrait dan landscape.
- Touch, keyboard, mouse, stylus dan screen reader.
- Insets status/navigation bars dan keyboard.
- Font scaling serta bahasa yang lebih panjang.

Gunakan breakpoint berdasarkan ruang kandungan, bukan nama model peranti. Pada ruang lebar, pertimbangkan list-detail, navigation rail atau multi-pane. Pada ruang sempit, susun kandungan secara satu lajur.

## Screen specification

Bagi setiap screen, tentukan:
1. Tujuan dan tindakan utama.
2. Route masuk, back behavior dan deep link.
3. Loading, empty, content, error dan offline.
4. Scroll behavior dan state restoration.
5. Dialog confirmation untuk tindakan yang sukar dipulihkan.
6. Keyboard/focus dan accessibility semantics.

## Jetpack Compose

- Simpan state UI pada pemilik state yang sesuai.
- Hantar state ke composable dan callback untuk event (unidirectional data flow).
- Gunakan stable keys untuk senarai dinamik.
- Elakkan side effect daripada body composable.
- Jangan simpan reference Activity dalam ViewModel.
- Gunakan lifecycle-aware collection untuk Flow.
- Pisahkan UI state daripada model database/network.

## Visual dan interaction

- Gunakan warna semantic, bukan hard-coded raw color pada setiap screen.
- Nyatakan pressed, focused, disabled, loading dan selected states.
- Pastikan touch target selesa dan tidak terlalu rapat.
- Animasi perlu membantu memahami perubahan, bukan melambatkan tindakan.
- Hormati setting reduced motion dan animator duration scale.

## Ujian

Uji sekurang-kurangnya skrin sempit, skrin lebar, text scaling tinggi, dark theme, offline, keyboard terbuka dan back navigation. Simpan screenshot baseline hanya selepas design disahkan; jangan jadikan screenshot sebagai satu-satunya ujian.

## Rujukan

- [Android: Material Design for Android](https://developer.android.com/design/ui/mobile/guides)
- [Android: Adaptive layouts](https://developer.android.com/develop/ui/compose/layouts/adaptive)
- [Android accessibility](https://developer.android.com/guide/topics/ui/accessibility)
