# Peta, Koordinat dan GIS

Cartography ialah ilmu menghasilkan peta. GIS menyimpan, mengurus, menganalisis dan memaparkan data yang mempunyai lokasi.

## 1. Koordinat

Latitude dan longitude mengenal pasti lokasi pada permukaan bumi menggunakan sistem koordinat geografi. Semak datum atau geodetic reference system yang digunakan. Koordinat yang sama dalam datum berbeza boleh mempunyai kedudukan sedikit berbeza.

## 2. Sistem koordinat dan projection

Permukaan bumi melengkung, manakala peta biasanya rata. Map projection menukar koordinat geografi kepada satah dan setiap projection mempunyai distortion. Pilih projection berdasarkan tujuan, kawasan dan jenis pengukuran.

## 3. Data vector dan raster

- Vector: point, line dan polygon.
- Raster: grid cell yang menyimpan nilai seperti elevation, temperature atau imagery.

Gunakan vector untuk objek diskret dan raster untuk permukaan berterusan atau imej, tetapi pilihan akhir bergantung pada dataset dan analisis.

## 4. Layer dan attribute

Layer mengumpulkan data geospatial. Attribute table menyimpan maklumat berkaitan feature. Semak field type, unique identifier, missing values, geometry validity dan coordinate reference system.

## 5. Workflow GIS asas

1. Tentukan soalan spatial.
2. Kenal pasti sumber data dan lesen.
3. Periksa CRS dan metadata.
4. Bersihkan geometry dan attribute.
5. Jalankan spatial join, buffer, overlay atau raster analysis yang diperlukan.
6. Visualisasikan hasil dengan legenda, skala, sumber dan tarikh.
7. Simpan project serta data dengan struktur yang boleh diulang.

## 6. Peta yang bertanggungjawab

- Jangan memaparkan lokasi sensitif tanpa sebab.
- Nyatakan sumber, tarikh dan skala.
- Elakkan color ramp yang mengelirukan.
- Jangan membandingkan nilai mentah daripada kawasan berlainan tanpa normalisasi yang sesuai.
- Bezakan data sebenar daripada interpolasi atau model.

## Rujukan

- [USGS The National Map](https://www.usgs.gov/programs/national-geospatial-program/national-map)
- [QGIS Documentation](https://docs.qgis.org/)
- [Natural Earth Data](https://www.naturalearthdata.com/)
