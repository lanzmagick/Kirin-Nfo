# GitHub Releases: Tag, Prerelease dan Release Assets

GitHub Release digunakan untuk mengedarkan satu versi software bersama release notes dan fail muat turun. Release dikaitkan dengan Git tag yang menunjuk kepada commit tertentu.

## 1. Bezakan commit, tag dan release

- **Commit:** Snapshot perubahan source code.
- **Tag:** Pengenal pada commit, lazimnya nama versi seperti `v1.4.0`.
- **Release:** Penerbitan di GitHub berdasarkan tag, dengan nota dan fail keluaran.
- **Release asset:** APK, ZIP, checksum atau binary yang dilampirkan pada Release.
- **Prerelease:** Release percubaan yang belum disahkan sebagai stable.

Tarikh tag dan tarikh release boleh berbeza kerana release boleh diterbitkan selepas tag dibuat.

## 2. Semak sebelum release

```bash
git status
git log -1 --oneline
git tag --list
```

Pastikan:
- version file dan release notes sepadan;
- commit yang digunakan ialah commit yang telah diuji;
- build release berjaya;
- nama setiap APK menyatakan variant/ABI dengan jelas;
- tiada keystore, token atau fail konfigurasi rahsia dalam aset.

## 3. Tag versi

Contoh annotated tag:

```bash
git tag -a v1.4.0 -m "Release v1.4.0"
git push origin v1.4.0
```

Semak tag sebelum push. Jika tag tersilap diterbitkan, jangan padam atau gerakkan tag stable secara senyap kerana pengguna dan automation mungkin sudah merujuknya.

## 4. Terbitkan prerelease menggunakan GitHub CLI

Contoh selepas build menghasilkan folder `dist/`:

```bash
gh release create v1.4.0-rc.1 dist/* \
  --title "v1.4.0-rc.1" \
  --notes-file RELEASE_NOTES.md \
  --prerelease
```

Semak senarai aset selepas release dibuat. Pastikan fail yang dimuat naik ialah output build sebenar dan bukan sekadar artifact sementara.

## 5. Terbitkan stable

Selepas ujian prerelease selesai:
1. Semak semula APK dan checksum.
2. Pastikan release notes versi stable betul.
3. Terbitkan stable menggunakan tag versi stable yang dikehendaki.
4. Semak status prerelease/stable pada halaman Releases.
5. Pastikan pautan muat turun dan assets boleh diakses.

Jika polisi projek menggunakan satu tag yang sama untuk dipromosikan daripada prerelease ke stable, lakukan perubahan pada release yang sama dengan berhati-hati. Jika polisi menggunakan tag RC berasingan, cipta tag stable baharu pada commit yang telah diuji. Jangan mencampur dua strategi.

## 6. Release assets berbanding Actions artifacts

| Jenis | Tujuan | Jangka hayat |
|---|---|---|
| Actions artifact | Simpan output sementara workflow untuk debugging atau handoff | Mengikut retention workflow |
| Release asset | Edaran fail kepada pengguna bersama versi release | Kekal sebagai sebahagian halaman Release sehingga diubah/dipadam |

Jika pengguna perlu memuat turun APK versi tertentu, letakkan APK pada Release assets. Jangan anggap artifact run ialah pengganti Release.

## 7. Nama aset

Contoh pola:

```text
AppName-v1.4.0-arm64-v8a.apk
AppName-v1.4.0-armeabi-v7a.apk
AppName-v1.4.0-universal.apk
SHA256SUMS.txt
```

Nama perlu konsisten dan menerangkan versi serta ABI. Jangan namakan APK daripada build yang belum disahkan sebagai stable.

## 8. Checksum

Linux:

```bash
sha256sum dist/*.apk > SHA256SUMS.txt
sha256sum -c SHA256SUMS.txt
```

Checksum membantu mengesan fail yang berubah semasa pemindahan. Ia bukan bukti bahawa aplikasi itu selamat; ia hanya membandingkan integriti terhadap nilai checksum yang dipercayai.

## 9. Checklist release

- [ ] Commit/tag tepat.
- [ ] Versi dalam source sama dengan tag.
- [ ] Release notes disemak.
- [ ] Workflow build berjaya.
- [ ] Semua ABI/variant wajib tersedia.
- [ ] APK boleh dipasang dan diuji.
- [ ] Checksum dijana dan disahkan.
- [ ] Prerelease/stable ditetapkan dengan betul.
- [ ] Tiada secret atau debug file dilampirkan.

## Rujukan rasmi

- [About GitHub Releases](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases)
- [Managing releases](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository)
- [GitHub CLI: gh release create](https://cli.github.com/manual/gh_release_create)
