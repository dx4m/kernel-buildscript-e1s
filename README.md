# Kernel Build Script for the Samsung Galaxy S24 (Exynos) - SM-921B

[![Build with Root](https://github.com/dx4m/kernel-buildscript-e1s/actions/workflows/build_root.yml/badge.svg)](https://github.com/dx4m/kernel-buildscript-e1s/actions/workflows/build_root.yml)
[![Build clean Kernel](https://github.com/dx4m/kernel-buildscript-e1s/actions/workflows/build_clean.yml/badge.svg)](https://github.com/dx4m/kernel-buildscript-e1s/actions/workflows/build_clean.yml)
[![Issues](https://img.shields.io/github/issues/dx4m/kernel-buildscript-e1s?color=%230055AA)](https://github.com/dx4m/kernel-buildscript-e1s/issues)
[![Pull Requests](https://img.shields.io/github/issues-pr/dx4m/kernel-buildscript-e1s?color=%230055AA)](https://github.com/dx4m/kernel-buildscript-e1s/pulls)
![GitHub Downloads (specific asset, all releases)](https://img.shields.io/github/downloads/dx4m/kernel-buildscript-e1s/boot.img.tar?color=%2300AA11)
![GitHub Downloads (specific asset, all releases)](https://img.shields.io/github/downloads/dx4m/kernel-buildscript-e1s/boot.img?color=%2300AA11)
![GitHub Downloads (specific asset, all releases)](https://img.shields.io/github/downloads/dx4m/kernel-buildscript-e1s/AK3-Kernel.zip?color=%2300AA11)



This repository contains a simple build script and environment setup for compiling the **Samsung Galaxy S24 (Exynos - SM-921B)** kernel based on the AOSP toolchain and Samsung kernel sources.

## Intro

- Automated setup of the Android build toolchain (prebuilts, clang, kernel build tools, etc.)
- Support for SukiSU-Nova, KernelSU and KernelSU-Next (e.g. `--enable-suki`, `--enable-ksu`, `--enable-ksu-next`) - Use `--help` for more info
- `setup_buildchain.sh` remembers what was set up, so `build_kernel.sh` needs no extra arguments
- `--disable-samsung-protection` is enabled by default, otherwise your device won't boot.
- Actions support
- Also works on the [S24+ (SM-926B)](https://xdaforums.com/t/kernel-sukisu-ksu-susfs-hymofs-dx4m-kernel-for-s24-exynos-s921b.4756264/page-2#post-90422692)

## Requirements

- Linux environment (tested on WSL2 + Ubuntu)
- Install dependencies:
  ```bash
  sudo apt-get update
  sudo apt-get install git make bc bison flex libssl-dev wget curl lzop git-core gnupg flex bison build-essential zip zlib1g-dev libc6-dev-i386 x11proto-core-dev libx11-dev lib32z1-dev libgl1-mesa-dev libxml2-utils xsltproc unzip fontconfig python3 repo -y
  ```
  or use
  ```bash
  sudo ./install_dep.sh
  ```
- Sufficient disk space (~100GB+ recommended)

## Usage

1. Clone the repository:
   ```bash
   git clone https://github.com/dx4m/kernel-buildscript-e1s.git
   cd kernel-buildscript-e1s
   chmod +x *.sh
   ```

2. Install dependencies:
   ```bash
   ./install_dep.sh
   ```
   
   and then you need to setup your identity
   ```bash
   git config --global user.email "your@email.com"
   git config --global user.name "Your Name"
   ```

3. Setup the toolchain with KernelSU and SuSFS (downloads AOSP prebuilts):
   
   ```bash
   ./setup_buildchain.sh
   ```
   or without SuSFS:
   ```bash
   ./setup_buildchain.sh --disable-susfs
   ```
   
  - To setup the toolchain with SukiSU-Nova instead of KernelSU use:
	```bash
	./setup_buildchain.sh --enable-suki --enable-susfs
	```

  - To setup with KernelSU-Next (branch `dev-susfs` with SuSFS, `dev` without):
	```bash
	./setup_buildchain.sh --enable-ksu-next --enable-susfs
	```
	
  - To setup with clean sources:
	```bash
	./setup_buildchain.sh --disable-ksu --disable-susfs
	```

  - To switch to a different setup later, add `--cleanKernel` to get fresh kernel sources.

4. Build the kernel (uses what `setup_buildchain.sh` set up):
   ```bash
   ./build_kernel.sh
   ```

  - Options can still be overridden, e.g. build without SuSFS:
	```bash
	./build_kernel.sh --disable-susfs
	```

  - For help use:
	```bash
	./build_kernel.sh --help
	```

5. The compiled kernel output will be placed in:
   ```
   out/arch/arm64/boot/
   ```
   and a flashable boot.img & boot.img.tar will be generated in the root of the repo.
   
## Github Actions

The workflows run on GitHub-hosted runners, so no own runner is needed. Fork this repository, then go to your repo -> Actions and spin up a kernel build.
Use "Build with Root" and pick KernelSU (default), SukiSU-Nova or KernelSU-Next from the drop-down, or "Build with Stock Kernel" for a clean kernel.
When finished, you find your kernel on your repo -> Releases

## License

This project is licensed under the **GNU General Public License v3.0** (GPL-3.0).  
See the [LICENSE](LICENSE) file for details.

## Credits
Special thanks to:
- [Samsung](https://opensource.samsung.com/) for releasing the [kernel sources](https://opensource.samsung.com/uploadSearch?searchValue=sm-s921b)
- [Lucius](https://github.com/Luciiuss) for his buildscript and [kernel](https://github.com/Luciiuss/sm-a566b) for the Galaxy A56.

## Resources
- [AOSP Kernel Sources](https://android.googlesource.com/kernel/manifest/)
- [Samsung Kernel Source(Github)](https://github.com/dx4m/android-kernel-samsung-e1s) or [Samsung Kernel Source(OSRC)](https://opensource.samsung.com/uploadSearch?searchValue=sm-s921b)
- [Kernel Buildscript](https://github.com/dx4m/kernel_buildscript_gts10fewifi) for the Galaxy Tab S10 FE where this bases on
- [SukiSU-Nova Project](https://github.com/SukiSU-Nova/SukiSU-Nova)
- [KernelSU Project](https://github.com/tiann/KernelSU)
- [KernelSU-Next (pershoot)](https://github.com/pershoot/KernelSU-Next)
- [susfs4ksu](https://gitlab.com/simonpunk/susfs4ksu)
