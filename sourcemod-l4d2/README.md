# SourceMod & Left 4 Dead 2

Folder ini mengumpulkan rujukan plugin server L4D2 dan kandungan add-on Source Engine.

## Panduan
- [SourceMod & SourcePawn Guide](Sourcemod%20sourcepawn%20guide.md) — struktur plugin, SourcePawn, event, hook, client/entity validation, timer dan debugging.

## Skop
SourceMod, SourcePawn, Metamod:Source, SDKTools, SDKHooks, Left4DHooks, Multi-Colors, natives, forwards, commands, ConVars, in-game UI dan VPK addons.

## Prinsip
- Pastikan versi extension serasi dengan server.
- Validasi client dan entity sebelum digunakan.
- Bersihkan timer, hook dan handle.
- Uji pada server pembangunan sebelum server awam.
- Bezakan plugin server .smx daripada kandungan addon .vpk.
- Semak permission pada masa tindakan dilaksanakan, bukan menu sahaja.

## Kamus istilah
- [Kamus istilah](Glossary.md) — definisi ringkas istilah teknikal bidang ini.

<details>
<summary>Subfolder SourceMod dan L4D2</summary>

- [SourcePawn](sourcepawn/README.md) — bahasa dan struktur plugin.
- [Plugin Architecture](plugin-architecture/README.md) — lifecycle, resource dan pembahagian modul.
- [Plugin Testing](plugin-testing/README.md) — compile, test server dan diagnosis runtime.
- [L4D2 Events & Hooks](l4d2-events-hooks/README.md) — event dan hook permainan.
- [Admin Commands](admin-commands/README.md) — command, ConVar dan access control.
- [UI UX Plugin](ui-ux/README.md) — menu, panel, chat, HUD dan player feedback.
- [VPK Packaging](vpk-packaging/README.md) — struktur addon, addoninfo.txt dan pembungkusan VPK.

</details>
