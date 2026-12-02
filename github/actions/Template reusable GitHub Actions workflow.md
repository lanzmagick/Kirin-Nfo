# Template Reusable GitHub Actions Workflow

## Tujuan

Reusable workflow mengurangkan salinan YAML antara repository atau pipeline. Gunakan apabila job yang sama benar-benar mempunyai input, output dan security boundary yang stabil.

## Bezakan mekanisme

- Reusable workflow menggunakan workflow_call dan dipanggil dari workflow lain.
- Composite action membungkus beberapa step untuk digunakan semula dalam job.
- Workflow biasa mengatur trigger, job dan deployment untuk satu repo.

## Contoh reusable workflow

    name: Reusable validation
    on:
      workflow_call:
        inputs:
          java-version:
            required: true
            type: string

    permissions:
      contents: read

    jobs:
      validate:
        runs-on: ubuntu-latest
        steps:
          - uses: actions/checkout@v6
          - uses: actions/setup-java@v4
            with:
              distribution: temurin
              java-version: ${{ inputs.java-version }}
          - name: Run validation
            run: ./gradlew test lint

Versi action dalam contoh ialah placeholder yang mesti disahkan semula sebelum penggunaan. Pastikan versi action serasi dengan repo dan runner semasa.

## Contract

Dokumentasikan input dan default, secrets yang diperlukan, permissions minimum, runner dan toolchain, output, failure behavior, timeout/cancel behavior serta cara versioning reusable workflow.

## Security

- Jangan forward semua secrets secara automatik.
- Jangan gunakan pull request dari fork untuk akses secret.
- Pin action mengikut polisi keselamatan repo.
- Gunakan permission minimum.
- Semak log supaya token dan signing data tidak dicetak.
- Jangan percaya input yang datang daripada branch/fork tanpa validation.

## Penggunaan dan version

Panggil workflow menggunakan ref branch/tag/commit yang sesuai dengan polisi organisasi. Gunakan tag versi yang disenggara atau SHA pin untuk kawalan lebih ketat. Update dan semak action secara berkala.

## Checklist

- [ ] Trigger workflow caller sesuai.
- [ ] Input divalidasi.
- [ ] Secret tidak bocor.
- [ ] Permission minimum.
- [ ] Tests berjalan pada runner yang disokong.
- [ ] Failure jelas dan tidak disembunyikan.
- [ ] Workflow caller dan reusable workflow dipantau bersama.
