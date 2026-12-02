# Pengurusan Timer, Handle dan Lifetime Entity

Banyak runtime error SourceMod berlaku kerana callback dipanggil selepas client disconnect, entity dipadam, map berubah atau handle sudah ditutup. Dokumen ini memberi pola untuk mengurus lifetime resource.

## 1. Prinsip ownership

Bagi setiap timer, handle dan hook, jawab:
- Siapa menciptanya?
- Adakah ia one-shot atau repeating?
- Bila ia sepatutnya berhenti?
- Siapa membatalkannya?
- Adakah callback boleh berlaku selepas state owner berubah?
- Apa yang berlaku ketika map transition atau plugin unload?

Jangan cipta timer baru setiap kali event berlaku tanpa menyemak sama ada timer sebelumnya masih aktif.

## 2. Simpan dan batalkan timer

Contoh pola timer yang dipegang oleh plugin:

~~~sourcepawn
Handle g_UpdateTimer = null;

void StartUpdateTimer()
{
    if (g_UpdateTimer != null)
    {
        return;
    }

    g_UpdateTimer = CreateTimer(5.0, Timer_Update, 0, TIMER_REPEAT);
}

void StopUpdateTimer()
{
    if (g_UpdateTimer != null)
    {
        KillTimer(g_UpdateTimer);
        g_UpdateTimer = null;
    }
}

public Action Timer_Update(Handle timer, any data)
{
    if (timer != g_UpdateTimer)
    {
        return Plugin_Stop;
    }

    if (!IsServerProcessing())
    {
        g_UpdateTimer = null;
        return Plugin_Stop;
    }

    // Semak state plugin sebelum melakukan kerja.
    return Plugin_Continue;
}
~~~

Contoh ini menunjukkan ownership asas. Semak signature native timer dan flags pada SourceMod version yang digunakan. Jika timer tamat sendiri, pastikan variable global tidak terus dianggap menunjuk kepada timer aktif. Tetapkan state global sebelum mengembalikan Plugin_Stop.

## 3. Map transition

Resource yang berkaitan dengan map perlu diurus ketika map berakhir atau bermula. Jangan menganggap entity index, model precache state atau timer map lama masih sah selepas transition.

- Gunakan callback map lifecycle untuk reset map state.
- Simpan timer map-scoped dengan jelas.
- Tentukan sama ada timer patut berhenti pada map change.
- Jangan gunakan TIMER_FLAG_NO_MAPCHANGE tanpa memahami kesannya.
- Uji round restart dan map change berulang kali.

## 4. Client lifetime

Event game sering memberi UserID, sedangkan native client memerlukan client index. Tukar UserID menggunakan GetClientOfUserId dan semak hasilnya.

~~~sourcepawn
int client = GetClientOfUserId(userId);

if (client <= 0 || client > MaxClients || !IsClientInGame(client))
{
    return;
}
~~~

Client index boleh digunakan semula selepas pemain disconnect. Jika kerja tertangguh melalui timer, simpan UserID dan dapatkan client semula apabila callback berlaku, kemudian semak IsClientInGame. Jangan mempercayai client index lama tanpa validation.

## 5. Entity lifetime

Entity index boleh digunakan semula selepas entity dipadam. Untuk kerja tertangguh:
- semak IsValidEntity sebelum mengakses entity;
- semak classname jika jenis entity penting;
- gunakan EntRef atau serial-aware reference apabila sesuai;
- invalidasi reference apabila entity dimusnahkan;
- jangan simpan offset/property tanpa memahami entity class.

## 6. Plugin unload

Dalam OnPluginEnd:
- hentikan timer yang dimiliki plugin;
- unhook event yang dipasang secara manual;
- unhook SDKHook jika lifecycle memerlukannya;
- tutup handle yang masih dimiliki;
- hentikan kerja asynchronous;
- kosongkan global state.

Pastikan cleanup selamat dipanggil apabila resource sudah tiada. Jangan menutup handle yang telah ditutup oleh callback atau sistem tanpa menyemak ownership.

## 7. Concurrency dan callback

SourcePawn callbacks lazimnya diproses pada game/server thread, tetapi urutan event masih boleh menyebabkan state berubah sebelum timer atau callback berikutnya dijalankan. Jangan menganggap state tidak berubah hanya kerana tiada thread parallel yang anda cipta.

Setiap callback perlu:
1. semak plugin state;
2. semak client/entity reference;
3. semak permission/ownership;
4. jalankan operasi;
5. kemas kini state dan hentikan timer jika syarat tamat dipenuhi.

## 8. Bug yang perlu diuji

- [ ] Client disconnect ketika timer berjalan.
- [ ] Client reconnect dan mendapat index yang sama.
- [ ] Entity dipadam sebelum callback.
- [ ] Map berubah ketika repeating timer aktif.
- [ ] Plugin unload ketika menu/timer aktif.
- [ ] ConVar dimatikan ketika timer masih berjalan.
- [ ] Event diterima dua kali dengan cepat.
- [ ] Server restart dengan config lama.

## Rujukan rasmi

- [SourceMod Timers API](https://sm.alliedmods.net/new-api/timers)
- [SourceMod Handles API](https://sm.alliedmods.net/new-api/handles)
- [SourceMod Clients API](https://sm.alliedmods.net/new-api/clients)
- [SourceMod SDKHooks API](https://sm.alliedmods.net/new-api/sdkhooks)
