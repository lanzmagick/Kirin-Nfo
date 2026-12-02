# Risk, Dependency dan Compatibility Register

## Risk register

| ID | Risiko | Kebarangkalian | Impak | Mitigasi | Owner | Status |
|---|---|---|---|---|---|---|
| R-001 | | rendah/sederhana/tinggi | rendah/sederhana/tinggi | | | |

Nilai risiko selepas mitigasi perlu dibezakan daripada risiko asal. Catat trigger yang menunjukkan risiko sedang berlaku.

## Dependency register

| Dependency | Kegunaan | Versi | Source | License | Criticality | Update plan |
|---|---|---|---|---|---|---|
| | | | | | | |

Periksa direct dan transitive dependencies. Jangan hanya menyalin nama package; catat versi, repository, license dan sebab diperlukan.

## Compatibility matrix

| Komponen | Minimum | Diuji | Maximum/known limit | Notes |
|---|---|---|---|---|
| OS/runtime | | | | |
| SDK/API | | | | |
| Browser/server | | | | |
| Plugin/extension | | | | |
| Build tool | | | | |

Jangan isi versi sebagai disokong sehingga build atau runtime test benar-benar dibuat.

## Change impact

Sebelum dependency upgrade atau API migration:
1. Kenal pasti modul dan public API yang terjejas.
2. Semak release notes rasmi.
3. Jalankan test baseline.
4. Upgrade satu kumpulan dependency yang berkaitan.
5. Jalankan tests dan smoke test.
6. Rekod breaking changes dan rollback route.

## Kriteria penerimaan

- Dependency utama mempunyai sumber dan versi.
- License diperiksa untuk cara pengedaran yang dirancang.
- Compatibility claim mempunyai bukti ujian.
- Risiko kritikal mempunyai mitigasi dan rollback.
- Update cadence dan pemilik dependency jelas.
