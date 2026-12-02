# Panduan Penyelenggaraan Repository GitHub

Dokumen ini melengkapkan nota GitHub dalam folder ini dengan aliran kerja harian untuk menjaga repository.

## 1. Sebelum mengubah kod

```bash
git status
git switch main
git pull --ff-only
git switch -c feature/nama-ciri
```

Gunakan branch berasingan untuk perubahan yang berkaitan. Jangan terus force-push ke branch utama tanpa sebab yang kukuh.

## 2. Commit yang jelas

Contoh:

```text
feat: tambah pilihan ABI arm64
fix: baiki laluan output APK
docs: kemas kini panduan release
chore: naik taraf dependency
```

Satu commit sebaiknya mewakili satu perubahan logik. Jangan masukkan fail build, token atau fail tempatan yang tidak diperlukan.

## 3. Pull request

Sebelum membuka PR:
- jalankan test dan lint;
- semak diff;
- kemas kini dokumentasi jika tingkah laku berubah;
- nyatakan cara menguji;
- senaraikan risiko dan perubahan konfigurasi.

Reviewer perlu boleh memahami apa yang berubah dan bagaimana mengesahkan hasilnya.

## 4. GitHub Actions

Gunakan workflow untuk automasi yang boleh diulang:
- test dan lint pada Pull Request;
- build manual untuk ujian tertentu;
- release workflow selepas semakan;
- cache dependency untuk mempercepat build.

Gunakan permission minimum:

```yaml
permissions:
  contents: read
```

Jika workflow perlu membuat release atau menulis ke repository, berikan permission tambahan hanya pada job yang memerlukannya.

## 5. Secrets

- Simpan token dan signing key sebagai GitHub Actions Secrets.
- Jangan echo secret ke log.
- Jangan gunakan secret pada workflow daripada fork yang tidak dipercayai.
- Hadkan environment protection untuk release production.
- Rotate token jika disyaki terdedah.

## 6. Release yang boleh dipercayai

Aliran yang disyorkan:
1. semak version file dan release notes;
2. jalankan test;
3. jalankan build;
4. sahkan fail APK/AAB benar-benar wujud;
5. muat naik aset ke GitHub Release;
6. tandakan prerelease jika perlu diuji;
7. selepas ujian, promosikan release kepada stable.

Jangan menganggap artifact workflow sama dengan asset GitHub Release. Artifact biasanya untuk simpanan output run; asset release ialah fail yang dilampirkan pada release.

## 7. Pemulihan

Jika release bermasalah:
- hentikan promosi release;
- nyatakan versi terjejas;
- keluarkan release pembetulan;
- jangan padam sejarah tanpa sebab;
- kekalkan nota perubahan supaya pengguna tahu tindakan yang perlu dibuat.

## Rujukan rasmi

- [GitHub Actions](https://docs.github.com/actions)
- [Workflow syntax](https://docs.github.com/actions/writing-workflows/workflow-syntax-for-github-actions)
- [Managing releases](https://docs.github.com/repositories/releasing-projects-on-github)
- [Repository security](https://docs.github.com/code-security)
