# Visualisasi Data dan Carta

Carta yang baik membantu pembaca memahami pola, perbandingan dan ketidakpastian. Pilih jenis carta berdasarkan soalan, bukan semata-mata rupa.

## 1. Padankan carta dengan tujuan

| Tujuan | Carta sesuai |
|---|---|
| Banding kategori | Bar chart |
| Perubahan mengikut masa | Line chart |
| Hubungan dua nilai berangka | Scatter plot |
| Taburan satu pemboleh ubah | Histogram atau box plot |
| Komposisi keseluruhan | Stacked bar; pie hanya untuk kategori sedikit |
| Kedudukan geografi | Map dengan skala dan legenda jelas |

Elakkan 3D chart apabila ia memesongkan perbandingan.

## 2. Label dan skala

- Tajuk menerangkan soalan atau hasil.
- Paksi mempunyai label dan unit.
- Skala bermula pada nilai yang sesuai.
- Legenda tidak menutup data.
- Sumber dan tempoh data dinyatakan.
- Jangan potong paksi bar tanpa penjelasan.

## 3. Warna

Gunakan palet yang mempunyai kontras memadai. Jangan gunakan warna sahaja untuk membezakan status; tambah label, corak atau simbol. Pastikan visual boleh difahami dalam grayscale jika perlu.

## 4. Contoh dengan Matplotlib

~~~python
import matplotlib.pyplot as plt

months = ["Jan", "Feb", "Mac", "Apr"]
sales = [12, 15, 13, 21]

fig, ax = plt.subplots()
ax.plot(months, sales, marker="o")
ax.set_title("Jualan mengikut bulan")
ax.set_xlabel("Bulan")
ax.set_ylabel("Unit jualan")
ax.grid(True, alpha=0.25)
fig.tight_layout()
plt.show()
~~~

Label dan unit perlu disesuaikan dengan dataset sebenar. Jangan menyembunyikan nilai kosong atau outlier tanpa menerangkannya.

## 5. Dashboard

Dashboard patut menjawab beberapa soalan penting dengan cepat. Letakkan metrik utama, trend dan penapis yang berkaitan. Elakkan terlalu banyak chart dan pastikan penapis mempengaruhi visual yang dijangka.

## 6. Rujukan rasmi

- [Matplotlib Tutorials](https://matplotlib.org/stable/tutorials/)
- [seaborn User Guide](https://seaborn.pydata.org/tutorial.html)
- [Data Visualization Catalogue](https://datavizcatalogue.com/)
