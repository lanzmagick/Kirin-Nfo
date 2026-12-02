# Cloudflare Workers: Bindings, Environment dan D1

Bindings ialah cara Worker mendapat akses kepada resource Cloudflare seperti D1, R2, KV, service binding dan secrets. Anggap binding sebagai capability yang diberikan kepada Worker, bukan sekadar nama pemboleh ubah.

## 1. Bezakan vars, secrets dan bindings

| Jenis | Contoh | Sifat |
|---|---|---|
| Variable (vars) | APP_ENV, PUBLIC_API_URL | Teks/JSON konfigurasi; bukan tempat rahsia |
| Secret | API key, signing secret | Nilai sulit yang tidak patut muncul dalam Git |
| Resource binding | D1, R2, KV | Memberi API untuk mengakses resource tertentu |

Jangan masukkan password atau token ke bahagian vars. Gunakan secret management.

## 2. Contoh konfigurasi Wrangler JSONC

%%%jsonc
{
  "$schema": "./node_modules/wrangler/config-schema.json",
  "name": "sample-api",
  "main": "src/index.ts",
  "compatibility_date": "2026-12-01",
  "vars": {
    "APP_ENV": "development"
  },
  "d1_databases": [
    {
      "binding": "DB",
      "database_name": "sample-db",
      "database_id": "REPLACE_WITH_REAL_ID"
    }
  ]
}
%%%

database_id dalam contoh ialah placeholder. Gunakan ID resource sebenar daripada akaun yang betul. Jangan salin konfigurasi development terus ke production tanpa mengesahkan binding dan resource.

## 3. Akses binding daripada env

%%%ts
interface Env {
  DB: D1Database;
  APP_ENV: string;
}

export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    return Response.json({
      ok: true,
      environment: env.APP_ENV
    });
  }
};
%%%

Objek env dibekalkan kepada handler. Elakkan menyimpan client yang menggunakan secret lama dalam global state tanpa memahami lifecycle isolate dan perubahan binding.

## 4. Prepared statement D1

Gunakan parameter binding untuk data daripada pengguna:

%%%ts
const id = "item-123";

const row = await env.DB
  .prepare("SELECT id, title FROM items WHERE id = ?")
  .bind(id)
  .first<{ id: string; title: string }>();
%%%

Untuk insert:

%%%ts
const result = await env.DB
  .prepare("INSERT INTO items (id, title) VALUES (?, ?)")
  .bind(id, "Contoh")
  .run();
%%%

Jangan cantum input pengguna terus ke string SQL. Parameter binding membantu mengelakkan SQL injection dan mengurus nilai dengan betul.

## 5. Migrations database

Simpan migration SQL sebagai fail mengikut urutan:

%%%text
migrations/
  0001_create_items.sql
  0002_add_created_at.sql
%%%

Aliran biasa:
1. Tulis migration.
2. Uji pada database development.
3. Semak perubahan schema dan data sedia ada.
4. Ambil backup apabila sesuai.
5. Jalankan migration pada environment sasaran.
6. Deploy kod yang sepadan dengan schema.
7. Sediakan pelan rollback atau pemulihan.

Jangan ubah migration lama yang sudah digunakan pada production tanpa memahami kesan kepada database sedia ada.

## 6. Local development dan production

Gunakan nama environment dan resource yang jelas. Pastikan arahan Wrangler menyasarkan environment yang dimaksudkan.

%%%bash
npx wrangler dev
npx wrangler deploy
npx wrangler secret put API_TOKEN
npx wrangler d1 migrations list sample-db
%%%

Semak project, account dan database binding sebelum menjalankan arahan yang mengubah production. Sintaks tepat boleh berubah mengikut versi Wrangler; rujuk wrangler --help.

## 7. Keselamatan API

- CORS menentukan origin browser yang dibenarkan membaca response; CORS bukan authentication.
- Validasi setiap input, panjang data dan jenis kandungan.
- Semak identiti pengguna dan hak akses pada setiap endpoint terlindung.
- Hadkan saiz upload dan kadar request.
- Jangan dedahkan stack trace atau credential dalam response.
- Asingkan data development dan production.
- Log request ID dan hasil operasi, tetapi tapis header/token sulit.

## 8. Troubleshooting

| Simptom | Semakan |
|---|---|
| env.DB undefined | Nama binding dalam konfigurasi tidak sama dengan kod |
| Resource tidak ditemui | Semak ID resource, account dan environment |
| Query gagal | Semak migration/schema dan parameter binding |
| Secret kosong | Pastikan secret dipasang pada environment yang digunakan |
| Local dan production berbeza | Semak local/remote bindings dan konfigurasi environment |

## Dokumentasi rasmi

- [Workers bindings](https://developers.cloudflare.com/workers/runtime-apis/bindings/)
- [Environment variables](https://developers.cloudflare.com/workers/configuration/environment-variables/)
- [D1 Workers Binding API](https://developers.cloudflare.com/d1/worker-api/)
- [D1 prepared statements](https://developers.cloudflare.com/d1/worker-api/prepared-statements/)
