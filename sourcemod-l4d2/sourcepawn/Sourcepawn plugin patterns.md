# SourcePawn: Corak Plugin dan Pengurusan Lifecycle

SourcePawn digunakan untuk membina plugin SourceMod. Plugin berinteraksi dengan server melalui natives, forwards, events, hooks, commands dan ConVars. Pastikan include serta extension yang digunakan tersedia pada server.

## 1. Struktur plugin

%%%sourcepawn
#include <sourcemod>

public Plugin myinfo =
{
    name = "Contoh",
    author = "Developer",
    description = "Contoh struktur plugin",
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
%%%

OnPluginStart() dipanggil apabila plugin sudah dimuatkan dan rujukan luaran yang diketahui tersedia. Ia tempat biasa untuk mendaftarkan command, ConVar dan event hook.

## 2. Command dan validasi client

Command boleh dipanggil oleh client atau server console. Jangan anggap parameter client sentiasa nombor pemain yang sah.

%%%sourcepawn
public Action Command_Status(int client, int args)
{
    if (client == 0)
    {
        ReplyToCommand(client, "Command ini memerlukan pemain.");
        return Plugin_Handled;
    }

    if (!IsClientInGame(client))
    {
        return Plugin_Handled;
    }

    ReplyToCommand(client, "Status tersedia.");
    return Plugin_Handled;
}
%%%

Untuk command yang menyokong server console, cipta aliran berasingan bagi client == 0 dan gunakan log/ReplyToCommand mengikut kesesuaian.

## 3. Events

Event sesuai apabila game menghantar peristiwa bernama tertentu. Pastikan nama event dan nama property sepadan dengan dokumentasi permainan.

%%%sourcepawn
public void OnPluginStart()
{
    HookEvent("player_death", Event_PlayerDeath);
}

public void Event_PlayerDeath(Event event, const char[] name, bool dontBroadcast)
{
    int victim = GetClientOfUserId(event.GetInt("userid"));
    if (victim <= 0 || !IsClientInGame(victim))
    {
        return;
    }

    // Jalankan logik selepas victim disahkan.
}
%%%

Event user ID tidak boleh dianggap sebagai client index. Tukarkan menggunakan fungsi sesuai dan sahkan hasilnya.

## 4. ConVars

ConVar membolehkan operator server mengubah tingkah laku plugin tanpa kompilasi semula. Tetapkan default, description dan batas nilai dengan jelas.

%%%sourcepawn
ConVar gCvarEnabled;

public void OnPluginStart()
{
    gCvarEnabled = CreateConVar(
        "sm_example_enabled",
        "1",
        "Aktifkan fungsi contoh",
        FCVAR_NOTIFY,
        true, 0.0,
        true, 1.0
    );
}
%%%

Baca nilai ConVar ketika diperlukan atau gunakan hook perubahan untuk menyegerakkan state dalaman. Jangan gunakan nama ConVar yang bertindih dengan plugin lain.

## 5. Timer dan callback

Timer berguna untuk kerja tertangguh atau berulang. Simpan handle jika perlu membatalkan timer apabila state berubah.

%%%sourcepawn
Handle g_Timer = null;

public void StartExampleTimer()
{
    if (g_Timer != null)
    {
        delete g_Timer;
    }

    g_Timer = CreateTimer(5.0, Timer_Example);
}

public Action Timer_Example(Handle timer)
{
    if (timer == g_Timer)
    {
        g_Timer = null;
    }

    // Semak state semasa sebelum bertindak.
    return Plugin_Stop;
}
%%%

Jangan gunakan client index yang disimpan lama tanpa semakan semula. Slot pemain boleh digunakan oleh client lain selepas pemain asal disconnect.

## 6. Entity dan client

Bezakan:
- Client index: slot pemain pada server.
- User ID: identifier pemain dalam event tertentu.
- Entity index: objek dalam entity list game.
- Handle: rujukan kepada resource yang diurus oleh SourceMod.

Sebelum memanggil native pada client atau entity, sahkan ia masih sah dan masih dalam state yang diperlukan. Fungsi validasi tepat bergantung kepada jenis objek dan API.

## 7. Include dan extension

Include menyediakan deklarasi API semasa kompilasi. Include sahaja tidak membuktikan extension yang diperlukan sudah dipasang atau dimuatkan pada server.

Contoh:
- sourcemod: API asas SourceMod.
- sdktools: fungsi SDKTools.
- sdkhooks: hook pada entity/client.
- left4dhooks: fungsi dan hook khusus Left 4 Dead 2.

Catat dependency plugin dan semak versi extension pada server pembangunan sebelum release.

## 8. Cleanup dan unload

SourceMod mengurus pelepasan resource plugin ketika plugin di-unload. Namun, logik plugin tetap perlu menamatkan kerja yang tidak lagi diperlukan ketika fungsi dinyahaktifkan atau map berubah.

Amalan baik:
- Simpan handle timer apabila perlu dibatalkan.
- Elakkan callback menggunakan state yang sudah tidak sah.
- Unhook event atau hook dinamik apabila fungsinya dimatikan.
- Jangan cipta timer berulang tanpa kawalan.
- Gunakan OnPluginEnd() untuk cleanup khusus yang diperlukan oleh reka bentuk plugin; bukan semua handle perlu ditutup secara manual.

## 9. Compile dan debug

%%%text
addons/sourcemod/scripting/plugin.sp
addons/sourcemod/scripting/include/
addons/sourcemod/plugins/plugin.smx
%%%

Compile fail .sp menggunakan compiler SourcePawn yang sepadan dengan versi SourceMod. Baca nombor baris dan mesej compiler, bukan hanya baris terakhir.

Untuk runtime:
- Semak log SourceMod dan server.
- Tambah log diagnostik yang tidak mendedahkan data sensitif.
- Uji ketika map change, player disconnect dan plugin reload.
- Uji keadaan tanpa pemain serta keadaan ramai pemain.

## Dokumentasi rasmi

- [SourceMod API Reference](https://sm.alliedmods.net/new-api/)
- [RegConsoleCmd](https://sm.alliedmods.net/new-api/console/RegConsoleCmd)
- [OnPluginEnd](https://sm.alliedmods.net/new-api/sourcemod/OnPluginEnd)
- [SourceMod Wiki](https://wiki.alliedmods.net/)
