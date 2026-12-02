# Transaksi, Index dan Prestasi Relational Database

Database relational bukan hanya tempat menyimpan table. Ia perlu mengekalkan integriti data apabila ramai pengguna membaca dan mengubah data pada masa yang sama.

## 1. Transaksi ACID

- Atomicity: semua operasi transaksi berlaku atau tiada yang berlaku.
- Consistency: constraint database kekal dipatuhi.
- Isolation: transaksi serentak tidak menghasilkan keadaan yang tidak dibenarkan oleh isolation level.
- Durability: perubahan yang commit kekal mengikut jaminan DBMS.

~~~sql
BEGIN;

UPDATE accounts
SET balance = balance - 50
WHERE account_id = 1;

UPDATE accounts
SET balance = balance + 50
WHERE account_id = 2;

COMMIT;
~~~

Dalam aplikasi, pastikan kegagalan pada mana-mana langkah menyebabkan rollback. Jangan commit transaksi separuh jalan jika operasi perlu atomik.

## 2. Isolation

Isolation level menentukan fenomena transaksi yang dibenarkan. Tahap lebih tinggi boleh mengurangkan anomaly tetapi menambah kemungkinan retry, lock atau serialization failure.

Dokumentasikan andaian transaksi dan uji operasi concurrent yang penting. Jangan memilih isolation level hanya berdasarkan nama.

## 3. Index

Index mempercepat sesetengah pencarian tetapi memerlukan ruang dan kos ketika INSERT/UPDATE/DELETE. Index perlu berdasarkan query sebenar.

~~~sql
CREATE INDEX idx_orders_customer_date
ON orders (customer_id, created_at);
~~~

Urutan column dalam composite index penting. Index di atas mungkin sesuai untuk carian berdasarkan customer_id, dan carian gabungan customer_id serta created_at; ia tidak semestinya terbaik untuk filter created_at sahaja.

## 4. Query plan

Dalam PostgreSQL:

~~~sql
EXPLAIN
SELECT *
FROM orders
WHERE customer_id = 12;
~~~

EXPLAIN memaparkan pelan perancangan. EXPLAIN ANALYZE benar-benar menjalankan query dan merekod masa serta row sebenar. Berhati-hati menggunakannya pada query yang mengubah data; query itu boleh memberi kesan sebenar.

## 5. Constraint dan integriti

Gunakan PRIMARY KEY, FOREIGN KEY, UNIQUE, NOT NULL dan CHECK untuk melindungi data pada lapisan database. Validation aplikasi masih berguna untuk pengalaman pengguna tetapi tidak menggantikan constraint.

## 6. Backup dan restore

- Tetapkan RPO dan RTO berdasarkan kepentingan data.
- Simpan backup di lokasi yang berasingan.
- Lindungi backup dengan encryption dan access control.
- Uji pemulihan secara berkala.
- Rekod versi schema dan prosedur restore.

Backup yang belum diuji belum membuktikan sistem boleh dipulihkan.

## 7. Rujukan rasmi

- [PostgreSQL Transactions](https://www.postgresql.org/docs/current/tutorial-transactions.html)
- [PostgreSQL Indexes](https://www.postgresql.org/docs/current/indexes.html)
- [PostgreSQL EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)
