# Panduan Sambung Projek Lama

## Prosedur permulaan sesi

1. Buka repository dan sahkan branch serta HEAD terkini.
2. Baca PROJECT_CONTEXT.md jika ada.
3. Bandingkan tarikh dan commit dokumen dengan keadaan repo.
4. Baca changelog, release note, known issues dan workflow.
5. Semak isu, PR dan commit terakhir yang berkaitan dengan permintaan.
6. Jalankan pemeriksaan yang relevan sebelum membuat perubahan.
7. Rumuskan keadaan semasa dalam confirmed facts, assumptions dan blockers.

## Jangan bergantung pada memori sahaja

Memori boleh membantu mengenal pasti peraturan penting tetapi tidak menggantikan fail semasa, commit terkini atau keputusan yang direkod. Jika catatan bercanggah dengan repository, berhenti daripada membuat perubahan berisiko dan utamakan bukti terkini.

## Peraturan branch

- Jangan membuat kerja release dalam branch yang salah.
- Jangan force-push atau reset sejarah tanpa arahan.
- Jangan satukan perubahan tidak berkaitan.
- Jangan buang perubahan pengguna yang belum disimpan.
- Gunakan branch kerja apabila perubahan luas atau berisiko.

## Selepas kerja

Kemas kini status tugas, commit/PR, file changed, ujian yang dijalankan dan tidak dijalankan, masalah belum selesai serta arahan build/test/release yang disahkan.

## Handoff summary

    Project:
    Branch / HEAD:
    Request:
    Changes:
    Tests:
    Not tested:
    Known issues:
    Next safe step:

Jangan tulis status done hanya berdasarkan fail berjaya diubah. Bezakan code changed, build passed, tests passed dan release published.
