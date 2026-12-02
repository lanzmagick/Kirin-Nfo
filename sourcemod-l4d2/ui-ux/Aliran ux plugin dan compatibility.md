# Aliran UX Plugin dan Compatibility

## Tentukan aliran sebelum command

Setiap fungsi plugin perlu menjawab:
- Siapa boleh memulakan tindakan?
- Keadaan server yang diperlukan?
- Apa yang berlaku jika tindakan tidak tersedia?
- Adakah tindakan mengubah state pemain, round atau server?
- Bagaimana pengguna membatalkan atau pulih?

## State model

Gunakan state yang boleh dijangka: idle, selecting, running, completed dan failed. Elakkan boolean berselerak yang membenarkan dua tindakan eksklusif berjalan serentak.

Untuk setiap state, catat:
- Label yang dipaparkan.
- Tindakan yang dibenarkan.
- Timeout atau cancellation.
- Resource yang dimiliki.
- Log yang perlu ditulis.

## Permission dan keselamatan

Semak akses di tempat tindakan dilaksanakan, bukan menu sahaja. Menu yang dibuka sebelum permission berubah tidak boleh memberi laluan pintas. Validasi client, entity, team, alive state dan round state apabila relevan.

## Localization

- Letakkan teks yang dilihat pemain dalam translation file apabila plugin menyasarkan lebih daripada satu bahasa.
- Jangan bina ayat dengan gabungan fragmen yang sukar diterjemah.
- Gunakan parameter format dengan jenis yang betul.
- Uji bahasa yang mempunyai teks lebih panjang.
- Jangan letak technical debug detail ke dalam mesej pemain.

## Compatibility matrix

Catat versi:
- SourceMod.
- Metamod:Source.
- Game build.
- Extension (SDKHooks, Left4DHooks dan lain-lain).
- Dependency plugin.
- Platform server.

Jangan hanya nyatakan "latest"; tulis nombor versi atau commit/tag yang benar-benar diuji.

## Kriteria penerimaan

- Pemain faham apa yang berlaku selepas command.
- Admin tidak boleh menggunakan fungsi tanpa permission.
- Menu tidak meninggalkan handle atau timer.
- Plugin reload dan map transition tidak menghasilkan state lama.
- Dependency yang tiada menghasilkan amaran yang boleh difahami.
- Behavior sama pada semua konfigurasi yang disokong.

Rujuk dokumentasi rasmi [SourceMod API](https://sm.alliedmods.net/new-api/) dan [SourceMod Scripting](https://wiki.alliedmods.net/Category:SourceMod_Scripting).
