# Panduan FFmpeg, yt-dlp, aria2 dan Gallery-dl

Folder ini menyimpan nota alat pemprosesan dan muat turun media. Gunakan alat ini hanya untuk kandungan yang anda miliki, dibenarkan untuk diakses atau dimuat turun, dan mematuhi terma perkhidmatan serta undang-undang tempatan.

## 1. FFmpeg

FFmpeg ialah toolkit untuk membaca, menukar, memotong, menggabung dan memproses audio/video.

Semak pemasangan:

```bash
ffmpeg -version
ffprobe -version
```

Lihat maklumat media:

```bash
ffprobe -hide_banner input.mp4
```

Tukar container tanpa encode semula jika codec serasi:

```bash
ffmpeg -i input.mkv -c copy output.mp4
```

Ekstrak audio:

```bash
ffmpeg -i input.mp4 -vn -c:a libopus output.opus
```

Potong klip; pilihan `-ss` dan `-to` boleh memberi kesan kepada ketepatan dan kelajuan bergantung pada kedudukan:

```bash
ffmpeg -ss 00:00:10 -i input.mp4 -t 00:00:20 -c:v libx264 -c:a aac clip.mp4
```

Jika muncul ralat protocol, semak URL input, protokol yang disokong binaan FFmpeg, dan sama ada input memerlukan header atau cookie yang sah.

## 2. yt-dlp

yt-dlp ialah alat baris perintah untuk memproses URL daripada laman yang disokongnya.

```bash
yt-dlp --version
yt-dlp --list-formats "URL"
yt-dlp -f "bv*+ba/b" "URL"
yt-dlp -x --audio-format opus "URL"
```

Amalan:
- kemas kini yt-dlp apabila laman sasaran berubah;
- semak format sebelum memilih format tertentu;
- gunakan output template yang konsisten;
- jangan simpan cookie atau akaun dalam repository;
- jangan anggap semua URL atau live stream boleh dimuat turun.

## 3. aria2

aria2 ialah downloader yang menyokong HTTP(S), FTP, BitTorrent dan Metalink mengikut konfigurasi binaan.

```bash
aria2c "https://example.org/file.zip"
aria2c -c -x 4 -s 4 "https://example.org/file.zip"
```

Pilihan `-c` menyambung muat turun yang boleh disambung. Bilangan sambungan perlu menghormati had server; lebih banyak sambungan tidak semestinya lebih pantas.

## 4. Gallery-dl

gallery-dl digunakan untuk memuat turun imej atau galeri daripada laman yang disokong.

```bash
gallery-dl --version
gallery-dl "URL"
```

Semak konfigurasi, direktori output dan polisi laman sasaran. Jangan berkongsi fail cookies atau credential.

## 5. Debugging pipeline

Apabila proses media gagal, periksa secara berurutan:
1. URL input masih boleh dicapai?
2. Tool mengenali extractor/protocol?
3. Format yang dipilih wujud?
4. FFmpeg tersedia dan menyokong codec?
5. Ruang storan dan permission mencukupi?
6. Proses child ditutup dengan betul apabila dibatalkan?
7. Adakah server menyekat request atau memerlukan autentikasi?

Simpan log yang membantu diagnosis tetapi tapis token, cookies, header Authorization dan URL bertandatangan.

## Rujukan rasmi

- [FFmpeg Documentation](https://ffmpeg.org/documentation.html)
- [yt-dlp Documentation](https://github.com/yt-dlp/yt-dlp#readme)
- [aria2 Manual](https://aria2.github.io/manual/en/html/)
- [gallery-dl](https://github.com/mikf/gallery-dl)
