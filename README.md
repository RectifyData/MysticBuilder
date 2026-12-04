# MysticBuilder

Automated Android GSI builds powered by [MysticGSI](https://github.com/MysticGSI/mysticgsi) and GitHub Actions.

## Features

- Automated GSI builds on Ubuntu 24.04
- Samsung firmware downloads via samloader-rs
- Support for direct firmware URLs
- Configurable ROM types and MysticGSI revisions
- One UI Core compatibility patch
- Optional debloating control and EXT4 optimization
- GitHub Actions artifacts
- Optional GitHub Release publishing
- Build failure diagnostics

## Usage

1. Add `mystic-builder.yml` to `.github/workflows/`.
2. Push the workflow to your repository.
3. Open **Actions → MysticGSI Builder**.
4. Select **Run workflow**.
5. Configure your firmware and build options.
6. Download the generated files from the workflow artifacts or GitHub Release.

## Configuration

| Input | Description | Default |
|---|---|---|
| `build_name` | Build name | `MysticGSI-build` |
| `firmware_source` | Samsung or direct URL | `samsung` |
| `samsung_model` | Samsung device model | `SM-A045F` |
| `samsung_region` | CSC / region | `SEK` |
| `firmware_url` | Direct firmware URL | — |
| `mysticgsi_ref` | Branch, tag or commit | `main` |
| `rom_type` | ROM family | `auto` |
| `no_debloat` | Disable debloating | `false` |
| `resize_ext4` | Minimize EXT4 image | `true` |
| `publish_release` | Publish a GitHub Release | `false` |

Supported ROM types: `auto`, `pixel`, `oneui`, `hyperos`, `miui`, `coloros`, `realmeui`, `oxygenos`, `nothing`, `motorola`.

## Outputs

Generated ZIP and IMG files are uploaded as GitHub Actions artifacts.

When `publish_release` is enabled, the workflow creates a GitHub Release containing the generated files.

Diagnostic logs are collected when builds fail.

## Requirements

- GitHub Actions enabled.
- `contents: write` permission for release publishing.
- Ubuntu 24.04 runner.
- At least 25 GiB available disk space.
- Maximum build duration: 6 hours.

## Credits

- [MysticGSI](https://github.com/MysticGSI/mysticgsi)
- [samloader-rs](https://github.com/topjohnwu/samloader-rs)
- [GitHub Actions](https://github.com/features/actions)

MysticBuilder is an independent automation project and is not affiliated with the upstream projects.
