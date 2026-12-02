# Proses Compile, Test dan Diagnosis Plugin SourceMod

Compile yang berjaya hanya membuktikan source boleh diterjemahkan. Plugin masih perlu diuji pada server L4D2 dengan dependency, map, player state dan konfigurasi sebenar.

## 1. Sahkan toolchain

Rekod:
- SourceMod version;
- SourcePawn compiler version;
- Left4DHooks version jika digunakan;
- SDKHooks/SDKTools availability;
- custom include revision;
- server build dan game version.

Jangan compile dengan include daripada satu versi dan terus menganggap ia serasi dengan extension server yang lain.

## 2. Compile

Gunakan spcomp daripada pemasangan SourceMod yang sepadan dengan target. Pastikan compiler boleh mencari include standard dan custom. Semak semua warning, bukan hanya fatal error.

Output .smx perlu dinamakan konsisten dengan source dan diletakkan dalam folder plugin server. Simpan command compile dalam README atau build script supaya orang lain boleh mengulanginya.

## 3. Semakan server selepas load

Arahan berguna:
- sm plugins list — senarai plugin dan status.
- sm plugins info <id> — maklumat plugin.
- sm exts list — status extension.
- sm cvars <pattern> — semak ConVar berkaitan.
- sm_help atau command help mengikut konfigurasi server.

Lihat juga addons/sourcemod/logs dan console server. Jangan menganggap "loaded" bermaksud semua feature atau native path sudah diuji.

## 4. Test matrix untuk L4D2

| Keadaan | Apa yang diuji |
|---|---|
| Server start | Plugin load dan dependency |
| Map start | Event, state dan timer awal |
| Map transition | Cleanup dan initialization semula |
| Client connect | State, permission dan command access |
| Client disconnect | Tiada stale client reference |
| Bot dan player | Logik tidak tersalah anggap client jenis berbeza |
| Round restart | State tidak berganda |
| Plugin reload | Resource dibersihkan |
| Extension tiada | Mesej dependency jelas, tiada native error |
| ConVar diubah | Config change tidak memasang timer/hook berulang |

## 5. Runtime error

Apabila berlaku error:
1. Dapatkan error lengkap dan nombor baris.
2. Kenal pasti callback yang sedang berjalan.
3. Periksa client/entity index dan lifetime.
4. Sahkan handle belum ditutup.
5. Periksa array bounds dan buffer size.
6. Periksa callback timer atau event boleh dipanggil selepas state berubah.
7. Uji semula dengan plugin lain yang berkaitan dimatikan jika dibenarkan.

Jangan menyelesaikan runtime error dengan mematikan semua check atau menyembunyikan log.

## 6. Debug logging

Gunakan ConVar debug supaya log terperinci boleh diaktifkan ketika ujian dan dimatikan di production. Log:
- callback/event;
- client/entity reference yang sudah disahkan;
- nilai state yang relevan;
- keputusan cabang;
- sebab task dibatalkan.

Jangan log setiap frame atau setiap paket kerana ia boleh membebankan server. Jangan log credential, private token atau data sensitif.

## 7. Regression test

Setiap bug yang dibaiki perlu mempunyai langkah menghasilkan semula dan ujian pencegahan. Contohnya:
- timer dipanggil dua kali selepas map change;
- client disconnect ketika timer menunggu;
- plugin unload ketika menu masih terbuka;
- ConVar diubah beberapa kali;
- event tidak mempunyai user ID sah.

Simpan test case dalam docs supaya pembaikan akan datang tidak menghidupkan semula bug lama.

## 8. Release plugin

Sebelum release:
- [ ] Compile dengan toolchain yang direkod.
- [ ] Tiada warning yang tidak dijelaskan.
- [ ] Load/unload berjaya.
- [ ] Test map transition.
- [ ] Test player disconnect dan reconnect.
- [ ] Dependency dan minimum version dinyatakan.
- [ ] Default ConVar disemak.
- [ ] Release notes dan changelog dikemas kini.
- [ ] Fail .smx diuji daripada folder distribution bersih.

## Rujukan rasmi

- [SourceMod Scripting API](https://sm.alliedmods.net/new-api/)
- [SourceMod Scripting Wiki](https://wiki.alliedmods.net/)
- [SourcePawn Compiler](https://wiki.alliedmods.net/Compiling_SourcePawn)
