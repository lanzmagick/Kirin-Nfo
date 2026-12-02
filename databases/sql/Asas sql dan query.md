# Asas SQL dan Query

SQL digunakan untuk membaca dan mengubah data dalam database relational. Sintaks asas hampir sama antara DBMS, tetapi jenis data, fungsi dan ciri lanjutan boleh berbeza.

## 1. Bentuk jadual

~~~sql
CREATE TABLE customers (
    customer_id INTEGER PRIMARY KEY,
    full_name TEXT NOT NULL,
    email TEXT UNIQUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
~~~

PRIMARY KEY mengenal pasti row. NOT NULL mewajibkan nilai. UNIQUE menghalang nilai pendua pada constraint tersebut. Pilih jenis data mengikut keperluan DBMS.

## 2. Baca data dengan SELECT

~~~sql
SELECT customer_id, full_name
FROM customers
WHERE full_name LIKE 'A%'
ORDER BY full_name
LIMIT 20;
~~~

Fahami clause berikut:
- SELECT memilih column atau expression.
- FROM menentukan jadual/sumber.
- WHERE menapis row sebelum grouping.
- ORDER BY menyusun hasil.
- LIMIT mengehadkan bilangan row dalam DBMS yang menyokong sintaks tersebut.

## 3. JOIN

~~~sql
SELECT orders.order_id, customers.full_name
FROM orders
JOIN customers
  ON customers.customer_id = orders.customer_id;
~~~

INNER JOIN hanya mengembalikan padanan. LEFT JOIN mengekalkan semua row kiri walaupun tiada padanan kanan. Semak relationship dan cardinality supaya query tidak menggandakan hasil secara tidak sengaja.

## 4. Aggregate dan grouping

~~~sql
SELECT customer_id, COUNT(*) AS order_count
FROM orders
GROUP BY customer_id
HAVING COUNT(*) > 2;
~~~

WHERE menapis row sebelum grouping. HAVING menapis kumpulan selepas aggregate dikira.

## 5. Ubah data

~~~sql
INSERT INTO customers (customer_id, full_name)
VALUES (101, 'Nadia');

UPDATE customers
SET full_name = 'Nadia Ali'
WHERE customer_id = 101;

DELETE FROM customers
WHERE customer_id = 101;
~~~

Sebelum UPDATE atau DELETE, jalankan SELECT menggunakan syarat WHERE yang sama untuk memeriksa row sasaran. Gunakan transaction apabila beberapa perubahan perlu berjaya atau gagal bersama.

## 6. Query selamat

- Gunakan parameterized query dalam aplikasi.
- Jangan gabungkan input pengguna terus ke SQL string.
- Berikan database user permission minimum.
- Hadkan row hasil.
- Elakkan SELECT * bagi query aplikasi yang perlu stabil.
- Semak execution plan untuk query berat.

## 7. Rujukan rasmi

- [PostgreSQL SQL Tutorial](https://www.postgresql.org/docs/current/tutorial-sql.html)
- [PostgreSQL SELECT](https://www.postgresql.org/docs/current/sql-select.html)
- [SQLite SQL Language](https://www.sqlite.org/lang.html)
