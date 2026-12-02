# Kamus SourceMod dan Left 4 Dead 2

- **SourceMod:** Platform plugin server untuk permainan berasaskan Source Engine.
- **SourcePawn:** Bahasa skrip untuk menulis plugin SourceMod.
- **Plugin:** Fail skrip yang dimuatkan SourceMod untuk menambah fungsi server.
- **Include (.inc):** Fail deklarasi yang membekalkan fungsi, enum, constant dan native.
- **Native:** Fungsi yang disediakan oleh SourceMod atau extension.
- **Forward:** Mekanisme memanggil plugin lain apabila event atau fungsi berlaku.
- **Event:** Pemberitahuan apabila kejadian permainan berlaku.
- **Hook:** Pautan kepada fungsi atau event untuk memerhati atau mengubah tingkah laku.
- **Timer:** Callback yang dijalankan selepas tempoh tertentu atau berulang.
- **Handle:** Rujukan kepada sumber seperti timer, menu atau objek plugin.
- **ConVar:** Console variable untuk konfigurasi plugin atau server.
- **Command:** Arahan console atau chat yang boleh didaftarkan plugin.
- **Admin flag:** Tahap kebenaran pentadbir untuk menjalankan arahan.
- **Client index:** Indeks pemain dalam server semasa; bukan pengenal kekal.
- **Entity:** Objek permainan yang diurus oleh engine.
- **Entity index:** Nombor yang mengenal pasti entity semasa.
- **Left4DHooks:** Extension yang menyediakan hook dan fungsi khusus Left 4 Dead.
- **Multi-Colors:** Include untuk mesej berwarna dalam chat SourceMod.
- **Horde:** Serangan kumpulan infected ke arah survivor.
- **Special Infected (SI):** Infected khas seperti Smoker, Boomer, Hunter, Charger, Spitter dan Jockey.
- **Tank:** Special Infected besar dengan ketahanan dan serangan tinggi.
- **Witch:** Infected khas yang biasanya pasif sehingga diganggu.
- **Compile error:** Ralat yang menghalang SourcePawn daripada dikompil.
- **Runtime error:** Ralat ketika plugin sedang berjalan.
- **In-game UX:** Cara pemain memahami, memilih dan menerima maklum balas melalui menu, chat, hint atau HUD plugin.
- **Menu:** Antara muka pilihan interaktif yang disediakan SourceMod untuk client.
- **Panel:** Antara muka teks/pilihan ringkas yang dipaparkan kepada client.
- **HUD:** Paparan status sementara pada skrin permainan.
- **Localization:** Pemisahan teks pemain daripada kod supaya plugin boleh menggunakan bahasa berlainan.

## Istilah event dan hook
- **HookEvent:** Fungsi SourceMod untuk mendaftarkan callback bagi game event.
- **EventHookMode:** Mod callback event seperti Pre atau Post.
- **SDKHook:** API untuk memasang hook pada entity bagi callback yang disokong.
- **SDKUnhook:** Fungsi menanggalkan SDKHook yang dipasang.
- **Callback:** Fungsi yang dipanggil apabila event atau hook tertentu berlaku.
- **UserID:** Pengenal pemain yang digunakan game event; perlu ditukar kepada client index sebelum memanggil native client.
- **EntRef:** Rujukan entity berasaskan serial yang membantu mengelakkan penggunaan entity index lama selepas entity diganti.

## Istilah plugin engineering
- **OnPluginStart:** Forward yang dipanggil apabila plugin selesai diinisialisasi dan external reference yang diketahui telah diselesaikan.
- **OnPluginEnd:** Forward ketika plugin hendak ditanggalkan.
- **AutoExecConfig:** Native untuk menentukan config file yang dilaksanakan selepas plugin dimuatkan.
- **spcomp:** Compiler SourcePawn yang menghasilkan fail .smx.
- **.smx:** Fail plugin yang dimuatkan oleh SourceMod.
- **Resource cleanup:** Proses menghentikan timer, menanggalkan hook dan melepaskan handle.
- **Map transition:** Peralihan daripada satu map kepada map lain, yang boleh menukar lifetime entity dan state map.

## Istilah VPK dan addon
- **VPK (Valve Pak):** Format arkib untuk membungkus kandungan permainan Source Engine.
- **addoninfo.txt:** Fail KeyValues yang menyediakan metadata addon.
- **addonSteamAppID:** Medan metadata untuk mengenal pasti permainan sasaran addon.
- **VPK tool:** Utiliti untuk membuat, membaca atau mengekstrak VPK.
- **Addon root:** Direktori asas yang mengandungi addoninfo.txt dan direktori aset.
- **.vpk:** Fail arkib add-on; bukan plugin SourceMod.
- **Authoring Tools:** Tool rasmi/berkaitan game untuk membina dan menerbitkan kandungan.
