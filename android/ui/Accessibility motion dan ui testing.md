# Accessibility, Motion dan UI Testing Android

## Accessibility

- Letakkan label yang bermakna pada kawalan interaktif.
- Gabungkan semantics bagi komponen kompleks jika satu penerangan lebih jelas.
- Semak traversal order dan heading.
- Jangan umumkan setiap perubahan kecil kepada TalkBack.
- Jangan gunakan ikon sahaja untuk tindakan yang tidak jelas.
- Uji font scaling, display size dan kontras.

## Motion

Animasi perlu menjelaskan perubahan state, arah atau hubungan. Elakkan gerakan hiasan berulang yang tidak membantu. Hormati animator duration scale dan sediakan alternatif apabila gerakan boleh mengganggu pengguna.

## UI testing

Pisahkan pemeriksaan kepada:
- Semantics test untuk accessibility tree.
- Compose UI test untuk tindakan dan state.
- Screenshot test untuk visual regression.
- End-to-end test untuk aliran rentas screen.
- Manual TalkBack dan keyboard test bagi aliran kritikal.

## Contoh Compose UI test

```kotlin
@get:Rule
val composeRule = createComposeRule()

@Test
fun submitButtonShowsLoadingState() {
    composeRule.setContent {
        var loading by remember { mutableStateOf(false) }
        Button(onClick = { loading = true }) {
            Text(if (loading) "Loading" else "Submit")
        }
    }

    composeRule.onNodeWithText("Submit").performClick()
    composeRule.onNodeWithText("Loading").assertExists()
}
```

Ujian contoh ini menguji state ringkas. Ujian projek sebenar perlu memeriksa behavior, semantics dan kesan terhadap data.

## Checklist release UI

- [ ] Tiada teks terpotong pada font scale besar.
- [ ] TalkBack menyebut label dan state yang betul.
- [ ] Focus order logik.
- [ ] Butang dan menu boleh dicapai dengan input yang disokong.
- [ ] Dark/light theme mempunyai kontras memadai.
- [ ] Animation tidak menghalang tindakan.
- [ ] Loading/empty/error state diuji.
- [ ] UI tidak crash apabila rotate, resume atau process recreation berlaku.

## Rujukan

- [Test Compose UI](https://developer.android.com/develop/ui/compose/testing)
- [Android accessibility testing](https://developer.android.com/guide/topics/ui/accessibility/testing)
