# Bianca Project

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/BiancaShinkaiPrjkt/.github/main/assets/bianca_banner_dark.png">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/BiancaShinkaiPrjkt/.github/main/assets/bianca_banner_light.png">
  <img alt="Bianca Project" src="https://raw.githubusercontent.com/BiancaShinkaiPrjkt/.github/main/assets/bianca_banner_light.png">
</picture>

## Getting Started

To get started with the Bianca Project source code, you'll need to be
familiar with [Git and Repo](https://source.android.com/setup/build/downloading).

To initialize your local repository, run:

```bash
repo init --depth=1 -u https://github.com/BiancaShinkaiPrjkt/shinkai_manifest.git -b septendecim-qpr2 --git-lfs
```

Then, sync the repository:

```bash
repo sync --force-sync --no-clone-bundle --no-tags
```

## Building the System

Initialize the ROM build environment by sourcing the envsetup.sh script:

```bash
. b*/env*
```

After cloning the device-specific sources, use lunch to configure the build for your device:

```bash
lunch shinkai_marble-cp4a-userdebug
```

Start the compilation:

```bash
mka shinkai
```
