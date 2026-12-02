# Panduan SourceMod dan SourcePawn untuk Left 4 Dead 2

Dokumen ini ialah rujukan asas membina plugin server L4D2 menggunakan SourceMod dan SourcePawn.

## 1. Komponen

- **SourceMod**: framework plugin server.
- **SourcePawn**: bahasa untuk menulis plugin.
- **Metamod:Source**: lapisan plugin yang memuatkan SourceMod.
- **Left4DHooks**: extension/include yang menyediakan hook dan fungsi khusus L4D2.
- **SDKTools/SDKHooks**: fungsi tambahan untuk berinteraksi dengan engine.

Pastikan versi SourceMod, Metamod dan extension sepadan dengan server.

## 2. Struktur plugin

```text
addons/sourcemod/
├── plugins/
├── scripting/
│   ├── my_plugin.sp
│   └── include/
└── translations/
```

Fail `.sp` ialah source. Fail `.smx` ialah plugin yang telah dikompilasi dan biasanya diletakkan dalam folder `plugins/`.

## 3. Plugin minimum

```sourcepawn
#include <sourcemod>

public Plugin myinfo =
{
    name = "Contoh Plugin",
    author = "Developer",
    description = "Plugin contoh untuk L4D2",
    version = "1.0.0"
};

public void OnPluginStart()
{
    RegConsoleCmd("sm_test", Command_Test);
}

public Action Command_Test(int client, int args)
{
    ReplyToCommand(client, "Plugin aktif.");
    return Plugin_Handled;
}
```

Compile menggunakan compiler SourcePawn yang sepadan dengan SourceMod server.

## 4. Event dan hook

Pilih event atau hook berdasarkan tindakan yang hendak dikesan. Jangan menganggap nama event daripada game lain sama dengan L4D2.

Amalan:
- semak dokumentasi event L4D2;
- sahkan entity/client masih valid sebelum digunakan;
- elakkan kerja berat dalam callback yang kerap dipanggil;
- unregister timer, hook dan handle apabila plugin ditutup;
- elakkan memanggil fungsi entity pada entity yang sudah dibuang.

## 5. Client dan entity validation

Sebelum menggunakan client:
- pastikan indeks berada dalam julat;
- pastikan client sedang connected;
- semak in-game jika operasi memerlukan client berada dalam game;
- semak team dan status hidup jika berkaitan.

Untuk entity, semak entity index dan classname sebelum membaca property atau memanggil fungsi.

## 6. Timer dan resource

Simpan handle timer apabila perlu membatalkan timer. Elakkan timer berulang yang tidak pernah dihentikan. Tutup handle dan bersihkan state apabila map bertukar atau plugin unload.

## 7. Debugging

- semak log server;
- tambah log sementara pada callback penting;
- compile dengan warning diperhatikan;
- uji pada server pembangunan dahulu;
- uji map change, player disconnect dan round restart;
- uji beberapa pemain serentak.

Jangan menguji plugin baru terus pada server awam tanpa backup dan cara rollback.

## 8. Rujukan rasmi

- [SourceMod Documentation](https://wiki.alliedmods.net/Category:SourceMod_Scripting)
- [SourcePawn API](https://sm.alliedmods.net/new-api/)
- [Left4DHooks](https://forums.alliedmods.net/showthread.php?t=321696)
- [AlliedModders Wiki](https://wiki.alliedmods.net/)
