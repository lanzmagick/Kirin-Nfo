# Panduan Pembangunan Produk Digital dengan AI

## Tujuan

Panduan ini menerangkan cara menggunakan GPT dan alat AI lain untuk merancang, mereka bentuk, membina, menguji serta menerbitkan aplikasi Android, website, template website, tema Blogger, dashboard, game dan produk digital lain.

Idea utamanya: **GPT bukan keseluruhan development stack.** Developer biasanya menggabungkan model AI dengan editor kod, design tool, repository, backend, testing dan hosting. Pilih alat berdasarkan produk; jangan memasukkan terlalu banyak servis hanya kerana ia popular.

Panduan ini ialah peta pemilihan dan workflow. Semak dokumentasi rasmi setiap alat kerana nama model, harga, kuota, ciri dan sokongan platform boleh berubah.

## 1. Faham istilah: GPT, model, agent dan app builder

| Istilah | Maksud | Contoh kegunaan |
|---|---|---|
| AI model / GPT model | Model yang memahami prompt, menganalisis dan menghasilkan jawapan atau kod | Menulis Kotlin, CSS, SQL, dokumentasi dan test |
| ChatGPT | Aplikasi untuk berbual, menyelidik, menganalisis fail, menghasilkan aset dan menyusun kerja | Idea, spesifikasi, review design dan penerangan |
| Custom GPT | Assistant yang dikonfigurasi dengan arahan, knowledge dan tools tertentu; bukan bermaksud ia model asas yang berbeza | Assistant khusus untuk Blogger, Android atau QA jika ciri ini tersedia |
| Coding agent | Model bersama tools yang boleh memahami repo, mengedit fail, menjalankan command/test dan menyediakan perubahan untuk disemak | Implement feature, baiki bug, refactor dan review |
| AI app builder | Platform prompt-to-app yang menjana prototype atau aplikasi dalam workspace platform tersebut | Landing page, dashboard, CRUD app dan MVP |
| IDE/editor | Persekitaran tempat developer membuka, mengedit, menjalankan dan debug source code | Android Studio, VS Code, Cursor dan editor lain |
| Design/prototype tool | Alat untuk menyusun skrin, komponen dan interaction sebelum atau semasa coding | Figma dan Figma Make |

Jangan keliru antara **model** dengan **agent**. Model menjana dan menganalisis; agent menyediakan akses kepada fail, terminal, Git, ujian dan tools supaya kerja boleh dibuat dalam repository. Hasil agent masih perlu diperiksa oleh developer.

Custom GPT pula bukan syarat untuk membina app. Ia konfigurasi assistant dengan arahan, knowledge dan tools, bukan satu bahasa programming atau IDE. Ketersediaannya bergantung pada akaun/workspace; halaman bantuan OpenAI yang disemak pada 3 Disember 2026 menyatakan penciptaan/penerbitan GPT baharu tidak tersedia pada akaun peribadi Free, Go, Plus dan Pro. Gunakan Project instructions, fail context, prompt boleh ulang dan panduan dalam repository sebagai alternatif yang lebih mudah dipindahkan.

## 2. Pilihan ChatGPT dan coding workflow

| Mod / alat | Gunakan apabila | Hasil yang diharapkan |
|---|---|---|
| ChatGPT Chat | Bertanya, brainstorm, belajar API, menyusun idea atau meminta contoh kecil | Penjelasan, pelan dan cadangan |
| ChatGPT Work | Tugasan berbilang langkah yang mempunyai hasil untuk disemak, fail, sumber dan workflow | Dokumen, analisis, perubahan kerja dan output yang boleh direview |
| OpenAI Codex | Kerja coding pada repository: memahami struktur, edit source, debug, menjalankan ujian dan menyediakan diff | Perubahan kod yang boleh diperiksa dan diuji |
| Codex IDE extension | Mahu coding agent berada di sebelah source dalam editor | Context dari fail terbuka, edit dan diff dalam IDE |
| Codex CLI | Mahu agent bekerja melalui terminal pada folder projek | Pemeriksaan repo, edit dan arahan terminal |
| Image generation | Mahu konsep visual, ilustrasi, icon concept atau artwork baharu | Imej rujukan/aset visual; bukan pengganti source vector atau code |
| Web search / dokumentasi | Perlu API, versi library, harga, polisi atau perubahan semasa | Maklumat terkini yang disahkan daripada sumber berkaitan |

Untuk coding, Codex boleh digunakan melalui pengalaman web/cloud, CLI dan IDE extension. Dokumentasi OpenAI menyenaraikan integrasi editor seperti VS Code, Cursor dan Windsurf, serta pilihan Xcode dan JetBrains. Pilih cara yang sesuai dengan cara kerja dan akses akaun.

**Amalan penting:** minta agent buat satu perubahan yang jelas, periksa diff, jalankan test/build dan simpan checkpoint Git. Jangan beri arahan besar yang mengubah seluruh repo tanpa plan dan acceptance criteria.


### Cara memilih model AI

Nama dan susunan model berubah dari semasa ke semasa, jadi pilih berdasarkan kerja, bukan nombor model semata-mata:

- **Planning dan architecture:** gunakan model yang kuat dalam reasoning dan boleh membaca konteks panjang.
- **Coding dan debugging:** pilih model/coding agent yang boleh memahami banyak fail, menerangkan diff dan menjalankan tool.
- **UI dan visual:** gunakan model multimodal untuk menilai screenshot, serta image generation untuk menghasilkan konsep artwork.
- **Tugas kecil/rutin:** model yang lebih pantas dan menjimatkan boleh digunakan jika kualitinya mencukupi.
- **Dokumentasi semasa:** gunakan web search atau sumber rasmi; jangan bergantung pada ingatan model untuk API yang kerap berubah.

Contoh ekosistem agent yang boleh dibandingkan termasuk OpenAI Codex, GitHub Copilot, Claude agents dan Gemini-based agents. VS Code dan Android Studio menyokong pilihan agent/model yang berbeza; semak sokongan dan syarat akaun semasa. Tidak perlu memasang semua serentak—uji satu atau dua pilihan dengan task yang sama dan bandingkan ketepatan, kos serta kemudahan review.

## 3. Alat yang biasa digabungkan dengan GPT

### A. Design dan UI prototyping

| Alat | Peranan | Sesuai untuk |
|---|---|---|
| Figma Design | Wireframe, design system, component, responsive screen dan handoff | App, website, dashboard dan design system |
| Figma Make | Mengubah prompt atau design sedia ada menjadi prototype interaktif/web app untuk dicuba dan diperhalusi | Idea awal, UI proof-of-concept dan prototype |
| Image generation | Mencipta konsep artwork, background, visual hero dan ilustrasi | Branding, onboarding, game concept dan website |
| SVG / icon library | Ikon vector yang konsisten dan boleh diskalakan | Navigation, toolbar dan control |
| Rive | Animasi vector yang boleh bertindak balas terhadap state/input | Button, logo dan interactive loader |
| Lottie | Memainkan animasi vector yang telah direka | Success, empty state, onboarding dan logo loader |

Jangan jadikan prototype AI sebagai design system secara automatik. Semak grid, spacing, typography, responsive behavior, accessibility dan component reuse. Figma Make ialah alat prompt-to-app/prototype; bezakan hasil prototype daripada aplikasi production yang sudah melalui QA.

### B. Editor dan IDE

| Alat | Kegunaan |
|---|---|
| Android Studio | Pembangunan Android native, Kotlin, Jetpack Compose, Gradle, emulator, Logcat dan profiling |
| Visual Studio Code | Editor serba guna untuk HTML/CSS/JS, TypeScript, Python, configuration dan dokumentasi |
| Cursor / Windsurf | Editor berorientasikan AI coding; semak kemampuan, plan dan integrasi semasa |
| IntelliJ IDEA / JetBrains | Kotlin, Java dan projek JVM |
| Godot Editor | Scene, script, UI, animation, shader dan game testing |
| Editor XML/HTML | Mengubah template Blogger dan fail markup secara teliti |

Editor perlu dipilih berdasarkan platform dan toolchain projek. Untuk Android, Android Studio kekal tempat penting untuk Gradle sync, emulator, Logcat, build variant, test dan profiling walaupun source code dibantu oleh agent.

### C. AI app builders dan prompt-to-app

Contoh platform yang boleh dinilai:

- **Figma Make** — bermula daripada prompt atau Figma design untuk prototype dan web app interaktif.
- **v0** — sesuai dinilai untuk UI/component dan workflow web yang berasaskan React/Next.js.
- **Bolt.new** — sesuai untuk prototyping web/full-stack melalui prompt dan iterasi.
- **Lovable** — sesuai untuk menghasilkan MVP web app melalui prompt.
- **Replit Agent** — membina dan menguji projek dalam persekitaran coding Replit.

Platform ini berguna untuk mencuba idea atau menghasilkan rangka awal. Sebelum memilih, periksa:
1. Bolehkah source code dieksport atau disegerakkan ke GitHub?
2. Adakah backend/database milik sendiri atau terikat kepada platform?
3. Bolehkah environment variable dan secret dikawal dengan selamat?
4. Bolehkah ujian automated dijalankan?
5. Apakah had penggunaan, harga, kuota dan syarat hosting?
6. Bolehkah projek dipindahkan keluar tanpa kehilangan data atau fungsi?

Jangan anggap semua app builder sesuai untuk Android native atau template Blogger. Kebanyakannya lebih sesuai untuk web prototype atau web app.

### D. Version control dan kolaborasi

- **Git** — menyimpan sejarah perubahan dan membolehkan rollback.
- **GitHub** — repository, Issues, Pull Requests, code review, Actions dan Releases.
- **README.md** — cara setup, build dan jalankan projek.
- **AGENTS.md / project instructions** — arahan untuk coding agent mengikut repo, jika tool menyokong format tersebut.
- **Project Context** — rekod branch, commit, versi, struktur, keputusan, status test dan isu semasa.

Sambungkan app builder/IDE ke repository sendiri seawal mungkin. Jangan biarkan satu-satunya salinan projek terkunci dalam workspace AI. Review perubahan sebelum merge ke branch utama.

### E. Backend, database dan API

| Perkhidmatan | Fungsi biasa | Pilih apabila |
|---|---|---|
| Supabase | PostgreSQL, Auth, Storage, Realtime dan Edge Functions | Perlu database relational dan backend siap guna |
| Firebase | Authentication, Firestore, Storage, messaging dan servis aplikasi Google | Perlu ekosistem Firebase dan SDK client |
| Cloudflare Workers | API/backend serverless dan logic di edge | Perlu endpoint, routing atau backend ringan |
| Cloudflare D1 | SQLite database untuk Worker | Perlu database relational ringan dalam ekosistem Cloudflare |
| Cloudflare R2 | Object storage | Simpan imej, fail, backup dan media |
| API sendiri | Backend/service custom | Logic, control atau integrasi khusus |

Jangan tambah backend jika projek cuma website statik atau tema Blogger tanpa data pengguna. Backend membawa tanggungjawab security rules, authentication, backup, migration, monitoring, privacy dan kos.

### F. Hosting dan penerbitan

| Jenis output | Pilihan yang boleh dinilai |
|---|---|
| Website statik / portfolio / dokumentasi | GitHub Pages, Cloudflare Workers Static Assets, Cloudflare Pages |
| React/Next.js dan framework web | Vercel atau Cloudflare Workers mengikut framework dan keperluan |
| API/backend | Cloudflare Workers, Supabase Edge Functions atau server sendiri |
| Blogger theme | Terbit melalui Blogger selepas diuji pada test blog |
| Android APK/AAB | GitHub Actions atau pipeline CI; edarkan melalui GitHub Releases / Play Console |
| Game | Export melalui Godot atau game engine yang digunakan; edarkan melalui saluran sasaran |

Untuk projek baru di Cloudflare, semak dokumentasi Workers Static Assets/Workers. Dokumentasi semasa mengarahkan projek statik baharu ke Workers Static Assets atau konfigurasi Workers; jangan menyalin panduan legacy tanpa menyemak statusnya. Git-connected deployment dan preview environment memudahkan semakan sebelum production.

## 4. Stack mengikut jenis projek

| Jenis projek | Gabungan yang praktikal | Nota |
|---|---|---|
| Android native | ChatGPT/Codex + Android Studio + Kotlin/Compose + Gradle + emulator + GitHub | Build dan test mesti dijalankan melalui toolchain Android sebenar |
| Website statik | ChatGPT/Codex + VS Code + HTML/CSS/JS atau static-site framework + GitHub + hosting | Jangan guna framework besar jika HTML statik sudah mencukupi |
| Web app/dashboard | ChatGPT/Codex + Figma + VS Code + React/Next/Astro atau stack sesuai + Supabase/Firebase/Workers jika perlu | Tetapkan data model, auth dan permission awal |
| Template Blogger | ChatGPT/Codex + VS Code/XML editor + Blogger XML tags + test blog + backup theme | AI mesti faham Blogger namespace, data tags, includable dan page context |
| WordPress/theme lain | ChatGPT/Codex + local development environment + theme framework + staging site | Jangan campur arahan Blogger XML dengan WordPress/PHP |
| Game 2D/3D | ChatGPT/Codex + Godot/Unity/Unreal + asset tool + profiler + Git | AI boleh bantu script dan shader, tetapi visual dan FPS wajib diuji |
| Discord bot/API | ChatGPT/Codex + IDE + SDK/API docs + local test server + GitHub Actions | Jangan dedahkan token bot atau secret |
| SourceMod plugin | ChatGPT/Codex + editor + SourcePawn compiler + SourceMod test server + include/API docs | Compile dan test pada server sebenar; semak signature/native |
| Dokumentasi / knowledge base | ChatGPT Work/Chat + Markdown editor + GitHub Pages atau platform docs | Susun indeks, version, pautan dan sumber rujukan |

### Contoh stack untuk template Blogger

1. Gunakan ChatGPT untuk menyusun layout, senarai page type dan component inventory.
2. Gunakan Figma atau sketch untuk tentukan header, navigation, post card, sidebar, footer dan mobile layout.
3. Minta Codex/ChatGPT menghasilkan satu komponen Blogger XML pada satu masa.
4. Validate XML dan periksa Blogger tags, namespace, conditional dan data availability.
5. Import ke test blog; uji homepage, post, static page, label/archive, search dan mobile.
6. Simpan salinan theme asal dan rekod diff sebelum menggantikan theme utama.

### Contoh stack untuk Android

1. Tulis feature specification dan screen flow.
2. Reka component/token dan state UI.
3. Implement Kotlin/Compose dalam Android Studio menggunakan Codex atau agent pilihan.
4. Gunakan emulator dan peranti untuk semak layout, permission, navigation, process death dan performance.
5. Jalankan unit test, UI test, lint dan build variant yang diperlukan.
6. Simpan source dalam GitHub dan keluarkan APK/AAB daripada pipeline yang boleh diulang.

## 5. Workflow AI dari idea hingga release

1. **Idea** — terangkan masalah, pengguna dan hasil yang mahu dicapai.
2. **Research** — semak platform, API, library, license, kos dan batasan semasa.
3. **Specification** — hasilkan feature list, user flow, screen list, data model, permission dan acceptance criteria.
4. **Design** — tentukan style, design tokens, layout, responsive rules, state dan motion.
5. **Prototype** — bina sample interaktif untuk mengesahkan aliran sebelum membina semuanya.
6. **Architecture** — pilih platform, module, storage, backend, API dan dependency.
7. **Implementation** — pecahkan kerja kepada task kecil; edit dan review diff setiap task.
8. **Testing** — compile, lint, automated test, manual test, accessibility dan performance.
9. **Release** — tag version, changelog, build provenance, checksum/signing jika berkaitan dan release notes.
10. **Maintenance** — rekod bug, keputusan, dependency update, rollback dan project context.

Untuk setiap peringkat, simpan hasil yang boleh diperiksa. Jangan hanya menyimpan sejarah chat sebagai satu-satunya spesifikasi projek.

## 6. Cara menulis arahan/prompt kepada GPT atau coding agent

Prompt yang baik menerangkan objektif, konteks, ruang kerja, had, hasil dan cara mengesahkan kerja.

### A. Prompt permulaan projek

~~~text
Aku mahu membina [jenis produk] untuk [platform dan pengguna].

Objektif:
[masalah yang mahu diselesaikan]

Fungsi utama:
1. [fungsi]
2. [fungsi]
3. [fungsi]

Reka bentuk:
[style, warna, layout, navigation dan behavior]

Teknologi:
[platform/framework yang ditetapkan atau minta cadangan dengan alasan]

Had:
- Kekalkan perkara sedia ada yang tidak diminta untuk diubah.
- Jangan tambah backend/dependency tanpa sebab.
- Jangan padam fail atau workflow tanpa semakan.
- Jangan masukkan secret ke source code.

Sebelum coding:
1. Periksa struktur projek.
2. Senaraikan perkara yang sudah ada dan yang belum ada.
3. Cadangkan architecture dan pecahan task.
4. Nyatakan risiko dan perkara yang perlu disahkan.
5. Tunggu arahan jika keputusan akan mengubah architecture atau data penting.
~~~

### B. Prompt untuk satu feature

~~~text
Implementasikan feature [nama] dalam repository ini.

Sebelum mengubah:
- Baca README dan project context.
- Periksa branch, struktur dan implementation sedia ada.
- Kenal pasti komponen/file yang terlibat.

Keperluan:
[behavior yang dijangka]

Acceptance criteria:
- [hasil yang mesti berlaku]
- [edge case]
- [error state]
- [accessibility atau responsive requirement]

Had:
- Jangan ubah feature lain.
- Jangan menambah dependency jika boleh guna stack sedia ada.
- Kekalkan naming dan architecture projek.

Selepas implement:
1. Ringkaskan fail yang berubah.
2. Jalankan test/build yang sesuai.
3. Laporkan output sebenar dan kegagalan.
4. Tunjukkan risiko atau kerja yang belum selesai.
~~~

### C. Prompt debugging

~~~text
Siasat bug ini berdasarkan bukti, bukan tekaan.

Masalah:
[gejala dan langkah menghasilkan semula]

Expected:
[hasil sepatutnya]

Actual:
[hasil sebenar]

Log/error:
[tampal log yang telah dibuang secret]

Periksa punca dari code path, state, lifecycle, API dan dependency.
Berikan punca yang disahkan, kemudian buat fix sekecil mungkin.
Tambah regression test atau langkah ujian manual.
Jangan dakwa selesai jika ujian belum dijalankan.
~~~

### D. Prompt review UI

~~~text
Review UI ini sebagai product designer dan frontend/mobile developer.

Semak:
- visual hierarchy dan spacing
- typography, contrast dan theme
- navigation dan user flow
- loading, empty, error, success dan disabled states
- responsive/adaptive layout
- motion, microinteraction dan reduced motion
- accessibility dan performance

Asingkan:
1. masalah yang benar-benar wujud
2. cadangan polish
3. perubahan yang memerlukan asset atau API tambahan

Jangan ubah behavior atau branding tanpa menerangkan sebabnya.
~~~

## 7. Fail context yang membantu agent memahami projek

Sediakan dokumen yang pendek, jelas dan dikemas kini:

- `README.md` — tujuan dan cara menjalankan projek.
- `AGENTS.md` atau arahan agent setara — peraturan coding untuk agent yang menyokongnya.
- `PROJECT_CONTEXT.md` — branch, commit, architecture, versi, feature status dan known issues.
- `ARCHITECTURE.md` — modul, data flow, backend dan integrasi.
- `CHANGELOG.md` — perubahan mengikut versi.
- `docs/` — keputusan, API, test plan dan spesifikasi feature.

Jangan menduplikasi semua dokumentasi dalam satu fail yang terlalu panjang. Letakkan maklumat di folder tanggungjawab masing-masing dan pautkan melalui README.

## 8. Keselamatan dan hak milik projek

- Jangan masukkan API key, password, bot token, private key, keystore atau `.env` sebenar ke chat, prompt, commit atau screenshot.
- Gunakan secret manager/environment variables dan permission minimum.
- Semak dependency, package name, license, update activity dan supply-chain risk.
- Periksa sama ada prompt-to-app platform menyimpan code, data, credentials atau deployment dalam akaun mereka.
- Simpan source code di repository yang pengguna kawal.
- Backup database dan fail media secara berasingan.
- Jangan hantar data peribadi pengguna ke tool AI tanpa asas dan kebenaran yang sesuai.
- Review code yang menyentuh login, payment, encryption, permissions, file upload dan network security dengan lebih teliti.

## 9. Perkara yang AI tidak boleh dianggap sudah selesai

| Dakwaan | Bukti yang diperlukan |
|---|---|
| Code sudah siap | Diff diperiksa dan acceptance criteria dipenuhi |
| App boleh compile | Build log sebenar berjaya |
| Bug sudah fix | Regression test atau reproduction test lulus |
| Website responsive | Ujian viewport dan browser sebenar |
| Blogger template valid | XML lulus validation dan import ke test blog |
| API selamat | Auth, permission, validation, secret handling dan security rules diperiksa |
| APK boleh dipasang | APK dihasilkan dan diuji pada device/emulator sasaran |
| Release berjaya | Release page/asset dan checksum diperiksa |
| Performance baik | Profiling dan ujian pada device/traffic sasaran |

## 10. Status alat dan perkara yang perlu diperhatikan

- **ChatGPT Work dan Codex:** OpenAI menyediakan pengalaman kerja untuk tugasan besar serta Codex untuk workflow coding. Ciri, kuota dan integrasi bergantung pada plan, platform dan rollout.
- **Codex IDE/CLI:** semak panduan pemasangan dan editor yang disokong sebelum menyediakan workflow team.
- **Figma Make:** sesuai untuk prototype interaktif dan web app daripada prompt/design; tetap lakukan QA dan tentukan bagaimana source/backend akan diuruskan.
- **Android Studio AI:** boleh membantu Compose UI, Gradle, Logcat dan debugging Android; semak agent/model provider yang disokong dalam versi semasa.
- **Firebase Studio:** dokumentasi Google menyatakan pendaftaran/workspace baharu telah dinyahaktifkan pada 22 Jun 2026 dan perkhidmatan dijadualkan sunset pada 22 Mac 2027. Jangan pilih sebagai platform untuk projek baharu; semak laluan migrasi Google yang terkini.
- **Cloudflare:** dokumentasi projek baharu kini mengutamakan Workers/Workers Static Assets untuk static dan full-stack app tertentu. Semak panduan lama seperti Workers Sites sebelum menyalin konfigurasi.
- **Custom GPT:** ketersediaan create/edit/publish berbeza mengikut akaun dan workspace. Jangan jadikan Custom GPT sebagai satu-satunya tempat menyimpan arahan projek.

## 11. Checklist memilih stack

- [ ] Jenis produk dan platform sudah jelas.
- [ ] Bahasa/framework dipilih kerana keperluan, bukan trend.
- [ ] AI tool boleh bekerja dengan source code yang boleh disimpan.
- [ ] Repository dan backup dikawal pemilik projek.
- [ ] Design tool sesuai dengan output yang diperlukan.
- [ ] Backend hanya ditambah apabila fungsi memerlukannya.
- [ ] Hosting menyokong framework, domain dan traffic sasaran.
- [ ] Kos, kuota, license dan lock-in telah diperiksa.
- [ ] Testing dan release pipeline tersedia.
- [ ] Rahsia dan data pengguna dilindungi.
- [ ] README, context dan dokumentasi dikemas kini.

## Rujukan rasmi

### OpenAI
- [ChatGPT Work dan Codex](https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex)
- [Codex IDE Extension](https://learn.chatgpt.com/docs/ide)
- [Codex CLI](https://github.com/openai/codex)
- [Creating and Editing GPTs — availability dan rules](https://help.openai.com/en/articles/8554397-creating-and-editing-gpts)

### Design dan prototyping
- [Figma Make](https://help.figma.com/hc/en-us/articles/31304412302231-Explore-Figma-Make)
- [Figma AI](https://help.figma.com/hc/en-us/articles/23870272542231-Get-started-with-Figma-AI)

### Development
- [VS Code: Build with AI](https://code.visualstudio.com/docs/agents/overview)
- [Android Studio AI](https://developer.android.com/studio/gemini/overview)
- [Godot Documentation](https://docs.godotengine.org/)

### Backend dan hosting
- [Supabase Documentation](https://supabase.com/docs)
- [Cloudflare Workers Static Assets](https://developers.cloudflare.com/workers/static-assets/)
- [Cloudflare Workers Get Started](https://developers.cloudflare.com/workers/static-assets/get-started/)
- [Vercel: Deploy Git Repositories](https://vercel.com/docs/git)

### Blogger
- [Blogger Developer Documentation](https://developers.google.com/blogger/)
- [Blogger Help: Edit HTML and CSS](https://support.google.com/blogger/answer/176245)


## Rujukan dalaman Kirin-Nfo

Gunakan panduan platform khusus selepas memilih stack:

- [Android](../../android/README.md) — app native, build dan release.
- [Web Development](../../web-development/README.md) — HTML, CSS, JavaScript dan accessibility.
- [Blogger](../../blogger/README.md) — theme XML, widget, SEO dan performance.
- [GitHub](../../github/README.md) — repository, Actions, Pages dan Releases.
- [Cloudflare](../../cloudflare/README.md) — Workers, storage, database dan backend.
- [Databases](../../databases/README.md) — SQL dan database design.
- [Game Development](../../game-development/README.md) — Godot, 2D/3D dan game UI.
- [SourceMod L4D2](../../sourcemod-l4d2/README.md) — plugin SourcePawn dan game server testing.
- [Digital Design / UI UX](../../digital-design/ui-ux/README.md) — visual style, design system, motion dan loading.

Tarikh semakan: 3 Disember 2026. Semak semula dokumentasi dan status perkhidmatan sebelum memilih alat untuk projek sebenar.