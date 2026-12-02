# Discord Voice: Sambungan, Opus dan Pipeline Audio

Panduan ini menerangkan aliran audio bot secara konseptual. Ia bukan pengganti spesifikasi protokol Discord. Untuk kebanyakan bot, gunakan library voice yang aktif diselenggara dan menyokong keperluan protokol semasa.

## 1. Dua sambungan berasingan

Sambungan Gateway utama mengurus keadaan bot dan permintaan memasuki voice channel. Sambungan Voice pula mengurus sesi media dan penghantaran paket audio. Data voice tidak dihantar sebagai mesej biasa melalui Gateway.

Aliran asas:
1. Bot meminta perubahan voice state untuk menyertai channel.
2. Gateway menghantar maklumat voice state dan voice server.
3. Library menunggu maklumat sesi dan endpoint yang diperlukan.
4. Library menyambung ke Voice Gateway dan melengkapkan handshake.
5. Library memilih protokol/encryption mode yang disokong.
6. Media dihantar melalui UDP menggunakan packet format yang ditetapkan.

**Jangan cache endpoint voice** untuk sesi seterusnya. Endpoint dan maklumat sesi perlu diperoleh semula mengikut proses rasmi.

## 2. Format audio

Discord menggunakan audio Opus pada 48 kHz stereo untuk penghantaran voice. Pipeline lazim bagi audio daripada fail atau sumber live:

```text
URL / File / Stream
        |
        v
    yt-dlp (jika perlu)
        |
        v
  FFmpeg / Decoder
        |
        v
 PCM 48 kHz Stereo
        |
        v
    Opus Encoder
        |
        v
 RTP packetization
        |
        v
 Encryption + UDP
        |
        v
 Discord Voice Server
```

Perincian packetization, encryption, sequence dan timing perlu diurus oleh voice implementation yang mematuhi protokol.

## 3. Peranan FFmpeg dan Opus

- **FFmpeg** membaca sumber, menyahkod codec dan menukar sample rate/channel layout.
- **PCM** ialah audio mentah sebelum encoding.
- **Opus encoder** memampatkan audio untuk penghantaran.
- **Voice library** mengendalikan sesi, packetization, encryption, heartbeat dan transport.

Pastikan FFmpeg binary yang dipanggil benar-benar tersedia pada environment server. Uji `ffmpeg -version` dan laluan executable dalam environment service, bukan hanya terminal interaktif.

## 4. Kestabilan live stream

Sumber live berbeza dengan fail biasa:
- Sambungan boleh tamat atau URL media boleh luput.
- Sumber boleh mengeluarkan audio dengan bitrate berubah-ubah.
- Proses downloader dan FFmpeg boleh mati secara berasingan.
- Buffer yang terlalu kecil mudah menghasilkan audio putus-putus; buffer terlalu besar menambah latency.
- Proses child perlu dihentikan apabila pengguna skip, stop atau bot keluar dari channel.

Gunakan pipeline yang mempunyai:
- timeout dan retry dengan had;
- pemeriksaan exit code;
- pengendalian stderr;
- had buffer yang munasabah;
- cleanup process dan stream pada semua laluan keluar;
- mekanisme reconnect yang tidak menghasilkan dua player serentak.

Jangan terus melakukan retry tanpa had kerana ia boleh menyebabkan proses zombie dan penggunaan CPU/RAM meningkat.

## 5. Perubahan keselamatan voice: DAVE

Discord telah memperkenalkan DAVE untuk end-to-end encryption (E2EE) pada panggilan audio/video. Dokumentasi Discord menyatakan sokongan E2EE menjadi wajib mulai **1 Mac 2026** untuk kategori panggilan yang disenaraikan dalam spesifikasi mereka. Maka, pada tarikh rujukan dokumen ini, implementasi voice yang tidak menyokong DAVE berisiko gagal menyertai sesi yang memerlukannya.

Perkara penting:
- Transport encryption dan DAVE E2EE ialah lapisan yang berbeza.
- Transport encryption melindungi paket dalam perjalanan ke voice server.
- DAVE melindungi media frame antara peserta.
- Menghantar Opus sahaja tidak bermaksud implementasi sudah menyokong DAVE.
- Semak sama ada library voice, Lavalink node atau wrapper yang digunakan benar-benar menyokong DAVE dan versi protokol semasa.

Jangan cuba membina sendiri kriptografi DAVE tanpa mengikuti spesifikasi dan ujian interoperability rasmi.

## 6. Semakan bila tiada bunyi

| Gejala | Semakan |
|---|---|
| Bot join tetapi senyap | Player state, speaking state, stream input dan callback error |
| FFmpeg tidak dijumpai | PATH service, permission executable dan lokasi binary |
| Protocol not found | URL input, FFmpeg build/protocol support dan downloader output |
| Audio berulang/terputus | Buffering, packet timing, reconnect dan proses berganda |
| Gagal join voice | Voice state/server update, UDP firewall, token/session dan library compatibility |
| Sesi ditolak selepas update Discord | Semak versi Voice Gateway, encryption mode dan DAVE support |
| CPU tinggi | Banyak transcoding serentak, proses bocor atau codec/bitrate tidak sesuai |

## 7. Checklist pembangunan library audio

- [ ] Sumber local file dan URL diuji berasingan.
- [ ] Sumber live diuji dengan rangkaian yang tidak stabil.
- [ ] FFmpeg disahkan tersedia pada server sebenar.
- [ ] Stop/skip/disconnect menghentikan child process.
- [ ] Tiada dua playback pipeline aktif untuk satu player.
- [ ] Error log tidak mencetak token atau URL bertandatangan yang sensitif.
- [ ] Voice dependency menyokong protokol semasa termasuk DAVE jika diperlukan.
- [ ] Ujian dibuat terhadap library dan server version yang digunakan.

## Rujukan rasmi

- [Discord Developer Documentation: Voice Connections](https://github.com/discord/discord-api-docs/blob/main/developers/topics/voice-connections.mdx)
- [Discord API: Opcodes and Status Codes](https://github.com/discord/discord-api-docs/blob/main/developers/topics/opcodes-and-status-codes.mdx)
- [FFmpeg Documentation](https://ffmpeg.org/documentation.html)
- [Opus Codec](https://opus-codec.org/)

> Spesifikasi voice boleh berubah. Semak dokumentasi Discord semasa dan changelog library sebelum menaik taraf dependency.
