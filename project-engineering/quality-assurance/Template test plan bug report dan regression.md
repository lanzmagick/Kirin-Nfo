# Template Test Plan, Bug Report dan Regression

Dokumen ini menyediakan satu format ujian yang boleh digunakan merentas Android app, SourceMod plugin, VPK addon, GitHub Pages dan Blogger theme.

## 1. Maklumat ujian

~~~text
Projek:
Versi / commit:
Build ID:
Tarikh dan masa:
Tester:
Environment:
OS / browser / game / server:
Dependency / extension:
Test data:
~~~

## 2. Test case template

| Test ID | Prasyarat | Langkah | Hasil dijangka | Hasil sebenar | Status |
|---|---|---|---|---|---|
| TC-001 | Build tersedia | Launch fungsi utama | Fungsi dipaparkan tanpa error | | Not run |

Gunakan status:
- Not run
- Pass
- Fail
- Blocked
- Not applicable

Simpan bukti seperti log, screenshot, video atau output command apabila sesuai. Padam data sensitif sebelum menyimpan bukti.

## 3. Smoke test mengikut jenis output

### Android app
- Install APK pada peranti bersih.
- Cold start dan first-run flow.
- Permission granted/denied.
- Fungsi utama dan navigation.
- Offline/timeout.
- Rotate/resume/process recreation jika berkaitan.
- Upgrade daripada versi terdahulu.
- Signature dan ABI.

### SourceMod plugin
- Plugin load dan dependency available.
- Commands/ConVars berfungsi.
- Event/hook dipanggil.
- Client connect/disconnect.
- Map start/end dan map transition.
- Timer/handle cleanup.
- Reload/unload.
- Runtime log bersih.

### VPK addon
- Metadata addon dibaca.
- VPK boleh dipasang dan disenaraikan.
- Path aset tepat.
- Kandungan yang dimaksudkan muncul dalam game.
- Konflik addon lain diperiksa.
- Ujian pada map/game mode berkaitan.

### GitHub Pages
- Build site berjaya.
- Root output mengandungi index.
- Semua asset dan internal links dimuatkan.
- Project site base path betul.
- 404, mobile layout dan keyboard navigation.
- Deployment hanya berlaku daripada branch yang dibenarkan.
- Custom domain dan HTTPS jika digunakan.

### Blogger theme
- XML well-formed dan Blogger menerima theme.
- Header, main, footer dan widget.
- Homepage, item, static page, archive, label/search dan 404.
- Layout editor boleh mengurus widget.
- Mobile menu, images, comments dan pagination.
- Tiada error JavaScript atau data tags kosong yang tidak dijangka.
- Backup theme boleh dipulihkan.

## 4. Bug report template

~~~text
ID bug:
Tajuk ringkas:
Severity: Blocker / Critical / Major / Minor
Priority:
Versi / commit:
Environment:
Prasyarat:
Langkah reproduce:
1.
2.
3.
Hasil dijangka:
Hasil sebenar:
Kekerapan:
Log / stack trace:
Screenshot / rakaman:
Regression mula pada:
Workaround:
~~~

Severity dan priority ialah dua perkara berbeza. Severity menerangkan kesan teknikal; priority menerangkan urutan pembaikan.

## 5. Reproduction quality

Bug report yang baik mesti:
- mempunyai langkah minimum tetapi cukup;
- menyatakan versi dan environment;
- boleh diulang oleh orang lain;
- membezakan bug konsisten dengan intermittent;
- tidak mengandungi secret atau maklumat peribadi;
- menunjukkan log pada masa yang berkaitan.

Jika bug tidak dapat diulang, catatkan maklumat yang masih diketahui dan jangan mereka punca.

## 6. Root cause dan pembaikan

Bagi setiap bug:
1. Cari punca, bukan hanya simptom.
2. Kenal pasti lapisan yang bertanggungjawab.
3. Tambah ujian yang gagal sebelum pembaikan.
4. Baiki punca.
5. Jalankan ujian baru dan regression.
6. Periksa kesan terhadap API/config/data lama.
7. Catat commit dan perubahan.

Jangan menghapuskan assertion, validation atau logging hanya untuk menjadikan test hijau.

## 7. Regression matrix

| Area | Selepas bug fix | Selepas refactor | Sebelum release |
|---|---|---|---|
| Fungsi yang diubah | Wajib | Wajib | Wajib |
| Laluan berkaitan | Wajib | Wajib | Wajib |
| Permission/security | Jika terlibat | Wajib | Wajib |
| Data migration | Jika terlibat | Jika terlibat | Wajib jika schema berubah |
| Performance | Jika terjejas | Wajib | Untuk fungsi berat |
| Compatibility | Versi berkaitan | Versi sokongan | Semua target wajib |

## 8. Release gate

Build tidak boleh dilabel stabil jika:
- test penting belum dijalankan;
- artifact tidak dapat dipasang/dibaca;
- dependency wajib tidak tersedia;
- migration tidak diuji;
- blocker masih terbuka;
- sumber build dan output tidak dapat dipadankan.

## 9. Rekod keputusan

~~~text
Test run:
Commit:
Build:
Tests passed:
Tests failed:
Tests blocked:
Known issues:
Evidence location:
Keputusan: Accept / Reject / Needs fixes
Disemak oleh:
~~~
