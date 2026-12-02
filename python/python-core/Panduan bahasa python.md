# Panduan Bahasa Python

Python ialah bahasa serbaguna yang sering digunakan untuk automasi, analisis data, web backend dan scripting.

## 1. Persekitaran projek

Semak versi:

~~~bash
python --version
python -m pip --version
~~~

Bina virtual environment supaya dependency projek tidak bercampur:

~~~bash
python -m venv .venv
~~~

Aktifkan persekitaran mengikut sistem operasi. Pada Windows gunakan Scripts; pada macOS/Linux gunakan bin. Kemudian:

~~~bash
python -m pip install --upgrade pip
~~~

## 2. Sintaks asas

~~~python
name = "Aina"
count = 3

if count > 0:
    print(f"Hello, {name}")

for number in range(count):
    print(number)
~~~

Indentation menentukan blok kod. Gunakan empat ruang secara konsisten.

## 3. Koleksi data

- list: urutan boleh diubah.
- tuple: urutan tidak boleh diubah.
- dict: pasangan key dan value.
- set: koleksi unsur unik.

~~~python
user = {"name": "Aina", "active": True}
names = ["Aina", "Budi", "Chong"]

for name in names:
    print(name)
~~~

Pilih struktur data berdasarkan operasi yang diperlukan, bukan sekadar kemudahan menulis.

## 4. Fungsi dan jenis

~~~python
def calculate_total(prices: list[float]) -> float:
    return sum(prices)
~~~

Type hint membantu pembaca dan static analysis tetapi Python tidak menguatkuasakannya secara automatik ketika runtime.

## 5. Exception dan fail

~~~python
from pathlib import Path

path = Path("notes.txt")

try:
    text = path.read_text(encoding="utf-8")
except FileNotFoundError:
    text = ""
~~~

Tangani exception yang dijangka. Jangan gunakan except kosong kerana ia menyembunyikan masalah sebenar.

## 6. Struktur module

Pisahkan fungsi berkaitan kepada module. Letakkan kod permulaan program dalam entry point yang jelas. Elakkan menjalankan operasi berat ketika module diimport.

## 7. Amalan baik

- Gunakan nama yang menerangkan tujuan.
- Pilih fungsi kecil dengan tanggungjawab jelas.
- Tambah ujian untuk logik penting.
- Gunakan formatter dan linter.
- Pin dependency projek apabila reproducibility diperlukan.
- Jangan simpan password atau token dalam source code.

## Rujukan rasmi

- [Python Tutorial](https://docs.python.org/3/tutorial/)
- [Python Library Reference](https://docs.python.org/3/library/)
- [PEP 8 Style Guide](https://peps.python.org/pep-0008/)
