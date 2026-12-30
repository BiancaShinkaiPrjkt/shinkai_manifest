# Bianca Project

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/bianca_banner_dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/bianca_banner_light.png">
  <img alt="Bianca Project (septendecim-altera)" src="assets/bianca_banner_light.png">
</picture>

Android 17 QPR2 (`septendecim-altera`, CP4A) custom ROM based on [Shinkai Project](https://github.com/ShinkaiProject) (`heptakaideka-deuteros`), [PixelOS](https://github.com/PixelOS-AOSP), and AOSP.

## Getting Started

To get started with the Bianca Project Android 17 QPR2 source code, you'll need to be
familiar with [Git and Repo](https://source.android.com/setup/build/downloading).

Initialize your local repository:

```bash
repo init --depth=1 -u https://github.com/BiancaShinkaiPrjkt/shinkai_manifest.git -b septendecim-altera --git-lfs
```

Sync the repository:

```bash
repo sync --force-sync --no-clone-bundle --no-tags
```

## Building the System

Initialize the ROM build environment by sourcing `envsetup.sh`:

```bash
. b*/env*
```

After cloning your device-specific sources, configure the build target:

```bash
lunch shinkai_marble-cp4a-user
```

Start the compilation:

```bash
mka shinkai
```
