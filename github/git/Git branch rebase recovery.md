# Git: Branch, Rebase, Revert dan Pemulihan

Panduan ini menerangkan aliran kerja Git harian serta cara membatalkan perubahan dengan risiko minimum.

## 1. Semak keadaan repository

```bash
git status
git branch --show-current
git log --oneline --decorate -n 10
git remote -v
```

Sebelum menjalankan arahan yang mengubah sejarah, pastikan anda tahu branch semasa, remote dan sama ada terdapat perubahan belum commit.

## 2. Aliran kerja branch

```bash
git switch main
git pull --ff-only
git switch -c feature/nama-perubahan

# Buat perubahan, kemudian:
git status
git add .
git commit -m "feat: tambah fungsi baharu"
git push -u origin feature/nama-perubahan
```

- Gunakan branch khusus untuk kerja yang berasingan.
- Ambil perubahan terkini sebelum mula.
- Gunakan nama branch yang menerangkan tujuan.
- Semak staged diff dengan `git diff --cached` sebelum commit.

## 3. Rebase branch ke pangkal terkini

Rebase memainkan semula commit branch di atas commit pangkal baharu:

```bash
git fetch origin
git switch feature/nama-perubahan
git rebase origin/main
```

Jika berlaku conflict:
1. Jalankan `git status` untuk melihat fail terlibat.
2. Buka dan selesaikan conflict marker.
3. Jalankan test atau build yang berkaitan.
4. Stage fail yang selesai: `git add <fail>`.
5. Sambung: `git rebase --continue`.

Untuk batalkan rebase yang sedang berjalan:

```bash
git rebase --abort
```

Rebase mengubah commit ID. Jangan rebase branch yang sedang digunakan orang lain tanpa persetujuan.

## 4. Merge atau rebase?

| Kaedah | Kegunaan |
|---|---|
| Merge | Menggabungkan sejarah branch dengan commit merge; sesuai untuk branch bersama |
| Rebase | Memainkan semula commit di atas base baharu; sesuai untuk kemas sejarah branch kerja sendiri |
| Squash merge | Menggabungkan perubahan PR kepada satu commit pada branch sasaran |

Pilih polisi yang konsisten untuk repository. Jangan ubah sejarah branch utama secara paksa.

## 5. Batalkan perubahan dengan cara yang betul

| Arahan | Kesan |
|---|---|
| `git restore <fail>` | Buang perubahan working tree pada fail yang dinyatakan |
| `git restore --staged <fail>` | Keluarkan fail daripada staging tanpa membuang perubahan working tree |
| `git revert <commit>` | Buat commit baharu yang membalikkan perubahan commit terdahulu |
| `git reset --soft <commit>` | Gerakkan HEAD, kekalkan perubahan staged |
| `git reset --mixed <commit>` | Gerakkan HEAD, perubahan kekal tetapi unstaged |
| `git reset --hard <commit>` | Gerakkan HEAD dan buang perubahan working tree/index yang bercanggah |

Untuk branch yang sudah dikongsi atau digunakan dalam release, `git revert` biasanya lebih selamat kerana sejarah asal kekal.

**Amaran:** `git reset --hard` boleh memadam kerja yang belum disimpan. Semak `git status` dan buat salinan/commit sementara sebelum menggunakannya.

## 6. Ambil satu commit sahaja

```bash
git cherry-pick <commit-sha>
```

Ini memindahkan perubahan daripada satu commit kepada branch semasa dengan menghasilkan commit baharu. Jika berlaku conflict, selesaikan kemudian gunakan:

```bash
git cherry-pick --continue
# atau
git cherry-pick --abort
```

## 7. Pemulihan melalui reflog

Jika HEAD atau branch tersalah bergerak:

```bash
git reflog --date=local
git show <commit-sha>
```

Cari commit yang betul sebelum melakukan pemulihan. Pilihan lebih selamat ialah membuat branch penyelamat:

```bash
git branch rescue/kerja-tersekat <commit-sha>
```

Reflog bersifat setempat dan tidak menggantikan backup remote.

## 8. Push selepas rebase

Jika branch milik sendiri telah diterbitkan dan commit history berubah:

```bash
git push --force-with-lease origin feature/nama-perubahan
```

Gunakan `--force-with-lease`, bukan `--force`, supaya Git menolak push jika remote telah berubah tanpa pengetahuan anda. Jangan lakukan ini pada branch release/main yang dikongsi.

## 9. Checklist sebelum PR

- [ ] Branch berdasarkan base yang betul.
- [ ] Tiada fail rahsia atau output build yang tidak sepatutnya.
- [ ] Diff telah diperiksa.
- [ ] Test/build berjaya.
- [ ] Commit message menerangkan perubahan.
- [ ] Branch tidak menimpa kerja orang lain.

## Rujukan rasmi

- [Git switch](https://git-scm.com/docs/git-switch)
- [Git rebase](https://git-scm.com/docs/git-rebase)
- [Git revert](https://git-scm.com/docs/git-revert)
- [Git reset](https://git-scm.com/docs/git-reset)
- [Git reflog](https://git-scm.com/docs/git-reflog)
