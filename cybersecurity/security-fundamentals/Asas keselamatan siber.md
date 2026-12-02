# Asas Keselamatan Siber

Keselamatan siber bermula dengan memahami aset yang perlu dilindungi, ancaman yang boleh berlaku dan kesan jika kawalan gagal. Matlamatnya ialah mengurangkan risiko, bukan menjanjikan sistem kebal.

## 1. Prinsip CIA

- Confidentiality: data hanya boleh dilihat pihak yang dibenarkan.
- Integrity: data tidak diubah tanpa kebenaran.
- Availability: sistem dan data tersedia apabila diperlukan.

Setiap kawalan perlu dikaitkan dengan satu atau lebih objektif ini.

## 2. Threat modeling

Untuk setiap sistem, senaraikan:
1. Aset penting seperti akaun, data dan servis.
2. Actor yang boleh berinteraksi dengan sistem.
3. Trust boundary antara browser, API, database dan pihak luar.
4. Cara data masuk dan keluar.
5. Ancaman dan kesannya.
6. Kawalan serta risiko baki.

Threat model perlu dikemas kini apabila seni bina atau keperluan sistem berubah.

## 3. Authentication dan MFA

Gunakan password unik, password manager dan MFA. Utamakan passkey atau kaedah phishing-resistant apabila tersedia. Jangan kongsi one-time code atau recovery code. Pastikan akaun pemulihan turut dilindungi.

## 4. Encryption, hashing dan password storage

Encryption boleh dipulihkan oleh pihak yang mempunyai kunci. Hashing menghasilkan digest dan tidak direka untuk dipulihkan. Password tidak patut disimpan dalam plaintext atau menggunakan hash umum yang terlalu laju. Gunakan password hashing algorithm khusus seperti Argon2id, bcrypt atau scrypt dengan parameter yang disemak.

## 5. Patch dan konfigurasi

- Buang servis dan port yang tidak diperlukan.
- Kemas kini OS, aplikasi, firmware dan dependency.
- Hadkan akaun admin.
- Gunakan firewall dan segmentation.
- Simpan backup yang diuji.
- Pantau log dan amaran.

## 6. Incident response asas

Apabila insiden disyaki:
1. Lindungi keselamatan orang dan sistem.
2. Asingkan affected asset mengikut prosedur.
3. Jangan padam bukti sebelum direkodkan.
4. Tukar credential yang berpotensi terdedah melalui saluran dipercayai.
5. Pulihkan daripada backup yang telah disahkan.
6. Catat timeline dan tindakan.
7. Lakukan post-incident review.

Ikut undang-undang dan proses organisasi. Jika berlaku kebocoran data, dapatkan nasihat keselamatan dan undang-undang yang sesuai.

## Rujukan rasmi

- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [CISA Secure Our World](https://www.cisa.gov/secure-our-world)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
