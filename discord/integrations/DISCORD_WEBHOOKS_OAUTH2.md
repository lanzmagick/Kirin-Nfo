# Discord Integrations: Webhook dan OAuth2

Panduan ini menerangkan dua cara aplikasi berhubung dengan Discord tanpa membina bot voice atau Gateway penuh untuk setiap kegunaan.

## 1. Webhook berbanding bot

| Keperluan | Pilihan |
|---|---|
| Hantar notifikasi satu hala ke channel | Incoming webhook |
| Baca event, respond kepada command dan interaksi | Bot + Gateway/Interactions API |
| Benarkan pengguna menyambung akaun Discord kepada aplikasi | OAuth2 |
| Hantar mesej bagi pihak bot dengan kawalan permission | Bot API |

Webhook biasanya lebih ringkas untuk notifikasi. Ia bukan pengganti bot apabila aplikasi perlu membaca event atau menjalankan command.

## 2. Incoming webhook

Webhook URL mengandungi token rahsia. Sesiapa yang memilikinya boleh menghantar mesej ke destinasi webhook tersebut.

Amalan selamat:
- Simpan URL dalam secret store atau environment variable.
- Jangan commit URL ke repository.
- Jangan paparkan URL dalam log atau error report.
- Hadkan siapa boleh menukar konfigurasi webhook.
- Padam/rotate webhook jika URL terdedah.

Contoh payload ringkas:

```json
{
  "content": "Build berjaya.",
  "allowed_mentions": {
    "parse": []
  }
}
```

`allowed_mentions` membantu mengelakkan teks yang tidak dipercayai mencetuskan mention yang tidak dikehendaki. Sahkan payload dan had kandungan berdasarkan dokumentasi Discord semasa.

## 3. OAuth2: konsep

OAuth2 membolehkan pengguna memberi permission terhad kepada aplikasi tanpa menyerahkan password Discord.

Aliran Authorization Code secara ringkas:
1. Aplikasi menghasilkan nilai `state` rawak dan menyimpan kaitannya dengan sesi pengguna.
2. Pengguna diarahkan ke Discord authorization URL dengan client ID, redirect URI dan scopes.
3. Pengguna menyemak dan meluluskan kebenaran.
4. Discord mengalihkan pengguna kembali ke redirect URI bersama authorization code dan state.
5. Server mengesahkan state dan menukar code kepada token menggunakan client credentials di server.
6. Server menyimpan token dengan selamat dan menggunakan scopes yang diluluskan sahaja.

Jangan anggap redirect callback bermakna pengguna sudah sah. Semak state, redirect URI, hasil token exchange dan identiti yang diperoleh.

## 4. Scopes dan permission

Pilih scopes minimum untuk fungsi yang diperlukan. Contoh yang mungkin digunakan:
- `identify` untuk mengenal pasti pengguna.
- `guilds` untuk membaca senarai guild yang dibenarkan oleh scope.
- `bot` untuk proses pemasangan bot ke guild.
- `applications.commands` untuk pendaftaran application commands.

Scopes OAuth2 dan permission bot ialah perkara berbeza. Scope menentukan jenis akses OAuth yang diminta; permission bot menentukan tindakan yang dibenarkan dalam guild/channel.

## 5. Token handling

- Jangan simpan access token dalam browser local storage jika server boleh mengurus sesi dengan lebih selamat.
- Jangan masukkan client secret dalam aplikasi mobile atau frontend.
- Simpan refresh token jika digunakan dengan encryption/secret management yang sesuai.
- Tetapkan polisi expiry, refresh dan revoke.
- Padam token apabila pengguna disconnect akaun.
- Jangan log Authorization header atau token response penuh.

Untuk aplikasi web, gunakan HTTPS dan cookie session yang selamat. Pertimbangkan PKCE apabila flow/platform dan penyedia menyokongnya; ikut parameter serta keperluan rasmi Discord yang terkini.

## 6. Webhook/API rate limits

- Hormati HTTP status dan rate-limit metadata daripada Discord.
- Gunakan retry dengan backoff apabila sesuai.
- Jangan retry tanpa had pada permintaan yang ditolak.
- Bezakan 401/403, 404 dan 429.
- Pastikan retry tidak menghantar mesej duplicate tanpa idempotency strategy.

## 7. Troubleshooting

| Masalah | Semakan |
|---|---|
| Webhook 404 | Webhook telah dipadam atau URL/token salah |
| Webhook 401/403 | Credential atau kebenaran tidak sah |
| OAuth callback invalid | Redirect URI, state atau code exchange |
| Scope tidak cukup | Semak scope yang diminta dan diluluskan |
| Bot tidak nampak command | Pendaftaran command, guild/global scope dan permission |
| Token tamat | Refresh flow atau pengguna perlu authorize semula |

## Rujukan rasmi

- [Discord Developer Docs: Webhooks](https://discord.com/developers/docs/resources/webhook)
- [Discord Developer Docs: OAuth2](https://discord.com/developers/docs/topics/oauth2)
- [Discord Developer Docs: Permissions](https://discord.com/developers/docs/topics/permissions)
- [Discord Developer Docs: Rate Limits](https://discord.com/developers/docs/topics/rate-limits)
