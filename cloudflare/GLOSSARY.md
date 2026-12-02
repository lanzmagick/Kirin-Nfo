# Kamus Cloudflare

- **Worker:** Kod serverless yang berjalan pada rangkaian Cloudflare.
- **Workers runtime:** Persekitaran API untuk kod Worker.
- **Wrangler:** CLI rasmi untuk membangun, menguji dan menerbitkan Workers.
- **Binding:** Sambungan yang membolehkan Worker mengakses D1, R2, KV dan sumber lain.
- **D1:** Pangkalan data SQL terurus berasaskan SQLite.
- **R2:** Storan objek yang serasi dengan model API S3.
- **KV:** Storan key-value teragih.
- **Durable Objects:** Objek stateful dengan identiti dan storan tersendiri.
- **Queues:** Perkhidmatan mesej untuk pemprosesan asynchronous.
- **Pages:** Platform untuk menerbitkan laman web dan aplikasi web.
- **Environment variable:** Konfigurasi bukan rahsia untuk aplikasi.
- **Secret:** Nilai sensitif yang disimpan secara rahsia.
- **Migration:** Perubahan skema pangkalan data yang direkod dan dilaksanakan mengikut turutan.
- **CORS:** Mekanisme kawalan permintaan silang-origin oleh pelayar.
- **Origin:** Gabungan skema, host dan port bagi sesuatu laman.
- **Cron Trigger:** Jadual yang menjalankan Worker pada masa tertentu.
- **Route:** Corak URL yang mengarahkan permintaan kepada Worker.
- **Deployment:** Versi Worker yang diterbitkan.
- **Rollback:** Kembali kepada versi deployment terdahulu.

## Istilah D1 dan R2
- **D1 migration:** Fail SQL bernombor yang merekod perubahan schema database dan digunakan mengikut turutan.
- **Prepared statement:** Query SQL dengan placeholder yang menerima nilai melalui bind; membantu mengelakkan SQL injection.
- **R2 object:** Fail atau data yang disimpan sebagai objek dalam bucket.
- **Bucket:** Container logik untuk menyimpan objek R2.
- **Object key:** Nama/laluan unik yang mengenal pasti objek dalam bucket.
- **Object metadata:** Maklumat berkaitan objek seperti content type, custom metadata atau checksum.
- **Database binding:** Nama runtime yang digunakan Worker untuk mengakses database.
