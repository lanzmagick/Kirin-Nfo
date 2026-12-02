# Cloudflare & Backend

Folder ini mengumpulkan rujukan backend dan perkhidmatan Cloudflare.

## Panduan
- [Cloudflare Workers Guide](Cloudflare%20workers%20guide.md) — Worker, Wrangler, D1, R2, CORS, authentication dan deployment.

## Skop
Workers, Pages, D1, R2, bindings, environment, migration SQL, API design, backup dan keselamatan backend.

## Prinsip
- Asingkan resource development dan production.
- Gunakan secrets untuk credential.
- CORS bukan pengganti authentication.
- Uji migration dan prosedur backup sebelum production.

## Kamus istilah
- [Kamus istilah](Glossary.md) — definisi ringkas istilah teknikal bidang ini.

<details>
<summary>Subfolder Cloudflare</summary>

- [Workers](workers/README.md) — runtime, Wrangler dan deployment.
- [Storage & Database](storage-database/README.md) — D1, R2, KV dan backup.
- [Backend Security](backend-security/README.md) — API, authentication dan perlindungan servis.

</details>
