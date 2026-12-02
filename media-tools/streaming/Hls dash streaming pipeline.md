# Streaming Media: HLS, DASH dan FFmpeg

HLS dan MPEG-DASH ialah kaedah adaptive streaming yang membahagikan media kepada segmen dan menggunakan manifest untuk menerangkan aliran yang tersedia.

## 1. Komponen streaming

| Komponen | Peranan |
|---|---|
| Encoder | Menghasilkan stream video/audio dalam codec tertentu |
| Segment | Bahagian kecil media yang dimuat turun mengikut masa |
| Manifest/playlist | Menyenaraikan segmen atau rendition yang tersedia |
| CDN/origin | Menyediakan manifest dan segmen kepada client |
| Player | Membaca manifest, memilih rendition dan memainkan media |

HLS lazimnya menggunakan playlist `.m3u8`; DASH lazimnya menggunakan manifest `.mpd`. Manifest bukan fail media penuh.

## 2. Adaptive bitrate (ABR)

ABR membolehkan player memilih rendition berdasarkan bandwidth, buffer, resolusi skrin dan keadaan playback.

Contoh rendition konseptual:
- 360p bitrate rendah;
- 720p bitrate sederhana;
- 1080p bitrate tinggi.

Untuk ABR sebenar, setiap rendition mesti mempunyai timing/segment alignment yang serasi dan manifest yang betul. Satu fail HLS biasa tidak semestinya mempunyai pelbagai bitrate.

## 3. HLS VOD dengan FFmpeg

Contoh paling asas untuk menghasilkan HLS daripada fail yang anda miliki:

```bash
ffmpeg -i input.mp4 \
  -c:v libx264 -c:a aac \
  -f hls -hls_time 4 \
  -hls_playlist_type vod \
  -hls_segment_filename "segment_%03d.ts" \
  output.m3u8
```

Ini menghasilkan satu rendition. Untuk ABR, sediakan beberapa rendition video/audio, map stream secara eksplisit dan hasilkan master playlist. Pastikan keyframe dan segment boundary diselaraskan antara rendition.

## 4. DASH VOD dengan FFmpeg

Contoh asas:

```bash
ffmpeg -i input.mp4 \
  -map 0:v:0 -map 0:a:0? \
  -c:v libx264 -c:a aac \
  -f dash -seg_duration 4 \
  output.mpd
```

`-map 0:a:0?` menjadikan pemilihan audio pilihan jika input tiada audio. Output DASH menghasilkan manifest MPD dan segmen. Untuk ABR, gunakan konfigurasi rendition/representation yang disokong oleh FFmpeg dan semak hasil manifest.

## 5. Live berbanding VOD

| Aspek | VOD | Live |
|---|---|---|
| Sumber | Fail lengkap | Input yang sedang masuk |
| Manifest | Biasanya lengkap | Dikemas kini sepanjang siaran |
| Segment lama | Lazimnya kekal | Boleh dikeluarkan mengikut window |
| Latency | Tidak kritikal untuk masa nyata | Sangat penting |
| Kegagalan | Boleh ulang dari awal | Perlu reconnect dan recovery |

Live streaming memerlukan pengendalian timestamp, reconnect, buffer, keyframe interval dan playlist window yang konsisten.

## 6. Serving dari web server

Pastikan server/CDN:
- menghantar MIME type yang sesuai untuk manifest dan segmen;
- membenarkan CORS jika player berada pada origin berbeza;
- tidak cache live playlist terlalu lama;
- cache segmen immutable mengikut strategi URL;
- melindungi kandungan yang memerlukan authorization;
- menyediakan range request apabila format/player memerlukannya.

CORS bukan mekanisme pengesahan. Jangan jadikan bucket media private seolah-olah public hanya untuk menyelesaikan masalah player.

## 7. Semak stream dan manifest

```bash
ffprobe -hide_banner -show_streams input.mp4
ffmpeg -i input.mp4 -f null -
```

Semak:
- codec video/audio;
- sample rate dan channel;
- frame rate;
- time base dan timestamp;
- resolusi dan bitrate;
- error decoding atau packet corruption.

Untuk HLS/DASH, uji manifest dengan player sebenar serta pastikan semua URL segmen boleh dicapai.

## 8. Masalah lazim

| Gejala | Punca yang mungkin |
|---|---|
| Playlist boleh dibuka tetapi video gagal | Segment URL, MIME type, codec atau CORS |
| Player sentiasa pilih resolusi rendah | Bandwidth estimation, manifest atau rendition |
| Audio/video tidak sync | Timestamp, encoder settings atau stream mapping |
| Live playback tertangguh | Segment duration, playlist caching dan buffer |
| Segment 404 | Segment belum siap, sudah dipadam atau URL salah |
| Stutter apabila tukar rendition | Keyframe/segment alignment atau codec profile |

Jangan cuba memintas DRM atau kawalan akses kandungan. Gunakan sumber yang anda miliki atau dibenarkan untuk diproses.

## Rujukan rasmi

- [FFmpeg Formats: HLS](https://ffmpeg.org/ffmpeg-formats.html#hls-2)
- [FFmpeg Formats: DASH](https://ffmpeg.org/ffmpeg-formats.html#dash)
- [FFmpeg Documentation](https://ffmpeg.org/documentation.html)
- [Apple HTTP Live Streaming](https://developer.apple.com/streaming/)
- [MPEG-DASH](https://www.mpeg.org/standards/MPEG-DASH/)
