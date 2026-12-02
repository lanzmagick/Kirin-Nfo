# yt-dlp: Pemilihan Format, Output dan Audio

Panduan ini menerangkan cara memilih stream yang betul menggunakan yt-dlp. Pilihan format bergantung pada apa yang disediakan oleh laman sumber; tidak semua video mempunyai kombinasi codec atau resolusi yang sama.

## 1. Senaraikan format tersedia

```bash
yt-dlp -F "URL"
```

Output lazim memaparkan format ID, extension, resolusi, codec, bitrate dan maklumat audio/video. Perhatikan sama ada format mengandungi:
- video sahaja;
- audio sahaja;
- audio dan video dalam satu fail.

Jangan anggap format ID yang sama wujud untuk semua laman atau video.

## 2. Pilih video dan audio terbaik

```bash
yt-dlp -f "bv*+ba/b" "URL"
```

Maksud selector:
- `bv*` memilih format terbaik yang mempunyai video, termasuk format gabungan jika sesuai.
- `ba` memilih audio terbaik.
- `+` meminta kedua-dua stream digabungkan apabila boleh.
- `/b` ialah fallback kepada format terbaik gabungan.

Ini ialah corak umum untuk mendapatkan video bersama audio. FFmpeg biasanya diperlukan untuk menggabungkan stream yang berasingan.

## 3. Pilih format gabungan sahaja

```bash
yt-dlp -f "b" "URL"
```

Gunakan apabila mahukan satu format yang sudah mengandungi audio dan video. Kualiti yang tersedia mungkin lebih rendah daripada gabungan video-only dan audio-only.

## 4. Had resolusi

Contoh had resolusi maksimum 1080p:

```bash
yt-dlp -f "bv*[height<=1080]+ba/b[height<=1080]" "URL"
```

Jika tiada format sepadan, pilihan tersebut mungkin gagal. Jalankan `-F` dahulu dan laraskan filter mengikut output sebenar.

## 5. Pilih container output

```bash
yt-dlp -f "bv*+ba/b" --merge-output-format "mkv" "URL"
```

Pilihan container tidak menukar codec secara automatik. MP4 atau MKV hanya membungkus stream; keserasian sebenar bergantung pada codec yang dipilih. Pilih container yang serasi dengan codec dan pemain sasaran.

Elakkan menulis extension secara paksa dalam template nama output. Biarkan yt-dlp mengurus extension sebenar selepas post-processing.

## 6. Ekstrak audio

```bash
yt-dlp -x --audio-format opus "URL"
```

Pilihan `-x` menggunakan FFmpeg untuk proses audio extraction. Format sasaran bergantung pada codec yang disokong oleh FFmpeg. Semak fail output selepas proses selesai.

Untuk audio yang perlu dimainkan pada sistem lain, uji keserasian codec/container dan bukannya hanya menukar nama extension.

## 7. Output template

```bash
yt-dlp -o "%(title).200B [%(id)s].%(ext)s" "URL"
```

Metadata template berguna:
- `%(title)s` — tajuk.
- `%(id)s` — ID media.
- `%(ext)s` — extension output.
- `%(uploader)s` — nama uploader jika tersedia.
- `%(playlist_index)s` — kedudukan item dalam playlist jika tersedia.

Metadata tidak semestinya ada untuk setiap extractor. Untuk melihat maklumat tanpa memuat turun:

```bash
yt-dlp --skip-download -j "URL"
```

Output JSON boleh digunakan untuk debugging atau pemprosesan metadata; jangan anggap semua field wajib wujud.

## 8. Semak FFmpeg dan versi yt-dlp

```bash
yt-dlp --version
ffmpeg -version
ffprobe -version
```

Jika format video dan audio perlu digabungkan atau audio perlu diekstrak, pastikan FFmpeg boleh dipanggil oleh proses yt-dlp. Dalam aplikasi server, semak PATH dan permission pada akaun service yang menjalankan proses.

## 9. Ralat biasa

| Ralat/gejala | Punca yang mungkin |
|---|---|
| Requested format is not available | Selector terlalu ketat atau format ID tiada |
| Merged output tiada audio | Stream audio tidak dipilih atau proses merge gagal |
| FFmpeg not found | Binary tiada, PATH salah atau permission |
| Unsupported URL | URL tidak disokong extractor atau URL tidak lengkap |
| HTTP 403 / expired URL | Token/cookies/URL media luput atau akses ditolak |
| Fail extension tidak sepadan | Template memaksa extension; post-processing menukar container |
| Playlist berhenti separuh | Item tertentu gagal, rate limit atau sambungan terputus |

Jangan terus menghantar cookies akaun peribadi kepada orang lain. Simpan cookies dan token sebagai rahsia, hadkan permission fail, dan jangan masukkannya ke dalam log.

## 10. Corak integrasi aplikasi

Untuk aplikasi yang memanggil yt-dlp:
1. Bina argumen sebagai senarai parameter, bukan gabungkan input pengguna ke shell string.
2. Escape/validasi URL dan pilihan output.
3. Hadkan masa, jumlah proses dan saiz output.
4. Tangkap stdout dan stderr secara berasingan.
5. Periksa exit code.
6. Hantar progress melalui parser yang diuji terhadap format output sebenar.
7. Hentikan child process apabila pengguna membatalkan tugas.

## Rujukan rasmi

- [yt-dlp README: Format Selection](https://github.com/yt-dlp/yt-dlp#format-selection)
- [yt-dlp README: Output Template](https://github.com/yt-dlp/yt-dlp#output-template)
- [yt-dlp README: Post-processing Options](https://github.com/yt-dlp/yt-dlp#post-processing-options)
- [FFmpeg Documentation](https://ffmpeg.org/documentation.html)
