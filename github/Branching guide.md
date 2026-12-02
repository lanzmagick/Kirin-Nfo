# Panduan Branch, Fork dan Pull Request

Git membantu merekod perubahan kod. GitHub menyediakan alat untuk bekerjasama melalui branch, fork dan pull request.

## Istilah asas

| Istilah | Maksud |
|---|---|
| Repository | Tempat menyimpan kod dan sejarah Git |
| Branch | Laluan kerja berasingan daripada branch lain |
| Main / default branch | Branch utama yang ditetapkan repository |
| Fork | Salinan repository di akaun atau organisasi lain |
| Clone | Salinan repository ke komputer |
| Commit | Rekod perubahan |
| Push | Hantar commit ke remote |
| Pull | Ambil dan gabungkan perubahan remote ke branch semasa |
| Pull Request (PR) | Cadangan untuk menggabungkan perubahan |
| Merge | Gabungkan perubahan |
| Rebase | Susun semula commit di atas asas commit lain |
| Conflict | Perubahan yang tidak boleh digabung secara automatik |

## Aliran kerja biasa

1. Pastikan branch utama mempunyai kod terkini.
2. Cipta branch untuk satu tugasan, contohnya `fix/login-crash`.
3. Buat perubahan dan commit dengan mesej yang jelas.
4. Push branch ke GitHub.
5. Buka Pull Request ke branch sasaran.
6. Semak diff, jalankan ujian dan baiki konflik.
7. Merge selepas semua syarat projek dipenuhi.

Untuk perubahan kecil pada projek peribadi, commit terus ke branch utama mungkin dibenarkan. Namun, branch berasingan lebih selamat untuk perubahan besar atau berisiko.

## Nama branch yang mudah difahami

Contoh:
- `feature/gallery-download`
- `fix/audio-routing`
- `docs/github-guide`
- `release/1.4.0`
- `hotfix/crash-on-start`

Pilih satu gaya nama dan gunakannya secara konsisten.

## Mesej commit

Mesej commit patut menerangkan perubahan:
- `feat: tambah sokongan GalleryDL`
- `fix: baiki routing audio`
- `docs: kemas kini panduan pemasangan`
- `refactor: susun semula modul downloader`
- `ci: kemas kini workflow build`

Jangan gunakan mesej yang tidak jelas seperti `update`, `fix` sahaja atau `changes`.

## Pull Request

PR patut menerangkan:
- Apa yang diubah.
- Sebab perubahan dibuat.
- Cara menguji.
- Risiko atau kesan kepada pengguna.
- Screenshot atau log jika relevan.

Gunakan Draft PR jika perubahan belum siap untuk review. Gunakan templat PR supaya maklumat penting tidak tertinggal.

## Merge strategy

- **Merge commit:** mengekalkan sejarah branch dan commit merge.
- **Squash and merge:** gabungkan perubahan PR menjadi satu commit.
- **Rebase and merge:** letakkan commit PR di atas branch sasaran tanpa merge commit.

Pilih strategi yang sesuai dengan polisi repository. Jangan tukar strategi secara rawak antara PR.

## Konflik merge

Apabila berlaku konflik:
1. Kenal pasti fail dan bahagian yang bercanggah.
2. Tentukan perubahan mana yang patut dikekalkan.
3. Gabungkan perubahan secara manual.
4. Jalankan ujian.
5. Commit penyelesaian konflik.

Jangan pilih "accept all" tanpa membaca kandungan konflik.

## Tag dan branch

Branch bergerak apabila commit baharu ditambah. Tag biasanya digunakan sebagai penanda versi tertentu. Untuk release, pastikan tag menunjuk kepada commit yang betul.

## Dokumentasi rasmi

- [Tentang branch](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-branches)
- [Tentang Pull Request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests)
- [Mengurus konflik merge](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/addressing-merge-conflicts)
