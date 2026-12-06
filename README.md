# Samsung Galaxy A01 Core (`a01core`) — KernelSU Next (`legacy`)

Custom kernel source for **Samsung Galaxy A01 Core (`SM-A013G` / MediaTek MT6739, `ARCH=arm` 32-bit, Linux `4.14.141` non-GKI)** forked from [`almondnguyen/android_kernel_samsung_a01core`](https://github.com/almondnguyen/android_kernel_samsung_a01core) with **KernelSU Next (`v3.4.0-legacy`, rev `33327`)** integrated via **Manual Hooks**.

---

## Target & Build Summary

| Item | Value |
| --- | --- |
| Device / Codename | Samsung Galaxy A01 Core (`SM-A013G` / `a01core`) |
| SoC / Architecture | MediaTek MT6739 (`ARCH=arm`, 32-bit) |
| Kernel Version | `4.14.141` (non-GKI) |
| KernelSU Next | `v3.4.0-legacy` (`KSU_VERSION=33327`) |
| Hook Mode | `CONFIG_KSU_MANUAL_HOOK=y` (`CONFIG_KPROBES` disabled) |
| Toolchain | `LineageOS/android_prebuilts_gcc_linux-x86_arm_arm-linux-androideabi-4.9` (`lineage-19.1`) |
| Defconfig | `arch/arm/configs/a01core_defconfig` |
| Stock Base Tested for Repack | `A013GXXU5AWA2` (`boot.img` header v2, `ZIMAGE_KERNEL`, `DTB_SZ=65063`) |

---

## Changes Included

### 1. KernelSU Next Manual Hooks (`#ifdef CONFIG_KSU`)
Because `kprobes` is unstable on legacy MediaTek Linux 4.14 kernels, KernelSU Next is wired directly into the 5 core syscall/VFS paths:

- `fs/exec.c`: `ksu_handle_execveat(...)` in `do_execve()` and `compat_do_execve()`.
- `fs/open.c`: `ksu_handle_faccessat(...)` in `SYSCALL_DEFINE3(faccessat, ...)`.
- `fs/read_write.c`: `ksu_handle_sys_read(fd)` guarded by `unlikely(ksu_init_rc_hook)` in `SYSCALL_DEFINE3(read, ...)`.
- `fs/stat.c`: `ksu_handle_stat(...)` in `SYSCALL_DEFINE4(newfstatat, ...)` and `SYSCALL_DEFINE4(fstatat64, ...)` (required for 32-bit ARM `stat64` syscalls).
- `kernel/reboot.c`: `ksu_handle_sys_reboot(...)` in `SYSCALL_DEFINE4(reboot, ...)`.

### 2. Linux 4.14 & ARM32 (`__arm__`) Compatibility Fixes
KernelSU Next `v3.4.0-legacy` was missing ARM32 (`__arm__`) definitions and `struct __kernel_timespec` for Linux 4.14:

- `KernelSU-Next/kernel/preinit/runner/nolibc/types.h`: Added `struct __kernel_timespec` fallback definition for Linux 4.14 headers.
- `KernelSU-Next/kernel/include/arch.h`: Added `#elif defined(__arm__)` register mappings (`uregs[0..15]`) and 32-bit syscall symbol names (`sys_reboot`, `sys_read`, `sys_execve`, `sys_execveat`, `sys_setns`, `sys_fstat64`).
- `KernelSU-Next/kernel/hook/patch_memory.h`: Allowed `defined(__arm__)` alongside `__x86_64__` to include `<asm/ptrace.h>`.
- `KernelSU-Next/kernel/include/klog.h`: Added `#ifndef untagged_addr` fallback `#define untagged_addr(addr) (addr)` for ARM32 Linux 4.14.
- `KernelSU-Next/kernel/Kbuild`: Set `KSU_VERSION_FALLBACK := 33327` and `KSU_VERSION_TAG_FALLBACK := v3.4.0-legacy` for vendored builds.

### 3. Defconfig (`arch/arm/configs/a01core_defconfig`)
- Enabled: `CONFIG_KSU=y`, `CONFIG_KSU_MANUAL_HOOK=y`
- Disabled: `CONFIG_KPROBES`, `CONFIG_HAVE_KPROBES`, `CONFIG_KPROBE_EVENTS`, `CONFIG_SECURITY_DEFEX`, `CONFIG_PROCA`

### 4. Auto-Backports (from KernelSU Next `setup.sh` / `Kbuild`)
- `drivers/Kconfig`, `drivers/Makefile`, `drivers/kernelsu` (symlink to `../KernelSU-Next/kernel`)
- `fs/namespace.c` (`can_umount`, `path_umount`), `fs/internal.h`
- `include/linux/seccomp.h`
- `security/selinux/hooks.c`, `security/selinux/include/objsec.h`, `security/selinux/selinuxfs.c`, `security/selinux/xfrm.c`

---

## Build Instructions (Ubuntu / Debian)

```bash
# 1. Install build dependencies
sudo apt-get update && sudo apt-get install -y bc bison flex libssl-dev make python3 git curl

# 2. Clone this repository and ARM 4.9 toolchain
git clone https://github.com/ArmicZeroGTRS/android_kernel_samsung_a01core.git
git clone --depth=1 -b lineage-19.1 https://github.com/LineageOS/android_prebuilts_gcc_linux-x86_arm_arm-linux-androideabi-4.9.git

# 3. Configure and build
cd android_kernel_samsung_a01core
export ARCH=arm
export CROSS_COMPILE=$(pwd)/../arm-linux-androideabi-4.9/bin/arm-linux-androidkernel-
export KCFLAGS=-w
export CONFIG_SECTION_MISMATCH_WARN_ONLY=y

make O=out a01core_defconfig
make O=out -j$(nproc)
```

Outputs:
- Uncompressed kernel: `out/arch/arm/boot/Image`
- Compressed kernel: `out/arch/arm/boot/zImage`
- Compressed kernel + DTB: `out/arch/arm/boot/zImage-dtb`

---

## Repack Stock `boot.img` with `magiskboot`

Samsung A01 Core stock `boot.img` uses `ZIMAGE_KERNEL` (`KERNEL_FMT [gzip]`) with an appended `kernel_dtb`. Use the **uncompressed** `out/arch/arm/boot/Image` as `kernel` when repacking with `magiskboot` so `magiskboot` compresses it cleanly without double-compressing `zImage-dtb`:

```bash
mkdir repack && cd repack
cp /path/to/stock_boot.img ./boot.img
magiskboot unpack boot.img
cp /path/to/out/arch/arm/boot/Image ./kernel
magiskboot repack boot.img boot-ksun.img

# Optional: package for Odin (AP slot)
cp boot-ksun.img boot.img
tar -cf boot-ksun.tar boot.img
```

---

## Flashing Notes & Verification

1. Ensure the device bootloader is unlocked and `vbmeta` is patched/disabled for your firmware revision (tested repack against `A013GXXU5AWA2`).
2. Flash `boot-ksun.tar` via Odin (`AP` slot) or `boot-ksun.img` via TWRP/fastboot.
3. Install **KernelSU Next Manager (`v3.4.x`)** matching `v3.4.0-legacy` (`33327`).
4. Prebuilt `zImage-dtb`, `boot-ksun.img`, and `boot-ksun.tar` (for `A013GXXU5AWA2`) are attached in the GitHub Release.

---

## TWRP Flashable Zip (AnyKernel3)

Branch \	wrp-anykernel3\ includes the AnyKernel3 template (\nykernel3/\) and the prebuilt TWRP flashable zip \A01Core-KernelSU-Next-v3.4.0-legacy-TWRP.zip\ (SHA-256: $hash\).

- **Flash method**: Boot into TWRP -> **Install** -> select \A01Core-KernelSU-Next-v3.4.0-legacy-TWRP.zip\ -> Swipe to confirm Flash.
- **How it works**: \nykernel.sh\ runs \split_boot\ and \lash_boot\ on \/dev/block/platform/bootdevice/by-name/boot\, replacing only the kernel with uncompressed \Image\ (compressed by \magiskboot\ into \ZIMAGE_KERNEL\) while preserving the device's existing ramdisk and DTB.
