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

## Istilah event dan hook
- **HookEvent:** Fungsi SourceMod untuk mendaftarkan callback bagi game event.
- **EventHookMode:** Mod callback event seperti Pre atau Post.
- **SDKHook:** API untuk memasang hook pada entity bagi callback yang disokong.
- **SDKUnhook:** Fungsi menanggalkan SDKHook yang dipasang.
- **Callback:** Fungsi yang dipanggil apabila event atau hook tertentu berlaku.
- **UserID:** Pengenal pemain yang digunakan game event; perlu ditukar kepada client index sebelum memanggil native client.
- **EntRef:** Rujukan entity berasaskan serial yang membantu mengelakkan penggunaan entity index lama selepas entity diganti.
