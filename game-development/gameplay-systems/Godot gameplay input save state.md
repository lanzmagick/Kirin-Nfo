# Godot: Input, Gameplay State dan Save System

Panduan ini menerangkan cara memisahkan input pemain, sistem gameplay dan penyimpanan progress supaya projek mudah dikembangkan.

## 1. Input Map

Daftarkan action melalui **Project > Project Settings > Input Map**. Gunakan nama action seperti:
- `move_left`
- `move_right`
- `jump`
- `interact`
- `pause_game`

Contoh:

```gdscript
func _physics_process(delta: float) -> void:
    var direction := Input.get_axis("move_left", "move_right")
    velocity.x = direction * move_speed

    if Input.is_action_just_pressed("jump") and is_on_floor():
        velocity.y = jump_velocity

    move_and_slide()
```

Contoh ini mengandaikan script berada pada CharacterBody2D/CharacterBody3D dengan property yang sesuai. Gunakan input action, bukan hardcode key, supaya keyboard, gamepad dan touch boleh dipetakan semula.

## 2. Pisahkan sistem gameplay

Contoh pembahagian tanggungjawab:
- Player controller: gerakan dan tindakan watak.
- Health component: HP, damage dan death.
- Inventory: item yang dimiliki.
- Quest system: objektif dan progress.
- UI: memaparkan state melalui signal.
- Save system: serialize progress.
- Game flow: menu, loading, gameplay, pause dan result.

Jangan letakkan semua logic dalam satu script Player atau satu Autoload besar.

## 3. State machine

State machine membantu mengawal keadaan yang saling eksklusif seperti Idle, Run, Jump, Attack dan Dead.

```gdscript
enum PlayerState {
    IDLE,
    RUN,
    JUMP,
    ATTACK,
    DEAD
}

var state: PlayerState = PlayerState.IDLE

func change_state(next_state: PlayerState) -> void:
    if state == next_state:
        return

    state = next_state
    state_changed.emit(state)
```

Contoh menunjukkan idea state dan signal. Dalam sistem sebenar, masukkan peraturan transition dan entry/exit behavior supaya state tidak boleh berubah ke kombinasi yang tidak sah.

## 4. Signal untuk komunikasi

Gunakan signal apabila satu sistem perlu memberitahu sistem lain tentang sesuatu yang berlaku:

```gdscript
signal health_changed(current: int, maximum: int)
signal died

func take_damage(amount: int) -> void:
    health = max(health - amount, 0)
    health_changed.emit(health, max_health)

    if health == 0:
        died.emit()
```

UI boleh connect kepada `health_changed` tanpa Player perlu mengetahui susunan node UI.

## 5. Autoload dan global state

Autoload sesuai untuk sistem yang benar-benar diperlukan merentasi scene seperti:
- pengurus audio;
- konfigurasi pengguna;
- save/load service;
- game session coordinator.

Jangan jadikan semua script sebagai Autoload. Gunakan scene node, Resource dan signal jika skopnya hanya satu bahagian permainan. Autoload Godot bukan singleton mutlak dari segi reka bentuk; ia ialah node yang dimuatkan di root scene tree.

## 6. Simpan progress ke user://

Contoh ringkas JSON save:

```gdscript
const SAVE_PATH := "user://save.json"

func save_game(data: Dictionary) -> Error:
    var file := FileAccess.open(SAVE_PATH, FileAccess.WRITE)
    if file == null:
        return FileAccess.get_open_error()

    file.store_string(JSON.stringify(data))
    return OK

func load_game() -> Dictionary:
    if not FileAccess.file_exists(SAVE_PATH):
        return {}

    var file := FileAccess.open(SAVE_PATH, FileAccess.READ)
    if file == null:
        return {}

    var parsed = JSON.parse_string(file.get_as_text())
    if parsed is Dictionary:
        return parsed

    return {}
```

Untuk permainan sebenar:
- letakkan schema version dalam save;
- validasi setiap field semasa load;
- sediakan default apabila field tiada;
- tangani fail rosak;
- gunakan backup atau slot save jika progress penting;
- jangan percaya fail save yang boleh diubah pemain jika ia mempengaruhi multiplayer/leaderboard.

## 7. Data Resource

Gunakan Resource untuk data yang boleh digunakan semula seperti item, senjata, musuh dan konfigurasi level. Bezakan data definisi daripada state runtime. Contohnya, resource item menerangkan nama/rarity/icon, manakala inventory menyimpan jumlah dan status item yang dimiliki.

## 8. Pause dan time scale

Bezakan pause gameplay daripada pause keseluruhan tree. UI menu mungkin perlu terus berjalan semasa gameplay berhenti. Tetapkan process mode node yang sesuai dan uji timer, animation, audio serta input ketika pause.

## 9. Troubleshooting

| Masalah | Pemeriksaan |
|---|---|
| Input tidak berfungsi | Nama action, Input Map, focus UI dan input handling |
| Player bergerak tidak konsisten | Physics process, delta dan physics tick |
| State berubah berulang | Transition condition atau signal dipanggil berkali-kali |
| UI tidak dikemas kini | Signal tidak connect atau data tidak dipancarkan |
| Save hilang | Path, permission, error ketika write atau data tidak diserialkan |
| Load crash | Field hilang/jenis salah dalam JSON; tambah validation dan default |
| Data global bercampur | Skop Autoload terlalu luas; pisahkan manager dan state |

## Rujukan rasmi

- [Godot InputEvent and InputMap](https://docs.godotengine.org/en/stable/tutorials/inputs/index.html)
- [InputMap class](https://docs.godotengine.org/en/stable/classes/class_inputmap.html)
- [Autoloads versus regular nodes](https://docs.godotengine.org/en/stable/tutorials/best_practices/autoloads_versus_regular_nodes.html)
- [Saving games](https://docs.godotengine.org/en/stable/tutorials/io/saving_games.html)
- [Runtime file loading and saving](https://docs.godotengine.org/en/stable/tutorials/io/runtime_file_loading_and_saving.html)
