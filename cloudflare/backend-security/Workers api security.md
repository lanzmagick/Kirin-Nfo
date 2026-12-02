# Cloudflare Workers: Keselamatan API dan Backend

Panduan ini merangkumi kawalan asas untuk API yang berjalan pada Cloudflare Workers. Binding D1/R2 tidak melindungi endpoint secara automatik; authorization tetap perlu dilaksanakan oleh aplikasi.

## 1. Lapisan keselamatan

Backend yang selamat biasanya mempunyai beberapa lapisan:
1. **Authentication:** Siapa pemanggil?
2. **Authorization:** Apa yang pemanggil dibenarkan lakukan?
3. **Validation:** Adakah input sah dan dalam had?
4. **Rate limiting:** Adakah request terlalu kerap?
5. **Storage controls:** Adakah data dan objek hanya boleh dicapai oleh pemilik yang betul?
6. **Audit/logging:** Bolehkah tindakan penting dijejaki tanpa mendedahkan rahsia?

Satu lapisan tidak menggantikan lapisan yang lain.

## 2. Simpan secret dengan betul

Gunakan Wrangler secret:

```bash
npx wrangler secret put SESSION_SECRET
npx wrangler secret put API_TOKEN
```

Akses secret melalui environment binding yang sesuai. Jangan simpan nilai rahsia dalam:
- source code atau fail contoh yang commit;
- frontend JavaScript;
- log request/response;
- screenshot konfigurasi;
- error message kepada pengguna.

Environment variable bukan rahsia jika nilainya diterbitkan ke client bundle atau repository.

## 3. Authentication dan session

Pola sesi yang perlu dipertimbangkan:
- Gunakan cookie `HttpOnly`, `Secure` dan `SameSite` yang sesuai untuk aplikasi web.
- Tetapkan expiry dan mekanisme revoke.
- Rotate session ID selepas login atau perubahan privilege.
- Simpan hanya data sesi minimum.
- Jangan percaya user ID daripada body/query tanpa mengaitkannya dengan sesi yang telah disahkan.
- Lindungi operasi state-changing daripada CSRF jika authentication menggunakan cookie.

Untuk aplikasi mobile atau API token, simpan token dalam secure storage platform dan tentukan expiry/rotation yang jelas.

## 4. Authorization pada setiap rekod

Contoh prinsip:
- User A hanya boleh membaca rekod milik A.
- User A tidak boleh menukar `owner_id` kepada user B melalui request.
- Delete, download dan update perlu mengesahkan pemilikan.
- Admin route perlu mempunyai pemeriksaan role yang berasingan.

Jangan hanya menyembunyikan button pada UI; backend mesti menolak request yang tidak dibenarkan.

## 5. Input validation

Validasi sebelum query atau storage:
- jenis data dan format;
- panjang string;
- had nombor;
- enum yang dibenarkan;
- saiz request;
- content type;
- nama fail dan object key;
- bilangan item dalam array.

Gunakan prepared statement untuk D1 dan binding value. Escape output mengikut konteks jika data dimasukkan ke HTML.

## 6. CORS

CORS mengawal sama ada browser membenarkan JavaScript dari origin tertentu membaca response. Ia bukan authentication dan bukan firewall untuk API.

Contoh polisi:
- Senaraikan origin frontend yang benar-benar digunakan.
- Jangan pulangkan wildcard origin bersama credential cookies.
- Jawab preflight OPTIONS dengan method dan header yang diperlukan sahaja.
- Semak `Origin` tetapi jangan jadikan ia satu-satunya bukti identiti.

Contoh response header (sesuaikan dengan keperluan):

```http
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Methods: GET, POST, PATCH, DELETE, OPTIONS
Access-Control-Allow-Headers: Content-Type, Authorization
Vary: Origin
```

## 7. Rate limiting

Rate limit boleh mengurangkan spam dan penyalahgunaan endpoint. Hadkan mengikut:
- IP atau client fingerprint yang sesuai;
- user ID selepas authentication;
- route dan jenis operasi;
- tier akaun;
- kos operasi seperti upload, search atau export.

Rate limiting bukan pengganti authorization. Semak model consistency API yang digunakan: sesetengah limiter bersifat approximate dan boleh membenarkan lebihan kecil ketika counter tersebar dikemas kini.

## 8. R2 upload dan download

Sebelum menerima upload:
1. Sahkan pengguna.
2. Pastikan pengguna boleh menulis pada ruang tersebut.
3. Hadkan byte dan bilangan upload.
4. Tentukan object key di server.
5. Semak content type berdasarkan data sebenar jika perlu.
6. Simpan pemilik, saiz dan checksum di D1.
7. Hadkan download kepada pemilik atau pautan sementara yang sah.

Jangan membina object key terus daripada path bebas yang dihantar pengguna.

## 9. Log dan error handling

Log maklumat untuk debugging:
- request ID;
- route;
- status code;
- tempoh operasi;
- jenis error yang telah ditapis.

Jangan log password, authorization header, cookie, session ID, token, private URL atau secret. Balas dengan mesej generik kepada client dan simpan butiran dalaman dalam log yang dikawal aksesnya.

## 10. Checklist release backend

- [ ] Semua endpoint private memerlukan authentication.
- [ ] Authorization disemak pada setiap resource.
- [ ] Input divalidasi dan saiz dihadkan.
- [ ] Prepared statement digunakan untuk query.
- [ ] CORS menggunakan origin allowlist yang sesuai.
- [ ] Rate limit disediakan untuk route sensitif.
- [ ] Secret disimpan melalui secret store.
- [ ] R2 object access dikawal.
- [ ] Session expiry/rotation/revoke diuji.
- [ ] Log tidak mengandungi credential.
- [ ] Ujian unauthorized/forbidden dijalankan.

## Rujukan rasmi

- [Cloudflare Workers Rate Limiting API](https://developers.cloudflare.com/workers/runtime-apis/bindings/rate-limit/)
- [Cloudflare Workers Security](https://developers.cloudflare.com/workers/configuration/security/)
- [Cloudflare Workers Secrets](https://developers.cloudflare.com/workers/configuration/secrets/)
- [Cloudflare CORS example](https://developers.cloudflare.com/workers/examples/cors-header-proxy/)
- [OWASP API Security](https://owasp.org/www-project-api-security/)
