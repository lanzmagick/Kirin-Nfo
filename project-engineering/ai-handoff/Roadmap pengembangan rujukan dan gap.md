# Roadmap Pengembangan Rujukan dan Gap

Dokumen ini ialah senarai kerja berterusan untuk mengembangkan Kirin-Nfo. Ia menghalang topik yang belum lengkap daripada terlupa apabila projek lain sedang dibina.

## Cara membaca status

- **Ada** — panduan asas atau struktur sudah tersedia.
- **Perlu dikembangkan** — topik sudah disebut tetapi memerlukan contoh, edge case atau panduan lebih mendalam.
- **Perlu disahkan** — kandungan perlu dibandingkan dengan dokumentasi rasmi dan versi semasa.
- **Perlu diuji** — contoh perlu dibina, dijalankan atau diuji pada platform sebenar.
- **Belum mula** — belum ada panduan yang mencukupi.

Status ini bukan pengesahan bahawa sesuatu kod atau konfigurasi sudah diuji.

## 1. Android app development

| Topik | Status | Kerja seterusnya |
|---|---|---|
| Architecture, Repository, UDF dan DI | Ada | Tambah contoh projek end-to-end dengan test doubles. |
| Modularization dan dependency boundary | Ada | Tambah contoh multi-module sebenar dan ukur build time. |
| UI/UX dan adaptive layout | Ada | Tambah pattern list-detail, tablet, foldable dan multi-window. |
| Compose component library | Ada | Tambah catalog bagi form, search, navigation, dialog, snackbar dan loading. |
| Storage dan networking | Ada | Tambah contoh migration Room, pagination, retry dan offline conflict. |
| Permission dan security | Perlu dikembangkan | Tambah permission matrix, Keystore, exported component, deep link dan backup rules. |
| Background work dan media | Perlu dikembangkan | Tambah WorkManager, foreground service, download manager, audio focus dan media session. |
| Testing dan performance | Ada | Tambah contoh Macrobenchmark, Baseline Profile, accessibility dan screenshot regression. |
| Build variants dan release | Ada | Uji template build multi-ABI, signing verification, APK install dan AAB validation. |
| Compatibility | Perlu dikembangkan | Tambah API-level matrix, foldable, vendor behavior dan minimum device set. |

## 2. SourceMod dan Left 4 Dead 2

| Topik | Status | Kerja seterusnya |
|---|---|---|
| Plugin lifecycle dan resource cleanup | Ada | Tambah contoh modular plugin yang lengkap. |
| Menu, panel, chat dan HUD UX | Ada | Tambah standard layout, pagination, localization dan confirmation pattern. |
| Event dan hook lifecycle | Ada | Bina katalog event daripada game resource dan sahkan field/type sebenar. |
| Left4DHooks | Perlu dikembangkan | Buat indeks native/forward dengan versi dan contoh yang benar-benar sah. |
| SDKHooks dan SDKTools | Perlu dikembangkan | Tambah matriks callback, parameter, return behavior dan risiko hook. |
| Entity, timer dan client lifetime | Ada | Tambah contoh test map transition, disconnect dan entity reuse. |
| GameData dan signature | Belum mula | Dokumentasikan file layout, signature, offset, verification dan fallback. |
| Admin, ConVar dan translation | Ada | Tambah template access matrix dan localization QA. |
| VPK | Ada | Tambah katalog asset path, materials, models, sounds, particles, scripts dan map packaging. |
| Compatibility | Perlu disahkan | Rekod SourceMod, Metamod, game build, extension dan dependency yang benar-benar diuji. |

## 3. GitHub, Actions dan Pages

| Topik | Status | Kerja seterusnya |
|---|---|---|
| Repository maintenance dan Git | Ada | Tambah prosedur recovery dan konflik kerja kolaboratif. |
| Workflow manual dan trigger | Ada | Tambah template yang boleh terus disalin untuk build, test, prerelease dan stable. |
| Reusable workflows | Ada | Sahkan contoh semasa, permissions dan secret passing dengan repo ujian. |
| Matrix, cache dan concurrency | Ada | Tambah contoh multi-project/multi-ABI beserta cache key dan cancellation. |
| Release dan release asset | Ada | Tambah audit asset, checksums, signature dan rollback release. |
| GitHub API dan CLI | Ada | Tambah pagination, rate limits, webhook verification dan token permissions. |
| GitHub Pages | Ada | Tambah preview/staging, custom domain runbook dan deployment recovery. |
| Static-site UX | Ada | Tambah template search, version switcher, sidebar dan mobile navigation. |
| Action versions | Perlu disahkan | Semak action version dan runner support semasa setiap kali template dikemas kini. |

## 4. Blogger theme development

| Topik | Status | Kerja seterusnya |
|---|---|---|
| XML, namespace dan Blogger tags | Ada | Tambah rujukan tag mengikut page context dan versi/theme baseline. |
| Widget dan includable | Ada | Tambah katalog widget dengan input/output dan fallback. |
| Responsive layout dan design tokens | Ada | Tambah starter theme yang boleh diimport dan diuji pada test blog. |
| Komponen reusable | Ada | Sediakan header, menu, post card, post body, sidebar, pagination dan footer yang diuji. |
| SEO dan performance | Ada | Tambah audit metadata, structured data dan Core Web Vitals menggunakan halaman sebenar. |
| Comments, search dan labels | Perlu dikembangkan | Uji behavior, empty state, pagination dan mobile. |
| Complete starter theme | Perlu diuji | Jangan label complete/import-ready sebelum import ke test blog dan uji semua page type. |
| Backup dan recovery | Ada | Tambah prosedur rollback dengan contoh backup theme dan content berasingan. |

## 5. UI/UX dan design system

| Topik | Status | Kerja seterusnya |
|---|---|---|
| User research dan design thinking | Ada | Tambah template interview notes, observation dan evidence log. |
| Information architecture dan user flow | Ada | Tambah contoh app, dashboard, plugin settings dan documentation site. |
| Wireframe dan prototype | Ada | Tambah checklist prototype interaction dan design review. |
| Design tokens dan component contract | Ada | Tambah token naming/versioning dan component deprecation process. |
| Accessibility dan usability | Ada | Tambah ujian dengan assistive technology sebenar. |
| UI handoff | Ada | Tambah redline/asset specification dan interaction handoff template. |
| Visual regression | Perlu dikembangkan | Tambah baseline policy dan cara mengelakkan false positives. |
| Cross-platform design | Perlu dikembangkan | Sediakan mapping antara Material, web components, Blogger dan in-game menu. |
| Katalog gaya visual UI moden | Ada | Tambah contoh perbandingan theme dan recipe mengikut kategori app. |
| Morphism-style UI | Ada | Tambah contoh design system gabungan, variasi glass surfaces dan component recipes lintas Android/web/Blogger. |
| Glassmorphism dan Liquid Glass | Ada | Bezakan CSS glassmorphism daripada bahan sistem Liquid Glass; uji contrast, fallback dan performance sebenar. |
| Neumorphism, Skeuomorphism dan Claymorphism | Ada sebagai rujukan | Tambah contoh component, theme tokens dan bila gaya ini patut dielakkan. |
| Motion dan transisi skrin | Ada sebagai panduan | Tambah demo Android/web untuk slide, fade-through, shared element, predictive back dan scroll-linked motion. |
| Microinteraction dan haptic | Ada sebagai panduan | Bina katalog komponen dengan state machine serta haptic mapping mengikut platform. |
| Progress dan loading | Ada sebagai panduan | Bina demo linear, circular, segmented, stepper, skeleton, shimmer dan queue progress berdasarkan state sebenar. |
| Animated logo dan custom loader | Ada sebagai panduan | Tambah contoh SVG, AnimatedVectorDrawable, Lottie dan Rive; semak saiz asset, license dan reduced motion. |
| UI effects premium | Ada sebagai katalog asas | Tambah recipe untuk glow, gradient border, parallax, particles, liquid morph dan 3D tilt, kemudian ukur performance. |
| Visual QA | Perlu dikembangkan | Tambah motion spec, accessibility review, screenshot/video capture dan ujian peranti sebenar. |

## 6. Project Engineering dan AI Handoff

| Topik | Status | Kerja seterusnya |
|---|---|---|
| Project specification dan acceptance criteria | Ada | Tambah contoh lengkap bagi app, plugin, VPK, website dan theme. |
| Repository audit | Ada | Uji checklist pada beberapa repo sebenar dan perhalusi. |
| Project context dan handoff | Ada | Gunakan PROJECT_CONTEXT.md dalam setiap repo projek baharu. |
| Pembangunan produk digital dengan AI | Ada sebagai panduan | Tambah contoh workflow sebenar untuk app, website, Blogger, AI coding agent, design-to-code dan semakan source export. |
| Decision log dan known issues | Ada | Tambah template changelog ringkas dan issue linking. |
| Risk/dependency/compatibility register | Ada | Tambah license review, SBOM dan dependency update policy. |
| QA dan regression | Ada | Tambah automation evidence dan standard pass/fail gate. |
| Release, rollback dan provenance | Ada | Tambah contoh release manifest dengan commit, toolchain, checksum dan signature. |

## 7. Piawaian kualiti dokumen

Gunakan senarai ini untuk semua bidang, bukan hanya lima bidang utama:

- [ ] Tujuan dan skop jelas.
- [ ] Versi platform/tool dinyatakan jika mempengaruhi langkah.
- [ ] Sumber rasmi dipautkan.
- [ ] Contoh ditandakan sama ada pseudocode, sample atau tested.
- [ ] Prasyarat dan langkah setup dinyatakan.
- [ ] Normal flow, edge case dan failure mode diterangkan.
- [ ] Security, privacy dan license dipertimbangkan.
- [ ] Ujian dan expected result disediakan.
- [ ] Troubleshooting menerangkan gejala, kemungkinan punca dan pemeriksaan.
- [ ] Changelog atau last reviewed date dikemas kini.
- [ ] README parent menyenaraikan dokumen baharu.
- [ ] Relative links dan gaya nama fail diperiksa.

## 8. Peraturan supaya AI tidak tersalah sambung

1. Baca README root dan Project Context sebelum mengubah repository.
2. Periksa branch dan commit semasa; jangan menganggap catatan lama masih tepat.
3. Baca panduan berkaitan platform sebelum menulis kod.
4. Semak dokumentasi rasmi untuk API/version yang mungkin berubah.
5. Jangan mereka signature, native, data tag, command, workflow action atau setting.
6. Jika belum pasti, label sebagai unknown atau perlu disahkan.
7. Jangan kata tested, compiled, deployed atau released tanpa bukti.
8. Jangan buang code/folder/workflow yang kelihatan tidak digunakan tanpa memeriksa rujukan dan arahan projek.
9. Setiap fix penting perlu menghasilkan regression test atau langkah manual yang boleh diulang.
10. Selepas selesai, kemas kini context, status roadmap dan known issues.

## Keutamaan seterusnya

1. Lengkapkan Project Context dalam setiap repo yang sedang aktif.
2. Bina contoh projek Android yang kecil tetapi end-to-end.
3. Bina plugin SourceMod contoh dengan test plan dan cleanup.
4. Bina starter GitHub Pages yang accessible dan responsive.
5. Import dan uji Blogger starter theme pada test blog.
6. Bentuk component catalog lintas platform berdasarkan design system UI/UX.
7. Sahkan semua dokumentasi API/extension mengikut versi yang digunakan.

Roadmap ini ialah backlog yang hidup. Tandakan item selesai hanya selepas kandungan, indeks dan bukti semakan dikemas kini.
