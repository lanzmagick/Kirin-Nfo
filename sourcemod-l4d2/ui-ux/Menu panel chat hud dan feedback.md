# Menu, Panel, Chat, HUD dan Feedback SourceMod

## Pilih saluran UI yang betul

| Saluran | Sesuai untuk | Elakkan |
|---|---|---|
| Menu | Pilihan terhad dan tindakan berperingkat | Menyembunyikan command penting sahaja dalam menu |
| Panel | Maklumat ringkas atau pilihan statik | Senarai terlalu panjang tanpa pagination |
| Chat | Pengesahan tindakan dan mesej ringkas | Spam setiap tick atau setiap pemain |
| Hint text | Peringatan sementara | Maklumat kritikal yang cepat hilang |
| HUD | Status yang perlu kelihatan ketika bermain | Menutup crosshair atau maklumat penting lain |

## Prinsip menu

- Tajuk menu menerangkan tujuan, bukan nama dalaman plugin.
- Label pilihan menyatakan hasil tindakan.
- Sediakan Back, Cancel atau Exit untuk aliran bertingkat.
- Susun pilihan paling lazim dahulu.
- Paparkan status permission dengan jelas.
- Semak permission semula apabila tindakan dipilih.
- Jangan anggap nombor item sentiasa sama jika menu boleh berubah.

## Contoh menu ringkas

    public void OpenToolsMenu(int client)
    {
        if (!IsClientInGame(client))
            return;

        Menu menu = new Menu(ToolsMenuHandler);
        menu.SetTitle("Kirin Tools");
        menu.AddItem("status", "View status");
        menu.AddItem("refresh", "Refresh data");
        menu.ExitButton = true;
        menu.Display(client, 20);
    }

    public int ToolsMenuHandler(Menu menu, MenuAction action, int client, int item)
    {
        if (action == MenuAction_Select && IsClientInGame(client))
        {
            char info[32];
            menu.GetItem(item, info, sizeof(info));

            if (StrEqual(info, "status"))
                ReplyToCommand(client, "Status requested.");
            else if (StrEqual(info, "refresh"))
                ReplyToCommand(client, "Refresh requested.");
        }
        else if (action == MenuAction_End)
        {
            delete menu;
        }

        return 0;
    }

Kod ini menunjukkan corak asas sahaja. Tambahkan semakan permission, cooldown, state server dan error path sebelum digunakan pada server awam.

## HUD dan feedback

- Gunakan HUD untuk state yang perlu dilihat berulang kali, bukan log aktiviti.
- Elakkan mengemas kini teks terlalu kerap jika kandungan tidak berubah.
- Jangan hantar mesej global untuk tindakan seorang pemain.
- Bagi tindakan berjaya, nyatakan hasil; bagi kegagalan, beri sebab dan langkah seterusnya.
- Gunakan log server untuk diagnosis teknikal; jangan dedahkan stack atau data sensitif kepada pemain.

## Resource lifecycle

Menu perlu ditamatkan pada callback yang betul. Timer, HUD state dan handle yang dibuat oleh plugin perlu mempunyai pemilik dan cleanup ketika map change atau plugin unload. Rujuk [pengurusan timer, handle dan entity](../plugin-architecture/Pengurusan%20timer%20handle%20dan%20lifetime%20entity.md).

## Ujian

- [ ] Client disconnect semasa menu terbuka.
- [ ] Menu tamat tempoh.
- [ ] Plugin reload semasa timer/HUD aktif.
- [ ] Permission berubah selepas menu dibuka.
- [ ] Pemain memilih item berulang kali.
- [ ] Dua pemain membuka menu serentak.
- [ ] Teks panjang dan localization diuji.
