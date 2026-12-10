# Samsung Galaxy A01 Core (`a01core`) — KernelSU Next (`v3.4.0-legacy`)

**English** | **[Bahasa Indonesia](#bahasa-indonesia)**

---

## English

Custom Linux `4.14.141` (non-GKI, `ARCH=arm` 32-bit) kernel for **Samsung Galaxy A01 Core (`SM-A013G` / MediaTek MT6739)** based on [`almondnguyen/android_kernel_samsung_a01core`](https://github.com/almondnguyen/android_kernel_samsung_a01core) (`A013GXXU4AVF4`), integrated with **KernelSU Next (`v3.4.0-legacy`, rev `33327`)** via **Manual Hooks**, plus **AnyKernel3** TWRP flashable packaging.

### Target & Build Specifications

| Specification | Detail |
| --- | --- |
| Device / Codename | Samsung Galaxy A01 Core (`SM-A013G` / `a01core`) |
| SoC / Architecture | MediaTek MT6739 (`ARCH=arm`, 32-bit) |
| Kernel Version | `4.14.141+` (non-GKI) |
| KernelSU Next | `v3.4.0-legacy` (`KSU_VERSION=33327`, vendored in `KernelSU-Next/`) |
| Hook Mode | `CONFIG_KSU_MANUAL_HOOK=y` (`CONFIG_KPROBES` disabled) |
| Toolchain | `LineageOS/android_prebuilts_gcc_linux-x86_arm_arm-linux-androideabi-4.9` (`lineage-19.1`) |
| Defconfig | `arch/arm/configs/a01core_defconfig` |
| Stock Boot Base (Repack) | `A013GXXU5AWA2` (`boot.img` header v2, `ZIMAGE_KERNEL`, `DTB_SZ=65063`, `KERNEL_DTB_SZ=64999`) |
| Boot Partition | `/dev/block/platform/bootdevice/by-name/boot` |

### Integrated Changes

1. **KernelSU Next Manual Hooks (`#ifdef CONFIG_KSU`)**
   - `fs/exec.c`: `ksu_handle_execveat(...)` in `do_execve()` and `compat_do_execve()`.
   - `fs/open.c`: `ksu_handle_faccessat(...)` in `SYSCALL_DEFINE3(faccessat, ...)`.
   - `fs/read_write.c`: `ksu_handle_sys_read(fd)` guarded by `unlikely(ksu_init_rc_hook)` in `SYSCALL_DEFINE3(read, ...)`.
   - `fs/stat.c`: `ksu_handle_stat(...)` in `SYSCALL_DEFINE4(newfstatat, ...)` and `SYSCALL_DEFINE4(fstatat64, ...)` (required for 32-bit ARM `stat64` syscalls).
   - `kernel/reboot.c`: `ksu_handle_sys_reboot(...)` in `SYSCALL_DEFINE4(reboot, ...)`.

2. **Linux 4.14 & ARM32 (`__arm__`) Compatibility Fixes**
   - `KernelSU-Next/kernel/preinit/runner/nolibc/types.h`: Added `struct __kernel_timespec` fallback definition for Linux 4.14 headers.
   - `KernelSU-Next/kernel/include/arch.h`: Added `#elif defined(__arm__)` register mappings (`uregs[0..15]`) and 32-bit syscall symbol names (`sys_reboot`, `sys_read`, `sys_execve`, `sys_execveat`, `sys_setns`, `sys_fstat64`).
   - `KernelSU-Next/kernel/hook/patch_memory.h`: Allowed `defined(__arm__)` alongside `__x86_64__` to include `<asm/ptrace.h>`.
   - `KernelSU-Next/kernel/include/klog.h`: Added `#ifndef untagged_addr` fallback `#define untagged_addr(addr) (addr)` for ARM32 Linux 4.14.
   - `KernelSU-Next/kernel/Kbuild`: Set `KSU_VERSION_FALLBACK := 33327` and `KSU_VERSION_TAG_FALLBACK := v3.4.0-legacy` for vendored builds.

3. **Defconfig (`arch/arm/configs/a01core_defconfig`)**
   - Enabled: `CONFIG_KSU=y`, `CONFIG_KSU_MANUAL_HOOK=y`
   - Disabled: `CONFIG_KPROBES`, `CONFIG_HAVE_KPROBES`, `CONFIG_KPROBE_EVENTS`, `CONFIG_SECURITY_DEFEX`, `CONFIG_PROCA`

4. **Auto-Backports & TWRP Packaging**
   - `drivers/Kconfig`, `drivers/Makefile`, `drivers/kernelsu` (symlink to `../KernelSU-Next/kernel`)
   - `fs/namespace.c` (`can_umount`, `path_umount`), `fs/internal.h`, `include/linux/seccomp.h`, `security/selinux/*`
   - `anykernel3/`: AnyKernel3 template (`split_boot` + `flash_boot` on `/dev/block/platform/bootdevice/by-name/boot`)
   - `A01Core-KernelSU-Next-v3.4.0-legacy-TWRP.zip`: Ready-to-flash TWRP AnyKernel3 zip

### Build Instructions (Ubuntu / Debian)

```bash
sudo apt-get update && sudo apt-get install -y bc bison flex libssl-dev make python3 git curl

git clone https://github.com/ArmicZeroGTRS/A01-Core-KernelSU-Next.git
git clone --depth=1 -b lineage-19.1 https://github.com/LineageOS/android_prebuilts_gcc_linux-x86_arm_arm-linux-androideabi-4.9.git

cd A01-Core-KernelSU-Next
export ARCH=arm
export CROSS_COMPILE=$(pwd)/../android_prebuilts_gcc_linux-x86_arm_arm-linux-androideabi-4.9/bin/arm-linux-androidkernel-
export KCFLAGS=-w
export CONFIG_SECTION_MISMATCH_WARN_ONLY=y

make O=out a01core_defconfig
make O=out -j$(nproc)
```

### Flashing & Repack Notes

- **TWRP (Recommended)**: Flash `A01Core-KernelSU-Next-v3.4.0-legacy-TWRP.zip` via TWRP -> **Install**. It preserves your device's existing ramdisk and DTB.
- **Odin (`AP` slot)**: Flash `boot-ksun.tar` (built from `A013GXXU5AWA2` stock `boot.img`).
- **Fastboot / TWRP Image**: Flash `boot-ksun.img` to `boot`.
- **Manual `magiskboot` Repack**: Unpack stock `boot.img`, replace `kernel` with uncompressed `out/arch/arm/boot/Image` (so `magiskboot` compresses it cleanly into `ZIMAGE_KERNEL` without double-compressing `zImage-dtb`), then repack.
- **Manager App**: Install **KernelSU Next Manager (`v3.4.x`)**.
- **Prerequisite**: Bootloader must be unlocked and `vbmeta` disabled/patched for your firmware revision.

### Release Artifacts & SHA-256

| File | Size (bytes) | SHA-256 |
| --- | --- | --- |
| `A01Core-KernelSU-Next-v3.4.0-legacy-TWRP.zip` | `11392385` | `F1998AE564C872BCC2A9C68EA2316BA632AE5315E2F40053A5F85421FCF5E92B` |
| `boot-ksun.img` | `33554432` | `22537E91B707DE01650A98DAA3CCC9E80B6D512180118031ECA8993F0A1870B1` |
| `boot-ksun.tar` | `33555968` | `C7FAE481BC667CB8E1A19A053C83F032CAA73832B7996EF8DD93C2A95C96423C` |
| `zImage-dtb` | `8356471` | `6D921687468B8E002972DE4D9F1BC8B14F35A707FF776456C6446B8412DC76EE` |

---

<a id="bahasa-indonesia"></a>

## Bahasa Indonesia

Kernel kustom Linux `4.14.141` (non-GKI, `ARCH=arm` 32-bit) untuk **Samsung Galaxy A01 Core (`SM-A013G` / MediaTek MT6739)** berbasis [`almondnguyen/android_kernel_samsung_a01core`](https://github.com/almondnguyen/android_kernel_samsung_a01core) (`A013GXXU4AVF4`), terintegrasi dengan **KernelSU Next (`v3.4.0-legacy`, rev `33327`)** menggunakan **Manual Hooks**, serta paket flashable TWRP **AnyKernel3**.

### Spesifikasi Target & Build

| Spesifikasi | Detail |
| --- | --- |
| Perangkat / Codename | Samsung Galaxy A01 Core (`SM-A013G` / `a01core`) |
| SoC / Arsitektur | MediaTek MT6739 (`ARCH=arm`, 32-bit) |
| Versi Kernel | `4.14.141+` (non-GKI) |
| KernelSU Next | `v3.4.0-legacy` (`KSU_VERSION=33327`, di-vendor di `KernelSU-Next/`) |
| Mode Hook | `CONFIG_KSU_MANUAL_HOOK=y` (`CONFIG_KPROBES` dimatikan) |
| Toolchain | `LineageOS/android_prebuilts_gcc_linux-x86_arm_arm-linux-androideabi-4.9` (`lineage-19.1`) |
| Defconfig | `arch/arm/configs/a01core_defconfig` |
| Basis `boot.img` Stok (Repack) | `A013GXXU5AWA2` (header v2, `ZIMAGE_KERNEL`, `DTB_SZ=65063`, `KERNEL_DTB_SZ=64999`) |
| Partisi Boot | `/dev/block/platform/bootdevice/by-name/boot` |

### Ringkasan Perubahan

1. **Manual Hooks KernelSU Next (`#ifdef CONFIG_KSU`)**
   - `fs/exec.c`: hook `ksu_handle_execveat(...)` pada `do_execve()` dan `compat_do_execve()`.
   - `fs/open.c`: hook `ksu_handle_faccessat(...)` pada `SYSCALL_DEFINE3(faccessat, ...)`.
   - `fs/read_write.c`: hook `ksu_handle_sys_read(fd)` berpenjaga `unlikely(ksu_init_rc_hook)` pada `SYSCALL_DEFINE3(read, ...)`.
   - `fs/stat.c`: hook `ksu_handle_stat(...)` pada `SYSCALL_DEFINE4(newfstatat, ...)` dan `SYSCALL_DEFINE4(fstatat64, ...)` (wajib untuk syscall `stat64` ARM 32-bit).
   - `kernel/reboot.c`: hook `ksu_handle_sys_reboot(...)` pada `SYSCALL_DEFINE4(reboot, ...)`.

2. **Fix Kompatibilitas Linux 4.14 & ARM32 (`__arm__`)**
   - `KernelSU-Next/kernel/preinit/runner/nolibc/types.h`: menambahkan definisi fallback `struct __kernel_timespec` untuk header Linux 4.14.
   - `KernelSU-Next/kernel/include/arch.h`: menambahkan blok `#elif defined(__arm__)` (`uregs[0..15]` dan simbol syscall `sys_reboot`, `sys_read`, `sys_execve`, `sys_execveat`, `sys_setns`, `sys_fstat64`).
   - `KernelSU-Next/kernel/hook/patch_memory.h`: mengizinkan `defined(__arm__)` bersama `<asm/ptrace.h>`.
   - `KernelSU-Next/kernel/include/klog.h`: menambahkan fallback `#define untagged_addr(addr) (addr)` untuk ARM32 Linux 4.14.
   - `KernelSU-Next/kernel/Kbuild`: menetapkan `KSU_VERSION_FALLBACK := 33327` dan `KSU_VERSION_TAG_FALLBACK := v3.4.0-legacy` untuk build tanpa `.git` di dalam `KernelSU-Next/`.

3. **Konfigurasi Defconfig (`arch/arm/configs/a01core_defconfig`)**
   - Diaktifkan: `CONFIG_KSU=y`, `CONFIG_KSU_MANUAL_HOOK=y`
   - Dinonaktifkan: `CONFIG_KPROBES`, `CONFIG_HAVE_KPROBES`, `CONFIG_KPROBE_EVENTS`, `CONFIG_SECURITY_DEFEX`, `CONFIG_PROCA`

4. **Auto-Backport & Paket TWRP**
   - `drivers/Kconfig`, `drivers/Makefile`, `drivers/kernelsu` (symlink ke `../KernelSU-Next/kernel`)
   - `fs/namespace.c` (`can_umount`, `path_umount`), `fs/internal.h`, `include/linux/seccomp.h`, `security/selinux/*`
   - `anykernel3/`: template AnyKernel3 (`split_boot` + `flash_boot` ke `/dev/block/platform/bootdevice/by-name/boot`)
   - `A01Core-KernelSU-Next-v3.4.0-legacy-TWRP.zip`: zip flashable TWRP siap pakai

### Cara Build (Ubuntu / Debian)

```bash
sudo apt-get update && sudo apt-get install -y bc bison flex libssl-dev make python3 git curl

git clone https://github.com/ArmicZeroGTRS/A01-Core-KernelSU-Next.git
git clone --depth=1 -b lineage-19.1 https://github.com/LineageOS/android_prebuilts_gcc_linux-x86_arm_arm-linux-androideabi-4.9.git

cd A01-Core-KernelSU-Next
export ARCH=arm
export CROSS_COMPILE=$(pwd)/../android_prebuilts_gcc_linux-x86_arm_arm-linux-androideabi-4.9/bin/arm-linux-androidkernel-
export KCFLAGS=-w
export CONFIG_SECTION_MISMATCH_WARN_ONLY=y

make O=out a01core_defconfig
make O=out -j$(nproc)
```

### Catatan Flashing & Repack

- **TWRP (Disarankan)**: Flash `A01Core-KernelSU-Next-v3.4.0-legacy-TWRP.zip` melalui TWRP -> **Install**. Ramdisk dan DTB bawaan perangkat tetap dipertahankan.
- **Odin (slot `AP`)**: Flash `boot-ksun.tar` (hasil repack dari `boot.img` stok `A013GXXU5AWA2`).
- **Fastboot / TWRP Image**: Flash `boot-ksun.img` ke partisi `boot`.
- **Repack Manual `magiskboot`**: Unpack `boot.img` stok, ganti `kernel` dengan `out/arch/arm/boot/Image` (uncompressed) agar `magiskboot` mengompresnya menjadi `ZIMAGE_KERNEL` tanpa double-compress `zImage-dtb`, lalu repack.
- **Aplikasi Manager**: Pasang **KernelSU Next Manager (`v3.4.x`)**.
- **Prasyarat**: Bootloader harus sudah unlock dan `vbmeta` sudah disabled/patched sesuai revisi firmware.
