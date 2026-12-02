# Design System dan Komponen Jetpack Compose

## Struktur yang disarankan

```text
ui/
  theme/
    Color.kt
    Type.kt
    Shape.kt
    Theme.kt
  components/
    buttons/
    cards/
    dialogs/
    fields/
    feedback/
    navigation/
  screens/
  previews/
```

Susunan ini contoh sahaja. Projek kecil boleh menggunakan struktur lebih ringkas; pecahkan komponen apabila ia benar-benar digunakan semula.

## Component contract

Setiap komponen perlu mempunyai:
- API kecil dan parameter bernama jelas.
- Default yang selamat.
- State seperti enabled, loading, selected dan error.
- Semantics dan content description apabila perlu.
- Preview untuk variant utama.
- Unit/UI test untuk behavior yang penting.

## Contoh button

```kotlin
@Composable
fun PrimaryActionButton(
    label: String,
    enabled: Boolean,
    loading: Boolean,
    onClick: () -> Unit,
    modifier: Modifier = Modifier,
) {
    Button(
        onClick = onClick,
        enabled = enabled && !loading,
        modifier = modifier,
    ) {
        if (loading) {
            CircularProgressIndicator(
                modifier = Modifier.size(18.dp),
                strokeWidth = 2.dp,
            )
            Spacer(Modifier.width(8.dp))
        }
        Text(label)
    }
}
```

Semak kontras, semantics, minimum target size dan behavior disabled/loading mengikut design system projek.

## Tema

Gunakan semantic roles untuk primary, surface, error, outline dan inverse colors. Pastikan light/dark theme mempunyai pasangan warna yang boleh dibaca. Jangan gunakan warna literal pada setiap screen apabila token semantic sudah tersedia.

## Preview matrix

Sediakan preview untuk:
- Light dan dark.
- Font scale normal dan besar.
- Bahasa pendek dan panjang.
- Content padat dan kosong.
- Loading, error dan disabled.
- Phone dan expanded width.

## Anti-pattern

- Membina satu composable gergasi untuk seluruh aplikasi.
- Mengubah state global dari komponen kecil tanpa kontrak.
- Menggunakan `remember` untuk data yang perlu survive process death.
- Mengulang nilai warna, spacing dan typography secara raw.
- Menganggap screenshot preview sebagai ujian behavior.

## Rujukan

- [Compose UI](https://developer.android.com/develop/ui/compose)
- [Material 3 for Compose](https://developer.android.com/develop/ui/compose/designsystems/material3)
