# Log Perubahan, Keputusan dan Known Issues

## Change log kerja

Catat perubahan yang memberi kesan kepada architecture, workflow, UI, dependency, data atau release.

| Tarikh | Commit/PR | Perubahan | Sebab | Ujian | Status |
|---|---|---|---|---|---|
| YYYY-MM-DD | SHA/URL | | | | |

## Architecture Decision Record (ADR)

Template:

    ID:
    Tajuk:
    Status: proposed / accepted / superseded
    Konteks:
    Pilihan:
    Keputusan:
    Sebab:
    Kesan positif:
    Trade-off/risiko:
    Migration:
    Tarikh:

## Known issue record

Setiap isu perlu mengandungi:
- ID dan tajuk.
- Versi/commit terjejas.
- Platform dan environment.
- Severity dan priority.
- Langkah reproduction.
- Expected result dan actual result.
- Bukti tanpa secret.
- Workaround.
- Suspected cause jika belum disahkan.
- Owner dan status.
- Regression test selepas fix.

## Status yang dibenarkan

- Confirmed — disokong bukti.
- Likely — petunjuk kuat tetapi belum disahkan.
- Unknown — maklumat belum cukup.
- Fixed, unverified — code berubah tetapi ujian belum lengkap.
- Verified fixed — ujian reproduction/regression berjaya pada environment yang dinyatakan.

## Peraturan

- Jangan padam sejarah bug; tandakan resolved dengan bukti.
- Jangan catat secret atau data peribadi dalam log.
- Jangan salin log mentah yang mengandungi token.
- Bezakan punca sebenar daripada andaian.
- Setiap bug fix penting perlu mempunyai regression coverage.
