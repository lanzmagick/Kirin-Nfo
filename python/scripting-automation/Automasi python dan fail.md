# Automasi Python dan Pengurusan Fail

Python boleh mengautomasikan kerja fail, folder, laporan, pemprosesan teks dan panggilan API. Automasi yang baik mempunyai validation, logging dan cara membatalkan kerja.

## 1. Gunakan pathlib

~~~python
from pathlib import Path

source = Path("input")
destination = Path("archive")
destination.mkdir(parents=True, exist_ok=True)

for file_path in source.glob("*.txt"):
    if file_path.is_file():
        target = destination / file_path.name
        target.write_text(
            file_path.read_text(encoding="utf-8"),
            encoding="utf-8"
        )
~~~

Uji dahulu pada folder contoh. Jangan jalankan operasi pemadaman atau overwrite secara pukal sebelum menyemak senarai sasaran.

## 2. Baca CSV

~~~python
import csv

with open("users.csv", newline="", encoding="utf-8") as handle:
    for row in csv.DictReader(handle):
        print(row.get("email", ""))
~~~

Periksa header, encoding, delimiter dan nilai kosong. Jangan menganggap setiap baris mempunyai semua field.

## 3. Jalankan proses luaran

~~~python
import subprocess

result = subprocess.run(
    ["python", "--version"],
    check=True,
    capture_output=True,
    text=True,
    timeout=15
)
print(result.stdout)
~~~

Gunakan senarai argumen dan elakkan shell=True untuk input yang boleh dikawal pengguna. Tetapkan timeout, periksa exit code dan rekod output yang diperlukan.

## 4. HTTP request

Gunakan client HTTP yang diselenggara. Tetapkan timeout, periksa status code dan validasi response. Jangan mencetak header authorization atau token ke log.

## 5. Logging

~~~python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(message)s"
)

logging.info("Proses bermula")
~~~

Log perlu membantu diagnosis tanpa menyimpan password, token, data peribadi atau kandungan fail sensitif.

## 6. Reka bentuk tugas selamat

- Mod dry-run untuk menunjukkan tindakan sebelum pelaksanaan.
- Hadkan bilangan fail dan saiz input.
- Skip fail yang sudah diproses apabila sesuai.
- Gunakan temporary file sebelum menggantikan fail asal.
- Simpan backup untuk operasi yang sukar dipulihkan.
- Catat hasil dan kegagalan secara berasingan.

## 7. Rujukan rasmi

- [pathlib](https://docs.python.org/3/library/pathlib.html)
- [csv](https://docs.python.org/3/library/csv.html)
- [subprocess](https://docs.python.org/3/library/subprocess.html)
- [logging](https://docs.python.org/3/library/logging.html)
