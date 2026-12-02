# Kamus Discord

- **Application:** Rekod aplikasi Discord yang menjadi asas bot atau integrasi.
- **Bot:** Akaun automatik yang dikawal melalui Discord API.
- **Bot token:** Rahsia untuk mengesahkan bot; jangan kongsi atau commit ke repo.
- **Gateway:** Sambungan WebSocket untuk menerima event masa nyata.
- **Intent:** Kategori event Gateway yang diminta aplikasi.
- **Interaction:** Tindakan pengguna seperti slash command, button atau select menu.
- **Slash command:** Arahan bermula dengan garis miring yang didaftarkan pada Discord.
- **Guild:** Istilah API untuk server Discord.
- **Channel:** Ruang teks, suara atau kategori dalam server.
- **Snowflake:** Format ID unik Discord yang mengandungi maklumat masa.
- **OAuth2:** Protokol kebenaran untuk memberi akses terhad tanpa berkongsi kata laluan.
- **Rate limit:** Had kadar permintaan API dalam tempoh tertentu.
- **Voice state:** Maklumat keadaan pengguna dalam voice channel.
- **Voice Gateway:** Sambungan untuk rundingan dan pengurusan sesi suara.
- **Opus:** Codec audio yang lazim digunakan untuk suara Discord.
- **FFmpeg:** Alat pemprosesan audio/video untuk pipeline bot.
- **Shard:** Bahagian sambungan Gateway untuk bot berskala besar.
- **Webhook:** Endpoint untuk menghantar mesej atau notifikasi tanpa Gateway penuh.
- **Permission integer:** Nilai bitfield yang mewakili kebenaran Discord.
- **Privileged intent:** Intent yang memerlukan pengaktifan atau kelulusan khas.

## Istilah audio dan keselamatan voice
- **RTP (Real-time Transport Protocol):** Format paket yang membawa media masa nyata seperti audio.
- **UDP (User Datagram Protocol):** Protokol rangkaian tanpa sambungan yang digunakan untuk penghantaran media voice.
- **PCM:** Bentuk audio digital mentah sebelum dimampatkan oleh codec.
- **DAVE:** Protokol Discord untuk end-to-end encryption media dalam sesi panggilan yang disokong.
- **E2EE:** End-to-End Encryption; media disulitkan antara peserta dan bukan sekadar antara client dengan server.
- **Voice Server Update:** Event Gateway yang memberikan endpoint dan token voice server.
- **Voice State Update:** Event yang membawa perubahan voice state serta maklumat session yang diperlukan.
- **Voice endpoint:** Alamat server voice yang diberikan untuk sesi tertentu; jangan guna semula tanpa proses handshake baharu.
- **Audio frame:** Unit audio yang dikodkan dan diproses sebagai sebahagian daripada media stream.
