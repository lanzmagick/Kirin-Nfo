# Workflow Deployment GitHub Pages

Panduan ini menerangkan deployment laman statik melalui GitHub Actions. Aliran asas ialah checkout source, bina output site dalam folder khusus, upload Pages artifact dan deploy ke environment GitHub Pages.

## 1. Tetapkan publishing source

Dalam repository:
1. Buka Settings.
2. Buka Pages.
3. Pada Build and deployment, pilih GitHub Actions.
4. Gunakan workflow yang membina site ke direktori output seperti `_site`, `dist` atau `public`.

GitHub Pages tidak secara automatik memautkan sebarang workflow yang wujud kepada deployment; workflow perlu menggunakan Pages actions yang betul.

## 2. Workflow contoh untuk site statik

Contoh ini menganggap kandungan yang hendak diterbitkan disusun dalam folder `site/`. Untuk Jekyll atau generator lain, bina ke direktori output seperti `_site/` dan tukar path artifact. Jangan upload keseluruhan root repository jika ia mengandungi source, fail kerja, dokumentasi atau konfigurasi yang tidak dimaksudkan untuk umum.

~~~yaml
name: Publish GitHub Pages

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: pages-${{ github.ref }}
  cancel-in-progress: true

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v6

      - name: Configure Pages
        uses: actions/configure-pages@v5

      - name: Upload site
        uses: actions/upload-pages-artifact@v4
        with:
          path: 'site'

  deploy:
    if: github.event_name != 'pull_request'
    needs: build
    runs-on: ubuntu-latest
    permissions:
      pages: write
      id-token: write
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - name: Deploy Pages
        id: deployment
        uses: actions/deploy-pages@v4
~~~

Untuk projek sebenar, bina direktori output khusus seperti `site/`, `dist/` atau `_site/` dan upload direktori itu sahaja. Pastikan direktori mengandungi `index.html` pada root output.

## 3. Pisahkan build dan deploy

Build perlu berjalan untuk pull request supaya error HTML, CSS, JS atau generator dikesan sebelum merge. Deploy hanya dijalankan untuk branch release/default yang dibenarkan.

Jika menggunakan workflow berasingan:
- Build workflow menghasilkan dan menguji site.
- Deploy workflow hanya menerima build yang berjaya.
- Environment `github-pages` boleh menggunakan deployment protection rules.
- Hanya job deploy memerlukan `pages: write` dan `id-token: write`.

Jangan dedahkan secrets kepada kod pull request daripada fork.

## 4. Jekyll

Untuk Jekyll:
1. Commit `Gemfile` dan `Gemfile.lock`.
2. Gunakan Bundler untuk mengurus dependency Ruby.
3. Bina site menggunakan `bundle exec jekyll build`.
4. Upload direktori output `_site`.
5. Semak baseurl dan url untuk project site.

GitHub Docs menyatakan GitHub Actions ialah pendekatan yang disyorkan untuk build/deploy automatik bagi site Jekyll berbanding bergantung pada gem github-pages untuk semua workflow.

## 5. Permissions dan keselamatan

- Workflow umum hanya memerlukan `contents: read`.
- Job deploy memerlukan `pages: write` dan `id-token: write`.
- Gunakan environment `github-pages`.
- Semak action yang digunakan dan pin kepada commit SHA bagi workflow yang memerlukan supply-chain hardening.
- Jangan simpan API key atau rahsia dalam fail site kerana kandungan Pages adalah public.
- Elakkan deployment daripada branch yang tidak dipercayai.

## 6. Troubleshooting

| Gejala | Punca yang biasa |
|---|---|
| Deployment mencari artifact berterusan | Job deploy tiada `needs: build` atau nama artifact salah |
| Site deploy tetapi kosong | Path upload tidak mengandungi fail HTML output |
| Asset 404 pada project site | URL menggunakan root path dan tidak mengambil baseurl |
| Workflow tiada kebenaran deploy | Pages belum aktif atau permission job tidak cukup |
| Pull request menerbitkan site | Job deploy tiada syarat event/branch |
| Custom domain tidak berfungsi | Domain belum diset pada Settings > Pages atau DNS belum betul |

## 7. Checklist sebelum publish

- [ ] Build site berjaya.
- [ ] Output folder mengandungi index.html.
- [ ] Link dalaman dan asset path betul.
- [ ] Pull request hanya menguji, bukan deploy production.
- [ ] Permissions minimum.
- [ ] Environment deployment dilindungi jika perlu.
- [ ] Site diuji selepas deploy.
- [ ] Custom domain/HTTPS disemak.

## Rujukan rasmi

- [Using custom workflows with GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)
- [Configuring a publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
- [Managing custom domain](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)
- [Creating a GitHub Pages site with Jekyll](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/creating-a-github-pages-site-with-jekyll)

> Semak tag action terkini dan dokumentasi GitHub Pages apabila membuat workflow baharu. Contoh versi di atas berpandukan dokumentasi yang disemak pada Disember 2026.
