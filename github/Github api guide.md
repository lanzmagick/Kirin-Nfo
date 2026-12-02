# Panduan GitHub API, CLI dan Webhooks

GitHub menyediakan API dan alat baris perintah untuk mengautomasikan kerja repository. Gunakan kaedah ini apabila operasi perlu dilakukan berulang kali atau disambungkan kepada aplikasi lain.

## GitHub REST API dan GraphQL API

- **REST API:** akses resource seperti repository, branch, commit, issue, pull request dan release melalui endpoint HTTP.
- **GraphQL API:** ambil atau ubah beberapa jenis data melalui satu query/mutation yang fleksibel.

Pilih API berdasarkan operasi dan dokumentasi endpoint. Semak had kadar permintaan (rate limit), pagination dan kebenaran token.

## Pengesahan

Gunakan token dengan skop atau permissions minimum yang diperlukan. Simpan token dalam secret manager atau GitHub Secrets. Jangan letak token dalam URL, source code, screenshot atau log.

Jika token disyaki terdedah, revoke dan cipta token baharu.

## GitHub CLI

GitHub CLI menggunakan arahan `gh` untuk mengurus repository, issue, PR, release dan workflow dari terminal.

Contoh arahan umum:

```bash
gh auth status
gh repo view OWNER/REPO
gh issue list
gh pr list
gh run list
gh workflow list
gh release list
```

Arahan yang mengubah repository perlu dijalankan dengan akaun dan repository yang betul. Semak bantuan arahan sebelum menjalankan operasi pemadaman atau penerbitan.

## Menjalankan workflow

Contoh:

```bash
gh workflow run build.yml --ref main
```

Jika workflow mempunyai input, nilai boleh dihantar menggunakan pilihan `-f` atau `-F` mengikut jenis input dan sintaks CLI. Semak `gh workflow run --help` untuk versi CLI yang digunakan.

## Webhooks

Webhook menghantar pemberitahuan HTTP apabila peristiwa berlaku, contohnya:
- Push.
- Pull request dibuka atau digabung.
- Issue dicipta.
- Release diterbitkan.

Server penerima perlu mengesahkan tandatangan webhook menggunakan secret, mengendalikan percubaan semula dan tidak menganggap payload sebagai arahan yang dipercayai.

## Pagination dan rate limit

- Sesetengah endpoint memulangkan data dalam beberapa halaman. Ikuti pautan atau cursor pagination sehingga selesai.
- API mempunyai had kadar penggunaan. Hormati header rate-limit dan gunakan retry/backoff apabila sesuai.
- Elakkan membuat permintaan berulang tanpa keperluan.

## Dokumentasi rasmi

- [GitHub REST API](https://docs.github.com/en/rest)
- [GitHub GraphQL API](https://docs.github.com/en/graphql)
- [GitHub CLI manual](https://cli.github.com/manual/)
- [Webhooks](https://docs.github.com/en/webhooks)
