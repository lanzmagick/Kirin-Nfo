# Analisis Data dengan pandas

Analisis data bermula dengan memahami soalan, sumber data dan kualiti dataset sebelum menghasilkan carta atau model. pandas menyediakan struktur Series dan DataFrame untuk kerja tabular.

## 1. Baca dataset

~~~python
import pandas as pd

df = pd.read_csv("sales.csv")
print(df.shape)
print(df.head())
print(df.info())
print(df.describe(include="all"))
~~~

Semak encoding, delimiter, jenis data dan nilai kosong. Jangan terus anggap column nombor telah dibaca sebagai numeric.

## 2. Data cleaning

~~~python
df = df.drop_duplicates()
df["price"] = pd.to_numeric(df["price"], errors="coerce")
df["date"] = pd.to_datetime(df["date"], errors="coerce")
~~~

Pilih polisi missing value berdasarkan maksud data. Drop row hanya apabila kehilangan itu tidak menjejaskan kesimpulan. Imputation perlu direkod dan dinilai.

## 3. Filter dan transform

~~~python
high_value = df.loc[df["price"] >= 100]
df["total"] = df["quantity"] * df["price"]
~~~

Gunakan loc untuk label-based selection dan iloc untuk kedudukan integer. Berhati-hati dengan chained assignment; buat operasi melalui satu langkah assignment yang jelas.

## 4. Group dan aggregate

~~~python
summary = (
    df.groupby("category", dropna=False)
      .agg(
          item_count=("quantity", "size"),
          units=("quantity", "sum"),
          revenue=("total", "sum")
      )
      .reset_index()
)
~~~

Semak sama ada aggregation menjawab soalan sebenar. Mean, median, sum dan count memberi makna berbeza.

## 5. Gabung dataset

merge menggabungkan jadual melalui key. Pastikan key unik atau fahami cardinality sebelum merge supaya tidak menggandakan row secara tidak sengaja.

## 6. Data quality checklist

- Bilangan row dan column munasabah.
- Primary key tidak mempunyai duplicate yang tidak dijangka.
- Tarikh berada dalam julat yang betul.
- Nilai missing dianalisis.
- Unit ukuran konsisten.
- Outlier disemak, bukan dipadam secara automatik.
- Transformasi boleh diulang dan diterangkan.

## 7. Rujukan rasmi

- [pandas Getting Started](https://pandas.pydata.org/docs/getting_started/index.html)
- [pandas User Guide](https://pandas.pydata.org/docs/user_guide/)
- [Python csv module](https://docs.python.org/3/library/csv.html)
