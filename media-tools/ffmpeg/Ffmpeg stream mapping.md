# FFmpeg: Stream Mapping, Codec dan Diagnosis

FFmpeg memproses input media melalui pilihan input, filter dan pilihan output. Memahami stream mapping membantu mengelakkan video, audio atau subtitle yang salah dipilih.

## 1. Periksa input dahulu

%%%bash
ffmpeg -version
ffmpeg -protocols
ffprobe -hide_banner -show_format -show_streams input.mkv
%%%

ffprobe menunjukkan stream, codec, resolusi, sample rate, metadata dan format container. Gunakan maklumat ini sebelum memilih output.

## 2. Fahami nombor stream

Contoh input dengan video, dua audio dan subtitle:

%%%text
Stream #0:0 video
Stream #0:1 audio
Stream #0:2 audio
Stream #0:3 subtitle
%%%

Pilihan mapping:
- -map 0:v:0 — stream video pertama daripada input pertama.
- -map 0:a:0 — stream audio pertama.
- -map 0:a? — semua stream audio jika wujud; tanda ? menjadikan padanan optional.
- -map 0:s? — semua subtitle jika tersedia.

## 3. Pilih audio tertentu

%%%bash
ffmpeg -i input.mkv -map 0:v:0 -map 0:a:1 -c copy output.mkv
%%%

Arahan ini mengekalkan video pertama dan audio kedua. -c copy menyalin stream tanpa encode semula; ia pantas dan tidak mengurangkan kualiti, tetapi codec mesti sesuai dengan container output.

## 4. Ekstrak atau buang stream

Ekstrak audio:

%%%bash
ffmpeg -i input.mp4 -map 0:a:0 -vn -c:a libopus output.opus
%%%

Buang audio dan simpan video:

%%%bash
ffmpeg -i input.mp4 -map 0:v:0 -an -c:v copy video-only.mp4
%%%

Pilihan -vn mengabaikan video, manakala -an mengabaikan audio.

## 5. Transcode berbanding remux

- **Transcode**: decode dan encode semula menggunakan codec/output setting baharu.
- **Remux**: pindahkan stream sedia ada ke container lain tanpa encode semula, jika serasi.

Contoh remux:

%%%bash
ffmpeg -i input.mkv -map 0 -c copy output.mkv
%%%

Jangan anggap setiap gabungan codec boleh dimasukkan ke setiap container. Jika tidak serasi, pilih codec yang disokong atau transcode stream tertentu sahaja.

## 6. Filter dan mapping

%%%bash
ffmpeg -i input.mp4 -vf "scale=1280:-2" -map 0:v:0 -map 0:a? -c:v libx264 -c:a aac output.mp4
%%%

Apabila menggunakan filter_complex, label output filter seperti [vout] atau [aout] perlu dipetakan menggunakan -map.

## 7. Metadata, subtitle dan thumbnail

- -map_metadata 0 cuba menyalin metadata global daripada input pertama.
- -map 0:s? memilih subtitle yang tersedia.
- -frames:v 1 mengehadkan output kepada satu frame video.
- -ss memilih kedudukan masa; lokasinya relatif kepada -i boleh mempengaruhi kelajuan dan ketepatan seek.

Contoh thumbnail:

%%%bash
ffmpeg -ss 00:00:05 -i input.mp4 -frames:v 1 -q:v 2 thumbnail.jpg
%%%

## 8. Diagnosis ralat protocol

Untuk ralat seperti Protocol not found atau Protocol not on whitelist, semak:
1. URL atau nama input dibina dengan betul dan tidak mengandungi aksara rosak.
2. Protokol disokong oleh binaan FFmpeg melalui ffmpeg -protocols.
3. Input bukan sebenarnya fail tempatan yang path-nya salah.
4. Jika menggunakan concat atau nested input, semak format input dan whitelist protokol.
5. Jika input memerlukan header atau cookie, pastikan ia sah dan tidak didedahkan dalam log.

Ralat protokol tidak semestinya berpunca daripada codec. Codec dan protokol ialah dua lapisan berbeza.

## 9. Amalan baik untuk pipeline

- Gunakan ffprobe untuk mengenal pasti stream sebelum membina command.
- Pilih stream dengan -map secara jelas apabila input mempunyai banyak audio/subtitle.
- Gunakan -c copy hanya apabila container dan codec serasi.
- Semak exit code proses dan kewujudan fail output.
- Tapis URL bertoken, cookie dan header Authorization daripada log.
- Uji pada fail kecil sebelum memproses koleksi besar.

## Dokumentasi rasmi

- [FFmpeg command line](https://ffmpeg.org/ffmpeg.html)
- [FFprobe](https://ffmpeg.org/ffprobe.html)
- [FFmpeg formats](https://ffmpeg.org/ffmpeg-formats.html)
