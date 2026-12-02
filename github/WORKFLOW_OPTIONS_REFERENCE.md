# GitHub Actions — Workflow Dispatch Options Reference

This document is a planning reference for the 25-input limit supported by GitHub Actions `workflow_dispatch`.

It documents possible manual build controls. It does **not** mean all 25 inputs are already implemented in a workflow. Each input must be declared under `on.workflow_dispatch.inputs` and connected to a real build/release step before it has any effect.

## GitHub input types

| Type | Purpose |
|---|---|
| `choice` | Dropdown with predefined options |
| `boolean` | True/false toggle |
| `string` | Free-text input |
| `number` | Numeric input |
| `environment` | Select a GitHub Environment |

GitHub allows up to **25 top-level inputs** for a `workflow_dispatch` event. The limit counts input fields, not the number of options inside a dropdown.

## Proposed 25 inputs

The following is a catalogue of possible controls for an Android APK/AAB build. Enable only controls that the project and its Gradle configuration actually support.

### A. Build configuration

| # | Suggested input ID | Display name | Type | Example choices / meaning |
|---:|---|---|---|---|
| 1 | `build_mode` | Build Mode | `choice` | Full Build, Quick Build, Rebuild |
| 2 | `abi` | ABI Architecture | `choice` | Universal, arm64-v8a, armeabi-v7a, x86_64, All |
| 3 | `build_variant` | Build Variant | `choice` | Project-defined variants only, e.g. standard/debug |
| 4 | `build_flavor` | Build Flavor | `choice` | Project-defined product flavors only |
| 5 | `output_format` | Output Format | `choice` | APK, AAB, Both |
| 6 | `build_type` | Build Type | `choice` | Debug, Release |

### B. Version and release

| # | Suggested input ID | Display name | Type | Example choices / meaning |
|---:|---|---|---|---|
| 7 | `version_mode` | Version Mode | `choice` | Read from version.kt, Manual |
| 8 | `custom_version` | Custom Version | `string` | Optional version name when Manual is selected |
| 9 | `version_code` | Version Code | `number` | Optional positive integer; validate before use |
| 10 | `release_channel` | Release Channel | `choice` | Dev Pre-release, Stable Release, Build Only |
| 11 | `release_tag` | Release Tag | `string` | Optional tag override; validate tag format |
| 12 | `release_notes_mode` | Release Notes Mode | `choice` | Automatic Changelog, Manual Notes |
| 13 | `custom_release_notes` | Custom Release Notes | `string` | Optional notes when Manual Notes is selected |

### C. Build options

| # | Suggested input ID | Display name | Type | Meaning |
|---:|---|---|---|---|
| 14 | `clean_build` | Clean Build | `boolean` | Run the Gradle clean task before building |
| 15 | `use_build_cache` | Use Build Cache | `boolean` | Enable or disable supported Gradle build caching |
| 16 | `refresh_dependencies` | Refresh Dependencies | `boolean` | Add Gradle dependency refresh only when needed |
| 17 | `enable_minify` | Enable R8 / Minify | `boolean` | Apply the project's supported minification setting |
| 18 | `enable_resource_shrinking` | Enable Resource Shrinking | `boolean` | Shrink resources where supported and compatible |
| 19 | `generate_mapping` | Generate Mapping Files | `boolean` | Preserve/upload R8 mapping output when minification is enabled |

### D. Testing and advanced

| # | Suggested input ID | Display name | Type | Meaning |
|---:|---|---|---|---|
| 20 | `run_unit_tests` | Run Unit Tests | `boolean` | Run the project's applicable unit-test tasks |
| 21 | `run_lint` | Run Lint Check | `boolean` | Run Android lint or the configured lint task |
| 22 | `logging_level` | Build Logging Level | `choice` | Quiet, Error, Warning, Info, Debug |
| 23 | `gradle_parallel` | Gradle Parallel Build | `boolean` | Enable parallel execution where safe |
| 24 | `gradle_workers` | Gradle Worker Count | `number` | Optional worker limit; validate against runner resources |
| 25 | `github_environment` | GitHub Environment | `environment` | Select a configured GitHub Environment, if the repository uses one |

## Implementation notes

1. **Do not add unsupported build variants or flavors.** The choices must match the actual Gradle project configuration.
2. **Avoid conflicting release paths.** Stable releases should have explicit safeguards; a manual build should not accidentally publish a stable release.
3. **Keep versioning consistent.** If the project uses `version.kt` as its source of truth, automatic mode should read that file. Manual overrides should be validated and should not silently rewrite the version file.
4. **Use conditional inputs.** For example, custom version is relevant only when Version Mode is Manual, and custom notes are relevant only when Release Notes Mode is Manual.
5. **Validate all user input.** Treat free-text values as untrusted. Validate version strings, tags, worker counts, and release notes before passing them to shell commands or release actions.
6. **Secrets are not ordinary workflow inputs.** Store signing keys, passwords, tokens, and other credentials in GitHub Secrets or protected Environments. Never expose them as plain-text dispatch inputs.
7. **An Environment input is optional.** It is useful only when the repository has configured GitHub Environments and needs their protection rules or environment-scoped secrets.
8. **The input count is a maximum, not a target.** Prefer a smaller, clear set of controls over a crowded Run workflow form.

## Minimal workflow syntax example

```yaml
on:
  workflow_dispatch:
    inputs:
      abi:
        description: "Target ABI"
        type: choice
        required: true
        default: "arm64-v8a"
        options:
          - universal
          - arm64-v8a
          - armeabi-v7a
          - x86_64
      clean_build:
        description: "Run a clean build"
        type: boolean
        required: false
        default: false
      custom_version:
        description: "Optional version override"
        type: string
        required: false
```

Read values in workflow steps through the `inputs` context, for example `${{ inputs.abi }}` and `${{ inputs.clean_build }}`.

## Official documentation

- [GitHub Actions: Workflow syntax — on.workflow_dispatch.inputs](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions#onworkflow_dispatchinputs)
- [GitHub Actions: Manually running a workflow](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/manually-run-a-workflow)

---
This is a reference document only. No workflow files are changed by adding this document.
