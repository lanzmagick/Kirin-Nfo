# Struktur dan Lifecycle Plugin SourceMod

Plugin SourceMod ialah fail SourcePawn yang dikompil menjadi .smx. Struktur yang jelas mengurangkan callback berulang, resource bocor dan masalah selepas map transition.

## 1. Struktur projek yang disyorkan

~~~text
my-plugin/
  addons/
    sourcemod/
      scripting/
        my_plugin.sp
        include/
          my_plugin/
            helpers.inc
      plugins/
      configs/
  docs/
  tests/
  README.md
  CHANGELOG.md
~~~

Struktur repository boleh berbeza. Dalam server sebenar, fail .smx diletakkan dalam addons/sourcemod/plugins; fail konfigurasi plugin lazimnya diletakkan dalam cfg/sourcemod jika plugin menggunakannya.

Jangan commit binary .smx sebagai satu-satunya source. Simpan .sp, custom .inc, changelog dan langkah compile supaya plugin boleh dibina semula.

## 2. Skeleton plugin

~~~sourcepawn
#include <sourcemod>
#include <sdktools>

public Plugin myinfo =
{
    name = "Example Plugin",
    author = "Author",
    description = "Contoh struktur plugin",
    version = "1.0.0",
    url = ""
};

ConVar g_Enable;
Handle g_Timer = null;

public void OnPluginStart()
{
    g_Enable = CreateConVar(
        "sm_example_enabled",
        "1",
        "Aktifkan fungsi contoh",
        FCVAR_NOTIFY,
        true,
        0.0,
        true,
        1.0
    );

    AutoExecConfig(true, "example_plugin");
    RegAdminCmd("sm_example_status", Command_Status, ADMFLAG_GENERIC);
}

public void OnPluginEnd()
{
    if (g_Timer != null)
    {
        delete g_Timer;
        g_Timer = null;
    }
}

public Action Command_Status(int client, int args)
{
    ReplyToCommand(client, "[Example] Plugin aktif.");
    return Plugin_Handled;
}
~~~

Skeleton ini hanya menunjukkan bentuk asas. Tambahkan library seperti Left4DHooks atau SDKHooks hanya jika fungsi plugin memerlukannya. Semak signature setiap native dengan include dan API server yang sebenar.

## 3. Lifecycle penting

| Callback | Kegunaan umum |
|---|---|
| AskPluginLoad2 | Semak dependency awal dan expose native/feature jika perlu |
| OnPluginStart | Daftar ConVar, command, event dan config |
| OnConfigsExecuted | Bertindak selepas konfigurasi server dieksekusi |
| OnMapStart | Persediaan khusus map seperti state dan precache yang diperlukan |
| OnMapEnd | Bersihkan state/timer yang terikat pada map |
| OnClientPutInServer | Sediakan state client selepas masuk server |
| OnClientDisconnect | Bersihkan state yang dimiliki client |
| OnPluginEnd | Lepaskan resource dan hook yang diurus plugin |

Jangan meletakkan semua kerja pada OnPluginStart. Map berubah tanpa plugin dimuat semula; pemain juga boleh connect/disconnect berkali-kali.

## 4. Pisahkan modul

Bagi plugin yang semakin besar, bahagikan kepada:
- config.inc: ConVar dan load settings;
- commands.inc: command handler;
- events.inc: HookEvent dan callbacks;
- player_state.inc: state setiap client;
- timers.inc: scheduled tasks;
- l4d2.inc: helper dan integrasi khusus L4D2.

Gunakan include guard atau corak import yang konsisten. Elakkan global state diduplikasi dalam beberapa include.

## 5. Config dan ConVar

Gunakan CreateConVar untuk pilihan runtime yang boleh dilaras server. Gunakan AutoExecConfig untuk menghasilkan atau memuat fail config. Beri default yang selamat, description jelas dan had minimum/maksimum jika nilai perlu dibatasi.

Perubahan ConVar boleh dipantau melalui HookConVarChange. Callback perubahan perlu mengemas kini state dengan selamat dan tidak memasang hook/timer berganda.

## 6. Dependency

Jika plugin memerlukan extension:
- Nyatakan keperluan dalam README.
- Semak library tersedia melalui fungsi/API SourceMod yang sesuai.
- Gunakan AskPluginLoad2 atau mekanisme dependency yang sesuai.
- Berikan mesej ralat yang menerangkan dependency hilang.
- Jangan terus memanggil native yang belum tersedia.

Untuk Left4DHooks, include dan extension di server perlu serasi. Include sahaja tidak bermaksud extension sudah dimuatkan.

## 7. Resource ownership

Setiap timer, menu, handle, hook, SDKHook dan callback perlu mempunyai pemilik serta masa cleanup. Catat:
- bila resource dibuat;
- siapa boleh mengubahnya;
- bila ia dibatalkan;
- apa berlaku ketika map berubah;
- apa berlaku ketika plugin unload.

Elakkan callback timer yang menggunakan client/entity index lama tanpa validasi semula.

## 8. Prinsip reka bentuk

- Satu callback menjalankan satu tanggungjawab utama.
- Gunakan helper untuk operasi berulang.
- Nama ConVar dan command mempunyai prefix unik.
- State client dikosongkan pada disconnect.
- Entity dirujuk dengan mekanisme yang sesuai untuk lifetime-nya.
- Log hanya maklumat yang berguna.
- Jangan gunakan OnGameFrame untuk kerja yang boleh dibuat melalui event atau timer.

## Rujukan rasmi

- [SourceMod Scripting API](https://sm.alliedmods.net/new-api/)
- [SourceMod Scripting Wiki](https://wiki.alliedmods.net/Category:SourceMod_Scripting)
- [OnPluginStart](https://sm.alliedmods.net/new-api/sourcemod/OnPluginStart)
- [AutoExecConfig](https://sm.alliedmods.net/new-api/sourcemod/AutoExecConfig)
