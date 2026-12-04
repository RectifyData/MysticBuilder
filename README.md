# MysticBuilder

Automated Android GSI building with [MysticGSI](https://github.com/MysticGSI/mysticgsi).

MysticBuilder provides a convenient way to build GSIs directly through GitHub Actions, without manually configuring a Linux build environment.

## Features

- Automated GSI compilation
- Samsung firmware downloading
- Custom firmware URL support
- Multiple ROM types
- One UI Core compatibility support
- Optional debloating control
- EXT4 image optimization
- Downloadable build artifacts
- Automatic GitHub Release publishing

## Getting Started

1. Open the repository's **Actions** tab.
2. Select **MysticGSI Builder**.
3. Click **Run workflow**.
4. Configure your build options.
5. Start the build.
6. Download your generated GSI.

## Supported Build Options

| Option | Description |
|---|---|
| Firmware | Samsung firmware or direct URL |
| ROM Type | Select the ROM family |
| MysticGSI Version | Choose a branch, tag or commit |
| Debloating | Enable or disable debloating |
| EXT4 Optimization | Minimize generated images |
| GitHub Release | Publish the finished build |

## Downloads

Only the compressed GSI `.zip` is uploaded as a GitHub Actions artifact. Raw `.img` files are not published.

If release publishing is enabled, ZIPs up to 1,900 MiB are attached directly to the GitHub Release. Larger ZIPs are automatically split into numbered parts, with a SHA-256 checksum manifest and a `reassemble.sh` script included. Download all parts and the helper files into the same folder, then run `./reassemble.sh <archive.zip> <output.zip>` to verify and rebuild the original ZIP. The Actions artifact retains the original unsplit ZIP.

## Requirements

- A GitHub account
- Access to GitHub Actions
- Sufficient repository Actions usage allowance

## Disclaimer

MysticBuilder is an independent automation project. Generated GSIs are not guaranteed to work on every device. Always verify compatibility before installation.

## Credits

- [MysticGSI](https://github.com/MysticGSI/mysticgsi)
- [samloader-rs](https://github.com/topjohnwu/samloader-rs)
- [GitHub Actions](https://github.com/features/actions)
