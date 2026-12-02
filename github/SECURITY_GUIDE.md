# Panduan Keselamatan GitHub

Keselamatan repository melibatkan kod, dependency, token, workflow dan cara perubahan digabungkan.

## 1. GitHub Secrets

Secrets digunakan untuk menyimpan nilai sensitif seperti:
- Token akses.
- Kata laluan.
- Signing keystore atau nilai Base64 keystore.
- API key.
- Maklumat sambungan deployment.

Peraturan:
1. Jangan tulis secrets terus dalam fail YAML, Kotlin, Gradle atau Markdown.
2. Jangan masukkan secrets ke dalam commit.
3. Jangan echo secrets ke log.
4. Beri akses hanya kepada workflow dan environment yang memerlukannya.
5. Putarkan atau batalkan token jika disyaki terdedah.

Secrets tidak boleh dianggap selamat hanya kerana repository private. Pengguna yang mempunyai akses tertentu atau workflow yang dikompromi mungkin masih boleh mendedahkannya.

## 2. Permissions workflow

Gunakan permissions paling minimum. Workflow baca kod mungkin hanya perlukan `contents: read`. Workflow yang mencipta Release mungkin memerlukan `contents: write`.

Jangan gunakan kebenaran luas secara lalai. Semak setiap job, terutamanya workflow yang menerima pull request daripada fork.

## 3. Dependabot

Dependabot boleh membantu:
- Mengesan versi dependency yang mempunyai kemas kini.
- Membuka pull request untuk kemas kini dependency.
- Mengemas kini GitHub Actions yang digunakan dalam workflow.
- Memberi amaran tentang dependency yang terdedah, bergantung pada tetapan dan sokongan repository.

Jangan gabungkan semua kemas kini secara automatik tanpa ujian. Semak changelog dan jalankan build/test.

## 4. Code scanning dan secret scanning

- Code scanning boleh mencari corak kelemahan dalam kod.
- Secret scanning boleh mengesan token atau rahsia yang tertinggal dalam repository.
- Dependency review boleh membantu menyemak perubahan dependency dalam pull request.

Ketersediaan ciri dan had penggunaan bergantung pada pelan, jenis repository dan tetapan organisasi. Semak halaman Security repository.

## 5. Branch protection dan Rulesets

Peraturan branch boleh membantu:
- Wajibkan pull request sebelum merge.
- Wajibkan status checks lulus.
- Wajibkan review.
- Halang force push atau pemadaman branch.
- Hadkan siapa yang boleh mengubah branch penting.

Rulesets menyediakan cara mengurus peraturan untuk branch atau tag. Tetapan yang tersedia bergantung pada kebenaran dan pelan GitHub.

## 6. Pull request daripada fork

Anggap kod daripada fork sebagai kod yang belum dipercayai. Jangan dedahkan secrets kepada workflow yang menjalankan kod tersebut. Fahami perbezaan trigger pull request sebelum memilih event yang mempunyai akses token atau secrets.

## 7. Jika rahsia terdedah

1. Batalkan atau revoke token/kunci yang terdedah secepat mungkin.
2. Jana nilai baharu dan kemas kini GitHub Secrets.
3. Semak log Actions dan sejarah penggunaan jika tersedia.
4. Buang rahsia daripada kod semasa dan cegah ia dimasukkan semula.
5. Ingat bahawa memadam teks daripada commit terkini tidak semestinya menghapuskan salinan dalam sejarah Git atau fork.

## Senarai semak ringkas

- [ ] Tiada token atau kata laluan dalam source code.
- [ ] Secrets disimpan dalam GitHub Secrets / Environment.
- [ ] Permissions workflow minimum.
- [ ] Dependency dan Actions disemak.
- [ ] Branch utama dilindungi mengikut keperluan.
- [ ] Pull request diuji sebelum merge.
- [ ] Log tidak mendedahkan maklumat sulit.

## Dokumentasi rasmi

- [Keselamatan untuk GitHub Actions](https://docs.github.com/en/actions/security-for-github-actions)
- [Menggunakan secrets dalam Actions](https://docs.github.com/en/actions/security-for-github-actions/security-guides/using-secrets-in-github-actions)
- [Dependabot](https://docs.github.com/en/code-security/dependabot)
- [Code scanning](https://docs.github.com/en/code-security/code-scanning)
