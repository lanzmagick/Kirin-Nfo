# Panduan Event, Lifecycle dan Hook L4D2

## Bezakan event dan hook

- Game event memberitahu bahawa sesuatu peristiwa permainan berlaku.
- SDKHook membolehkan plugin memintas atau bertindak pada callback entity/player tertentu.
- Forward extension bergantung kepada API extension seperti Left4DHooks.
- Timer menjalankan kerja kemudian; ia bukan pengganti event yang tepat.

Pilih mekanisme berdasarkan data yang diperlukan dan masa callback. Jangan tambah hook global jika event sedia ada sudah mencukupi.

## Kitaran hidup yang perlu difahami

Plugin perlu membezakan plugin startup dan map start, map end/transition, round start dan round end, client connect/put in server/disconnect, entity creation/spawn/removal serta plugin reload/unload.

Tidak semua callback berlaku dalam setiap keadaan. Semak API sebenar dan versi dependency sebelum menggunakan nama event atau signature.

## Cara membina rujukan event

Untuk setiap event, rekod:
- Nama event tepat daripada game event resource.
- Bila ia dipanggil.
- Field dan jenis data.
- Client/entity boleh jadi invalid atau tidak.
- Sama ada callback berlaku sekali atau berulang.
- Hubungan dengan round/map lifecycle.
- Contoh test reproduction.

## Hook safety

- Semak client index masih valid dan in-game.
- Semak entity valid sebelum membaca property.
- Jangan simpan entity index merentasi map tanpa semakan semula.
- Elakkan kerja berat dalam callback yang kerap.
- Jangan ubah state yang sama melalui beberapa hook tanpa koordinasi.
- Unhook resource ketika ia tidak lagi diperlukan.

## Debugging

Gunakan log yang menyatakan nama callback, map/round state dan identifier yang selamat. Jangan spam log setiap frame. Tambah debug toggle melalui ConVar dan matikan secara default pada release.

## Rujukan

- [SourceMod API](https://sm.alliedmods.net/new-api/)
- [Left4DHooks repository](https://github.com/DrAbcHat/Left4DHooks)
- [Valve Developer Community: Left 4 Dead 2](https://developer.valvesoftware.com/wiki/Left_4_Dead_2)
