# Keselamatan Aplikasi Web dan OWASP

Panduan ini berorientasikan pembinaan serta pengujian aplikasi sendiri atau sistem yang pengguna mempunyai kebenaran untuk audit. Semua ujian hendaklah dibuat dalam persekitaran yang dibenarkan.

## 1. Risiko utama

OWASP Top 10:2025 menyenaraikan kategori risiko web yang perlu difahami oleh pembangun, termasuk broken access control, security misconfiguration, software supply chain failures, cryptographic failures, injection dan authentication failures.

Gunakan senarai itu sebagai kesedaran risiko, bukan sebagai checklist lengkap untuk mengesahkan keselamatan sesuatu produk.

## 2. Access control

- Semak authorization di server pada setiap request.
- Jangan percaya role atau owner ID yang dihantar client.
- Bezakan authentication dengan authorization.
- Uji akses silang pengguna dan organisasi.
- Terapkan least privilege.
- Pastikan deny-by-default untuk resource private.

## 3. Injection dan input

Gunakan parameterized query untuk database. Validate input menggunakan schema dan had panjang/jenis. Escape output berdasarkan konteks HTML, JavaScript, URL atau SQL. Jangan menganggap satu kaedah escaping sesuai untuk semua konteks.

## 4. Session dan cookie

Cookie sesi web biasanya memerlukan Secure, HttpOnly dan SameSite yang sesuai. Rotate session selepas authentication atau perubahan privilege. Tetapkan expiry dan revoke. Lindungi operasi state-changing daripada CSRF apabila session cookie dihantar automatik oleh browser.

## 5. File upload

- Hadkan saiz request.
- Jangan percaya extension atau content type client.
- Tukar nama fail kepada identifier yang dijana server.
- Simpan fail di lokasi yang tidak boleh dilaksanakan sebagai program.
- Semak kandungan fail mengikut keperluan.
- Kawal download berdasarkan pemilik dan permission.

## 6. Security headers

Semak Content-Security-Policy, Strict-Transport-Security, X-Content-Type-Options, Referrer-Policy dan frame embedding controls. Tetapan perlu diuji supaya tidak mematahkan aplikasi; header bukan pengganti authorization.

## 7. Pengujian defensif

Gunakan SAST, dependency scanning, secret scanning, DAST dan manual review mengikut risiko. Jalankan ujian pada staging atau target yang dibenarkan. Jangan menguji domain atau sistem pihak lain tanpa kebenaran.

## 8. Rujukan rasmi

- [OWASP Top 10:2025](https://top10.owasp.org/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)
