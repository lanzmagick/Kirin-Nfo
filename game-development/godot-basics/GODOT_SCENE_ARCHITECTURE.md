# Godot: Scene, Node dan Komunikasi Sistem

Godot membina game melalui scene yang mengandungi node. Scene boleh disimpan sebagai resource dan digunakan semula dalam scene lain. Dokumen ini memfokuskan cara membahagikan game supaya kod mudah dikembangkan.

## 1. Scene tree

%%%text
Main (Node)
├── World (Node3D)
│   ├── Environment
│   ├── Player (CharacterBody3D)
│   └── Enemies
└── HUD (CanvasLayer)
    └── HealthBar
%%%

Setiap node sepatutnya mempunyai tanggungjawab yang jelas:
- Player: input, gerakan dan state pemain.
- World: level, spawn point dan objek dunia.
- HUD: paparan maklumat kepada pemain.
- GameManager: aliran game global yang benar-benar perlu dikongsi.

Jangan jadikan satu scene utama sebagai tempat semua logik, UI, AI dan sistem save.

## 2. Instance scene

Simpan objek boleh guna semula sebagai scene berasingan seperti Player.tscn, Enemy.tscn, Pickup.tscn atau InventorySlot.tscn.

%%%gdscript
@export var pickup_scene: PackedScene

func spawn_pickup(at_position: Vector3) -> void:
    var pickup := pickup_scene.instantiate()
    get_tree().current_scene.add_child(pickup)
    pickup.global_position = at_position
%%%

Pastikan PackedScene sudah ditetapkan dalam Inspector. Semak parent yang sesuai supaya transform dan lifecycle objek mudah difahami.

## 3. NodePath dan rujukan node

Gunakan rujukan yang jelas dan stabil. @onready sesuai apabila node perlu dicari selepas scene masuk ke tree:

%%%gdscript
@onready var health_bar: ProgressBar = $HUD/HealthBar
%%%

Jika node pilihan boleh tiada, kendalikan nilai null dengan jelas. Elakkan path yang terlalu bergantung pada struktur scene yang kerap berubah.

## 4. Signals untuk komunikasi

Signals membolehkan satu node memaklumkan peristiwa tanpa perlu mengenali semua penerima.

%%%gdscript
signal health_changed(current: int, maximum: int)

func take_damage(amount: int) -> void:
    health -= amount
    health_changed.emit(health, max_health)
%%%

HUD boleh menyambung signal itu untuk mengemas kini bar kesihatan. Ini mengurangkan kebergantungan terus antara sistem player dan UI.

Gunakan signal untuk peristiwa, bukan menggantikan semua pemanggilan fungsi. Jika satu objek perlu meminta hasil daripada objek lain, fungsi biasa mungkin lebih sesuai.

## 5. Groups

Groups membantu mengurus sekumpulan node yang mempunyai peranan serupa, contohnya semua musuh atau objek yang boleh dikutip.

%%%gdscript
for enemy in get_tree().get_nodes_in_group("enemies"):
    enemy.apply_slow(2.0)
%%%

Pastikan nama group konsisten dan semak jenis node atau method yang dipanggil. Jangan anggap semua ahli group mempunyai API sama melainkan kontrak itu ditetapkan.

## 6. Autoload dan global state

Autoload sesuai untuk sistem global yang perlu dicapai dari banyak scene seperti audio manager atau save manager. Jangan jadikan semua script sebagai singleton; ia meningkatkan kebergantungan dan menyukarkan ujian.

Simpan data global minimum. Data level atau enemy yang hanya digunakan dalam satu scene patut kekal dalam skop scene tersebut.

## 7. Resource dan data

Resource sesuai untuk data yang boleh digunakan semula seperti stats item, konfigurasi musuh atau definisi senjata. Asingkan definisi data daripada state runtime.

Contoh konsep:
- ItemData.tres: nama, ikon, nilai asas.
- Inventory: jumlah dan susunan item semasa pemain.
- Item scene: paparan atau interaksi item di dunia.

Jangan ubah Resource shared secara tidak sengaja apabila hanya mahu mengubah salinan runtime.

## 8. Physics dan frame update

- Gunakan _physics_process(delta) untuk gerakan/physics yang memerlukan tick physics tetap.
- Gunakan _process(delta) untuk kemas kini setiap frame yang tidak memerlukan physics tick.
- Gunakan delta untuk gerakan yang konsisten merentas frame rate.
- Elakkan kerja berat seperti scan seluruh scene tree atau membina semula UI setiap frame.

## 9. Susun atur projek

%%%text
res://
├── scenes/
│   ├── player/
│   ├── enemies/
│   ├── levels/
│   └── ui/
├── scripts/
│   ├── systems/
│   └── utilities/
├── resources/
├── assets/
│   ├── models/
│   ├── materials/
│   ├── textures/
│   └── audio/
└── project.godot
%%%

Susunan sebenar bergantung kepada skala projek. Utamakan konsistensi dan elakkan struktur terlalu dalam untuk projek kecil.

## 10. Prestasi dan debugging

- Gunakan profiler untuk mencari bottleneck sebelum mengoptimumkan.
- Kurangkan node dan draw call yang tidak perlu.
- Pilih resolusi texture dan tahap detail model ikut peranti sasaran.
- Uji pada telefon sebenar jika sasaran ialah Android.
- Gunakan Output, Debugger dan Remote Scene Tree untuk memeriksa state runtime.

## Dokumentasi rasmi

- [Nodes and scenes](https://docs.godotengine.org/en/stable/getting_started/step_by_step/nodes_and_scenes.html)
- [Signals](https://docs.godotengine.org/en/stable/getting_started/step_by_step/signals.html)
- [Resources](https://docs.godotengine.org/en/stable/tutorials/scripting/resources.html)
- [Performance](https://docs.godotengine.org/en/stable/tutorials/performance/index.html)
