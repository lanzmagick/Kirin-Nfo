# Discord & API

Folder ini mengumpulkan rujukan Discord API, bot dan sistem audio.

## Panduan
- [Discord Developer Guide](Discord%20developer%20guide.md) — Application, Bot, Gateway, intents, slash commands, interactions, rate limits, voice dan keselamatan.

## Skop
Discord REST API, Gateway, OAuth2, permission, bot lifecycle, voice connection, audio pipeline, deployment dan pengurusan token.

## Prinsip
- Gunakan permission dan intents minimum.
- Simpan token dalam secret manager.
- Hormati rate limits dan terma platform.
- Tutup proses audio dan resource apabila task tamat.

## Kamus istilah
- [Kamus istilah](Glossary.md) — definisi ringkas istilah teknikal bidang ini.

<details>
<summary>Subfolder Discord</summary>

- [Bot API](bot-api/README.md) — REST, Gateway dan interactions.
- [Audio & Voice](audio-voice/README.md) — voice connection dan pipeline audio.
- [Integrations](integrations/README.md) — webhook dan servis luaran.

</details>
