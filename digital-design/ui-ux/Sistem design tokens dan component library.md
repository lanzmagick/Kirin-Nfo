# Sistem Design Tokens dan Component Library

## Mengapa design system diperlukan

Design system ialah set peraturan, token, komponen dan contoh penggunaan yang memastikan pengalaman konsisten. Ia bukan sekadar fail warna atau koleksi button.

## Lapisan sistem

1. **Foundation** — warna, typography, spacing, radius, elevation, icon dan motion.
2. **Semantic tokens** — `surface`, `onSurface`, `primary`, `danger`, `border`, `focus`.
3. **Components** — button, text field, card, dialog, menu, list row dan navigation.
4. **Patterns** — form validation, empty state, search, loading dan confirmation.
5. **Templates** — screen atau page yang menggabungkan patterns.

## Contoh token

```css
:root {
  --color-primary: #315ea8;
  --color-on-primary: #ffffff;
  --color-surface: #ffffff;
  --color-on-surface: #202124;
  --color-danger: #b3261e;

  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-6: 24px;

  --radius-small: 8px;
  --radius-medium: 12px;
  --radius-large: 20px;
}
```

Nilai di atas hanyalah contoh awal. Semak kontras, platform guidelines dan identiti produk sebelum menggunakannya.

## Component contract

Setiap komponen perlu mendokumenkan:

| Bahagian | Contoh |
|---|---|
| Tujuan | Bila komponen patut digunakan |
| Variants | Filled, outlined, text |
| Size | Small, medium, large |
| States | Default, hover, pressed, focused, disabled, loading |
| Inputs | Label, value, icon, callback |
| Accessibility | Name, role, state, focus order |
| Layout | Minimum size, padding dan responsive behavior |
| Do/Don't | Situasi sesuai dan penggunaan yang perlu dielakkan |

## Naming dan governance

- Gunakan nama berdasarkan maksud, bukan warna literal.
- Jangan cipta komponen baru jika variasi komponen sedia ada sudah mencukupi.
- Rekod breaking changes dan migration.
- Elakkan token yang tidak digunakan.
- Semak dark theme, high contrast dan text scaling.
- Pastikan design token mempunyai padanan implementasi yang jelas.

## Version dan review

Setiap perubahan besar perlu mempunyai screenshot atau contoh sebelum/selepas, sebab perubahan, platform yang terkesan serta cara migration. Komponen yang dipakai merentas projek perlu diuji dalam konteks sebenar, bukan hanya Storybook atau preview.

## Rujukan

- [Material Design 3](https://m3.material.io/)
- [W3C Design Tokens Community Group](https://www.designtokens.org/)
