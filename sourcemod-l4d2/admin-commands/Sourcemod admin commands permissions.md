# SourceMod: Admin Commands dan Permission

Panduan ini menerangkan cara mendaftarkan command pentadbir, membaca argumen dan mengawal akses. Contoh command di sini tidak melakukan tindakan merosakkan pada server.

## 1. RegAdminCmd berbanding RegConsoleCmd

- `RegAdminCmd` mendaftarkan command yang memerlukan admin flag.
- `RegConsoleCmd` mendaftarkan command tanpa pemeriksaan admin flag automatik.
- `RegServerCmd` mendaftarkan command yang hanya digunakan server console.

Untuk operasi pentadbir seperti konfigurasi gameplay atau pengurusan server, gunakan `RegAdminCmd` dengan flag minimum yang sesuai.

## 2. Contoh command admin

```sourcepawn
public void OnPluginStart()
{
    RegAdminCmd(
        "sm_statusinfo",
        Command_StatusInfo,
        ADMFLAG_GENERIC,
        "Paparkan status ringkas plugin."
    );
}

public Action Command_StatusInfo(int client, int args)
{
    ReplyToCommand(client, "[SM] Plugin aktif.");
    return Plugin_Handled;
}
```

SourceMod memeriksa admin access sebelum callback command admin dijalankan. Flag `ADMFLAG_GENERIC` ialah contoh; pilih flag yang paling kecil skopnya dan sesuai dengan kes penggunaan.

## 3. Baca argumen

```sourcepawn
public Action Command_Example(int client, int args)
{
    if (args < 1)
    {
        ReplyToCommand(client, "[SM] Usage: sm_example <nama>");
        return Plugin_Handled;
    }

    char name[64];
    GetCmdArg(1, name, sizeof(name));

    ReplyToCommand(client, "[SM] Nilai diterima: %s", name);
    return Plugin_Handled;
}
```

Argumen bermula pada indeks 1; indeks 0 ialah nama command. Gunakan buffer yang cukup dan semak bilangan argumen sebelum membacanya.

## 4. Admin flags

SourceMod menyediakan flag seperti:
- `ADMFLAG_GENERIC`
- `ADMFLAG_KICK`
- `ADMFLAG_BAN`
- `ADMFLAG_SLAY`
- `ADMFLAG_CHANGEMAP`
- `ADMFLAG_CONFIG`
- `ADMFLAG_CHAT`
- `ADMFLAG_VOTE`

Senarai dan bit sebenar hendaklah disemak dalam include/API versi yang digunakan. Jangan memberikan flag luas seperti root jika command hanya memerlukan permission biasa.

## 5. Command override

Admin command boleh disesuaikan melalui konfigurasi SourceMod seperti `admin_overrides.cfg`. Ini membolehkan server owner mengubah akses command tanpa menukar kod plugin.

Jangan menganggap nama flag custom atau override tersedia secara automatik. Semak konfigurasi admin dan dokumentasi SourceMod.

## 6. Client console berbanding server console

Command yang dipanggil dari server console boleh mempunyai `client == 0`. Oleh itu:
- Jangan panggil `IsClientInGame(0)`.
- Jangan menggunakan native yang memerlukan client tanpa semakan.
- Untuk command yang hanya sesuai untuk pemain, berikan mesej bahawa ia mesti dijalankan dalam permainan.
- Pastikan reply sesuai untuk sumber command.

## 7. Sasaran pemain

Apabila command mengambil sasaran pemain:
- Gunakan API target processing SourceMod seperti `ProcessTargetString`.
- Hormati target immunity dan rules admin.
- Semak hasil target processing sebelum menggunakan client index.
- Jangan gunakan nama input terus sebagai client index.
- Ambil kira pemain boleh disconnect semasa proses berjalan.

Untuk command yang mengubah keadaan pemain, log tindakan admin dan gunakan permission yang khusus.

## 8. Reply dan logging

Gunakan `ReplyToCommand` untuk maklum balas kepada pemanggil. Gunakan `ShowActivity` atau `LogAction` bagi tindakan admin yang patut kelihatan atau direkodkan mengikut polisi server.

Jangan log maklumat sensitif pemain yang tidak diperlukan.

## 9. Masalah lazim

| Gejala | Punca |
|---|---|
| Command tidak muncul | Plugin tidak loaded, compile error atau nama bertindih |
| Player mendapat access denied | Admin flag atau override tidak sepadan |
| Command berjalan dari server console tetapi crash | Callback menganggap client sentiasa lebih 0 |
| Argumen terpotong | Buffer terlalu kecil atau parsing tidak sesuai |
| Target salah | Input target tidak diproses dengan API sasaran |
| Command tidak boleh digunakan | Case-sensitive, command/convar clash atau permission |

## Rujukan rasmi

- [RegAdminCmd](https://sm.alliedmods.net/new-api/console/RegAdminCmd)
- [SourceMod Console API](https://sm.alliedmods.net/new-api/console)
- [SourceMod Admin API](https://sm.alliedmods.net/new-api/admin)
- [SourceMod Scripting API](https://sm.alliedmods.net/new-api/)
