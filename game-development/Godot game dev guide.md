# Panduan Pembangunan Game dengan Godot

Godot menggunakan konsep scene dan node. Projek boleh dibina untuk 2D atau 3D, dengan sistem UI, physics, animation dan export.

## 1. Konsep asas

- **Project**: keseluruhan game dan konfigurasi.
- **Scene**: unit yang boleh diguna semula, contohnya menu, player atau level.
- **Node**: komponen dalam scene seperti Camera3D, CharacterBody3D atau Control.
- **Resource**: data atau aset yang boleh digunakan semula.
- **Script**: logik yang mengawal node dan game.

Contoh struktur:

```text
res://
├── scenes/
│   ├── main/
│   ├── player/
│   └── levels/
├── scripts/
├── assets/
│   ├── models/
│   ├── textures/
│   └── audio/
├── ui/
└── project.godot
```

## 2. Scene dan node

Bina scene kecil yang mempunyai satu tanggungjawab. Contohnya Player scene mengurus pergerakan, manakala Level scene mengurus dunia dan spawn point.

Gunakan instancing untuk meletakkan scene yang sama berulang kali tanpa menyalin semua node.

## 3. GDScript ringkas

```gdscript
extends CharacterBody3D

@export var move_speed: float = 5.0

func _physics_process(delta: float) -> void:
    var input_dir := Input.get_vector(
        "move_left", "move_right",
        "move_forward", "move_back"
    )
    var direction := Vector3(input_dir.x, 0.0, input_dir.y)
    velocity.x = direction.x * move_speed
    velocity.z = direction.z * move_speed
    move_and_slide()
```

Pastikan Input Map mempunyai action yang digunakan oleh script. Kod ini contoh asas; controller sebenar perlu mengambil kira kamera, gravity, slope dan animasi.

## 4. UI dan menu

UI Godot biasanya dibina dengan node Control. Asingkan:
- Main Menu;
- Settings;
- Pause Menu;
- HUD;
- dialog pengesahan.

Gunakan container dan anchor supaya UI menyesuaikan diri dengan resolusi dan aspect ratio. Uji pada skrin telefon dan tablet jika kedua-duanya disasarkan.

## 5. Asas prestasi 3D

- Gunakan model dengan tahap detail sesuai jarak kamera.
- Hadkan lampu realtime dan shadow yang mahal.
- Gunakan LOD atau impostor apabila sesuai.
- Kurangkan draw calls dan bahan yang berbeza tanpa sebab.
- Kompres texture dan pilih resolusi mengikut penggunaan.
- Uji pada peranti sasaran sebenar, bukan hanya editor PC.
- Ukur frame time sebelum membuat pengoptimuman.

## 6. Physics dan collision

Gunakan collision shape yang ringkas jika boleh. Mesh collision kompleks boleh meningkatkan kos physics. Pisahkan layer dan mask supaya objek hanya bertembung dengan kategori yang diperlukan.

## 7. Export Android

1. Pasang export template Godot yang sepadan dengan versi editor.
2. Sediakan Android SDK/JDK mengikut dokumentasi versi Godot.
3. Konfigurasi preset Android.
4. Tetapkan package name, orientation, icon dan permission.
5. Export APK untuk ujian; gunakan format penerbitan yang diperlukan untuk store.
6. Uji input sentuh, audio, resume/pause dan prestasi pada telefon sebenar.

## 8. Rujukan rasmi

- [Godot Documentation](https://docs.godotengine.org/en/stable/)
- [GDScript](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/)
- [3D](https://docs.godotengine.org/en/stable/tutorials/3d/)
- [Export Android](https://docs.godotengine.org/en/stable/tutorials/export/)
