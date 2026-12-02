# Godot 4: Rendering 3D dan Prestasi Mobile

Panduan ini menumpukan cara mendapatkan visual 3D yang kemas pada telefon tanpa membebankan GPU. Tetapan terbaik bergantung pada sasaran peranti, skala scene dan jenis permainan.

## 1. Pilih rendering method

Godot 4 menyediakan rendering method yang berbeza untuk sasaran hardware:
- **Forward+**: sesuai untuk hardware yang lebih moden dan ciri rendering yang lebih lengkap.
- **Mobile**: dioptimumkan untuk sasaran mobile dengan trade-off ciri tertentu.
- **Compatibility**: menyokong hardware/API grafik yang lebih luas tetapi ciri rendering lebih terhad.

Jangan pilih berdasarkan nama sahaja. Uji build pada peranti sasaran sebenar, bukan hanya editor PC.

## 2. Susun lighting

Lighting realtime dan shadow boleh menjadi kos GPU yang besar, khususnya pada telefon kelas rendah.

Amalan yang boleh diuji:
- Gunakan baked lighting untuk objek/struktur yang tidak bergerak.
- Kekalkan realtime light hanya untuk elemen yang benar-benar perlu berubah.
- Kurangkan bilangan lampu yang menghasilkan shadow.
- Hadkan jarak shadow dan gunakan resolusi shadow yang sesuai.
- Elakkan banyak transparent surface bertindih.
- Pastikan scene tidak menggunakan beberapa sistem GI realtime tanpa sebab.

Baked lighting boleh meningkatkan prestasi tetapi tidak sesuai untuk semua objek dinamik. Uji rupa objek bergerak di kawasan yang mempunyai baked light.

## 3. Environment dan kamera

Gunakan `WorldEnvironment` atau Environment yang dikaitkan dengan kamera untuk mengurus:
- sky/background;
- ambient light;
- tone mapping;
- adjustment warna;
- fog dan post-processing.

Kesan seperti glow, depth of field, volumetric fog dan screen-space effect boleh meningkatkan kos rendering. Tambah satu demi satu dan ukur FPS selepas setiap perubahan.

## 4. Material dan texture

Gunakan material yang konsisten dan elakkan variasi shader yang tidak perlu.

Cadangan:
- Gunakan texture resolution mengikut saiz objek di skrin.
- Sediakan mipmaps untuk texture 3D yang sesuai.
- Gunakan texture compression yang serasi dengan sasaran platform.
- Elakkan transparency apabila alpha cutout atau material opaque boleh digunakan.
- Gabungkan texture melalui atlas jika ia membantu mengurangkan material/state changes.
- Gunakan shader yang ringkas untuk objek jauh atau kecil.

Jangan mengecilkan semua texture secara rawak. Semak objek paling jelas dalam kamera dan tentukan resolusi berdasarkan jarak serta saiz paparan.

## 5. Kurangkan beban geometry

- Gunakan LOD untuk objek yang jauh.
- Gunakan occlusion culling apabila scene mempunyai banyak objek yang terlindung.
- Gunakan MultiMesh untuk banyak instance mesh yang sama.
- Elakkan mesh terlalu terperinci pada objek kecil.
- Kurangkan jumlah draw call/material berbeza.
- Pastikan collision mesh tidak lebih kompleks daripada yang diperlukan oleh gameplay.

LOD perlu mempunyai peralihan yang tidak terlalu ketara. Bandingkan bentuk objek pada jarak pertukaran LOD.

## 6. Profiling

Ukur prestasi sebelum membuat optimization:
- FPS dan frame time.
- CPU time berbanding GPU time.
- draw calls dan object count.
- penggunaan memori dan saiz texture.
- masa loading scene.
- suhu/performance throttling selepas permainan berjalan lama.

Bandingkan scene yang sama pada peranti sasaran, dengan resolusi dan tetapan yang sama. FPS tinggi selama beberapa saat tidak membuktikan prestasi stabil selepas telefon panas.

## 7. Profil kualiti mengikut peranti

Sediakan sekurang-kurangnya profil berikut:

| Profil | Sasaran | Strategi |
|---|---|---|
| Rendah | GPU/CPU terhad | Shadow minimum, texture lebih kecil, post-process minimum |
| Sederhana | Peranti mid-range | Shadow terpilih, LOD dan effect sederhana |
| Tinggi | Peranti lebih berkuasa | Texture lebih tinggi, lebih banyak effect jika stabil |

Gunakan setting projek dan quality profile yang boleh ditukar ketika runtime. Jangan memaksa satu konfigurasi berat untuk semua telefon.

## 8. Checklist visual polish

Sebelum menambah effect:
- [ ] Skala objek dan karakter konsisten.
- [ ] Lighting mempunyai sumber dan arah yang munasabah.
- [ ] Material tidak kelihatan terlalu plastik jika bukan itu gaya seni.
- [ ] Texture mempunyai resolusi sesuai.
- [ ] Kamera tidak clipping pada objek penting.
- [ ] Animasi dan pergerakan tidak menyebabkan jitter.
- [ ] UI tidak menutup maklumat gameplay.
- [ ] Scene kekal stabil selepas sesi panjang.

## 9. Punca visual nampak buruk atau lag

| Gejala | Punca yang mungkin |
|---|---|
| Scene terlalu gelap/flat | Environment, ambient light, exposure atau material |
| Shadow terlalu berat | Banyak realtime light, resolusi shadow atau jarak |
| Texture kabur | Texture source kecil, mipmap/filter atau compression |
| FPS jatuh bila banyak objek | Draw calls, material, overdraw, geometry atau script |
| Stutter ketika masuk kawasan | Asset loading, shader compilation atau resource creation |
| Telefon cepat panas | Beban GPU berterusan, resolution atau frame rate terlalu tinggi |

## Rujukan rasmi

- [Godot: Rendering methods](https://docs.godotengine.org/en/stable/tutorials/rendering/renderers.html)
- [Godot: Environment and post-processing](https://docs.godotengine.org/en/stable/tutorials/3d/environment_and_post_processing.html)
- [Godot: Optimizing 3D performance](https://docs.godotengine.org/en/stable/tutorials/performance/optimizing_3d_performance.html)
- [Godot: StandardMaterial3D](https://docs.godotengine.org/en/stable/tutorials/3d/standard_material_3d.html)

> Gunakan dokumentasi untuk versi Godot yang sama dengan projek. Pilihan renderer dan tetapan boleh berubah antara versi.
