# Discord Interactions dan Slash Commands

Interactions ialah cara Discord menghantar tindakan pengguna kepada aplikasi, termasuk slash command, button, select menu dan modal.

## 1. Aliran interaction

1. Pengguna menjalankan slash command atau menekan komponen.
2. Discord menghantar payload melalui Gateway atau HTTP endpoint.
3. Aplikasi mengesahkan dan membaca jenis interaction.
4. Aplikasi menghantar initial response atau deferred response.
5. Aplikasi mengemas kini atau mengikuti response menggunakan token interaction.

Dokumentasi Discord menyatakan initial response perlu dihantar dalam **3 saat**; token interaction pula boleh digunakan untuk follow-up selama **15 minit**. Semak semula dokumentasi rasmi kerana had dan butiran boleh berubah.

## 2. Jenis interaction biasa

| Jenis | Kegunaan |
|---|---|
| Application command | Slash command, user command atau message command |
| Message component | Button dan select menu |
| Modal submit | Pengguna menghantar borang modal |
| Autocomplete | Cadangan nilai semasa pengguna menaip pilihan command |

Gunakan command berstruktur dan pilihan typed berbanding membaca keseluruhan mesej teks apabila fungsi sesuai dilaksanakan melalui application command.

## 3. Initial response dan defer

Jika kerja boleh disiapkan serta-merta, hantar response terus. Jika kerja memerlukan panggilan API atau pemprosesan lama, defer dahulu dan kemudian edit/follow-up response.

%%%text
receive interaction
validate command and permissions
if task is quick:
    send initial response
else:
    defer response
    run task
    edit original response or send follow-up
%%%

Defer bukan kebenaran untuk kerja tanpa had. Pastikan proses mempunyai timeout, pengendalian ralat dan maklum balas jika task gagal.

## 4. Semakan permission

Jangan hanya menyembunyikan command daripada pengguna yang tiada akses. Semak permission di backend ketika interaction diterima.

Semak sekurang-kurangnya:
- identiti pengguna;
- guild dan channel jika command terhad kepada server;
- permission atau role yang diperlukan;
- sama ada bot masih mempunyai permission untuk melakukan tindakan;
- sama ada sasaran resource masih wujud.

Permission boleh berubah selepas command didaftarkan. Validasi semasa pelaksanaan tetap diperlukan.

## 5. Components dan custom ID

Button dan select menu biasanya membawa custom_id untuk mengenal pasti tindakan. Jangan letakkan token, password atau data peribadi dalam custom_id. Anggap nilai daripada pengguna sebagai input tidak dipercayai.

Gunakan identifier pendek yang boleh dipetakan kepada state server-side. Validasi semula pemilik tindakan, resource dan hak akses ketika komponen digunakan.

## 6. Gateway dan intents

Gateway intents menentukan kategori event yang diminta oleh bot. Minta intents minimum yang diperlukan. Sesetengah intents dikategorikan sebagai privileged dan memerlukan pengaktifan atau kelulusan mengikut keadaan aplikasi.

Jika bot hanya memerlukan slash command interactions, jangan minta akses kepada kandungan mesej tanpa keperluan jelas.

## 7. Rate limits dan retry

Discord API menggunakan rate limits:
- Baca header rate-limit dan respons 429.
- Hormati tempoh retry_after yang diberikan.
- Elakkan retry tanpa had atau retry serentak pada endpoint sama.
- Gunakan queue untuk kerja massal.
- Simpan log status dan endpoint tanpa mendedahkan token.

Jangan hardcode satu had request global untuk semua endpoint; bucket dan had boleh berbeza.

## 8. Keselamatan token

- Simpan bot token dalam secret manager atau environment yang selamat.
- Jangan commit token, OAuth secret atau data sulit ke Git.
- Jangan cetak header Authorization atau payload sensitif ke log.
- Jika token bocor, reset melalui Developer Portal dan kemas kini deployment.
- Hadkan permission bot ketika proses pemasangan.

## 9. Kesilapan lazim

| Simptom | Punca biasa | Semakan |
|---|---|---|
| Interaction failed | Initial response lambat atau gagal | Pastikan response/defer dalam tempoh dibenarkan |
| Unknown interaction | Token/interaction luput atau response tidak mengikut aliran | Semak masa dan urutan response |
| Missing access/permissions | Bot atau pengguna tiada akses | Semak guild, channel dan permission |
| Command tidak muncul | Command belum didaftarkan atau scope tidak betul | Semak registration dan application scope |
| 429 | Terlalu banyak request | Ikut retry_after dan hadkan concurrency |

## Dokumentasi rasmi

- [Receiving and responding to interactions](https://discord.com/developers/docs/interactions/receiving-and-responding)
- [Application commands](https://discord.com/developers/docs/interactions/application-commands)
- [Gateway](https://discord.com/developers/docs/events/gateway)
- [Rate limits](https://discord.com/developers/docs/topics/rate-limits)
