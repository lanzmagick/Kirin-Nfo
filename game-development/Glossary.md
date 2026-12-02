# Kamus Game Development

- **Engine:** Perisian teras yang menyediakan sistem untuk membina permainan.
- **Scene:** Unit kandungan permainan yang boleh mengandungi objek dan hierarki.
- **Node:** Komponen asas dalam hierarki scene Godot.
- **Scene tree:** Struktur hubungan parent-child antara node.
- **GDScript:** Bahasa skrip utama Godot yang sintaksnya mirip Python.
- **Signal:** Mekanisme komunikasi event antara node.
- **PackedScene:** Scene Godot yang disimpan sebagai aset dan boleh di-instantiate.
- **Instantiate:** Menghasilkan instance objek atau scene daripada definisi.
- **Delta time:** Tempoh masa antara dua frame.
- **Frame time:** Masa yang digunakan untuk menghasilkan satu frame.
- **FPS:** Bilangan frame yang dipaparkan setiap saat.
- **Physics tick:** Kitaran kemas kini fizik yang biasanya tetap.
- **Collision shape:** Bentuk untuk mengesan perlanggaran.
- **Rigid body:** Badan fizik yang bergerak mengikut simulasi.
- **Character controller:** Logik kawalan watak dan perlanggaran.
- **Shader:** Program kecil untuk mengawal pemprosesan grafik.
- **Material:** Tetapan permukaan seperti warna, tekstur dan pantulan.
- **Texture:** Imej yang digunakan pada permukaan atau elemen visual.
- **LOD:** Level of Detail; model ringkas digunakan pada jarak jauh.
- **Occlusion culling:** Mengelakkan objek tersembunyi daripada dirender.
- **Draw call:** Arahan render untuk menghantar geometri atau bahan kepada GPU.
- **Export preset:** Konfigurasi sasaran eksport permainan.

## Istilah rendering 3D
- **Renderer:** Sistem yang menukar scene dan material kepada imej pada skrin.
- **Forward+:** Rendering method Godot yang menyediakan ciri rendering lanjutan untuk hardware yang sesuai.
- **Mobile renderer:** Rendering method yang disasarkan kepada hardware mudah alih dengan trade-off ciri tertentu.
- **Compatibility renderer:** Rendering method yang mengutamakan keserasian dengan lebih banyak hardware/API grafik.
- **Baked lighting:** Cahaya yang dikira lebih awal dan disimpan dalam data lighting.
- **Realtime shadow:** Bayang yang dikira semula semasa permainan berjalan.
- **MultiMesh:** Teknik Godot untuk merender banyak instance mesh yang sama dengan kos lebih rendah berbanding node berasingan.
- **Post-processing:** Kesan imej yang digunakan selepas rendering scene utama.
- **Frame pacing:** Konsistensi masa antara frame supaya gerakan kelihatan lancar.
