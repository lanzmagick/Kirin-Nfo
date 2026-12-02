# Cloudflare D1 dan R2: Migration serta Object Storage

Panduan ini menyatukan dua keperluan backend yang berbeza: D1 untuk data berstruktur berbentuk SQL dan R2 untuk objek seperti gambar, arkib atau fail backup.

## 1. Pilih storan mengikut jenis data

| Keperluan | Perkhidmatan |
|---|---|
| Akaun, metadata, rekod, status dan hubungan data | D1 |
| Fail gambar, audio, video, arkib dan backup | R2 |
| Nilai ringkas, cache dan lookup | KV |
| Kerja/state yang memerlukan koordinasi berterusan | Durable Objects mengikut kes penggunaan |

Elakkan menyimpan kandungan fail besar sebagai BLOB D1 jika objek tersebut lebih sesuai disimpan di R2. Simpan metadata, object key, saiz, checksum dan pemilik dalam D1.

## 2. D1 binding

Contoh konfigurasi Wrangler TOML:

```toml
[[d1_databases]]
binding = "DB"
database_name = "nama-database"
database_id = "UUID-DARI-CLOUDFLARE"
migrations_dir = "migrations"
```

Nama `binding` ialah nama yang digunakan oleh kod Worker. Ia tidak semestinya sama dengan nama database di dashboard.

Contoh akses menggunakan prepared statement:

```ts
interface Env {
  DB: D1Database;
}

export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    const row = await env.DB
      .prepare("SELECT id, title FROM entries WHERE id = ?")
      .bind("entry-123")
      .first();

    if (!row) {
      return Response.json({ error: "Not found" }, { status: 404 });
    }

    return Response.json(row);
  }
};
```

Gunakan placeholder dan `bind()` untuk nilai input. Jangan bina query dengan mencantumkan input pengguna ke dalam SQL string.

## 3. Migration D1

Migration merekod perubahan schema sebagai fail SQL bernombor yang disimpan bersama kod.

Contoh arahan Wrangler:

```bash
npx wrangler d1 migrations create DB create_entries_table
npx wrangler d1 migrations list DB --local
npx wrangler d1 migrations apply DB --local
npx wrangler d1 migrations list DB --remote
npx wrangler d1 migrations apply DB --remote
```

Aliran kerja selamat:
1. Cipta migration baharu untuk setiap perubahan schema.
2. Edit fail SQL dan semak sintaks.
3. Uji pada database local.
4. Semak senarai migration yang belum digunakan.
5. Backup dan semak kesan perubahan sebelum remote apply.
6. Jalankan remote migration melalui proses release yang terkawal.
7. Uji endpoint aplikasi selepas migration.

Contoh migration:

```sql
CREATE TABLE IF NOT EXISTS entries (
  id TEXT PRIMARY KEY,
  title TEXT NOT NULL,
  created_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX IF NOT EXISTS idx_entries_created_at
  ON entries(created_at);
```

Jangan ubah migration lama yang telah digunakan pada environment bersama. Tambah migration baharu untuk pembetulan supaya local, staging dan production dapat bergerak ke schema yang sama.

## 4. R2 binding

Contoh Wrangler TOML:

```toml
[[r2_buckets]]
binding = "BACKUPS"
bucket_name = "nama-bucket"
```

Contoh operasi asas:

```ts
interface Env {
  BACKUPS: R2Bucket;
}

// Simpan objek
if (!request.body) {
  return new Response("Request body diperlukan", { status: 400 });
}
await env.BACKUPS.put("backups/daily/archive.zip", request.body);

// Dapatkan objek
const object = await env.BACKUPS.get("backups/daily/archive.zip");
if (!object) {
  return new Response("Not found", { status: 404 });
}

// Padam objek
await env.BACKUPS.delete("backups/daily/archive.zip");
```

Kod ini ialah contoh ringkas; endpoint sebenar masih perlu mengawal identiti pengguna, saiz, jenis fail dan kebenaran.

## 5. Reka bentuk object key

Gunakan key yang stabil dan tidak bergantung pada nama fail asal semata-mata:

```text
users/{userId}/avatars/{objectId}.webp
backups/{projectId}/{yyyy}/{mm}/{backupId}.zip
media/{ownerId}/{mediaId}/{variant}.webm
```

Amalan baik:
- Jana ID sendiri; jangan percaya path yang dihantar pengguna.
- Normalisasikan nama fail dan elakkan path traversal seperti `../`.
- Simpan metadata pemilik dan object key di D1.
- Semak MIME type dan saiz sebenar; jangan hanya percaya extension.
- Guna checksum untuk mengesan fail rosak jika sesuai.
- Hadkan akses bucket melalui Worker yang mempunyai authorization.

## 6. Keselamatan bucket

Binding R2 tidak bermaksud bucket selamat secara automatik. Jika Worker membenarkan sesiapa menghantar PUT, GET atau DELETE tanpa pemeriksaan, bucket boleh disalah guna.

Sebelum operasi:
1. Sahkan session/token.
2. Semak sama ada pengguna memiliki rekod objek.
3. Semak permission untuk tindakan itu.
4. Hadkan saiz upload dan bilangan request.
5. Tolak content type atau extension yang tidak dibenarkan.
6. Elakkan memaparkan object key dalaman jika tidak perlu.
7. Gunakan URL sementara atau endpoint authorization untuk muat turun terkawal.

Jangan masukkan API token Cloudflare atau secret key ke dalam source code, README atau log.

## 7. Backup dan pemulihan

Backup database dan fail R2 perlu dirancang berasingan:
- D1: gunakan backup/time travel atau eksport mengikut keperluan dan polisi akaun.
- R2: rekodkan object key, version/retention yang digunakan dan strategi salinan.
- Uji restore secara berkala; backup yang belum pernah diuji belum terbukti boleh dipulihkan.
- Catat masa, hasil, checksum dan kegagalan backup.
- Tetapkan retention supaya backup lama tidak terkumpul tanpa had.

## 8. Kesilapan biasa

| Masalah | Semakan |
|---|---|
| `env.DB` undefined | Nama binding dalam kod dan Wrangler mesti sama |
| Table not found | Migration belum digunakan pada database/environment itu |
| Local berfungsi, remote gagal | Migration remote, database ID, environment dan binding |
| R2 object not found | Key tepat, prefix/case dan bucket binding |
| Upload gagal | Request body, permission, had saiz dan konfigurasi binding |
| Data boleh dibaca orang lain | Authorization endpoint dan akses bucket |
| Migration bercanggah | Semak migration history; jangan edit migration lama yang sudah digunakan |

## Rujukan rasmi

- [D1 Migrations](https://developers.cloudflare.com/d1/reference/migrations/)
- [D1 Wrangler commands](https://developers.cloudflare.com/d1/wrangler-commands/)
- [Connect Workers to databases](https://developers.cloudflare.com/workers/databases/connecting-to-databases/)
- [Use R2 from Workers](https://developers.cloudflare.com/r2/api/workers/workers-api-usage/)
- [R2 Workers API reference](https://developers.cloudflare.com/r2/api/workers/workers-api-reference/)
