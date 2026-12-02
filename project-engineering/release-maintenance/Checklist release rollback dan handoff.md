# Checklist Release, Rollback dan Handoff

Dokumen ini memastikan projek boleh dibina, diuji, diterbitkan dan diselenggara oleh orang lain selepas kerja diserahkan.

## 1. Build provenance

Rekod maklumat berikut untuk setiap output yang diedarkan:

~~~text
Project:
Repository:
Branch:
Commit SHA:
Tag/version:
Build date:
Build environment:
Compiler/SDK/tool versions:
Dependency lock or versions:
Build command:
Artifact filename:
Artifact SHA-256:
Test run:
~~~

Build provenance membantu mengenal pasti source yang menghasilkan APK, SMX, VPK atau site bundle.

## 2. Artifact verification

### APK/AAB
- Sahkan package ID, versionName dan versionCode.
- Periksa signature.
- Uji install, launch dan upgrade.
- Pastikan ABI yang diminta tersedia.
- Kira checksum.

### SourceMod plugin
- Compile .smx daripada source yang direkod.
- Sahkan include/extension dependency.
- Test load dan unload.
- Simpan .sp, .inc, .smx dan changelog dengan jelas.

### VPK
- Periksa addoninfo.txt dan app ID.
- Senaraikan isi arkib.
- Extract ke lokasi sementara dan bandingkan struktur.
- Install dalam game sasaran dan uji aset.

### GitHub Pages
- Semak site output yang diterbitkan.
- Semak deployment commit dan URL.
- Uji internal links, asset path, 404, responsive dan custom domain.

### Blogger
- Simpan salinan XML yang diterbitkan.
- Simpan backup content blog secara berasingan.
- Catat theme revision dan tarikh pemasangan.
- Periksa semua page type dan Layout editor.

## 3. Release notes

Release notes perlu menyatakan:
- perubahan utama;
- bug yang dibaiki;
- breaking changes;
- dependency atau versi minimum baharu;
- migrasi yang perlu dilakukan;
- known issue;
- langkah install/update/rollback.

Jangan menulis "fixed all bugs" tanpa bukti. Nyatakan bug khusus yang telah dibaiki.

## 4. Rollback plan

Sebelum deploy atau menggantikan release:
1. Kenal pasti versi terakhir yang diketahui stabil.
2. Simpan artifact dan konfigurasi sebelumnya.
3. Backup data/theme/plugin config jika operasi boleh mengubahnya.
4. Tentukan prosedur rollback.
5. Tetapkan orang yang boleh meluluskan rollback.
6. Uji pemulihan pada environment bukan production apabila boleh.

Rollback code tidak semestinya boleh membalikkan database migration atau perubahan data. Migration perlu mempunyai strategi forward-fix atau backup restore.

## 5. Handoff package

Serahan projek sekurang-kurangnya mengandungi:
- source code dan commit SHA;
- struktur direktori;
- arahan build;
- versi toolchain;
- dependency dan setup;
- cara install/deploy;
- cara konfigurasi;
- test plan dan test result;
- artifact/checksum;
- known issues;
- rollback steps;
- pautan dokumentasi rasmi.

Jangan menyerahkan token, private key atau password melalui README. Gunakan secret manager dan proses access handoff yang betul.

## 6. Maintenance register

| Item | Nilai |
|---|---|
| Current stable version | |
| Last verified commit | |
| Toolchain version | |
| Dependencies to review | |
| Open bug count | |
| Known compatibility issue | |
| Next review date | |
| Owner/maintainer | |

## 7. Syarat penutupan tugas

Tugas hanya ditutup apabila:
- [ ] Source disimpan dan commit dikenal pasti.
- [ ] Build/release output disahkan.
- [ ] Test evidence disimpan.
- [ ] README dan changelog dikemas kini.
- [ ] Known issues dijelaskan.
- [ ] Rollback tersedia jika perlu.
- [ ] Tiada credential dimasukkan ke repository.
- [ ] Handoff boleh diikuti tanpa bergantung pada sejarah chat.
