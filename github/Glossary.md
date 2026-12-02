# Kamus GitHub dan Git

## Istilah utama
- **Action:** Komponen automasi yang digunakan dalam workflow GitHub Actions.
- **Artifact:** Fail yang dimuat naik oleh workflow untuk dimuat turun kemudian.
- **Attestation:** Bukti yang menghubungkan artifak dengan proses build atau sumber.
- **Actions runner:** Mesin yang menjalankan job workflow.
- **Base branch:** Branch sasaran untuk Pull Request.
- **Branch protection:** Peraturan yang mengawal perubahan pada branch penting.
- **Checkout:** Langkah mendapatkan kod repositori ke runner atau komputer.
- **Commit SHA:** Pengenal unik bagi satu commit.
- **Concurrency:** Kawalan supaya workflow atau job tidak berjalan bertindih.
- **Dependabot:** Alat untuk mengesan dan mencadangkan kemas kini dependency.
- **Dispatch:** Pencetus manual atau API untuk menjalankan workflow.
- **Environment:** Ruang deployment yang boleh mempunyai protection rules dan secrets.
- **Fork:** Salinan repositori di bawah akaun berbeza.
- **GitHub Release:** Halaman penerbitan versi yang boleh mengandungi release notes dan fail muat turun.
- **Job:** Kumpulan langkah yang dijalankan oleh runner.
- **Matrix:** Strategi menjalankan job dengan beberapa kombinasi input.
- **Merge conflict:** Perubahan bertindih yang perlu diselesaikan.
- **Pull Request:** Permintaan untuk menyemak dan menggabungkan perubahan.
- **Prerelease:** Versi percubaan yang belum ditandakan sebagai stabil.
- **Release asset:** Fail seperti APK atau ZIP yang dilampirkan pada Release.
- **Release tag:** Label versi Git bagi sesuatu keluaran.
- **Reusable workflow:** Workflow yang boleh dipanggil oleh workflow lain.
- **Secret:** Nilai sensitif yang disimpan dalam tetapan GitHub.
- **Self-hosted runner:** Runner yang diurus sendiri.
- **Status check:** Keputusan pemeriksaan automatik sebelum merge.
- **Workflow:** Fail YAML yang mentakrifkan automasi GitHub Actions.
- **Workflow dispatch:** Pencetus manual yang boleh menerima input.

## Istilah YAML workflow
- **on:** Pencetus workflow.
- **inputs:** Nilai yang diminta daripada pengguna atau pemanggil workflow.
- **permissions:** Skop kebenaran token GITHUB_TOKEN.
- **needs:** Kebergantungan antara job.
- **runs-on:** Jenis runner.
- **steps:** Arahan yang dijalankan dalam job.
- **uses:** Action atau reusable workflow yang digunakan.
- **with:** Parameter untuk action.
- **secrets:** Nilai rahsia yang diperlukan oleh langkah atau workflow.

## Istilah Matrix dan cache
- **Cache key:** Kunci unik yang digunakan untuk mencari cache berdasarkan OS, konfigurasi atau fail input.
- **Restore key:** Awalan fallback untuk memulihkan cache yang hampir sepadan apabila cache key tepat tiada.
- **Fail-fast:** Tetapan matrix yang boleh menghentikan job lain apabila satu kombinasi gagal.
- **Max-parallel:** Had bilangan job matrix yang berjalan serentak.
- **Concurrency group:** Kumpulan workflow/job yang tidak patut menjalankan proses bertindih.
- **Runner image:** Imej persekitaran sistem operasi yang digunakan runner hosted.

## Istilah GitHub Pages
- **GitHub Pages:** Perkhidmatan hosting laman statik daripada repository.
- **Project site:** Site yang diterbitkan pada subpath nama repository.
- **User site:** Site utama untuk akaun atau organisasi GitHub.
- **Pages artifact:** Arkib output site yang dihantar kepada deployment workflow.
- **pages: write:** Permission untuk menerbitkan GitHub Pages.
- **id-token: write:** Permission yang diperlukan oleh Pages deployment OIDC flow.
- **Deployment environment:** Environment seperti github-pages yang mengawal deployment.
- **Custom domain:** Domain sendiri yang digunakan untuk mengakses Pages site.
- **CNAME record:** Rekod DNS yang mengarahkan subdomain kepada hostname sasaran.
- **baseurl:** Prefix laluan yang digunakan generator seperti Jekyll untuk project site.
- **Static site generator:** Tool yang menghasilkan HTML daripada source dan template.
