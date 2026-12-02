# Panduan Cloudflare Workers, D1 dan R2

Cloudflare Workers boleh menjalankan kod backend di edge. D1 menyediakan pangkalan data SQL, manakala R2 ialah object storage.

## 1. Struktur Worker

Projek lazim mempunyai:
- fail entry point seperti `src/index.ts`;
- `wrangler.toml` atau `wrangler.jsonc` untuk konfigurasi;
- binding untuk D1, R2 dan service lain;
- environment berasingan seperti development dan production.

Jangan salin konfigurasi contoh ke production tanpa menyemak nama resource dan binding.

## 2. Contoh Worker ringkas

```ts
export default {
  async fetch(request: Request): Promise<Response> {
    const url = new URL(request.url);

    if (url.pathname === "/health") {
      return Response.json({ ok: true });
    }

    return new Response("Not Found", { status: 404 });
  },
};
```

Gunakan status HTTP yang betul, validasi input dan tetapkan header keselamatan yang sesuai.

## 3. Wrangler

```bash
npx wrangler --version
npx wrangler dev
npx wrangler deploy
npx wrangler secret put API_TOKEN
```

Semak akaun, project dan environment sebelum deploy. Rahsia patut dimasukkan melalui secret command atau dashboard, bukan commit ke fail konfigurasi.

## 4. D1 database

D1 menggunakan SQL. Simpan migration dalam repository supaya perubahan schema boleh dijejak.

Contoh migration:

```sql
CREATE TABLE IF NOT EXISTS users (
  id TEXT PRIMARY KEY,
  created_at TEXT NOT NULL
);
```

Amalan:
- gunakan prepared statement dan binding parameter;
- jangan bina SQL dengan menggabungkan input pengguna;
- buat migration yang boleh dijejak;
- uji migration pada database development dahulu;
- rancang backup dan pemulihan data.

## 5. R2 object storage

R2 sesuai untuk fail seperti imej, backup atau objek media. Tetapkan polisi akses yang sesuai dan elakkan menjadikan bucket private terbuka secara tidak sengaja.

Jangan menyimpan credential dalam metadata fail atau URL yang dipaparkan kepada umum.

## 6. CORS dan autentikasi

CORS mengawal permintaan browser dari origin lain; ia bukan mekanisme autentikasi. Senaraikan origin yang dibenarkan secara jelas dan jangan gunakan wildcard untuk endpoint yang membawa credential sensitif.

Backend perlu mengesahkan identiti dan kebenaran setiap permintaan. Jangan percaya ID pengguna yang dihantar dari client semata-mata.

## 7. Checklist sebelum deploy

- [ ] Binding D1/R2 menggunakan resource environment yang betul.
- [ ] Secrets sudah disediakan melalui secret manager.
- [ ] CORS hanya membenarkan origin yang diperlukan.
- [ ] Endpoint mengesahkan input dan akses.
- [ ] Migration diuji.
- [ ] Had saiz request dan upload ditetapkan.
- [ ] Log tidak membocorkan token atau data peribadi.
- [ ] Ada prosedur rollback dan backup.

## Rujukan rasmi

- [Cloudflare Workers](https://developers.cloudflare.com/workers/)
- [Wrangler](https://developers.cloudflare.com/workers/wrangler/)
- [D1](https://developers.cloudflare.com/d1/)
- [R2](https://developers.cloudflare.com/r2/)
