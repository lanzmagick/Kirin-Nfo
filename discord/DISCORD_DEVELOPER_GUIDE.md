# Panduan Discord API dan Bot

Dokumen ini ialah pengenalan teknikal untuk membina bot Discord dan integrasi aplikasi melalui Discord API.

## 1. Komponen utama

- **Application**: identiti aplikasi yang dibuat dalam Discord Developer Portal.
- **Bot user**: akaun bot yang menyertai server.
- **Gateway**: sambungan WebSocket untuk menerima event masa nyata.
- **REST API**: operasi seperti menghantar mesej, mengurus channel dan mendapatkan maklumat.
- **Interactions**: slash command, button, select menu dan modal.
- **OAuth2**: proses kebenaran dan pemasangan aplikasi.

## 2. Membuat bot

1. Buka [Discord Developer Portal](https://discord.com/developers/applications).
2. Cipta Application.
3. Tambah Bot jika fungsi memerlukan bot user.
4. Simpan token sebagai rahsia; token tidak boleh dimasukkan ke Git.
5. Tetapkan intents yang benar-benar diperlukan.
6. Gunakan OAuth2 URL Generator atau installation settings untuk memasang bot dengan scope dan permission minimum.

Token bot ialah rahsia penuh. Jika terdedah, reset token segera.

## 3. Gateway intents

Intent menentukan jenis event yang bot boleh terima. Sesetengah privileged intents perlu diaktifkan dalam Developer Portal dan mungkin memerlukan kelulusan untuk aplikasi tertentu.

Jangan meminta semua intents secara automatik. Pilih yang diperlukan, contohnya guild event atau message content hanya apabila ciri bot memerlukannya.

## 4. Slash command dan interactions

Slash command ditakrifkan dengan nama, description dan pilihan input. Interactions perlu dijawab dalam had masa Discord; jika kerja mengambil masa lebih lama, defer response dahulu kemudian edit/follow-up.

Reka command dengan:
- nama yang ringkas dan konsisten;
- permission yang sesuai;
- validasi input;
- mesej ralat yang boleh difahami;
- semakan sama ada pengguna dibenarkan menjalankan tindakan.

## 5. Rate limits

Discord menggunakan rate limits. Jangan anggap semua endpoint mempunyai had yang sama.

- Hormati header dan response rate-limit.
- Gunakan retry/backoff apabila sesuai.
- Elakkan loop request tanpa had.
- Cache data yang tidak perlu diminta berulang kali.
- Jangan mengulang request gagal secara agresif.

## 6. Bot audio dan voice

Audio bot memerlukan lebih daripada sekadar menghantar URL:
1. Dapatkan sumber media secara sah dan ikut terma platform.
2. Demux/decode atau transcode kepada format yang disokong pipeline voice.
3. Hantar paket audio melalui sambungan voice yang betul.
4. Urus buffer, latency, reconnect dan penamatan playback.
5. Bersihkan proses FFmpeg dan stream apabila lagu tamat atau pengguna menghentikan playback.

Untuk live stream, pastikan protokol input dan format audio disokong oleh binaan FFmpeg. Uji dahulu dengan fail tempatan sebelum menyalahkan Discord voice.

## 7. Keselamatan dan operasi

- Simpan bot token dalam environment variable atau secret manager.
- Jangan paparkan token dalam exception atau log.
- Hadkan permission bot kepada fungsi yang digunakan.
- Validasi ID server/channel dan input pengguna.
- Sediakan shutdown handler supaya task dan child process ditutup.
- Asingkan konfigurasi development dan production.

## Rujukan rasmi

- [Discord Developer Documentation](https://discord.com/developers/docs/intro)
- [Gateway](https://discord.com/developers/docs/events/gateway)
- [Interactions](https://discord.com/developers/docs/interactions/overview)
- [OAuth2](https://discord.com/developers/docs/topics/oauth2)
- [Rate Limits](https://discord.com/developers/docs/topics/rate-limits)
