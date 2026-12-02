# Spreadsheet: Formula dan Analisis Data

Spreadsheet sesuai untuk pengiraan, senarai, ringkasan dan analisis sederhana. Reka lembaran kerja supaya data, formula dan laporan boleh dibezakan dengan jelas.

## 1. Struktur data

Amalan baik:
- Satu row untuk satu rekod.
- Satu column untuk satu jenis maklumat.
- Header yang unik dan jelas.
- Elakkan merged cell dalam kawasan data.
- Gunakan tarikh dan nombor sebagai nilai sebenar, bukan teks berformat.
- Asingkan data mentah daripada laporan.

## 2. Rujukan sel

- Relative reference berubah apabila formula disalin.
- Absolute reference seperti $A$1 kekal.
- Mixed reference mengunci row atau column sahaja.

Contoh formula:

~~~text
=SUM(B2:B20)
=AVERAGE(C2:C20)
=COUNTIF(D2:D100,"Selesai")
=IF(E2>=50,"Lulus","Belum lulus")
~~~

Nama fungsi dan pemisah argumen boleh berbeza mengikut locale aplikasi.

## 3. Lookup

Gunakan XLOOKUP atau INDEX/MATCH apabila disokong. Pastikan lookup key mempunyai format konsisten dan semak nilai tidak ditemui. Jangan bergantung pada kedudukan row jika data boleh disusun semula.

## 4. Data validation

Gunakan dropdown, tarikh minimum/maksimum dan had nombor untuk mengurangkan input salah. Validation bukan kawalan keselamatan; data masih perlu diperiksa apabila dieksport atau diproses oleh sistem lain.

## 5. Pivot table

Pivot table meringkaskan data dengan grouping dan aggregation. Pastikan source range mengandungi header yang betul dan tiada subtotal yang bercampur ke dalam data mentah. Refresh pivot selepas data berubah.

## 6. Chart

Pilih chart mengikut soalan. Sertakan label dan unit. Jangan gunakan 3D pie chart atau skala yang mengelirukan. Nyatakan bila data ditapis atau sebahagiannya tidak tersedia.

## 7. Audit formula

- Uji formula dengan contoh kecil yang diketahui hasilnya.
- Semak division by zero dan blank cells.
- Periksa formula yang tersalin tidak tersasar.
- Bezakan angka sebenar dengan angka yang hanya kelihatan melalui format.
- Lindungi formula penting daripada overwrite tidak sengaja.

## 8. Rujukan rasmi

- [Microsoft Excel Help](https://support.microsoft.com/excel)
- [Google Sheets Help](https://support.google.com/docs/topic/9054603)
- [LibreOffice Calc Guide](https://documentation.libreoffice.org/)
