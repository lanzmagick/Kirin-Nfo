# Ujian dan Kualiti Kod Python

Ujian automatik mengesan regression dan membantu mengubah kod dengan lebih yakin. Uji hasil yang boleh diperhatikan, bukan butiran dalaman yang mudah berubah.

## 1. Struktur test

Simpan ujian dalam folder tests dan gunakan nama fail yang mudah dikenal pasti, seperti test_calculator.py.

~~~python
def add(a, b):
    return a + b

def test_add_two_numbers():
    assert add(2, 3) == 5
~~~

Jalankan ujian melalui pytest:

~~~bash
python -m pip install pytest
python -m pytest
~~~

## 2. Fixtures dan parametrization

Fixture menyediakan keadaan ujian yang boleh digunakan semula. Parametrization membolehkan satu ujian berjalan terhadap beberapa input dan output.

~~~python
import pytest

@pytest.mark.parametrize(
    "a,b,expected",
    [(1, 2, 3), (0, 0, 0), (-2, 2, 0)]
)
def test_add(a, b, expected):
    assert a + b == expected
~~~

## 3. Jenis ujian

- Unit test: fungsi atau komponen kecil.
- Integration test: interaksi antara module atau service.
- End-to-end test: aliran pengguna dari mula hingga akhir.
- Regression test: memastikan bug yang telah dibaiki tidak kembali.

Tidak semua fungsi memerlukan mock. Gunakan dependency injection supaya komponen luar boleh diganti ketika ujian.

## 4. Static quality

Gunakan formatter, linter dan type checker yang sesuai. Tetapkan konfigurasi dalam projek dan jalankan pemeriksaan yang sama pada local dan CI.

## 5. Liputan ujian

Code coverage menunjukkan bahagian kod yang dilalui semasa ujian. Ia bukan bukti bahawa semua tingkah laku telah diuji dengan baik. Utamakan branch penting, input sempadan, failure path dan risiko data.

## 6. Prinsip ujian yang baik

- Setiap test perlu boleh dijalankan berulang kali.
- Ujian tidak bergantung pada internet atau masa sebenar kecuali memang tujuan ujian.
- Gunakan temporary directory untuk ujian fail.
- Bersihkan resource selepas ujian.
- Jangan gunakan database production ketika ujian.
- Pastikan test failure memberi mesej yang membantu.

## 7. Rujukan rasmi

- [pytest Getting Started](https://docs.pytest.org/en/stable/getting-started.html)
- [Python unittest](https://docs.python.org/3/library/unittest.html)
- [Python typing](https://docs.python.org/3/library/typing.html)
