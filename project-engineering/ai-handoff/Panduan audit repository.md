# Panduan Audit Repository Sebelum Mengubah Code

## Matlamat

Audit awal mengelakkan perubahan pada branch salah, workflow yang tidak sepatutnya aktif, source yang sudah berubah atau komponen yang sebenarnya digunakan di tempat lain.

## Urutan audit

1. Identity — sahkan owner/repo, default branch dan visibility.
2. Working state — semak branch, HEAD commit, perubahan belum committed dan tag.
3. Project instructions — baca README, CONTRIBUTING, context file dan folder docs.
4. Architecture — kenal pasti entry point, module, dependency dan data flow.
5. Build — periksa build scripts, toolchain, CI workflow dan environment.
6. Test — cari unit, integration, UI, smoke dan regression tests.
7. Release — semak version source, changelog, tag dan release asset.
8. Risk — cari generated files, secret exposure, breaking API dan migration.
9. UI/UX — kenal pasti design system, navigation, theme dan behavior existing.
10. Baseline — jalankan build/test yang sesuai sebelum perubahan.

## Bukti yang perlu dicatat

| Soalan | Bukti |
|---|---|
| Branch mana sedang disunting? | Nama branch dan HEAD SHA |
| Build semasa berjaya? | Log dan workflow run |
| Apa versi aplikasi? | Sumber version sebenar |
| Fail mana sumber kebenaran? | Path dan link |
| Dependency serasi? | Version catalog/manifest/lockfile |
| Bug sedia ada? | Issue dan reproduction |
| Ada perubahan pengguna? | Git status/diff |

## Jangan buat

- Jangan delete folder hanya kerana nampak tidak digunakan.
- Jangan overwrite workflow sebelum membandingkan behavior.
- Jangan bump version tanpa menyemak release note.
- Jangan tukar dependency banyak serentak tanpa baseline.
- Jangan claim build succeeded jika hanya workflow dispatch diterima.
- Jangan menganggap artifact upload sama dengan GitHub Release.

## Output audit

Hasilkan ringkasan:
- confirmed facts;
- assumptions;
- blockers;
- files safe to edit;
- files requiring approval;
- baseline test status;
- proposed minimal change set.

## Checklist

- [ ] Repository dan branch betul.
- [ ] HEAD SHA direkod.
- [ ] Context/docs dibaca.
- [ ] Build/test baseline diperiksa.
- [ ] Workflow dan release rule difahami.
- [ ] Secret dan data peribadi tidak dicetak.
- [ ] Risiko perubahan dikenal pasti.
