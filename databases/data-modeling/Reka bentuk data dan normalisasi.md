# Reka Bentuk Data dan Normalisasi

Data modeling menentukan bagaimana maklumat diwakili, dihubungkan dan dilindungi oleh database. Reka bentuk yang baik mengurangkan duplikasi dan memastikan hubungan data jelas.

## 1. Kenal pasti entiti

Mulakan dengan mengenal pasti objek utama dalam domain. Contoh kedai:
- Customer
- Product
- Order
- OrderItem

Setiap entiti biasanya menjadi table. Tentukan atribut, primary key dan peraturan data.

## 2. Hubungan

- One-to-one: satu rekod berkaitan dengan satu rekod lain.
- One-to-many: satu customer boleh mempunyai banyak order.
- Many-to-many: satu order boleh mengandungi banyak product dan satu product boleh berada dalam banyak order.

Many-to-many biasanya memerlukan jadual penghubung seperti order_items.

## 3. Contoh schema

~~~sql
CREATE TABLE products (
    product_id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    price NUMERIC NOT NULL CHECK (price >= 0)
);

CREATE TABLE order_items (
    order_id INTEGER NOT NULL,
    product_id INTEGER NOT NULL,
    quantity INTEGER NOT NULL CHECK (quantity > 0),
    unit_price NUMERIC NOT NULL CHECK (unit_price >= 0),
    PRIMARY KEY (order_id, product_id),
    FOREIGN KEY (product_id) REFERENCES products(product_id)
);
~~~

Schema contoh ini menunjukkan composite key dan constraint. Jadual orders serta polisi cascade perlu ditentukan mengikut lifecycle data sebenar.

## 4. Normalisasi

- First Normal Form (1NF): setiap field menyimpan nilai atomik mengikut model yang dipilih; elakkan senarai bercampur dalam satu column.
- Second Normal Form (2NF): non-key attribute bergantung pada keseluruhan candidate key.
- Third Normal Form (3NF): kurangkan dependency transitif yang menyebabkan anomali.

Normalisasi membantu update consistency. Denormalization boleh digunakan untuk prestasi atau reporting tetapi perlu disokong pengukuran dan strategi menjaga keselarasan.

## 5. Natural key dan surrogate key

Natural key berasal daripada domain, contohnya nombor pendaftaran yang benar-benar unik dan stabil. Surrogate key dijana khusus sebagai pengenal. Pilih berdasarkan kestabilan, kerahsiaan dan keperluan integrasi.

Jangan anggap email sebagai primary key kekal kerana ia boleh berubah dan mungkin tidak semestinya unik sepanjang hayat data.

## 6. Migration schema

Setiap perubahan schema perlu direkod sebagai migration. Untuk perubahan besar, gunakan corak expand-and-contract:
1. Tambah column atau struktur baharu yang masih serasi.
2. Deploy kod yang boleh membaca atau menulis format baharu.
3. Pindahkan data.
4. Sahkan semua consumer.
5. Buang struktur lama selepas tiada lagi dependency.

## 7. Rujukan rasmi

- [PostgreSQL Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
- [PostgreSQL Data Definition](https://www.postgresql.org/docs/current/ddl.html)
- [PostgreSQL Foreign Keys](https://www.postgresql.org/docs/current/ddl-constraints.html#DDL-CONSTRAINTS-FK)
