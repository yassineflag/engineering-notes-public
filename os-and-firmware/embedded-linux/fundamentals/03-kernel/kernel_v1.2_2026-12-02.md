# The Linux Kernel

What the kernel does between the bootloader's jump and the first userspace program, and how to choose, configure, build, install, boot, change and debug it on a BeagleBone Black. Third note of the Embedded Linux fundamentals series: it starts where the [bootloader note](../02-bootloader/bootloader_v1.2_2026-12-02.md) jumps to the kernel and ends when `init` runs from the root filesystem of the [root filesystem note](../04-rootfs/). Writing drivers is in [device drivers](../../linux-kernel-device-driver-development/).

**Reference environment**

| | |
|---|---|
| Board | BeagleBone Black: TI AM3358, one Cortex-A8, 512 MiB DDR3L, 4 GB eMMC, microSD. Mainline U-Boot on the SD card, serial console on J1 at 115200 8N1 ([bootloader note](../02-bootloader/bootloader_v1.2_2026-12-02.md), Lab 6) |
| SD card | Partition 1 FAT (U-Boot, kernel, DTB, `extlinux/`), partition 2 ext4 root filesystem |
| Kernel | Mainline Linux at commit `66edb901bf87` (2 May 2026, just after 7.1-rc1), `omap2plus_defconfig` |
| Host | Ubuntu 22.04, `arm-linux-gnueabihf-` cross compiler ([toolchain note](../01-cross-compilation-toolchain/cross-compilation-toolchain_v1.2_2026-12-02.md)). The kernel needs no C library, so any `arm-linux-gnueabihf-` or `arm-none-linux-gnueabihf-` compiler works |
| Workspace | `~/embedded-linux/kernel/`: source in `linux/`, build output in `build-bbb/` |

Configuration and file-inspection outputs below come from this tree, and from an earlier build of it made with the Arm GNU Toolchain 15.2.Rel1: `zImage` 5,813,512 bytes, `am335x-boneblack.dtb` 98,077 bytes, 860 modules. Boot messages are quoted from the kernel source.

## Contents

**Lesson**
1. [From the bootloader's jump to init](#1-from-the-bootloaders-jump-to-init)
2. [Which kernel](#2-which-kernel)
3. [Source tree and Kbuild](#3-source-tree-and-kbuild)
4. [Configuration](#4-configuration)
5. [Build outputs](#5-build-outputs)
6. [Release string and module vermagic](#6-release-string-and-module-vermagic)
7. [The kernel command line](#7-the-kernel-command-line)
8. [The boot log, stage by stage](#8-the-boot-log-stage-by-stage)
9. [The device tree from the kernel's side](#9-the-device-tree-from-the-kernels-side)
10. [Root filesystem, initramfs and init](#10-root-filesystem-initramfs-and-init)
11. [Modules](#11-modules)
12. [Debugging](#12-debugging)
13. [Size and boot time](#13-size-and-boot-time)
14. [Maintenance and security](#14-maintenance-and-security)
15. [Other architectures: arm64, RISC-V, Raspberry Pi 4](#15-other-architectures-arm64-risc-v-raspberry-pi-4)

**Lab**
- [Lab 0: Source and host tools](#lab-0-source-and-host-tools)
- [Lab 1: Configure](#lab-1-configure)
- [Lab 2: Build](#lab-2-build)
- [Lab 3: Install on the SD card](#lab-3-install-on-the-sd-card)
- [Lab 4: Boot and inspect](#lab-4-boot-and-inspect)
- [Lab 5: A device tree for your board](#lab-5-a-device-tree-for-your-board)
- [Lab 6: An out-of-tree module](#lab-6-an-out-of-tree-module)
- [Lab 7: Keeping changes across releases](#lab-7-keeping-changes-across-releases)
- [Lab 8: Iterating fast](#lab-8-iterating-fast)
- [Lab 9: Catching a crash with pstore](#lab-9-catching-a-crash-with-pstore)
- [Lab 10: Raspberry Pi 4](#lab-10-raspberry-pi-4)

[Troubleshooting](#troubleshooting) · [Related notes](#related-notes) · [References](#references)

---

# Lesson

## 1. From the bootloader's jump to init

When the kernel's first instruction runs there is RAM, a CPU, a compressed kernel image in RAM, and a device tree blob whose address is in a register. No drivers, filesystems or processes. When the kernel's boot ends, one program, `init`, runs as PID 1 from a root filesystem, with `/dev/console` as its standard input and output.

| Input | Comes from | On the BeagleBone Black |
|---|---|---|
| Kernel image | Loaded by the bootloader | `zImage` at `0x82000000` |
| Hardware description | Device tree blob, address in `r2` | `am335x-boneblack.dtb` ([section 9](#9-the-device-tree-from-the-kernels-side)) |
| Command line | `/chosen/bootargs` in the DTB, written by U-Boot from `bootargs` | `console=ttyS0,115200n8 root=/dev/mmcblk0p2 rootwait` ([section 7](#7-the-kernel-command-line)) |
| initramfs (optional) | Built into the kernel, or loaded by the bootloader | None by default ([section 10](#10-root-filesystem-initramfs-and-init)) |

**What the kernel must find on its own:** a serial driver to print anything; the driver for the storage holding the root filesystem (the AM3358's SD/MMC controller); that filesystem's code (ext4); an executable `init`. The last console line tells which one is missing ([Troubleshooting](#troubleshooting)).

**Stages** (`init/main.c`, `init/do_mounts.c`, `arch/arm/kernel/`):

```
 zImage entry          decompressor: relocates if needed, unpacks the kernel
      │                (silent with this configuration, section 8)
      ▼
 start_kernel()        reads the DTB: machine, memory, command line;
      │                memory management, interrupts, timers, scheduler;
      │                the console starts here
      ▼
 kernel_init()         initcalls: buses, then drivers; each driver
      │                matches device tree nodes and probes its device
      ▼
 root filesystem       unpacks the initramfs if any; otherwise waits for the
      │                root= device, mounts it, mounts devtmpfs on /dev
      ▼
 init (PID 1)          /sbin/init or init=...; the kernel's boot is over
```

**Userspace** reaches hardware only through the kernel: system calls, device files in `/dev`, and the virtual filesystems `/proc` and `/sys`.

**Three things that must agree.** Most boot and driver problems are a disagreement between them:

| Kernel configuration (`.config`) | Device tree (`.dtb`) | Root filesystem |
|---|---|---|
| Which drivers exist; built in or modules | Which devices exist on this board, where, and which are enabled | Which modules are installed (`/lib/modules/<release>/`), which `init` runs |
| `menuconfig`, fragments ([section 4](#4-configuration)) | `.dts` edits, overlays ([section 9](#9-the-device-tree-from-the-kernels-side)) | The rootfs build ([rootfs note](../04-rootfs/)) |

An enabled driver does nothing if the device tree doesn't describe its device; a described device stays silent if its driver isn't built; a driver built as a module needs `/lib/modules/<release>/` matching the running kernel's exact release string ([section 6](#6-release-string-and-module-vermagic)).

## 2. Which kernel

| Source | What it is | Rhythm | Use when |
|---|---|---|---|
| Mainline (Linus Torvalds' tree) | Where development lands: two-week merge window ending with `-rc1`, weekly release candidates, then the release | A release every 9 to 10 weeks | The SoC is well supported upstream, you need new drivers, or you work on the kernel |
| Stable (`linux-7.0.y`) | Fixes backported to one release | Until shortly after the next release | Following mainline releases with fixes |
| Longterm (LTS) | A stable branch kept for years, usually the last release of each year | At least two years, longer for some | Products: one base for the product's life |
| Civil Infrastructure Platform (CIP) | Selected LTS kernels maintained about 10 years | Long | Industrial products shipped for a decade |
| Vendor (TI `ti-linux-kernel`, BeagleBoard.org kernels) | An LTS plus the vendor's not-yet-upstream patches | The vendor's SDK | The SoC needs drivers mainline lacks (GPU, some remoteproc and PRU uses, new SoCs) |

Version numbers: `7.1` is a mainline release, `7.1.3` its third stable update, `7.1-rc1` the first release candidate. `make kernelversion` prints `7.1.0-rc1`; the running kernel's release string may add a suffix ([section 6](#6-release-string-and-module-vermagic)). [kernel.org](https://www.kernel.org/category/releases.html) lists current stable and longterm branches with end-of-life dates.

The AM335x has been in mainline for over a decade: mainline or LTS with `omap2plus_defconfig` runs a BeagleBone Black with Ethernet, SD/eMMC, USB, I2C, SPI, GPIO and the PMIC. This note uses a mainline snapshot; a product would start from an LTS release and follow its stable updates ([section 14](#14-maintenance-and-security)).

**For a new board**, start from the vendor's kernel and measure how far mainline is from it: the larger the gap, the more time goes into carrying vendor patches.

## 3. Source tree and Kbuild

A tree is about 1.8 GB without Git history; board work touches a few places:

| Path | Contents | For the BeagleBone Black |
|---|---|---|
| `arch/arm/` | 32-bit Arm support | |
| `arch/arm/configs/` | Defconfigs | `omap2plus_defconfig` |
| `arch/arm/boot/dts/ti/omap/` | Device trees for TI 32-bit SoCs (149 `.dts`) | `am335x-boneblack.dts` and its `.dtsi` files |
| `arch/arm/mach-omap2/` | SoC support: power and clock domains, early setup | Generic for all OMAP2+ SoCs, matched by `ti,am33xx` |
| `arch/arm/boot/compressed/` | The `zImage` decompressor | |
| `drivers/` | Drivers by subsystem | `drivers/net/ethernet/ti/` (CPSW), `drivers/mmc/host/sdhci-omap.c`, `drivers/tty/serial/8250/8250_omap.c` |
| `init/` | `start_kernel()`, root mounting, starting `init` | [Section 10](#10-root-filesystem-initramfs-and-init) |
| `include/uapi/` | Headers userspace sees | Installed into toolchains by `make headers_install` |
| `scripts/` | `kconfig/`, `dtc/`, `config`, `diffconfig`, `decode_stacktrace.sh`, `faddr2line` | |
| `Documentation/` | Also at [docs.kernel.org](https://docs.kernel.org) | `admin-guide/kernel-parameters.txt`, `arch/arm/booting.rst` |

Each directory has a `Kconfig` (declares options) and a `Makefile` (which objects each option builds). The USB Ethernet gadget:

```
# drivers/usb/gadget/legacy/Kconfig
config USB_ETH
	tristate "Ethernet Gadget (with CDC Ethernet support)"
	depends on NET
	select USB_LIBCOMPOSITE
	select USB_U_ETHER
	...

# drivers/usb/gadget/legacy/Makefile
g_ether-y			:= ether.o
obj-$(CONFIG_USB_ETH)		+= g_ether.o
```

- `tristate`: `y` (built into the image), `m` (module, here `g_ether.ko`) or `n`. `bool`: `y` or `n`.
- `obj-$(CONFIG_USB_ETH)` becomes `obj-y`, `obj-m` or `obj-` (ignored): the whole built-in/module mechanism.
- `depends on` hides an option until its dependencies are met. `select` forces other options on **without checking their dependencies**, which is why enabling one driver can turn on libraries you never chose.
- Device trees use the same mechanism: `dtb-$(CONFIG_SOC_AM33XX) += am335x-boneblack.dtb` in `arch/arm/boot/dts/ti/omap/Makefile`.

This build system is **Kbuild**; out-of-tree modules use it too ([Lab 6](#lab-6-an-out-of-tree-module)).

**`ARCH` and `CROSS_COMPILE`** are needed by every `make` call on a build directory, including `menuconfig` and `modules_install`. `ARCH=arm` selects `arch/arm/` (Kconfig tree, defconfigs, image formats); `CROSS_COMPILE=arm-linux-gnueabihf-` prefixes `gcc`, `ld`, `objcopy`. A call without `ARCH` uses the build machine's architecture and a different set of options. The labs export both once per shell; `sudo` drops them ([Lab 3](#lab-3-install-on-the-sd-card)).

## 4. Configuration

The configuration is one file, `.config`, in the build directory: about 8,300 lines of `CONFIG_FOO=y`, `=m`, `="string"` or `# CONFIG_FOO is not set`. It is generated from a **defconfig** and changed with tools, never written by hand.

**A defconfig is a minimal list**: only options that differ from their Kconfig defaults. The 724-line `omap2plus_defconfig` expands to a `.config` with 1,431 options at `y` and 737 at `m`. `make savedefconfig` writes a minimal file back: here 697 lines. The 29 lines it drops are defaults, forced by a `select`, or options that no longer exist (`CONFIG_LEDS_LP5523`): upstream defconfigs are minimal by convention, not by guarantee.

| Tool | Use |
|---|---|
| `make menuconfig` (`nconfig`, `xconfig`) | Exploring. `/` searches a symbol: location, value, `depends on`, who `select`s it. Needs `libncurses-dev` |
| `scripts/config --file .config -e FOO -m BAR -d BAZ` | Scripted edits. `--set-str LOCALVERSION -bbb` for strings, `-s FOO` prints a value |
| Fragment + `scripts/kconfig/merge_config.sh` | Your changes as a short file in your repository |
| `make olddefconfig` | After any edit: resolves dependencies, gives new options their defaults, without asking |
| `scripts/diffconfig` | Compares two `.config` files. Always check the result with it |

**Pitfalls** ([Lab 1](#lab-1-configure) reproduces each):

| Pitfall | What happens |
|---|---|
| `scripts/config` checks nothing | A child of an `m` option can't be `y`: `olddefconfig` silently turns `USB_ETH=y` into `m` because `USB_GADGET=m` |
| Choice members | `-d DEBUG_INFO` changes nothing: it's selected by the chosen DWARF entry. Switch the choice: `-d DEBUG_INFO_DWARF4 -e DEBUG_INFO_NONE` |
| `merge_config.sh -O DIR` with a missing `DIR` | Prints `output directory ... does not exist`, writes nothing; a following `olddefconfig` builds a **generic Arm** `.config`. `diffconfig` shows hundreds of differences |
| `merge_config.sh -m` | Merge only: a misspelled option disappears silently in `olddefconfig`. Without `-m`, the script runs `alldefconfig` and warns about every requested value not in the result |
| Fragment order | Later files win: `base.config board.config debug.config`. Buildroot (`BR2_LINUX_KERNEL_CONFIG_FRAGMENT_FILES`) and Yocto (`.cfg` in `SRC_URI`) apply fragments this way |

**Running kernel's configuration.** `omap2plus_defconfig` sets `CONFIG_IKCONFIG_PROC=y`: `zcat /proc/config.gz` on the board is the fastest answer to "is this driver built in?", and recovers the configuration of a kernel whose sources are lost. `scripts/extract-ikconfig` does the same from a `zImage` or `vmlinux`.

## 5. Build outputs

| File (build directory) | What it is | On the board |
|---|---|---|
| `vmlinux` | The kernel as ELF, with symbols (and debug info if enabled) | No: keep it for decoding crashes |
| `arch/arm/boot/Image` | `vmlinux` as raw binary (`objcopy`) | Not on this board |
| `arch/arm/boot/zImage` | `Image` compressed, behind a decompressor | Yes |
| `System.map` | Every symbol and its address | No |
| `arch/arm/boot/dts/ti/omap/*.dtb` | Device trees | One of them |
| `**/*.ko` | Modules | Through `modules_install` |
| `modules.order`, `modules.builtin`, `Module.symvers` | Module build order, built-in module list, exported symbols with CRCs | The first two through `modules_install`; `Module.symvers` stays on the host for out-of-tree modules |
| `.config`, `include/generated/` | Configuration and headers generated from it | No |

**How a zImage is made.** `vmlinux` is linked for the kernel's virtual address (`0xC0008000`, from `CONFIG_PAGE_OFFSET=0xC0000000`); `objcopy` produces `Image`; it's compressed, and the decompressor (`arch/arm/boot/compressed/`) is linked in front. At boot the decompressor finds where it runs, unpacks the kernel just above the start of RAM and jumps to it. A zImage is position-independent, so U-Boot can load it at `0x82000000`. Magic `0x016f2818` at offset `0x24` is what `bootz` checks.

**Compression** (`omap2plus_defconfig`: `CONFIG_KERNEL_LZMA=y`):

| Option | Size | Decompression | When |
|---|---|---|---|
| `KERNEL_GZIP` | Medium | Fast | The usual default |
| `KERNEL_LZO`, `KERNEL_LZ4` | Larger | Fastest | Fast storage, boot time matters |
| `KERNEL_LZMA`, `KERNEL_XZ` | Smallest | Slowest | Small or slow storage |

On an SD card, reading a larger image and decompressing a smaller one take comparable time: measure before changing ([section 13](#13-size-and-boot-time)).

**Appended DTB.** `CONFIG_ARM_APPENDED_DTB` (on in `omap2plus_defconfig`) lets the decompressor use a DTB concatenated after the zImage (`cat zImage am335x-boneblack.dtb > zImage-dtb`) when the bootloader passes none. It exists for bootloaders without device tree support; with U-Boot, pass the DTB separately.

## 6. Release string and module vermagic

| Command | Prints | Built from |
|---|---|---|
| `make -s kernelversion` | `7.1.0-rc1` | `VERSION`, `PATCHLEVEL`, `SUBLEVEL`, `EXTRAVERSION` in the top `Makefile` |
| `make -s O=../build-bbb kernelrelease` | e.g. `7.1.0-rc1-g66edb901bf87` | Version + `localversion*` files + `CONFIG_LOCALVERSION` + a Git suffix (`scripts/setlocalversion`) |

The **release** matters: `uname -r` prints it, it names the module directory (`/lib/modules/7.1.0-rc1-g66edb901bf87/`), and every module's vermagic contains it.

**Git suffix** (`CONFIG_LOCALVERSION_AUTO=y`, the default):

| Source tree | Suffix |
|---|---|
| Exactly at a release tag (`v7.1-rc1`) | None |
| Commits after a tag | `-<count>-g<hash>`, e.g. `-00123-g66edb901bf87` |
| Git tree where the tag isn't found (shallow clone without tags) | `-g<hash>` |
| Uncommitted changes to tracked files | `-dirty` appended |
| Not a Git tree (tarball) | None |

The reference tree is a shallow clone without tags; `KERNELVERSION=7.1.0-rc1 scripts/setlocalversion` prints `-g66edb901bf87`. **The same source built from a tarball and from a Git clone gives two releases**, two module directories, and modules that don't load on the other kernel. For products, make the string independent of the tree's state: `CONFIG_LOCALVERSION_AUTO=n`, `CONFIG_LOCALVERSION="-bbb1"`.

**Vermagic** records the release and the options that change the module ABI:

```
$ modinfo -F vermagic g_ether.ko
7.1.0-rc1-g66edb901bf87 SMP mod_unload modversions ARMv7 p2v8
```

`SMP`, `mod_unload`, `modversions` follow `CONFIG_SMP`, `CONFIG_MODULE_UNLOAD`, `CONFIG_MODVERSIONS` (all set in `omap2plus_defconfig`); `ARMv7` and `p2v8` come from the CPU architecture and physical-to-virtual patching (`include/linux/vermagic.h`, `arch/arm/include/asm/module.h`). A mismatch makes `modprobe`/`insmod` report `Invalid module format`, and the kernel log says one of (`kernel/module/main.c`, `kernel/module/version.c`):

```
g_ether: version magic '7.1.0-rc1 SMP mod_unload modversions ARMv7 p2v8' should be '7.1.0-rc1-g66edb901bf87 SMP mod_unload modversions ARMv7 p2v8'
g_ether: disagrees about version of symbol <symbol>
```

The first is a release or configuration mismatch; the second (with `CONFIG_MODVERSIONS`) means the module was built against a kernel whose exported function had a different signature. **Build modules from the same tree, configuration and release as the running kernel, and install them together.**

## 7. The kernel command line

Space-separated parameters configuring the kernel at boot; part of it is passed to `init`. On device tree systems it travels in the DTB.

| Source | Used when (`drivers/of/fdt.c`, `arch/arm/Kconfig`) |
|---|---|
| U-Boot's `bootargs` | U-Boot writes it into `/chosen/bootargs`, replacing the DTB's value |
| `/chosen/bootargs` in the `.dts` | The bootloader sets nothing |
| `CONFIG_CMDLINE` | With `CONFIG_CMDLINE_FROM_BOOTLOADER` (default): only if the above are empty. `CONFIG_CMDLINE_EXTEND` appends it; `CONFIG_CMDLINE_FORCE` replaces the bootloader's |

**The `omap2plus_defconfig` trap.** Its `CONFIG_CMDLINE` is `root=/dev/mmcblk0p2 rootwait console=ttyO2,115200`, written for another OMAP board. When U-Boot boots without `bootargs` (a hand-typed `bootz` after `env default -a`), the kernel uses it, sends its console to UART2, and J1 stays silent after `Starting kernel ...`. `stdout-path` doesn't help: `console=` on the command line takes priority. Always set `bootargs` (or `append` in `extlinux.conf`), or your own `CONFIG_CMDLINE` in a fragment.

| Parameter | Effect |
|---|---|
| `console=ttyS0,115200n8` | Kernel messages and `/dev/console` on UART0 (J1). Several allowed; the last becomes `/dev/console`. `ttyS0`, not the old `ttyO0` |
| `earlycon`, `earlycon=uart8250,mmio32,0x44e09000,115200n8` | Messages from the first milliseconds, before the real console driver ([section 12](#12-debugging)) |
| `root=/dev/mmcblk0p2`, `root=PARTUUID=<uuid>` | Root filesystem. `mmcblk0` is the SD card, `mmcblk1` the eMMC ([section 9](#9-the-device-tree-from-the-kernels-side)); `PARTUUID` doesn't depend on numbering |
| `rootfstype=ext4` | Skip probing every filesystem type |
| `rootwait`, `rootwait=<seconds>` | Wait for the root device. Needed for SD and USB, detected asynchronously |
| `ro` / `rw` | Mount the root read-only (default; init scripts remount after `fsck`) or read-write |
| `init=/sbin/init` | First program. `init=/bin/sh` gives a repair shell without init scripts |
| `rdinit=/init` | First program in an initramfs |
| `loglevel=<n>`, `quiet`, `ignore_loglevel` | Which messages reach the console. `quiet` = `loglevel=4`; `ignore_loglevel` prints everything |
| `panic=10` | Reboot 10 s after a panic instead of hanging. Pairs with U-Boot's boot counter |
| `ip=...`, `nfsroot=...`, `root=/dev/nfs` | NFS root ([bootloader note](../02-bootloader/bootloader_v1.2_2026-12-02.md), Lab 8) |
| `<module>.<parameter>=<value>` | Module parameter, for built-in drivers and later-loaded modules |
| `initcall_debug` | Log every initcall and its duration |

**Unknown parameters go to `init`** (`init/main.c`): without `=` they become arguments of `init`, with `=` environment variables, and the kernel logs `Unknown kernel command line parameters "...", will be passed to user space.` (`single` works this way.) A misspelled kernel parameter also lands there: read that line when an option seems ignored. The line actually used is in `/proc/cmdline`.

## 8. The boot log, stage by stage

The console of this kernel booting from the SD card, assembled from the kernel's message formats (values elided, only the lines worth knowing; timestamps from `CONFIG_PRINTK_TIME=y`):

```
Starting kernel ...

[    0.000000] Booting Linux on physical CPU 0x0
[    0.000000] Linux version 7.1.0-rc1-... (...) (arm-linux-gnueabihf-gcc ...) #1 SMP ...
[    0.000000] CPU: ARMv7 Processor [...] revision ... (ARMv7), cr=...
[    0.000000] OF: fdt: Machine model: TI AM335x BeagleBone Black
...
[    0.000000] Kernel command line: console=ttyS0,115200n8 root=/dev/mmcblk0p2 rw rootfstype=ext4 rootwait
...
[    0.000000] Memory: ...K/524288K available (...K kernel code, ..., ...K highmem)
...
[    ...] 44e09000.serial: ttyS0 at MMIO 0x44e09000 (irq = ..., base_baud = 3000000) is a 8250
[    ...] printk: legacy console [ttyS0] enabled
...
[    ...] mmc0: new high speed SDHC card at address ...
[    ...] mmcblk0: mmc0:... ... GiB
[    ...]  mmcblk0: p1 p2
...
[    ...] Waiting for root device /dev/mmcblk0p2...
[    ...] EXT4-fs (mmcblk0p2): mounted filesystem ... r/w with ordered data mode. ...
[    ...] VFS: Mounted root (ext4 filesystem) on device 179:2.
[    ...] devtmpfs: mounted
[    ...] VFS: Pivoted into new rootfs
[    ...] Freeing unused kernel image (initmem) memory: ...K
[    ...] Run /sbin/init as init process
```

1. **Nothing between `Starting kernel ...` and the first line.** The decompressor prints `Uncompressing Linux... done, booting the kernel.` (`arch/arm/boot/compressed/misc.c`) only with `CONFIG_DEBUG_UNCOMPRESS`, which depends on `!ARCH_MULTIPLATFORM`; `omap2plus_defconfig` is multi-platform. The first lines go to a memory buffer and appear once a console exists.
2. **`setup_arch()` reads the DTB.** `Machine model` is the root node's `model`. `Kernel command line` is the final command line: check it first when the kernel behaves differently from `bootargs`.
3. **`Memory:`** `524288K` is the 512 MiB of the DTB's memory node, fixed up by U-Boot. With `CONFIG_HIGHMEM` and the 3 GB/1 GB split (`CONFIG_VMSPLIT_3G`), RAM above roughly 760 MiB would be highmem; on this board all of it is directly mapped.
4. **The console comes up** when the 8250 driver probes UART0: `0x44e09000` is UART0's address; `base_baud = 3000000` is its 48 MHz clock divided by 16. `printk: legacy console [ttyS0] enabled` (`legacy`: a console driver not yet converted to the `nbcon` interface) is when everything buffered is printed. Before it, only `earlycon` shows anything.
5. **Drivers probe** as initcalls run, in no guaranteed order. The SD card appears as `mmcblk0` with its partitions.
6. **Root filesystem.** `Waiting for root device` appears with `rootwait` while the card isn't detected yet. `179:2`: major 179 is MMC, minor 2 the second partition of the first card. devtmpfs is mounted on `/dev`, and the mounted root becomes `/` (`VFS: Pivoted into new rootfs`, `prepare_namespace()` in this tree).
7. **`Freeing unused kernel image (initmem) memory`**: boot-only code and data released. `Run /sbin/init as init process`: the kernel's boot is over.

`dmesg` on the running system shows the whole log, including lines printed before the console existed.

## 9. The device tree from the kernel's side

The bootloader loads and edits the DTB; the kernel reads it as the list of hardware on the board. On the host, the DTB of the reference build:

```console
$ fdtget -t s am335x-boneblack.dtb / model
TI AM335x BeagleBone Black
$ fdtget -t s am335x-boneblack.dtb / compatible
ti,am335x-bone-black ti,am335x-bone ti,am33xx
$ fdtget -t s am335x-boneblack.dtb /chosen stdout-path
serial0:115200n8
$ fdtget -t s am335x-boneblack.dtb /aliases serial0
/ocp/interconnect@44c00000/segment@200000/target-module@9000/serial@0
$ fdtget -t x am335x-boneblack.dtb /memory@80000000 reg
80000000 20000000
```

- **Machine.** The root `compatible` goes from most specific to most generic. `arch/arm/mach-omap2/board-generic.c` declares `DT_MACHINE_START(AM33XX_DT, "Generic AM33XX (Flattened Device Tree)")` for `ti,am33xx`. There's no BeagleBone-specific C code: the tree describes the board entirely.
- **Drivers.** Each node with `compatible` becomes a device; a driver binds when its `of_match_table` lists one of the node's strings:

  | Node | `compatible` | Driver |
  |---|---|---|
  | UART0 | `ti,am3352-uart`, `ti,omap3-uart` | `drivers/tty/serial/8250/8250_omap.c` |
  | MMC0 (SD slot) | `ti,am335-sdhci` | `drivers/mmc/host/sdhci-omap.c` |
  | Ethernet switch | `ti,am335x-cpsw-switch`, `ti,cpsw-switch` | `drivers/net/ethernet/ti/cpsw_new.c` |

  `grep -r '"<compatible>"' drivers/` finds the driver; its Kconfig symbol says what to enable.
- **`status`.** `status = "disabled"` creates no device. SoC `.dtsi` files disable most peripherals; the board `.dts` enables the wired ones with `status = "okay"`.
- **`aliases` fix numbering.** `serial0 = &uart0` makes UART0 `ttyS0`. In `am33xx.dtsi`, `mmc0 = &mmc1` and `mmc1 = &mmc2` make the SD slot (the SoC's first controller) `mmcblk0` and the eMMC `mmcblk1`, whatever the probe order. `ethernet0` names the first Ethernet port.
- **`/chosen`.** `bootargs` is the command line; `stdout-path` names the console when the command line has no `console=`.

On the board, the tree actually received (after U-Boot's changes) is visible as files:

```bash
cat /proc/device-tree/model; echo
ls /proc/device-tree/chosen/
dtc -I fs -O dts /sys/firmware/devicetree/base > running.dts    # needs dtc on the board
```

`make dtbs_check` validates trees against the binding schemas in `Documentation/devicetree/bindings/` (needs the `dtschema` Python package). A board-specific tree is in [Lab 5](#lab-5-a-device-tree-for-your-board).

## 10. Root filesystem, initramfs and init

**Order** (`init/main.c`, `init/initramfs.c`, `init/do_mounts.c`):

1. The kernel starts with a RAM filesystem as `/` (rootfs) and unpacks into it the built-in initramfs, then the one the bootloader passed, if any. Without configuration, the built-in one is `usr/default_cpio_list`:

   ```
   dir /dev 0755 0 0
   nod /dev/console 0600 0 0 c 5 1
   dir /root 0700 0 0
   ```

2. It opens `/dev/console` there as stdin, stdout and stderr of the first process. Without it: `Warning: unable to open an initial console.`
3. **If `/init` exists** in that RAM filesystem (or the `rdinit=` program), the kernel runs it and is done. Mounting the real root is then the initramfs's job (`switch_root`).
4. **Otherwise it mounts the root itself** (`prepare_namespace()`): waits `rootdelay=` seconds if given, waits for probing to finish, parses `root=`, waits for the device with `rootwait`, mounts it, mounts devtmpfs on its `/dev`, makes it `/`.
5. **It runs the first program**: `init=` if given (failure panics: `Requested init /sbin/xyz failed (error -2).`), else `CONFIG_DEFAULT_INIT` if set, else the first of `/sbin/init`, `/etc/init`, `/bin/init`, `/bin/sh` that starts. If none: `Kernel panic - not syncing: No working init found.  Try passing init= option to kernel. See Linux Documentation/admin-guide/init.rst for guidance.`

**What the kernel needs from the root filesystem** (the boundary with the [rootfs note](../04-rootfs/)):

- **Filesystem and storage drivers built in** (`CONFIG_EXT4_FS=y`, `CONFIG_MMC_SDHCI_OMAP=y`). A module can't load from a filesystem not yet mounted; only an initramfs can load storage drivers as modules.
- **An empty `/dev`** for devtmpfs (`CONFIG_DEVTMPFS_MOUNT=y`). Without it: `devtmpfs: error mounting -2` (`ENOENT`, `drivers/base/devtmpfs.c`), and `init` starts with an empty `/dev`.
- **An `init` this CPU can run**: an Arm binary and, if dynamic, its loader and C library. A missing loader makes `exec` fail with `ENOENT` (-2) although `/sbin/init` exists ([toolchain note](../01-cross-compilation-toolchain/cross-compilation-toolchain_v1.2_2026-12-02.md), section 1).
- **`/proc` and `/sys` directories**, mounted by init scripts.

**When the root can't be mounted** (`init/do_mounts.c`): `VFS: Cannot open root device "..." or unknown-block(...): error ...`, then `Please append a correct "root=" boot option; here are the available partitions:` with the block devices the kernel knows, then `VFS: Unable to mount root fs on ...`. That list is the most useful line: no `mmcblk0p2` means a storage driver or device tree problem; `mmcblk0p2` present means check `root=` and `rootfstype=`. An unparsable `root=` with `rootwait` prints `Disabling rootwait; root= is invalid.` instead of waiting forever.

**initramfs**: a cpio archive of a small root filesystem.

| | Built into the kernel | Loaded by the bootloader |
|---|---|---|
| How | `CONFIG_INITRAMFS_SOURCE` names a directory or file list; packed into `vmlinux` | Separate file, address passed in `/chosen` (`bootz <kernel> <initrd> <fdt>`) |
| Update | Rebuild the kernel | Replace the file |
| Typical use | Systems running from RAM; recovery images | Distribution early boot (decrypt, assemble RAID, then `switch_root`) |

An initramfs from earlier BeagleBone work, wrapped as a legacy U-Boot image, inspected on the host:

```console
$ mkimage -l initramfs
Image Name:   Root Filesystem
Created:      Sun Jun 14 19:50:37 2026
Image Type:   ARM Linux RAMDisk Image (uncompressed)
Data Size:    3098001 Bytes = 3025.39 KiB = 2.95 MiB
Load Address: 80800000
Entry Point:  80800000
$ dd if=initramfs bs=64 skip=1 2>/dev/null | file -
/dev/stdin: gzip compressed data, from Unix
$ dd if=initramfs bs=64 skip=1 2>/dev/null | zcat | cpio -tv 2>/dev/null | grep -E ' (init|sbin/init)( |$)'
lrwxrwxrwx   1 ...       10 May 12  2026 init -> /sbin/init
lrwxrwxrwx   1 ...       19 May 12  2026 sbin/init -> /sbin/init.sysvinit
```

After the 64-byte header is a gzip-compressed cpio archive of 849 entries. "RAMDisk Image (uncompressed)" describes the U-Boot wrapper, not the payload; the kernel decompresses gzip itself (`CONFIG_RD_GZIP=y`). It contains `/init`, so the kernel runs it (step 3) and ignores `root=`: SysV init runs from RAM. With a legacy header U-Boot knows the size (`bootz ${kernel_addr_r} ${ramdisk_addr_r} ${fdt_addr_r}`); a raw cpio file needs `${ramdisk_addr_r}:${filesize}`.

## 11. Modules

A module is a `.ko` ELF object the kernel links into itself at run time. `omap2plus_defconfig` builds about 860 because it serves many boards; one BeagleBone Black uses a few dozen.

| Command | Does |
|---|---|
| `modprobe g_ether` | Loads by name from `/lib/modules/$(uname -r)/`, dependencies first (`modules.dep`), options from `/etc/modprobe.d/*.conf`. Succeeds silently for a built-in module (`modules.builtin`) |
| `insmod /path/hello.ko` | Loads exactly that file: no dependencies, no options files. Missing dependency: `Unknown symbol` in `dmesg` |
| `modprobe -r g_ether`, `rmmod g_ether` | Unload (needs `CONFIG_MODULE_UNLOAD`). `modprobe -r` also removes unused dependencies |
| `lsmod`, `cat /proc/modules` | Loaded modules and their users |
| `modinfo g_ether` | File, license, description, `alias`, `depends`, `vermagic`, `parm` |
| `depmod -a` | Regenerate index files after adding modules by hand |

`modules_install` runs `depmod` on the host, so a fresh install needs no `depmod` on the board. BusyBox `modprobe` reads the same `modules.dep`; kmod adds the binary indexes (`modules.dep.bin`, `modules.alias.bin`).

**Automatic loading.** A new device without a driver produces a uevent carrying a `MODALIAS` built from its identity: for a device tree node, its `compatible` (`of:N...T...Cti,am3352-uart`); for USB, vendor and product IDs. `udev` (or BusyBox `mdev` with a rule) runs `modprobe <modalias>`, resolved through `modules.alias` (generated from the `alias` lines `modinfo` shows). At boot `udev` replays events of devices that appeared before it started (coldplug). Without a hotplug daemon nothing loads by itself: init scripts must `modprobe` what the board needs ([rootfs note](../04-rootfs/)).

**Parameters** (`modinfo -p` lists them):

- at load: `modprobe g_ether host_addr=02:00:00:00:00:01`
- permanently: `options g_ether host_addr=02:00:00:00:00:01` in `/etc/modprobe.d/g_ether.conf`
- on the command line: `g_ether.host_addr=02:00:00:00:00:01`, also for built-in drivers
- at run time, when writable: `/sys/module/<module>/parameters/`

| Build in (`y`) | Build as module (`m`) |
|---|---|
| Console UART, root storage and filesystem, anything needed before the root is mounted (unless an initramfs loads it) | Optional or run-time-detected hardware: USB devices, capes, Wi-Fi |
| Early drivers: PMIC, clocks, pin control | Drivers under development: reload without rebooting |
| Small fixed systems, to skip module handling | Drivers that need firmware files from `/lib/firmware` at probe time |

`CONFIG_MODULES=n` removes module support: a smaller kernel for a fixed product, and no loading of foreign code.

## 12. Debugging

### A silent console after `Starting kernel ...`

The most common kernel boot failure, with the least information. In order:

1. **Command line.** `printenv bootargs` in U-Boot, or the `append` line: `console=ttyS0,115200n8`, spelled right. No `bootargs` at all means `CONFIG_CMDLINE` and its `ttyO2` ([section 7](#7-the-kernel-command-line)).
2. **Files.** The right zImage (`md.l ${kernel_addr_r} 10` in U-Boot: word 9 is `016f2818`), the BeagleBone Black's DTB, loads that don't overlap. A kernel built for another CPU family also hangs here: `CONFIG_ARM_LPAE=y` (`multi_v7_lpae`) can't run on the Cortex-A8, which has no LPAE.
3. **Early console.** Add `earlycon` to the command line. It takes the UART from `stdout-path`; UART0's `compatible` includes `ti,omap3-uart`, which the 8250 OMAP early console matches (`drivers/tty/serial/8250/8250_early.c`). The explicit form doesn't depend on the device tree: `earlycon=uart8250,mmio32,0x44e09000,115200n8`. Both write to UART0's registers from early in `start_kernel()`, long before the 8250 driver probes (`CONFIG_SERIAL_EARLYCON=y`, `CONFIG_SERIAL_8250_CONSOLE=y` in `omap2plus_defconfig`). If messages now appear and stop, the last lines name the problem.
4. **`keep_bootcon`** when output stops exactly at `printk: legacy console [ttyS0] enabled`: the early console stays active even if the real driver is broken. Remove it afterwards; everything prints twice.
5. **`ignore_loglevel`**, and remove `quiet`.
6. **Low-level debug** when even `earlycon` is silent (the kernel dies before parsing its command line): `CONFIG_DEBUG_LL` with "Kernel low-level debugging messages via AM33XX UART1" (`CONFIG_DEBUG_AM33XXUART1`; TI numbers UARTs from 1, so UART1 is the board's UART0 at `0x44e09000`), `CONFIG_EARLY_PRINTK`, and `earlyprintk` on the command line. The kernel writes to the UART from its first instructions but only runs on this SoC: never ship it.

A hung board still has its log in RAM. A warm reset (reset button, not power cycle) keeps DDR contents; pstore recovers the log cleanly ([Lab 9](#lab-9-catching-a-crash-with-pstore)).

### Oops and panic

An **oops** reports a fault in kernel code (invalid access, `BUG()`, undefined instruction): the faulting task is killed, the kernel continues, tainted. A **panic** stops the system: an oops in interrupt context or in `init`, an oops with `panic_on_oops=1`, or a fatal condition such as `No working init found`. With `panic=10` the board reboots 10 s later.

A NULL pointer write in the module of [Lab 6](#lab-6-an-out-of-tree-module) produces an oops of this form (`arch/arm/mm/fault.c`, `arch/arm/kernel/traps.c`):

```
8<--- cut here ---
Unable to handle kernel NULL pointer dereference at virtual address 00000000 when write
[00000000] *pgd=00000000
Internal error: Oops: 805 [#1] SMP ARM
Modules linked in: hello(O+) g_ether usb_f_rndis u_ether libcomposite
CPU: 0 UID: 0 PID: 245 Comm: insmod Tainted: G           O        7.1.0-rc1-g66edb901bf87 #1
Hardware name: Generic AM33XX (Flattened Device Tree)
PC is at hello_init+0x14/0x1000 [hello]
LR is at do_one_initcall+0x...
pc : [<bf0a0014>]    lr : [<c0101e2c>]    psr: 60000013
...
Call trace:
 hello_init [hello] from do_one_initcall+0x...
 do_one_initcall from do_init_module+0x...
 ...
Code: e3a03000 e3a02001 ... (e5832000)
```

| Line | Meaning |
|---|---|
| `Unable to handle kernel NULL pointer dereference at virtual address 00000000 when write` | Cause and faulting address. A small address is NULL plus a structure offset |
| `Oops: 805 [#1]` | Fault status, and oops count since boot. Only `#1` is reliable; later ones may be consequences |
| `Modules linked in:` | Loaded modules with taint flags: `O` out-of-tree, `E` unsigned, `+` being loaded |
| `Tainted: G O` | `G` only GPL modules; `O` an out-of-tree module is loaded. Release string follows |
| `Hardware name:` | Machine description matched in [section 9](#9-the-device-tree-from-the-kernels-side) |
| `PC is at hello_init+0x14/0x1000 [hello]` | Function, offset, function size, module |
| `LR is at` | Return address: usually the caller |
| `Call trace:` | Chain of callers |
| `Code:` | Instruction bytes around the PC; the faulting one in parentheses |

**Addresses to source lines** need the exact build's `vmlinux` and unstripped modules, with `CONFIG_DEBUG_INFO` (without it, only function names):

```bash
cd ~/embedded-linux/kernel/linux
scripts/decode_stacktrace.sh ../build-bbb/vmlinux ../build-bbb < oops.txt
scripts/faddr2line ../build-bbb/vmlinux do_one_initcall+0x5c/0x2a0
scripts/faddr2line ~/embedded-linux/kernel/hello/hello.ko hello_init+0x14/0x1000
arm-linux-gnueabihf-objdump -dS ~/embedded-linux/kernel/hello/hello.ko | less
```

`decode_stacktrace.sh` rewrites each `function+offset` as `file:line`; its second argument is where the modules are. **Keep `vmlinux` and the unstripped modules of every shipped kernel**, with its release string: a field oops can only be decoded with those exact files.

**pstore** writes the kernel log into a RAM area that a warm reset preserves (watchdog reset, `panic=`; not a power cut). It needs `CONFIG_PSTORE` and `CONFIG_PSTORE_RAM` (not in `omap2plus_defconfig`; the fragment of [Lab 1](#lab-1-configure) adds them) and a reserved area in the device tree ([Lab 9](#lab-9-catching-a-crash-with-pstore)).

### Looking inside a running kernel

| Question | Where |
|---|---|
| What did the kernel say? | `dmesg` (`-w` follow, `-l err,warn`, `-T` wall clock). Levels 0 (`emerg`) to 7 (`debug`); `/proc/sys/kernel/printk` sets which reach the console |
| Built in, module, or absent? | `zcat /proc/config.gz \| grep FOO`; `lsmod`; `/lib/modules/$(uname -r)/modules.builtin` |
| Which driver handles a device? | `ls -l /sys/bus/platform/devices/<device>/driver`; `/sys/bus/platform/drivers/<driver>/` |
| Why didn't a device probe? | `cat /sys/kernel/debug/devices_deferred`: devices waiting for a clock, regulator, GPIO..., with the reason |
| Interrupts, mapped addresses | `/proc/interrupts`, `/proc/iomem` |
| Current device tree | `/proc/device-tree/` |

- **debugfs** (`CONFIG_DEBUG_FS=y` in `omap2plus_defconfig`; `mount -t debugfs none /sys/kernel/debug`): `devices_deferred`, clock tree (`clk/clk_summary`), regulators, `gpio`, `pinctrl/`, driver files.
- **Dynamic debug** enables `pr_debug()`/`dev_dbg()` at run time (`CONFIG_DYNAMIC_DEBUG`, added by the fragment): `echo 'module g_ether +p' > /sys/kernel/debug/dynamic_debug/control`, or `echo 'file drivers/mmc/core/* +p' > ...`. For built-in drivers or drivers loaded at boot, use the command line: `dyndbg="module sdhci_omap +p"` or `<module>.dyndbg=+p`.
- **ftrace** (`/sys/kernel/tracing`). `omap2plus_defconfig` enables the framework (`CONFIG_FTRACE=y`), not the function tracer (`CONFIG_FUNCTION_TRACER=y`). Events need nothing more: `echo 1 > events/irq/irq_handler_entry/enable`, then `cat trace_pipe`.
- **Magic SysRq** (`CONFIG_MAGIC_SYSRQ=y`) works when userspace is stuck: on the serial console, a BREAK then a letter (picocom: Ctrl-A, Ctrl-\ sends BREAK); from a shell, `echo <letter> > /proc/sysrq-trigger`. `t` all tasks, `w` blocked tasks, `m` memory, `s` sync, `b` reboot now, `c` crash (to test pstore).
- **KGDB** debugs the kernel with GDB over the serial line (`kgdboc=ttyS0,115200 kgdbwait`): `Documentation/process/debugging/kgdb.rst`.

## 13. Size and boot time

**Size.** `omap2plus_defconfig` serves a dozen SoC families; most of it never runs on a BeagleBone Black.

```bash
cd ~/embedded-linux/kernel
arm-linux-gnueabihf-size build-bbb/vmlinux                         # text, data, bss
ls -l build-bbb/arch/arm/boot/zImage
linux/scripts/bloat-o-meter old/vmlinux build-bbb/vmlinux          # which functions grew or shrank
```

From the safest cut to the most work:

1. **Remove other SoCs**: turn off `ARCH_OMAP3`, `ARCH_OMAP4`, `SOC_OMAP5`, `SOC_AM43XX`, `SOC_DRA7XX`; keep `SOC_AM33XX`.
2. **Drop modules the board never loads**: `lsmod > lsmod.txt` on the board with all hardware in use, copy it to `~/embedded-linux/kernel/`, then `make O=../build-bbb LSMOD=$HOME/embedded-linux/kernel/lsmod.txt localmodconfig`. Hardware plugged in later must have been in use, or be added back in the fragment.
3. **Remove subsystems** the product lacks: sound, graphics, Bluetooth, wireless, unused filesystems.
4. **Start from `tinyconfig`**: smallest result, every missing option a debugging session.

Keep the result as a fragment or defconfig ([Lab 7](#lab-7-keeping-changes-across-releases)); each removed option is a difference from the configuration everyone else tests.

**Boot time.** Measure first: log timestamps give the kernel's share; `initcall_debug` logs each initcall with its duration, and `dmesg > boot.log` on the board then `perl scripts/bootgraph.pl < boot.log > boot.svg` on the host draws them.

| Cause | Fix |
|---|---|
| **The serial console.** 115200 baud is about 11,500 characters/s: a 30 KB log takes over two seconds, and printing slows the boot | `quiet` or `loglevel=3`: messages still go to `dmesg` |
| Waiting for the root device | Normal for SD; on eMMC, check how long `Waiting for root device` lasts |
| Slow or retried probes (deferred probe) | `initcall_debug`; build in what the boot needs, the rest as modules |
| Drivers for absent hardware | The size cuts above |
| Sequential probing | `driver_async_probe=<driver>,...` for drivers that support it |
| Decompression | Compare LZ4 or gzip with LZMA on your storage ([section 5](#5-build-outputs)) |

## 14. Maintenance and security

- **Base a product on an LTS release** and follow its stable updates. Stable releases contain only fixes: moving from `7.1.3` to `7.1.9` is a rebase of your patches and a test run, not a port.
- **CVEs.** Since 2024 the kernel is its own CVE numbering authority and assigns CVEs to a large share of fixes. Triage each one doesn't scale: stay on the latest stable update of your branch and use the configuration (what isn't built can't be exploited) to prioritize. `Documentation/process/cve.rst`.
- **License.** GPL-2.0: shipping a kernel binary means providing its corresponding source, with your patches and configuration. Patches and fragments ([Lab 7](#lab-7-keeping-changes-across-releases)) make that easy.

**Hardening.** `omap2plus_defconfig` already has `CONFIG_STACKPROTECTOR_STRONG` and `CONFIG_STRICT_KERNEL_RWX`. Worth considering, after measuring their cost on this CPU:

| Option | Effect |
|---|---|
| `HARDENED_USERCOPY` | Bounds checks on copies between kernel and user memory |
| `FORTIFY_SOURCE` | Compile- and run-time checks of string and memory functions |
| `INIT_ON_ALLOC_DEFAULT_ON` | Zero memory on allocation: no stale data, some cost |
| `RANDOMIZE_KSTACK_OFFSET` | Random kernel stack offset per system call |
| `SECURITY_DMESG_RESTRICT` | Only root reads `dmesg`, which holds kernel addresses |
| `STRICT_DEVMEM` or no `DEVMEM` | No raw physical memory access through `/dev/mem` |

`make hardening.config` applies the kernel's own hardening fragment on top of the base configuration.

**Remove debugging features from production builds**: `DEBUG_FS` (or don't mount it), SysRq on the serial console, `KGDB`, `IKCONFIG_PROC` if the configuration is sensitive, and the `earlycon`/`ignore_loglevel` parameters.

**Module signing.** `CONFIG_MODULE_SIG=y` with `CONFIG_MODULE_SIG_ALL=y` signs every module at `modules_install` with a key generated at build time (`certs/signing_key.pem` in the build directory, unless `CONFIG_MODULE_SIG_KEY` names yours). `CONFIG_MODULE_SIG_FORCE=y` refuses unsigned modules; out-of-tree modules are signed with `scripts/sign-file`. Keep the private key out of the product and out of version control. Signing only means something if the kernel itself is verified ([bootloader note](../02-bootloader/bootloader_v1.2_2026-12-02.md), verified boot) and the root filesystem is protected (dm-verity, [rootfs note](../04-rootfs/)).

## 15. Other architectures: arm64, RISC-V, Raspberry Pi 4

| | 32-bit Arm (BeagleBone Black) | 64-bit Arm (Raspberry Pi 4, i.MX8M, RK3399...) | RISC-V |
|---|---|---|---|
| `ARCH`, `CROSS_COMPILE` | `arm`, `arm-linux-gnueabihf-` | `arm64`, `aarch64-linux-gnu-` | `riscv`, `riscv64-linux-gnu-` |
| Configuration | Per SoC family (`omap2plus_defconfig`, `imx_v6_v7_defconfig`...) or `multi_v7_defconfig` | One `defconfig` for every SoC | One `defconfig` |
| Image | `zImage`, self-decompressing | `Image` (header with size and load offset); `Image.gz` decompressed by the bootloader | `Image` |
| U-Boot command | `bootz` | `booti` | `booti` |
| Device trees | `arch/arm/boot/dts/<vendor>/` | `arch/arm64/boot/dts/<vendor>/` | `arch/riscv/boot/dts/<vendor>/` |
| DTB address in | `r2` | `x0` | `a1`, with OpenSBI before the kernel |
| RAM above ~760 MiB | Highmem (`CONFIG_HIGHMEM`) | Directly mapped | Directly mapped |

**Raspberry Pi 4.** The firmware usually loads the kernel, so files follow the firmware's names:

- Raspberry Pi OS ships the Raspberry Pi fork, `github.com/raspberrypi/linux` (branches `rpi-<version>.y`), built with `bcm2711_defconfig`. Mainline supports the Pi 4 with the arm64 `defconfig` and `broadcom/bcm2711-rpi-4-b.dtb`, but camera, display and some peripherals work best on the fork.
- The image goes on the FAT boot partition as `kernel8.img` (or the name given by `kernel=` in `config.txt`); DTBs (`broadcom/bcm2711-rpi-4-b.dtb`) at the partition's root; overlays (`overlays/*.dtbo`) in `overlays/`.
- The command line comes from `cmdline.txt`; the firmware edits the device tree (memory, MAC address, overlays from `config.txt`) before starting the kernel.

Build commands are in [Lab 10](#lab-10-raspberry-pi-4).

---

# Lab

## Lab 0: Source and host tools

On the host:

```bash
sudo apt install build-essential bc bison flex libssl-dev libelf-dev \
    libncurses-dev xz-utils u-boot-tools gcc-arm-linux-gnueabihf
mkdir -p ~/embedded-linux/kernel
cd ~/embedded-linux/kernel
git clone --depth 1 --branch v7.1-rc1 https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git
```

`libssl-dev`: module signing and certificate tools. `libelf-dev`: `objtool`, BTF. `libncurses-dev`: `menuconfig`. `xz-utils`: the LZMA compressor of `omap2plus_defconfig`'s zImage. `u-boot-tools`: only for `make uImage`. The kernel builds its own `dtc` and configuration tools.

A clone at the tag gives the release `7.1.0-rc1`; the reference tree, a tagless shallow clone at commit `66edb901bf87`, gives `7.1.0-rc1-g66edb901bf87` ([section 6](#6-release-string-and-module-vermagic)). For a product, clone an LTS release instead.

Every shell that builds the kernel needs:

```bash
export ARCH=arm
export CROSS_COMPILE=arm-linux-gnueabihf-
```

## Lab 1: Configure

```console
$ cd ~/embedded-linux/kernel/linux
$ make O=../build-bbb omap2plus_defconfig
  HOSTCC  scripts/basic/fixdep
  ...
  HOSTLD  scripts/kconfig/conf
#
# configuration written to .config
#
```

`make` first builds the configuration tool with the host compiler (`HOSTCC`), then expands the defconfig, in a few seconds.

**A child can't be more built-in than its parent:**

```console
$ scripts/config --file ../build-bbb/.config -e USB_ETH
$ grep '^CONFIG_USB_ETH=' ../build-bbb/.config
CONFIG_USB_ETH=y
$ make -s O=../build-bbb olddefconfig
$ grep -E '^CONFIG_(USB_ETH|USB_GADGET)=' ../build-bbb/.config
CONFIG_USB_ETH=m
CONFIG_USB_GADGET=m
```

`olddefconfig` turned `y` into `m` without a message.

Keep a pristine configuration to compare against:

```bash
make O=../build-defconfig omap2plus_defconfig
```

**What the earlier build changed** (`previous-build/` is that build's directory), compared with the fresh defconfig:

```console
$ scripts/diffconfig ../build-defconfig/.config previous-build/.config
 USB_ETH n -> m
+USB_ETH_EEM y
+USB_ETH_RNDIS y
```

One change: the USB Ethernet gadget as a module, with RNDIS (Windows sees the board as a USB network adapter) and EEM. `+` lines are options that exist only once `USB_ETH` is enabled.

**A fragment**, `~/embedded-linux/kernel/bbb.config`, with a deliberate typo on the last line:

```
# bbb.config - changes on top of omap2plus_defconfig
CONFIG_LOCALVERSION="-bbb"
CONFIG_USB_ETH=m
CONFIG_USB_ETH_RNDIS=y
CONFIG_DEBUG_INFO_NONE=y
CONFIG_PSTORE=y
CONFIG_PSTORE_RAM=y
CONFIG_DYNAMIC_DEBUG=y
CONFIG_NO_SUCH_OPTION=y
```

`DEBUG_INFO_NONE` switches the DWARF choice off: debug information makes the build directory several times larger, so turn it back on (remove the line) when you need line numbers in oops decoding ([section 12](#oops-and-panic)).

Merge it. The output directory must exist ([section 4](#4-configuration)):

```console
$ mkdir -p ../build-bbb
$ scripts/kconfig/merge_config.sh -m -O ../build-bbb arch/arm/configs/omap2plus_defconfig ../bbb.config
Using arch/arm/configs/omap2plus_defconfig as base
Merging ../bbb.config
#
# merged configuration written to ../build-bbb/.config (needs make)
#
$ make O=../build-bbb olddefconfig
$ scripts/diffconfig ../build-defconfig/.config ../build-bbb/.config
 ...
 DEBUG_INFO_DWARF4 y -> n
 DEBUG_INFO_NONE n -> y
 DYNAMIC_DEBUG n -> y
 DYNAMIC_DEBUG_CORE n -> y
 LOCALVERSION "" -> "-bbb"
 PSTORE n -> y
 USB_ETH n -> m
+PSTORE_RAM y
 ...
+USB_ETH_RNDIS y
```

`...` are dependent options that appeared or disappeared (`DEBUG_INFO_*` sub-options, `PSTORE_COMPRESS`). The typo vanished silently. Without `-m`:

```console
$ scripts/kconfig/merge_config.sh -O ../build-bbb arch/arm/configs/omap2plus_defconfig ../bbb.config
...
WARNING: Value requested for CONFIG_LEDS_LP5523 not in final .config
Requested value: CONFIG_LEDS_LP5523=m
Actual value:
WARNING: CONFIG_DEBUG_INFO_DWARF4 differs:
Requested value: CONFIG_DEBUG_INFO_DWARF4=y
Actual value:    # CONFIG_DEBUG_INFO_DWARF4 is not set
WARNING: Value requested for CONFIG_DEBUG_INFO_SPLIT not in final .config
...
WARNING: Value requested for CONFIG_NO_SUCH_OPTION not in final .config
Requested value: CONFIG_NO_SUCH_OPTION=y
Actual value:
```

The typo is caught, among warnings about stale lines of the upstream defconfig and options the fragment overrides on purpose. Run without `-m` after each change to the fragment, and read the warnings naming your options. Remove the typo line before going on.

## Lab 2: Build

```bash
cd ~/embedded-linux/kernel/linux
make O=../build-bbb -j$(nproc) zImage modules dtbs
```

- **`O=`** keeps all generated files in `build-bbb/`: one source tree serves several boards, and `rm -rf ../build-bbb` is a full clean. The source tree must stay clean: if a `.config` exists in the source directory, an `O=` build stops with `The source tree is not clean, please run 'make mrproper'`. Pick one style per tree.
- **`-j$(nproc)`**: about 860 modules plus the kernel take tens of minutes on a laptop, and a few GB in the build directory (several times more with debug information).
- **Targets.** `zImage`, `modules` and `dtbs` are the Arm defaults (marked `*` in `make help`); plain `make` builds them.

| Target | Builds | Notes |
|---|---|---|
| `zImage` | `arch/arm/boot/zImage` | Booted with `bootz` |
| `Image` | `arch/arm/boot/Image` | Uncompressed; rare on 32-bit Arm |
| `uImage` | `arch/arm/boot/uImage` | zImage behind a legacy U-Boot header; needs `LOADADDR=0x80008000` on a multi-platform kernel. `bootz` makes it unnecessary |
| `modules` | Every `=m` option as `.ko` | |
| `dtbs` | Every DTB enabled by the configuration | `make O=../build-bbb ti/omap/am335x-boneblack.dtb` builds one |
| `modules_install`, `dtbs_install`, `headers_install` | Copy into a staging directory | [Lab 3](#lab-3-install-on-the-sd-card) |
| `kernelrelease`, `kernelversion` | Version strings | [Section 6](#6-release-string-and-module-vermagic) |
| `clean`, `mrproper` | Remove outputs; `mrproper` also `.config` | |

The Arm part of `make help`:

```
Architecture-specific targets (arm):
* zImage        - Compressed kernel image (arch/arm/boot/zImage)
  Image         - Uncompressed kernel image (arch/arm/boot/Image)
* xipImage      - XIP kernel image, if configured (arch/arm/boot/xipImage)
  uImage        - U-Boot wrapped zImage
  bootpImage    - Combined zImage and initial RAM disk
                  (supply initrd image via make variable INITRD=<path>)
  install       - Install uncompressed kernel
  zinstall      - Install compressed kernel
  uinstall      - Install U-Boot wrapped compressed kernel
```

**Reading the output.** `CC` built-in object, `CC [M]` module object, `LD [M]` module link, `HOSTCC` host tool, `DTC` device tree. `V=1` prints full commands, `-s` only warnings and errors. A failure stops after the running jobs finish, so the error is often a screen above the last line: search for `error:`.

**Partial rebuilds** while working on a driver (neither relinks `vmlinux` or the zImage; run the full command before installing):

```bash
make O=../build-bbb drivers/usb/gadget/legacy/          # one directory
make O=../build-bbb drivers/usb/gadget/legacy/ether.o   # one object
```

## Lab 3: Install on the SD card

The card from the [bootloader note](../02-bootloader/bootloader_v1.2_2026-12-02.md) (Lab 6): kernel and DTB on partition 1 next to `extlinux/extlinux.conf`, modules on partition 2, which holds a root filesystem ([rootfs note](../04-rootfs/)).

```bash
cd ~/embedded-linux/kernel
sudo mkdir -p /mnt/boot /mnt/rootfs
sudo mount /dev/sdX1 /mnt/boot
sudo mount /dev/sdX2 /mnt/rootfs

# keep the previous kernel and DTB as a fallback
sudo cp /mnt/boot/zImage /mnt/boot/zImage.old
sudo cp /mnt/boot/am335x-boneblack.dtb /mnt/boot/am335x-boneblack.dtb.old
sudo cp build-bbb/arch/arm/boot/zImage /mnt/boot/
sudo cp build-bbb/arch/arm/boot/dts/ti/omap/am335x-boneblack.dtb /mnt/boot/

# modules: install as a normal user into a staging directory, then copy
cd linux
make O=../build-bbb INSTALL_MOD_PATH=$HOME/embedded-linux/kernel/staging INSTALL_MOD_STRIP=1 modules_install
sudo cp -a ../staging/lib/modules /mnt/rootfs/lib/

sudo umount /mnt/boot /mnt/rootfs
```

(On the first install there's no `zImage` to keep: skip the two `.old` copies.)

- **`modules_install`** copies every `.ko` into `<INSTALL_MOD_PATH>/lib/modules/<release>/kernel/` (source tree layout), plus `modules.order` and `modules.builtin`, then runs the host's `depmod` for `modules.dep`, `modules.alias` and the other indexes. Without `INSTALL_MOD_PATH` it installs into the host's own `/lib/modules`. Give it as an absolute path.
- **`sudo` resets the environment**: the exported `ARCH` and `CROSS_COMPILE` vanish and `make` sees an x86 build. Install as a normal user into a staging directory, as above, or put them on the command line: `sudo make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- O=../build-bbb ...`.
- **`INSTALL_MOD_STRIP=1`** strips the installed copies (several times smaller with debug information); the unstripped `.ko` files stay in `build-bbb/`.
- **Install modules with every kernel**, even for a one-driver change: a new release string means a new module directory.
- `/lib/modules/<release>/build` links to the build directory on the host. It dangles on the board, harmlessly; it's how a native out-of-tree build finds the kernel.

`/mnt/boot/extlinux/extlinux.conf`, with the previous kernel as a second entry:

```
label current
    kernel /zImage
    fdt /am335x-boneblack.dtb
    append console=ttyS0,115200n8 root=/dev/mmcblk0p2 rw rootfstype=ext4 rootwait

label previous
    kernel /zImage.old
    fdt /am335x-boneblack.dtb.old
    append console=ttyS0,115200n8 root=/dev/mmcblk0p2 rw rootfstype=ext4 rootwait
```

| Other install targets | Installs | Use |
|---|---|---|
| `make O=../build-bbb dtbs_install INSTALL_DTBS_PATH=/mnt/rootfs/boot/dtbs/<release>` | Every DTB built, in `ti/omap/` subdirectories | Distribution-style layout; name the DTB with its subdirectory in `extlinux.conf`: `fdt /boot/dtbs/<release>/ti/omap/am335x-boneblack.dtb` |
| `make O=../build-bbb headers_install INSTALL_HDR_PATH=<sysroot>/usr` | UAPI headers (`linux/*.h`, `asm/*.h`) | Building a toolchain or sysroot; headers no newer than the oldest kernel the programs run on ([toolchain note](../01-cross-compilation-toolchain/cross-compilation-toolchain_v1.2_2026-12-02.md), section 4) |
| `make O=../build-bbb zinstall INSTALL_PATH=...` | zImage, `System.map`, `.config`, with the release in their names | Runs `installkernel` if found; rarely useful for a board |

## Lab 4: Boot and inspect

Power the board with S2 held and watch the console ([section 8](#8-the-boot-log-stage-by-stage)). On the board:

```bash
uname -r                           # 7.1.0-rc1-bbb... : must match /lib/modules/
cat /proc/cmdline
zcat /proc/config.gz | grep USB_ETH
cat /proc/device-tree/model; echo
modprobe g_ether
lsmod
modinfo -F vermagic g_ether
```

With `g_ether` loaded, the board's USB client port is a network interface (`usb0`), enough for `scp` and `ssh` without an Ethernet cable.

## Lab 5: A device tree for your board

A product based on the BeagleBone Black, or a cape that is always fitted, gets its own `.dts` including the board's. Example: an SSD1306 OLED display on I2C2 (header pins P9_19 and P9_20), `arch/arm/boot/dts/ti/omap/am335x-boneblack-myproduct.dts`:

```dts
/dts-v1/;
#include "am335x-boneblack.dts"

/ {
	model = "My product (BeagleBone Black)";
};

&i2c2 {
	oled@3c {
		compatible = "solomon,ssd1306fb-i2c";
		reg = <0x3c>;
	};
};
```

Add it to `arch/arm/boot/dts/ti/omap/Makefile`, next to the BeagleBone Black's lines:

```make
dtb-$(CONFIG_SOC_AM33XX) += am335x-boneblack-myproduct.dtb
DTC_FLAGS_am335x-boneblack-myproduct += -@
```

```bash
cd ~/embedded-linux/kernel/linux
make O=../build-bbb ti/omap/am335x-boneblack-myproduct.dtb
```

- `-@` keeps label symbols so overlays can still be applied on top ([bootloader note](../02-bootloader/bootloader_v1.2_2026-12-02.md), section 8).
- I2C2 is already enabled in `am335x-bone-common.dtsi` (it carries the cape EEPROMs), so only the child node is new. A peripheral on other pins also needs pin multiplexing (`pinctrl-0`, `AM33XX_PADCONF`).
- The display's driver must be enabled in the configuration: the "three things must agree" of [section 1](#1-from-the-bootloaders-jump-to-init).

## Lab 6: An out-of-tree module

`~/embedded-linux/kernel/hello/hello.c`:

```c
#include <linux/module.h>
#include <linux/init.h>

static int __init hello_init(void)
{
	pr_info("hello: loaded\n");
	return 0;
}

static void __exit hello_exit(void)
{
	pr_info("hello: unloaded\n");
}

module_init(hello_init);
module_exit(hello_exit);
MODULE_LICENSE("GPL");
MODULE_DESCRIPTION("Minimal out-of-tree module");
```

`~/embedded-linux/kernel/hello/Makefile`:

```make
obj-m := hello.o

KDIR ?= $(HOME)/embedded-linux/kernel/build-bbb

all:
	$(MAKE) -C $(KDIR) M=$(CURDIR) modules

install:
	$(MAKE) -C $(KDIR) M=$(CURDIR) INSTALL_MOD_PATH=$(HOME)/embedded-linux/kernel/staging modules_install

clean:
	$(MAKE) -C $(KDIR) M=$(CURDIR) clean
```

```bash
cd ~/embedded-linux/kernel/hello
make
modinfo -F vermagic hello.ko       # must match the board's kernel
scp hello.ko root@<board>:/tmp/
```

On the board: `insmod /tmp/hello.ko`, `dmesg | tail`, `rmmod hello`.

- **`-C $(KDIR)`** is the kernel's **build** directory (the `O=` directory, whose small `Makefile` forwards to the source); `M=` the module's directory. The kernel's Makefiles supply the compiler flags, configuration and vermagic.
- **The kernel must be built in `KDIR`**. `make O=../build-bbb modules_prepare` is enough to compile, but without the `Module.symvers` of a full build `modpost` can't check symbols and warns about each one; the module may then fail with `Unknown symbol` or `disagrees about version of symbol`.
- **`modules_install`** puts it in `/lib/modules/<release>/updates/` (`INSTALL_MOD_DIR ?= updates`, `scripts/Makefile.modinst`) and runs `depmod`. `updates/` takes priority over in-tree modules of the same name, which is how vendor drivers replace the kernel's. `INSTALL_MOD_DIR=extra` keeps them apart.
- **Loading taints the kernel**: `hello: loading out-of-tree module taints kernel.`, and later oopses show taint flag `O`. Functionally nothing changes, but kernel developers will ask whether the problem happens without it.
- A module using symbols exported by another out-of-tree module needs that module's `Module.symvers`: `KBUILD_EXTRA_SYMBOLS=/path/to/other/Module.symvers`.

Buildroot (`kernel-module` infrastructure) and Yocto (`module` class) wrap exactly this command. Writing the driver itself: [device drivers](../../linux-kernel-device-driver-development/).

## Lab 7: Keeping changes across releases

| Change | Keep it as | Applied by |
|---|---|---|
| Configuration | A fragment (`bbb.config`), or a full defconfig from `savedefconfig` | `merge_config.sh`; Buildroot and Yocto fragment variables |
| Board device tree | Your `.dts`, plus its `Makefile` line as a patch | A patch, or a copy into `arch/arm/boot/dts/ti/omap/` |
| Source fixes, drivers | Git commits on a branch, exported with `git format-patch` | `git am`; Buildroot `BR2_LINUX_KERNEL_PATCH` or a global patch directory; Yocto `.patch` in `SRC_URI` |
| Out-of-tree modules | Their own repository | The build system's module support |

A branch on a release tag keeps the patches visible (needs a full clone with tags, not `--depth 1`):

```bash
git switch -c bbb-7.1 v7.1
# edit, build, test
git commit -s -m "ARM: dts: am335x: add myproduct board"
git format-patch v7.1..bbb-7.1 -o patches/
```

Moving to a new release:

```bash
git branch bbb-7.2 bbb-7.1
git rebase --onto v7.2 v7.1 bbb-7.2
scripts/kconfig/merge_config.sh -O ../build-bbb arch/arm/configs/omap2plus_defconfig ../bbb.config
make O=../build-bbb listnewconfig        # options new in this release, with their defaults
```

Read the `merge_config.sh` warnings naming your options: a renamed or removed option otherwise disappears silently. Compare old and new `.config` with `scripts/diffconfig`, then build and boot.

**The cheapest patch is the upstream one.** A fix, or a device tree for a board sold to others, can go to mainline: `scripts/checkpatch.pl` checks style, `scripts/get_maintainer.pl` names the maintainers and lists (`Documentation/process/submitting-patches.rst`). Each merged patch is one less to rebase.

## Lab 8: Iterating fast

The slow part is getting the result onto the board, not compiling. From the biggest gain:

**Boot over the network** ([bootloader note](../02-bootloader/bootloader_v1.2_2026-12-02.md), Lab 8): installing becomes copying files on the host, then pressing reset.

```bash
cd ~/embedded-linux/kernel
cp build-bbb/arch/arm/boot/zImage build-bbb/arch/arm/boot/dts/ti/omap/am335x-boneblack.dtb /srv/tftp/
cd linux
sudo make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- O=../build-bbb \
    INSTALL_MOD_PATH=/srv/nfs/bbb modules_install
```

The kernel needs `CONFIG_ROOT_NFS=y`, `CONFIG_IP_PNP=y` (both in `omap2plus_defconfig`) and the Ethernet driver built in. Without an Ethernet cable, `g_ether` gives a network over USB once Linux runs: enough for `scp` and `ssh`, not for U-Boot's TFTP.

**Reload a module instead of rebooting:**

```bash
make O=../build-bbb drivers/usb/gadget/legacy/
scp ../build-bbb/drivers/usb/gadget/legacy/g_ether.ko root@<board>:/tmp/
```

On the board: `rmmod g_ether; insmod /tmp/g_ether.ko; dmesg | tail`. `insmod` with a path loads that file even if another version is installed; copy it into `/lib/modules/` once it works.

**Keep the build directory**: never `mrproper` between builds; one `O=` directory per configuration. `ccache` helps after `make clean` or a branch switch: `make CC="ccache arm-linux-gnueabihf-gcc" ...`, with the same `CC=` on every call.

**Build only what changed**: `make zImage` for built-in code, `make dtbs` (or one `.dtb`) for device trees, one directory for a driver.

## Lab 9: Catching a crash with pstore

Reserve 1 MiB at RAM + 448 MiB in the board's device tree (in `am335x-boneblack-myproduct.dts`, or add the `ramoops` child to an existing `reserved-memory` node):

```dts
/ {
	reserved-memory {
		#address-cells = <1>;
		#size-cells = <1>;
		ranges;

		ramoops@9c000000 {
			compatible = "ramoops";
			reg = <0x9c000000 0x100000>;
			record-size = <0x20000>;
			console-size = <0x20000>;
		};
	};
};
```

The area must be one U-Boot doesn't overwrite at the next boot: U-Boot relocates to the top of RAM (`bdinfo` shows where) and copies the DTB and initramfs below `0x90000000` (`bootm_size`). The kernel needs `CONFIG_PSTORE` and `CONFIG_PSTORE_RAM` (in the fragment of [Lab 1](#lab-1-configure)).

On the board, crash the kernel on purpose, let it reboot (`panic=10` on the command line) and read the log:

```bash
echo c > /proc/sysrq-trigger
# after the reboot:
mount -t pstore pstore /sys/fs/pstore      # systemd often mounts it already
ls /sys/fs/pstore/
cat /sys/fs/pstore/dmesg-ramoops-0
```

## Lab 10: Raspberry Pi 4

Raspberry Pi kernel fork, 64-bit, on the host:

```bash
sudo apt install gcc-aarch64-linux-gnu
cd ~/embedded-linux/kernel
git clone --depth 1 --branch rpi-<version>.y https://github.com/raspberrypi/linux.git linux-rpi
cd linux-rpi
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- O=../build-pi4 bcm2711_defconfig
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- O=../build-pi4 -j$(nproc) Image.gz modules dtbs
```

Install on the card's FAT boot partition (`/mnt/boot`) and root partition (`/mnt/rootfs`):

```bash
sudo cp ../build-pi4/arch/arm64/boot/Image.gz /mnt/boot/kernel8.img
sudo cp ../build-pi4/arch/arm64/boot/dts/broadcom/bcm2711-rpi-4-b.dtb /mnt/boot/
sudo cp ../build-pi4/arch/arm64/boot/dts/overlays/*.dtbo /mnt/boot/overlays/
sudo make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- O=../build-pi4 INSTALL_MOD_PATH=/mnt/rootfs modules_install
```

---

## Troubleshooting

Read the console from the top: the last line the kernel printed tells which stage failed ([section 8](#8-the-boot-log-stage-by-stage)). Quoted messages come from the kernel source.

**Build**

| Symptom | Likely cause | Action |
|---|---|---|
| `The source tree is not clean, please run 'make mrproper'` | `.config` or generated files in the source tree, with an `O=` build | One style per tree: `mrproper` in the source, everything in `O=` ([Lab 2](#lab-2-build)) |
| Build uses `gcc` instead of the cross compiler; x86 options | `ARCH` or `CROSS_COMPILE` missing for this call, often under `sudo` | Both on every call ([Lab 0](#lab-0-source-and-host-tools), [Lab 3](#lab-3-install-on-the-sd-card)) |
| An option you set is gone from `.config` | Unmet dependency, parent at `m`, choice member, or wrong name | `menuconfig` and `/`; `merge_config.sh` without `-m`; `diffconfig` ([section 4](#4-configuration)) |
| `merge_config.sh`: `output directory ... does not exist` | `-O` directory missing | `mkdir -p` it first |
| Hundreds of differences in `diffconfig` after a merge | The merge didn't happen; `olddefconfig` built a default configuration | Same as above |
| Out-of-tree build warns that every symbol is undefined | No `Module.symvers`: kernel not built in `KDIR` | Build the kernel; point `KDIR` at its `O=` directory ([Lab 6](#lab-6-an-out-of-tree-module)) |

**On the board**

| Symptom | Likely cause | Action |
|---|---|---|
| `Starting kernel ...` then silence | Wrong or missing `console=`; `CONFIG_CMDLINE` with `ttyO2` because `bootargs` is empty; wrong DTB; LPAE kernel on the Cortex-A8 | `printenv bootargs`; add `earlycon` ([section 12](#a-silent-console-after-starting-kernel-)) |
| Output stops at `printk: legacy console [ttyS0] enabled` | UART driver or its device tree node | `keep_bootcon` with `earlycon` |
| `Kernel panic - not syncing: VFS: Unable to mount root fs on ...` | Wrong `root=`, no `rootwait`, storage or filesystem driver built as a module | Read the partition list printed before it; drivers `=y` ([section 10](#10-root-filesystem-initramfs-and-init)) |
| `Waiting for root device /dev/mmcblk0p2...` forever | Storage driver missing, node disabled, or no such device | `mmcblk0` in the log? `sdhci-omap` built in? |
| `Disabling rootwait; root= is invalid.` | `root=` unparsable | Spelling of `root=`, `PARTUUID=` |
| `No working init found.` | No `/sbin/init`, or it can't run: wrong architecture, missing loader or library | `init=/bin/sh`; `file`, `readelf -l` on `init` ([rootfs note](../04-rootfs/)) |
| `Requested init /sbin/xyz failed (error -2).` | `init=` program or its loader missing on the root | Same as above |
| `devtmpfs: error mounting -2` | No `/dev` directory on the root | `mkdir /dev` in the root filesystem |
| `Warning: unable to open an initial console.` | No `/dev/console` in the initramfs that runs first | Add it to the initramfs |
| Kernel messages, but no login prompt | `getty` on `ttyO0` instead of `ttyS0`, or `init` misconfigured | `ttyS0` everywhere ([rootfs note](../04-rootfs/)) |
| `Unknown kernel command line parameters "...", will be passed to user space.` | Misspelled parameter, or driver not built | Spelling; `/proc/config.gz` ([section 7](#7-the-kernel-command-line)) |
| `Invalid module format`; `version magic '...' should be '...'` | Module built for another release or configuration | `uname -r` vs `modinfo -F vermagic`; install modules with the kernel ([section 6](#6-release-string-and-module-vermagic)) |
| `disagrees about version of symbol ...` | Module built against another kernel tree | Rebuild against the running kernel's tree |
| `modprobe: FATAL: Module xyz not found in directory /lib/modules/<release>` | Modules not installed for this release | `ls /lib/modules/`; `modules_install` ([Lab 3](#lab-3-install-on-the-sd-card)) |
| `Unknown symbol ...` when loading | Dependency not loaded (`insmod`), or GPL-only symbol in a non-GPL module | `modprobe`; `MODULE_LICENSE` ([section 11](#11-modules)) |
| A device doesn't appear | Driver not built, node `disabled`, probe deferred or failed | `/proc/config.gz`; `/proc/device-tree`; `devices_deferred`; `dmesg` |
| A module isn't loaded automatically | No hotplug daemon, or `modules.alias` missing | `udev`/`mdev`; `depmod` |
| `Internal error: Oops` | Kernel bug, often in the newest driver | `decode_stacktrace.sh` ([section 12](#oops-and-panic)) |
| Reboot loop after an update | Panic with `panic=`, or a watchdog | `dmesg-ramoops-0` from pstore ([Lab 9](#lab-9-catching-a-crash-with-pstore)); U-Boot's boot counter |

## Related notes

- Loading and starting the kernel, boot counter, verified boot: [bootloader](../02-bootloader/bootloader_v1.2_2026-12-02.md).
- What `init` finds: init systems, BusyBox, `/dev` management, read-only roots, dm-verity: [root filesystem](../04-rootfs/).
- Driver model, platform drivers, character devices, interrupts, DMA: [device drivers](../../linux-kernel-device-driver-development/).
- The same kernel build wrapped by [Buildroot](../../linux-build-systems/buildroot/) and [Yocto](../../linux-build-systems/yocto/).
- Not covered: `PREEMPT_RT` (in mainline since 6.12) and latency measurement; power management (AM335x suspend needs the Cortex-M3 firmware, cpufreq, cpuidle); KGDB, JTAG and tracing in depth (perf, trace-cmd, eBPF); porting to a new SoC.

## References

- Kernel documentation ([docs.kernel.org](https://docs.kernel.org)): `admin-guide/kernel-parameters.txt`, `admin-guide/init.rst`, `admin-guide/README.rst`; `kbuild/kbuild.rst`, `kbuild/kconfig.rst`, `kbuild/makefiles.rst`, `kbuild/modules.rst`; `arch/arm/booting.rst`, `arch/arm64/booting.rst`; `filesystems/ramfs-rootfs-initramfs.rst`; `devicetree/usage-model.rst`, `devicetree/bindings/`; `admin-guide/bug-hunting.rst`, `admin-guide/tainted-kernels.rst`; `admin-guide/ramoops.rst`, `admin-guide/dynamic-debug-howto.rst`, `trace/ftrace.rst`, `admin-guide/sysrq.rst`; `admin-guide/module-signing.rst`; `process/submitting-patches.rst`, `process/cve.rst`
- Source files cited (7.1-rc1): `init/main.c`, `init/do_mounts.c`, `init/initramfs.c`, `usr/default_cpio_list`, `drivers/of/fdt.c`, `arch/arm/Kconfig`, `arch/arm/Kconfig.debug`, `arch/arm/boot/compressed/misc.c`, `arch/arm/configs/omap2plus_defconfig`, `arch/arm/mach-omap2/board-generic.c`, `arch/arm/boot/dts/ti/omap/` (`Makefile`, `am335x-boneblack.dts`, `am335x-bone-common.dtsi`, `am33xx.dtsi`, `am33xx-l4.dtsi`), `drivers/tty/serial/8250/8250_omap.c`, `drivers/tty/serial/8250/8250_early.c`, `drivers/mmc/host/sdhci-omap.c`, `drivers/net/ethernet/ti/cpsw_new.c`, `drivers/base/devtmpfs.c`, `kernel/printk/internal.h`, `kernel/module/main.c`, `kernel/module/version.c`, `include/linux/vermagic.h`, `scripts/setlocalversion`, `scripts/kconfig/merge_config.sh`, `scripts/Makefile.modinst`
- Releases: [kernel.org releases](https://www.kernel.org/category/releases.html), [CIP](https://www.cip-project.org)
- Hardware: [AM335x TRM (SPRUH73Q)](https://www.ti.com/lit/ug/spruh73q/spruh73q.pdf), [BeagleBone Black SRM](https://docs.beagleboard.org/boards/beaglebone/black/), [Raspberry Pi: the Linux kernel](https://www.raspberrypi.com/documentation/computers/linux_kernel.html)
- Books: Chris Simmonds, *Mastering Embedded Linux Programming* (kernel chapters); Corbet, Rubini, Kroah-Hartman, *Linux Device Drivers*, 3rd edition (old, but the clearest introduction to modules; free online)

---

Version 1.2 · 2026-12-02
