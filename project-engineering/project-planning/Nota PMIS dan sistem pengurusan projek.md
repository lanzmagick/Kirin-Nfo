# Nota PMIS dan Sistem Pengurusan Projek

## Maksud PMIS

PMIS lazimnya digunakan sebagai singkatan kepada Project Management Information System: sistem untuk merekod, menyusun dan memantau maklumat projek seperti skop, tugas, jadual, kos, risiko, keputusan, dokumen dan status.

Istilah ini tidak semestinya bermaksud satu produk atau standard tertentu. Keperluan sebenar perlu ditentukan daripada proses pengguna dan jenis projek.

## Fungsi teras yang boleh dipertimbangkan

- Portfolio dan project overview.
- Project brief, objective dan scope.
- Milestone, task, owner dan due date.
- Status, dependency dan blocker.
- Risk/issue register.
- Change request dan approval.
- Document/decision log.
- Timeline, progress dan report.
- Role, permission dan audit trail.

## UI/UX untuk PMIS

- Dashboard memaparkan perkara yang memerlukan tindakan, bukan terlalu banyak nombor.
- Status mempunyai definisi konsisten dan warna bukan satu-satunya petunjuk.
- Filter dan search membantu projek besar.
- Setiap task mempunyai owner, status, due date dan activity history.
- Tindakan berisiko memerlukan confirmation dan rekod siapa melakukannya.
- Mobile view mengutamakan update status, notifikasi dan tugasan segera.
- Empty state menerangkan cara memulakan projek.
- Audit history boleh dicari dan difahami.

## Data model permulaan

Entity yang lazim: Project, Member/Role, Task, Milestone, Dependency, Risk, Issue, Change Request, Decision, Attachment dan Activity/Audit Event.

Jangan cipta semua entity sebelum mengenal pasti aliran sebenar. Mulakan dengan skop minimum dan elakkan duplicate source of truth.

## Nota istilah belum disahkan

Arahan menyebut PISM2X. Istilah itu belum dapat disahkan sebagai PMIS atau nama produk lain. Rujuk [nota istilah belum disahkan](../ai-handoff/Nota%20istilah%20belum%20disahkan.md); jangan menganggap kedua-duanya sama tanpa konteks tambahan.

## Kaedah menentukan skop

Temu bual pengguna, senaraikan proses sedia ada, tentukan role, tandakan maklumat sensitif, dan tulis acceptance criteria sebelum membina dashboard atau database.
