# SourceMod L4D2: Event dan Hook Patterns

Panduan ini menerangkan perbezaan game event, SDKHooks dan callback plugin. Nama event serta key data perlu disahkan mengikut game dan versi server yang digunakan.

## 1. Kenali tiga mekanisme

| Mekanisme | Kegunaan |
|---|---|
| Game event | Menerima peristiwa permainan seperti kematian pemain atau permulaan round |
| SDKHook | Hook tingkah laku entity tertentu seperti damage atau spawn callback yang disokong |
| Forward / callback extension | Menerima peristiwa khusus daripada SourceMod atau extension seperti Left4DHooks |

Gunakan event rasmi apabila ia sudah menyediakan maklumat yang diperlukan. Gunakan SDKHooks atau extension khusus apabila event biasa tidak mencukupi.

## 2. Hook game event

Contoh event generik `player_death`:

```sourcepawn
public void OnPluginStart()
{
    HookEvent("player_death", Event_PlayerDeath, EventHookMode_Post);
}

public void Event_PlayerDeath(
    Event event,
    const char[] name,
    bool dontBroadcast
)
{
    int userId = event.GetInt("userid");
    int client = GetClientOfUserId(userId);

    if (client <= 0 || !IsClientInGame(client))
    {
        return;
    }

    // Jalankan logik selepas client disahkan.
}
```

Callback menerima object Event. Key seperti `userid` perlu disemak terhadap dokumentasi event sebenar; jangan menganggap setiap event mempunyai key yang sama.

## 3. Pre dan Post

`EventHookMode_Pre` berjalan sebelum event dihantar kepada penerima biasa; `EventHookMode_Post` berjalan selepas event diproses untuk hook itu.

Gunakan Pre hanya apabila perlu mengubah atau menyekat event dan API membenarkannya. Untuk pemerhatian biasa, Post lebih mudah dan mengurangkan risiko mengubah aliran permainan tanpa sengaja.

## 4. Bersihkan hook

Jika hook dipasang secara dinamik atau plugin boleh pause/unload, pastikan ia dibersihkan.

```sourcepawn
public void OnPluginEnd()
{
    UnhookEvent("player_death", Event_PlayerDeath, EventHookMode_Post);
}
```

Jangan pasang hook yang sama berulang kali dalam callback round atau client tanpa menanggalkannya terlebih dahulu. Ini boleh menyebabkan callback berganda.

## 5. SDKHook pada entity

Pola konseptual:
1. Pastikan entity index masih sah.
2. Pasang SDKHook pada jenis callback yang diperlukan.
3. Dalam callback, validasi entity/client sebelum akses property.
4. Unhook apabila tidak lagi diperlukan jika hook dipasang secara manual/dinamik.

```sourcepawn
if (entity > MaxClients && IsValidEntity(entity))
{
    SDKHook(entity, SDKHook_OnTakeDamage, OnEntityTakeDamage);
}
```

Nama callback dan parameter mesti sepadan dengan jenis `SDKHookType` pada API SourceMod yang digunakan. Semak deklarasi sebenar sebelum menyalin contoh callback.

SDKHooks pada entity lazimnya dibersihkan apabila entity dimusnahkan, tetapi plugin masih perlu mengurus state sendiri dan memastikan callback tidak merujuk handle/entity lama.

## 6. Validasi client dan entity

Sebelum memanggil native yang memerlukan client:
- Semak index dalam julat 1 hingga MaxClients.
- Gunakan `IsClientInGame(client)`.
- Bezakan client manusia dengan bot melalui API yang sesuai.
- Semak sama ada client telah disconnect atau map berubah.

Sebelum memanggil native entity:
- Semak `IsValidEntity(entity)`.
- Semak classname atau property tersedia jika perlu.
- Jangan simpan entity index tanpa mempertimbangkan entity boleh dipadam dan index boleh digunakan semula.

Untuk sistem jangka panjang, gunakan EntRef/serial-aware handling apabila sesuai supaya entity baharu tidak disalah anggap sebagai entity lama.

## 7. L4D2 dan extension khusus

Left4DHooks menyediakan forward/native tambahan untuk peristiwa khusus Left 4 Dead 2. Keperluan extension:
- Pastikan extension dimuatkan pada server.
- Semak include yang sepadan dengan versi extension.
- Gunakan native hanya selepas memastikan library/extension tersedia.
- Sediakan fallback atau mesej ralat yang jelas jika dependency tiada.
- Elakkan menganggap event L4D2 ialah event SourceMod universal untuk game lain.

Nama event khusus L4D2, parameter dan timing perlu dirujuk daripada dokumentasi Left4DHooks dan fail event/game yang sepadan.

## 8. Debug event

Untuk mengenal pasti event:
1. Semak nama dan key dalam dokumentasi event.
2. Log event name dan field yang dijangka.
3. Uji pada map dan keadaan yang mencetuskan event.
4. Bezakan event yang tidak berlaku daripada callback yang tidak dipasang.
5. Matikan log debug selepas punca ditemui.

Jangan spam log pada setiap frame atau setiap paket; ia boleh menjejaskan prestasi dan menenggelamkan mesej penting.

## 9. Masalah lazim

| Masalah | Punca yang mungkin |
|---|---|
| Callback tidak dipanggil | Nama event salah, hook lewat, game event tidak tercetus |
| Client index 0 | UserID tidak sah atau client sudah disconnect |
| Callback berganda | Hook dipasang berulang kali |
| Invalid entity | Entity telah dipadam atau index lama digunakan |
| Native not found | Extension tiada, versi include tidak sepadan atau dependency belum dimuatkan |
| Server crash | Parameter callback salah, akses entity/client tanpa validasi atau memory/handle misuse |

## 10. Rujukan rasmi

- [SourceMod Scripting API](https://sm.alliedmods.net/new-api/)
- [HookEvent](https://sm.alliedmods.net/new-api/events/HookEvent)
- [SDKHook](https://sm.alliedmods.net/new-api/sdkhooks/SDKHook)
- [AlliedModders Wiki](https://wiki.alliedmods.net/)
- [Left4DHooks](https://github.com/fbef0102/L4D1_2-Plugins)

> SourcePawn signatures dan event fields mesti disemak pada include/API yang benar-benar dipasang di server. Jangan anggap contoh ringkas ini menggantikan semakan compile dan ujian server.
