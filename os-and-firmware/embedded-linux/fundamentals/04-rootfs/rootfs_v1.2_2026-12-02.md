# Root Filesystems

What a root filesystem must contain, and how to build one by hand around BusyBox and the toolchain's C library: `/dev`, `init`, logins, configuration, images, installation, then the differences between a development root filesystem and a product's. Last note of the Embedded Linux fundamentals series: it starts where the [kernel note](../03-kernel/kernel_v1.2_2026-12-02.md) (section 10) runs `/sbin/init`. Building by hand is what [Buildroot](../../linux-build-systems/buildroot/) and [Yocto](../../linux-build-systems/yocto/) automate; knowing every file makes their output readable.

**Reference environment**

| | |
|---|---|
| Board | BeagleBone Black (AM3358, Cortex-A8, 512 MiB, 4 GB eMMC, microSD), mainline U-Boot from SD; serial console `ttyS0` on J1, 115200 8N1 |
| SD card | Partition 1 FAT (U-Boot, `zImage`, DTB, `extlinux/`), partition 2 ext4 root filesystem ([bootloader note](../02-bootloader/bootloader_v1.2_2026-12-02.md), Lab 6) |
| Kernel | Linux 7.1-rc1, `omap2plus_defconfig` and the `bbb.config` fragment ([kernel note](../03-kernel/kernel_v1.2_2026-12-02.md)); build directory `~/embedded-linux/kernel/build-bbb` |
| Toolchain | Arm GNU Toolchain 15.2.Rel1, `arm-none-linux-gnueabihf-`, glibc |
| Userspace | BusyBox 1.37.0 (current stable; 1.38.0, May 2026, is still marked unstable) |
| Host | x86_64 Ubuntu 22.04 |
| Workspace | `~/embedded-linux/rootfs/`; the tree being built is `~/embedded-linux/rootfs/target/` |
| Addresses | Board `192.168.0.50`, host `192.168.0.10`; card `/dev/sdX` (placeholders) |

**Why a different toolchain than the other notes.** Here the toolchain's glibc is copied onto the board and becomes the system's C library. The Arm GNU Toolchain carries a self-contained sysroot with libraries in the standard `/lib` layout and a prebuilt target `gdbserver`. Ubuntu's cross packages carry a glibc configured for Debian's multiarch layout (`/lib/arm-linux-gnueabihf`), which a hand-built tree would have to reproduce. Programs built with the Ubuntu 22.04 toolchain (glibc 2.35) still run on this system, whose glibc is newer ([toolchain note](../01-cross-compilation-toolchain/cross-compilation-toolchain_v1.2_2026-12-02.md), section 4).

## Contents

**Lesson**
1. [What the kernel needs and what init does](#1-what-the-kernel-needs-and-what-init-does)
2. [Directory layout](#2-directory-layout)
3. [BusyBox](#3-busybox)
4. [The dynamic loader and the C library](#4-the-dynamic-loader-and-the-c-library)
5. [/dev: devtmpfs, mdev and udev](#5-dev-devtmpfs-mdev-and-udev)
6. [init and init systems](#6-init-and-init-systems)
7. [Users, logins and file ownership](#7-users-logins-and-file-ownership)
8. [System configuration](#8-system-configuration)
9. [Filesystem images and storage](#9-filesystem-images-and-storage)
10. [Distributions and build systems](#10-distributions-and-build-systems)
11. [Adding software](#11-adding-software)
12. [Read-only root and persistent data](#12-read-only-root-and-persistent-data)
13. [Updates](#13-updates)
14. [Security](#14-security)
15. [Size](#15-size)
16. [arm64 and the Raspberry Pi 4](#16-arm64-and-the-raspberry-pi-4)

**Lab**
- [Lab 0: Toolchain, workspace and skeleton](#lab-0-toolchain-workspace-and-skeleton)
- [Lab 1: BusyBox](#lab-1-busybox)
- [Lab 2: Shared libraries](#lab-2-shared-libraries)
- [Lab 3: /etc](#lab-3-etc)
- [Lab 4: Kernel modules](#lab-4-kernel-modules)
- [Lab 5: Images](#lab-5-images)
- [Lab 6: SD card, whole-card image and eMMC](#lab-6-sd-card-whole-card-image-and-emmc)
- [Lab 7: NFS root](#lab-7-nfs-root)
- [Lab 8: A Debian root filesystem](#lab-8-a-debian-root-filesystem)
- [Lab 9: Adding software](#lab-9-adding-software)
- [Lab 10: Read-only root](#lab-10-read-only-root)
- [Lab 11: dm-verity](#lab-11-dm-verity)
- [Lab 12: Only the needed modules](#lab-12-only-the-needed-modules)
- [Lab 13: When init doesn't start](#lab-13-when-init-doesnt-start)

[Troubleshooting](#troubleshooting) · [Related notes](#related-notes) · [References](#references)

---

# Lesson

## 1. What the kernel needs and what init does

When the kernel's boot ends it has mounted a filesystem as `/`, mounted devtmpfs on its `/dev`, and started `init` as PID 1. From then on the kernel only answers system calls: everything else is decided by files in the root filesystem, stored on an SD partition, eMMC, NFS or in RAM.

**Minimum for a BeagleBone Black that boots to a shell:**

| Item | Why | Where |
|---|---|---|
| `/sbin/init` (`/init` in an initramfs) | Run as PID 1 | BusyBox ([Lab 1](#lab-1-busybox)) |
| Dynamic loader and C library | Needed by every dynamic program before `main()` | `/lib/ld-linux-armhf.so.3`, `libc.so.6`, `libm.so.6` ([Lab 2](#lab-2-shared-libraries)) |
| Shell and basic commands | Startup scripts are shell scripts | BusyBox |
| Empty `/dev` | devtmpfs mount point; without it `devtmpfs: error mounting -2` | [Section 5](#5-dev-devtmpfs-mdev-and-udev) |
| Empty `/proc`, `/sys`, `/tmp`, `/run` | Mount points | [Section 2](#2-directory-layout) |
| `/etc/inittab` and a startup script | What `init` does | [Section 6](#6-init-and-init-systems) |
| `/etc/passwd`, `/etc/group` | Names for UIDs and GIDs; logins | [Section 7](#7-users-logins-and-file-ownership) |
| `/lib/modules/<release>/` | Modules of this exact kernel | [Lab 4](#lab-4-kernel-modules) |

**PID 1 has three duties:**

- **Start everything else**: mount filesystems, start daemons, open logins.
- **Reap orphans**: a process whose parent exits is re-parented to PID 1 and stays a zombie until PID 1 calls `wait()`.
- **Never exit.** If it does: `Kernel panic - not syncing: Attempted to kill init! exitcode=0x...`. At shutdown, `init` stops processes, unmounts filesystems and asks the kernel to reboot or power off.

**Startup chain** of the system built here:

```
 kernel            mounts the root (or unpacks an initramfs), mounts devtmpfs on /dev,
   │               opens /dev/console, runs /sbin/init
   ▼
 /sbin/init        BusyBox init reads /etc/inittab
   │
   ├── sysinit ──> /etc/init.d/rcS: mount /proc, /sys, /tmp, /run, /dev/pts;
   │               device handling (mdev), hostname, network, services
   │
   └── respawn ──> getty on ttyS0 ──> login ──> /bin/sh
```

**Three ways to get a root filesystem:**

| | By hand (this note) | Distribution (Debian) | Build system (Buildroot, Yocto) |
|---|---|---|---|
| Effort to a first prompt | An afternoon | Minutes with a ready image | An hour of build time |
| Size | 2 to 5 MiB without modules | Hundreds of MiB | A few MiB up to whatever you add |
| Adding software | Cross-compile it yourself | `apt install` | A package or recipe |
| Reproducible | Only if scripted | Hard to pin exactly | By design |
| Good for | Understanding, rescue images, very small systems | Prototypes, lab boards | Products |

## 2. Directory layout

The layout follows the [Filesystem Hierarchy Standard](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/index.html): programs find each other and their files through these paths.

| Directory | Contents | On the minimal system |
|---|---|---|
| `/bin`, `/sbin` | Essential commands; `sbin` for administration | BusyBox links |
| `/usr/bin`, `/usr/sbin` | Other commands | BusyBox links, added software |
| `/lib` | Loader, C library, modules, firmware | `ld-linux-armhf.so.3`, `libc.so.6`, `libm.so.6`, `modules/`, `firmware/` |
| `/usr/lib` | Other libraries | Added software |
| `/etc` | Configuration, startup scripts | `inittab`, `init.d/`, `fstab`, `passwd`, `group`, `shadow`, `hostname`... |
| `/dev` | Device nodes | Empty: devtmpfs is mounted on it |
| `/proc`, `/sys` | Kernel information and settings | Empty mount points |
| `/tmp` | Temporary files | Empty, mode `1777`, tmpfs |
| `/run` | Runtime state: PID files, sockets, leases | Empty, tmpfs |
| `/var` | Variable data: logs, spool, state | `var/log`; `var/run` → `../run` |
| `/root` | Root's home | Empty, mode `0700` |
| `/home`, `/mnt`, `/media`, `/opt`, `/srv` | Users, mounts, add-on software | Optional |
| `/boot` | Kernel and DTB, when the bootloader reads them from the root | Optional |

**Paths the kernel itself depends on**; the rest is convention between programs:

| Path | Used by | Configurable |
|---|---|---|
| `/sbin/init`, `/etc/init`, `/bin/init`, `/bin/sh` | The kernel, to start PID 1 | `init=` |
| `/init` | The kernel, in an initramfs | `rdinit=` |
| `/dev` | devtmpfs mount point | No |
| `/dev/console` | stdin/stdout of the first process | Opened in the kernel's built-in initramfs before a disk root is mounted, so a disk root doesn't need it |
| `/sbin/modprobe` | `request_module()` | `/proc/sys/kernel/modprobe` |
| `/lib/firmware/` | The firmware loader | `firmware_class.path=` |
| `/lib/ld-linux-armhf.so.3` | Every dynamic armhf program: the path is inside the program | Only by relinking |
| `/lib/modules/<release>/` | `modprobe`, `depmod` | No, by convention |

**Merged `/usr`.** Debian (since 12) and other recent distributions make `/bin`, `/sbin` and `/lib` links to their `/usr` counterparts, and systemd expects it. A hand-built BusyBox system works either way: this note keeps the classic layout; choose merged `/usr` for systemd.

## 3. BusyBox

One executable with about 400 applets: a shell (`ash`), file and text tools (`ls`, `cp`, `grep`, `sed`, `vi`), system tools (`mount`, `init`, `getty`, `login`, `mdev`, `modprobe`) and network tools (`ip`, `udhcpc`, `ntpd`, `syslogd`). Each command is a link to `busybox`, which picks the applet from the name it was started under (`argv[0]`). Configured with the kernel's Kconfig menus. Applets have fewer options than GNU coreutils and util-linux: the price of a ~1 MiB binary. BusyBox is GPLv2: shipping it means offering its source and your configuration.

| Option | Menu | Here |
|---|---|---|
| `CONFIG_CROSS_COMPILER_PREFIX` | Settings | Empty: the prefix is given with `CROSS_COMPILE=` on the command line |
| `CONFIG_STATIC` | Settings, "Build static binary" | Off: dynamic, with the libraries of [Lab 2](#lab-2-shared-libraries) |
| `CONFIG_INSTALL_APPLET_SYMLINKS` | Settings, "Applets links" | Default: symbolic links |
| `CONFIG_FEATURE_SUID` | Settings | On (default). Matters only with non-root users ([section 7](#7-users-logins-and-file-ownership)) |
| `CONFIG_TC` | Networking Utilities | **Off**, see below |
| `CONFIG_INIT`, `GETTY`, `LOGIN`, `MDEV`, `SYSLOGD`, `KLOGD`, `UDHCPC`, `IFUP`, `NTPD` | Various | On in `defconfig`; used by this system |
| `CONFIG_TELNETD`, `HTTPD`, `FTPD`, `TFTPD` | Networking Utilities | On in `defconfig`, inactive unless started. Off for a product ([section 14](#14-security)) |

**`tc` breaks the build with recent kernel headers.** BusyBox 1.37.0's `tc` uses the CBQ traffic-control definitions that kernel UAPI headers dropped in Linux 6.8. A toolchain with 6.8+ headers, such as 15.2.Rel1, stops in `networking/tc.c` with `TCA_CBQ_...` undeclared. Disable `tc`; use the full `iproute2` for traffic control.

| | Static (`CONFIG_STATIC=y`) | Dynamic (default) |
|---|---|---|
| Libraries on the board | None | Loader, `libc.so.6`, `libm.so.6`, `libresolv.so.2` |
| `busybox` size | Larger | Smaller |
| Whole system | Smaller when BusyBox is the only program | Smaller once other programs share the C library |
| With glibc | Links, with warnings such as `Using 'getaddrinfo' in statically linked applications requires at runtime the shared libraries from the glibc version used for linking`: name and user lookups then depend on libraries that aren't there | Nothing special |
| Use | Initramfs, rescue systems; best with musl | A normal root filesystem |

**Replacing an applet with the full tool.** A package installed later at the same path replaces the link. Install BusyBox first, full tools after, and don't rerun BusyBox's `install`: it puts its links back.

## 4. The dynamic loader and the C library

**Starting a dynamic program.** The kernel reads the program's `PT_INTERP` header (`readelf -l`: "program interpreter"), loads that file, here `/lib/ld-linux-armhf.so.3`, and hands it control. The loader reads the `NEEDED` entries and searches each library in ([`ld.so(8)`](https://man7.org/linux/man-pages/man8/ld.so.8.html)):

1. `DT_RPATH` of the program, if it has no `DT_RUNPATH`
2. `LD_LIBRARY_PATH`
3. `DT_RUNPATH`
4. `/etc/ld.so.cache`
5. The default directories, `/lib` and `/usr/lib`

It maps the libraries, resolves symbols, then calls `main()`. A hand-built root filesystem needs no `ld.so.cache` as long as libraries are in `/lib` or `/usr/lib`; `ldconfig` only matters for directories listed in `/etc/ld.so.conf`.

- **The loader's path is inside every program.** If it's missing, `exec` fails with `ENOENT` (-2), and the shell says `not found` about a file that's visibly there: the most common first-boot failure of a hand-built system ([Lab 13](#lab-13-when-init-doesnt-start)).
- **Libraries must come from the toolchain that built the programs**, same glibc version or newer: a program linked against a newer glibc fails with ``version `GLIBC_2.xx' not found``.
- **There's no `ldd` for a cross target**: `ldd` runs the program. `readelf -d` gives the same information one level at a time ([Lab 2](#lab-2-shared-libraries) follows it recursively).

**glibc on a small system:**

- Since glibc 2.34, `libpthread`, `libdl`, `libutil`, `libanl` and the `files` and `dns` NSS modules are inside `libc.so.6`: no `libnss_*` files are needed for `/etc/passwd`, `/etc/group` and `/etc/hosts` lookups. A short `/etc/nsswitch.conf` states the lookup order explicitly ([Lab 3](#lab-3-etc)).
- glibc 2.39 removed `libcrypt`, and Arm toolchain releases since 14.2.Rel1 don't ship it. BusyBox doesn't need it (it has its own `crypt()`); other programs that check passwords do: build `libxcrypt` for them.
- Locales (`/usr/lib/locale`) and `gconv` converters aren't needed by BusyBox; programs run in the `C` locale.
- Time zones: one zoneinfo file as `/etc/localtime`, or `TZ` ([section 8](#8-system-configuration)).

**Which C library** (chosen with the toolchain; a program built for one doesn't run on another):

| | glibc | musl | uClibc-ng |
|---|---|---|---|
| Size on the board | About 2 MiB | Under 1 MiB, loader and libc in one file | About 1 MiB, configurable |
| Static linking | Discouraged (name lookups, locales) | Clean | Works |
| Desktop software compatibility | Complete | Very good; some glibc extensions missing | Lower |
| Required by | systemd, most vendor binaries | Alpine, small static tools | Systems without an MMU |
| Toolchains | Arm GNU Toolchain, distributions, Bootlin, Buildroot, Yocto | Bootlin, Buildroot, Yocto, musl-cross-make | Bootlin, Buildroot |

## 5. /dev: devtmpfs, mdev and udev

A device node is a character or block special file whose major and minor numbers point to a driver (`/dev/ttyS0`, `/dev/mmcblk0p2`, `/dev/null`). Something must create the nodes with the right owners and permissions, including for devices that appear later.

| Method | Nodes created by | Owners, modes, links | Loads modules for new devices | Use |
|---|---|---|---|---|
| Static nodes | You, `mknod` at build time | Fixed | No | Kernels without devtmpfs; an initramfs's `/dev/console` |
| devtmpfs alone | The kernel, as drivers register | Kernel defaults: mostly `root`, `0600` | No | Simplest working system |
| devtmpfs + `mdev` | Kernel; BusyBox `mdev` applies rules | `/etc/mdev.conf` | Yes, with a rule | BusyBox systems |
| devtmpfs + `udev` | Kernel; `systemd-udevd` or `eudev` applies rules | `/etc/udev/rules.d/`, `/lib/udev/rules.d/` | Yes | Distributions, systemd |

**devtmpfs**: the kernel creates a node for every device with a major/minor number. `CONFIG_DEVTMPFS=y` creates it; `CONFIG_DEVTMPFS_MOUNT=y` mounts it on `/dev` after mounting a disk or NFS root (both in `omap2plus_defconfig`).

- **The root filesystem needs an empty `/dev`.** Nodes created with `mknod` in the image are hidden once devtmpfs is mounted over them. `/dev/console` isn't needed: the kernel opened it in its built-in initramfs before mounting the root.
- **`CONFIG_DEVTMPFS_MOUNT` doesn't apply to an initramfs.** When the kernel runs `/init`, it never reaches the code that mounts devtmpfs: the initramfs mounts it itself.

**mdev modes:**

- `mdev -s` (scan) walks `/sys` once and applies the rules to existing devices (coldplug).
- `mdev -d` runs as a daemon receiving uevents over netlink (hotplug). The older `echo /sbin/mdev > /proc/sys/kernel/hotplug` starts one `mdev` per event and needs `CONFIG_UEVENT_HELPER`; the daemon is the better choice.

Start the daemon first, then scan, so that no event falls between the two.

**`/etc/mdev.conf`**: the first rule whose regular expression matches the device name applies. Without the file, every node is `root:root 0660` ([Lab 3](#lab-3-etc) has a complete file). A `$MODALIAS=.*` rule runs `modprobe` for events of devices without a driver.

**Modules for devices present at boot.** An event happens once: devices found before `mdev -d` started already had theirs, and `mdev -s` only creates nodes. The workaround reads every `modalias` file in `/sys` and loads what matches (`modules.alias`); aliases with no module fail quietly:

```sh
find /sys/devices -name modalias | while read f; do modprobe -q "$(cat "$f")"; done 2>/dev/null
```

With every needed driver built in, this line does nothing.

**Firmware.** Drivers such as Wi-Fi chips, some USB devices and the AM335x power-management coprocessor (`am335x-pm-firmware.elf`, for suspend) load a file at probe time. The kernel reads `/lib/firmware/` itself, no helper involved. A driver probing **before** the root is mounted can't find it: build the firmware in (`CONFIG_EXTRA_FIRMWARE`), or build the driver as a module.

**`/dev/pts` and `/dev/shm`** aren't created by devtmpfs. `/dev/pts` (`devpts`) holds pseudo-terminals for SSH sessions, `script` and multiplexers: without it, SSH logins get no terminal. `/dev/shm` (tmpfs) holds POSIX shared memory (`shm_open()`). The startup script creates both directories, then `fstab` mounts them.

## 6. init and init systems

**BusyBox `init`** reads `/etc/inittab`. Without it, its built-in defaults are:

```
::sysinit:/etc/init.d/rcS
::askfirst:-/bin/sh                 (on the console, then on tty2, tty3 and tty4)
::ctrlaltdel:/sbin/reboot
::shutdown:/sbin/swapoff -a
::shutdown:/bin/umount -a -r
::restart:/sbin/init
```

Enough to boot to a shell, so a BusyBox system with no `/etc` still reaches a prompt: `Please press Enter to activate this console.`, then a shell without job control (`can't access tty; job control turned off`), because `/dev/console` isn't a real terminal.

**Format** `<id>:<runlevels>:<action>:<process>`:

- `id`: the terminal, without `/dev/` (`ttyS0`); empty means `/dev/console`.
- `runlevels`: ignored by BusyBox `init`; used by SysV `init`.
- `process`: a command line; a leading `-` makes a login shell, which reads `/etc/profile`.

| Action | When | Waits | Typical use |
|---|---|---|---|
| `sysinit` | First | Yes | `/etc/init.d/rcS` |
| `wait` | After `sysinit` | Yes | One-time setup that must finish first |
| `once` | After `sysinit` | No | Start something once |
| `respawn` | After the above; restarted when it exits | No | `getty`; a foreground daemon |
| `askfirst` | Like `respawn`, after `Please press Enter to activate this console.` | No | Development shell |
| `ctrlaltdel` | `init` receives `SIGINT` | | `reboot` |
| `shutdown` | `halt`, `reboot`, `poweroff` | Yes | Stop services, unmount |
| `restart` | `init` receives `SIGQUIT` | | Re-execute `init` |

**Supervision.** BusyBox `init` restarts only `inittab` entries: a daemon started from a script stays dead after a crash. For a product's application, the simplest supervision is a `respawn` line running it **in the foreground**: `::respawn:/usr/bin/myapp`.

**Init systems compared:**

| | BusyBox init | SysV init | systemd | OpenRC | runit, s6 |
|---|---|---|---|---|---|
| Configuration | `inittab` + shell scripts | `inittab` with runlevels, `/etc/rcN.d/` links | Unit files | Scripts with dependency headers | A directory per service with a `run` script |
| Order | Script name order | Name order per runlevel | Dependencies, parallel | Dependencies | Parallel; explicit waits |
| Restarts crashed services | `inittab` lines only | `inittab` lines only | Yes (`Restart=`) | With its supervisor | Yes, by design |
| Logs | `syslogd` | `syslogd` | journald | `syslogd` | Per-service loggers |
| Hardware watchdog | Separate `watchdog` daemon | Separate daemon | Built in (`RuntimeWatchdogSec=`) | Separate daemon | Separate daemon |
| Also brings | Nothing | Nothing | udev, networkd, time sync, logins, timers, cgroups per service | Nothing | Nothing |
| Size and needs | Inside BusyBox | Small | Several MiB, glibc, many kernel options | Small | Very small |
| Found in | Buildroot default, rescue images | Older distributions, Yocto's former default | Debian; option in Yocto and Buildroot | Alpine, Gentoo | Void Linux (runit), some products (s6) |

- **Few services, small storage, fast boot**: BusyBox init, application on a `respawn` line.
- **Many services with dependencies, network management, hardware watchdog, per-service limits, a team used to desktop Linux**: systemd. It costs storage and some boot time, and saves writing what it already does.
- **Supervision without systemd**: runit, s6, or BusyBox's own `runsv` and `runsvdir` applets.

A systemd unit for the same application, `/etc/systemd/system/myapp.service`:

```ini
[Unit]
Description=My application
After=network-online.target
Wants=network-online.target

[Service]
ExecStart=/usr/bin/myapp
Restart=on-failure
RestartSec=2
User=myapp
WatchdogSec=10

[Install]
WantedBy=multi-user.target
```

`WatchdogSec=` restarts the service if it stops calling `sd_notify("WATCHDOG=1")` for 10 s; it works only if the application does that. On a serial console, systemd starts `serial-getty@ttyS0.service` on the `console=` device by itself. Its kernel requirements (cgroups, `CONFIG_FHANDLE`, `CONFIG_DEVTMPFS`...) are listed in systemd's `README`.

## 7. Users, logins and file ownership

User and group names exist only in `/etc/passwd`, `/etc/group` and `/etc/shadow`; the kernel knows only numbers.

- `x` in `/etc/passwd`: the password hash is in `/etc/shadow`, readable only by root (`0600`, or `0640` with group `shadow`).
- **An empty hash field means no password**: `login` accepts the user without asking. Convenient on a development board; never ship it.
- Field 3 of `/etc/shadow` is the day of the last change since 1 January 1970; any value works here.
- **`/etc/shells`** lists valid shells; Dropbear and others refuse logins for users whose shell isn't listed.
- A SHA-512 hash (`$6$`) comes from `openssl passwd -6` on the host. BusyBox `login` verifies it with `CONFIG_USE_BB_CRYPT_SHA` (on in `defconfig`). `passwd` on the board does the same but can't write a read-only root.

**A login:** `init` starts `getty` on `ttyS0`; `getty` opens the line, sets its speed, prints `/etc/issue` and `<hostname> login:`, reads a name, runs `login`; `login` checks the hash, switches UID/GID and directory, and runs the shell from `/etc/passwd`, which as a login shell reads `/etc/profile`.

**setuid BusyBox.** `su`, `passwd` and `ping` need root privileges when run by other users. With one binary, that means `chmod 4755 bin/busybox`; BusyBox drops privileges for every applet that doesn't need them (`CONFIG_FEATURE_SUID`). A system where everything runs as root doesn't need it. In a product with non-root users, set it deliberately: it's the system's only setuid file.

**Host and board disagree on ownership.** Everything in the staging tree belongs to your host user, typically UID 1000. Copied as is, the board sees `/bin/busybox`, `/etc/shadow` and the rest owned by a user that doesn't exist there, and things break without pointing at the cause: a setuid bit that does nothing, an SSH server refusing a key file not owned by root, `/etc/shadow` readable by "someone". Files on the board must belong to root, except those of service users.

| Method | How | Notes |
|---|---|---|
| `sudo chown` on the copy | Copy to the card or NFS export, then `chown -R 0:0` | Simplest. Set setuid bits **after** `chown`, which clears them |
| `fakeroot` | Ownership changes and image creation in one `fakeroot` session | No root on the host; the tree on disk keeps your UID, only the image has the right owners |
| Image tool options | `mksquashfs -all-root`, `cpio -R 0:0`, `CONFIG_INITRAMFS_ROOT_UID` | Everything owned by root, no exceptions |
| A permission table | Buildroot's `makedevs` format: one line per path with owner, mode, type | What build systems use |

`fakeroot` intercepts `chown` and `stat` for the programs it runs and keeps the fake owners in memory, so `mkfs.ext4 -d` writes root-owned files into the image. The state is lost when the session ends; `fakeroot -s <file>` and `fakeroot -i <file>` save and reload it.

| Path | Mode |
|---|---|
| `/tmp` | `1777` |
| `/root` | `0700` |
| `/etc/shadow` | `0600` |
| `/etc/passwd`, `/etc/group` | `0644` |
| `/etc/init.d/*` | `0755` |
| `/bin/busybox` | `0755`, or `4755` for setuid applets |

## 8. System configuration

- **Mounts.** `rcS` runs `mount -a` on `/etc/fstab`. The root isn't listed: the kernel mounted it, read-write because of `rw` on the command line. tmpfs lives in RAM, starts empty at each boot, and without `size=` may grow to half of RAM. `CONFIG_PROC_FS`, `CONFIG_SYSFS`, `CONFIG_TMPFS`, `CONFIG_UNIX98_PTYS` are in `omap2plus_defconfig`.
- **`/etc/mtab`** links to `/proc/self/mounts`, so `mount` and `df` show the truth.
- **Network with BusyBox `ifup`.** `/etc/network/interfaces` in Debian format. `ifup` keeps state in `/var/run/ifstate`: `/var/run` must exist and be writable (here a link to the `/run` tmpfs), or `ifup` fails with `can't open '/var/run/ifstate'`.
- **`inet dhcp` runs `udhcpc`, which only negotiates the lease.** Configuring the address, route and `/etc/resolv.conf` is the job of `/usr/share/udhcpc/default.script`, which BusyBox doesn't install. Without it, `udhcpc` reports a lease and the interface stays unconfigured. Copy `examples/udhcp/simple.script` from the BusyBox source there.
- **On an NFS root, leave `eth0` alone**: the kernel configured it to mount the root; `ifdown`, a DHCP client restarting it or a network manager taking it over cuts the root off and freezes the system.
- **Time.** The AM335x has an RTC but the BeagleBone Black has no battery for it: after a power cut the clock restarts from an arbitrary date, usually in 2000. That breaks TLS certificate checks, triggers `make` clock-skew warnings on NFS, and confuses logs. Set it from the network (`ntpd -q -n -p pool.ntp.org`: set once and exit), then `hwclock -w` keeps it across reboots, not power cuts. `TZ=UTC0` is a POSIX time-zone string needing no files; named zones (`Europe/Paris`) need that zoneinfo file as `/etc/localtime`.
- **Logs.** BusyBox `syslogd` collects messages on `/dev/log`; `klogd` forwards kernel messages to it.

  | Command | Logs go to | Read with |
  |---|---|---|
  | `syslogd` | `/var/log/messages` | `cat`, `tail -f` |
  | `syslogd -C64` | 64 KiB ring buffer in shared memory, nothing written to flash (needs `CONFIG_SYSVIPC`) | `logread`, `logread -f` |
  | `syslogd -R 192.168.0.10` | A remote syslog server | The server |

- **Modules at boot** that no device event loads: BusyBox doesn't read `/etc/modules` itself; a script does. Options go in `/etc/modprobe.d/*.conf`, which BusyBox `modprobe` reads like kmod.

All files are in [Lab 3](#lab-3-etc).

## 9. Filesystem images and storage

**Block device or raw flash.** SD cards and eMMC have a controller hiding the flash behind a block device, with wear leveling and bad-block handling: they take the same filesystems as a disk. Raw NAND or NOR without a controller is an MTD device and needs flash filesystems. The BeagleBone Black has eMMC and SD: ext4 or squashfs. UBIFS is for boards with raw NAND.

| Format | Writable | Storage | Kernel option | Tool | Use |
|---|---|---|---|---|---|
| ext4 | Yes (or mounted `ro`) | Block | `CONFIG_EXT4_FS` | `mkfs.ext4 -d` | Default |
| squashfs | No, compressed | Block | `CONFIG_SQUASHFS` + `_XZ` or `_ZSTD` | `mksquashfs` | Read-only root, dm-verity |
| EROFS | No, compressed | Block | `CONFIG_EROFS_FS` | `mkfs.erofs` | Newer read-only option, used by Android |
| F2FS | Yes | Block | `CONFIG_F2FS_FS` | `mkfs.f2fs` | Writable, designed for flash |
| UBIFS on UBI | Yes | Raw NAND | `CONFIG_MTD_UBI`, `CONFIG_UBIFS_FS` | `mkfs.ubifs`, `ubinize` | Raw NAND boards |
| JFFS2 | Yes | Small NOR | `CONFIG_JFFS2_FS` | `mkfs.jffs2` | Older and small-flash systems |
| cpio (initramfs) | In RAM | Loaded with the kernel | `CONFIG_BLK_DEV_INITRD` | `cpio`, `gen_init_cpio` | Rescue, systems running from RAM |
| tar | | | | `tar` | Transport: NFS, update tools, `mmdebstrap` |

The kernel needs the filesystem driver **built in** to mount it as root. `omap2plus_defconfig` has ext4; check the others: `grep -E 'SQUASHFS|EROFS|F2FS|UBIFS' ~/embedded-linux/kernel/build-bbb/.config`.

- **ext4 features.** A recent `mkfs.ext4` enables `metadata_csum` and `orphan_file`. An old board-side `e2fsck` refuses such a filesystem, and U-Boot reads it but refuses to write it (`ext4write`, environment on ext4). When that matters: `mkfs.ext4 -O ^metadata_csum ...`.
- **squashfs** is read-only: `/tmp`, `/run` and other writable paths must be tmpfs or another partition ([section 12](#12-read-only-root-and-persistent-data)).
- **UBIFS** parameters come from the NAND geometry (page size, erase block size). Wrong geometry is the usual failure, and the kernel's UBI messages name the mismatch.
- **initramfs**: the same tree works with three changes: a `/init` (the kernel then ignores `root=`), `rcS` mounts devtmpfs itself, and the whole archive stays in RAM, so leave modules out or keep only the needed ones. `-H newc` is the only cpio format the kernel reads. An archive passed by U-Boot needs no `/dev/console`: the kernel unpacks its built-in default list (which has it) first. A **built-in** initramfs from a directory replaces that default list, so `/dev/console` must then be added. Every change of a built-in initramfs means rebuilding the kernel: suited to recovery images, not daily development.

## 10. Distributions and build systems

**Debian** gives `apt` and every Debian package for a few hundred MiB. Debian's `armhf` port runs on the Cortex-A8; BeagleBoard.org publishes ready images. To build one with your own kernel, `mmdebstrap` runs the target's package scripts through QEMU user-mode emulation ([Lab 8](#lab-8-a-debian-root-filesystem)). `chroot` into an armhf tree works on x86 because `binfmt_misc` hands Arm binaries to QEMU, which is also a quick way to try a program without the board.

**Buildroot** builds toolchain, BusyBox, packages, root filesystem and images in one `make`, starting from `beaglebone_defconfig`. **Yocto** builds a distribution from recipes; its reference BSP layer has a `beaglebone-yocto` machine. What they generate maps to what this note builds:

| Piece | By hand | Buildroot | Yocto |
|---|---|---|---|
| BusyBox configuration | [Lab 1](#lab-1-busybox) | `BR2_PACKAGE_BUSYBOX_CONFIG` | `busybox` recipe: `defconfig` and `.cfg` fragments in a `.bbappend` |
| C library | [Section 4](#4-the-dynamic-loader-and-the-c-library) | Toolchain menu: glibc, musl, uClibc-ng | `TCLIBC` |
| `/dev` management | [Section 5](#5-dev-devtmpfs-mdev-and-udev) | `BR2_ROOTFS_DEVICE_CREATION_*` | `VIRTUAL-RUNTIME_dev_manager` |
| Init system | [Section 6](#6-init-and-init-systems) | `BR2_INIT_BUSYBOX`, `_SYSV`, `_OPENRC`, `_SYSTEMD` | `INIT_MANAGER` |
| Console login | [Lab 3](#lab-3-etc) | `BR2_TARGET_GENERIC_GETTY_PORT="ttyS0"` | `SERIAL_CONSOLES = "115200;ttyS0"` |
| Root password | [Section 7](#7-users-logins-and-file-ownership) | `BR2_TARGET_GENERIC_ROOT_PASSWD` | `extrausers` class, `EXTRA_USERS_PARAMS` |
| Hostname | [Lab 3](#lab-3-etc) | `BR2_TARGET_GENERIC_HOSTNAME` | `hostname:pn-base-files` |
| Your own files | [Lab 3](#lab-3-etc) | `BR2_ROOTFS_OVERLAY`, `BR2_ROOTFS_POST_BUILD_SCRIPT` | A recipe, or `ROOTFS_POSTPROCESS_COMMAND` |
| Image format | [Lab 5](#lab-5-images) | `BR2_TARGET_ROOTFS_EXT2_4`, `BR2_TARGET_ROOTFS_SQUASHFS` | `IMAGE_FSTYPES` |
| Whole-card image | [Lab 6](#lab-6-sd-card-whole-card-image-and-emmc) | `genimage` from `BR2_ROOTFS_POST_IMAGE_SCRIPT` | `wic` with a `.wks` file |

**Build by hand** to learn, for a rescue or factory-test initramfs with a few tools, and to debug what a build system produced. For a product, a build system's reproducibility, license reports and CVE tracking are worth its learning curve.

## 11. Adding software

**`--prefix` is where files will be on the board; `DESTDIR` is where they go now.** `--prefix=<tree>/usr` seems to work but records the host path wherever a program stores its own location (configuration paths, plugin directories). CMake: `-DCMAKE_INSTALL_PREFIX=/usr` and `DESTDIR=` at install; Meson: `--prefix=/usr` and `meson install --destdir` ([toolchain note](../01-cross-compilation-toolchain/cross-compilation-toolchain_v1.2_2026-12-02.md), section 7 and Labs 3–5).

**Libraries need two trees:**

| | Staging tree | Root filesystem tree |
|---|---|---|
| Contains | Headers, `.so` links, `.a`, `.pc`, unstripped libraries | Runtime libraries (`libfoo.so.1`), stripped |
| Used by | Compiler and linker on the host; GDB | The board |
| Filled by | `make DESTDIR=<staging> install` for each library | Copying runtime files from the staging tree |

- `PKG_CONFIG_LIBDIR` replaces pkg-config's search path, so the host's `.pc` files are never found; `PKG_CONFIG_SYSROOT_DIR` prefixes the paths with the staging tree.
- **Delete libtool's `.la` files** in the staging tree: their absolute paths (`/usr/lib`) send later links to the host's libraries.
- Keep the `libfoo.so.1 -> libfoo.so.1.2.3` link the loader looks up (`cp -a`).
- Drop what the board doesn't need: `usr/include`, `usr/share/man`, `usr/share/doc`, `usr/share/info`, `*.a`, `usr/lib/pkgconfig`.

Buildroot and Yocto have recipes for thousands of packages with these steps solved; their recipes show which configure options work for a cross build, even when building by hand.

## 12. Read-only root and persistent data

A read-write root is written constantly by logs, temporary files and state. Products usually mount it **read-only**:

- **Power cuts.** ext4's journal protects the structure, not the contents of files being written: a board unplugged at the wrong time can come back with a truncated configuration file.
- **Flash wear.** SD and eMMC wear with writes.
- **A known state.** Every board runs exactly the tested image: the base for image updates and integrity checking.

| Path | Written by | On a read-only root |
|---|---|---|
| `/tmp`, `/run`, `/var/run` | Everything | tmpfs (already) |
| `/var/log` | `syslogd` | `syslogd -C` ring buffer, tmpfs, or `/data/log` to keep logs |
| `/var/lib`, `/var/cache`, `/var/spool` | Package state | Link to `/data`, or tmpfs when it may be lost |
| `/etc/resolv.conf` | The `udhcpc` script | Link to `/run/resolv.conf`; the script writes there |
| `/etc/dropbear/` host keys | `dropbear -R` | Keys in `/data`; `-r` names the key file |
| `/etc/shadow` | `passwd` | Fixed in the image, or an overlay on `/etc` |
| `/etc/machine-id` | systemd at first boot | systemd handles a read-only root itself |
| Application settings | The application | `/data` |

- **A data partition** mounted on `/data`, with `ro` instead of `rw` on the command line. `mount -o remount,rw /` makes the root writable until the next boot, for maintenance. BusyBox has no `e2fsck`: for the `fstab` pass field to mean anything, add e2fsprogs and check `/data` in `rcS` before `mount -a`.
- **Write files safely**: write a temporary file, `fsync` it, then `rename` it over the old one. `rename` is atomic: after a power cut the file is either old or new.
- **An overlay on `/etc`** (overlayfs, `CONFIG_OVERLAY_FS`) shows a writable upper directory on top of the read-only one; upper and work directories must be on the same filesystem. A change made on one board survives image updates: wanted for a network setting, unwanted for a file the new image changed. Decide which files may change, and reset the upper directory when the image changes.
- **An overlay on the whole root**, set up by an initramfs before `init`. With a tmpfs upper layer, every boot starts from the image: popular for kiosks and appliances.

Commands in [Lab 10](#lab-10-read-only-root).

## 13. Updates

| Strategy | How | For | Against |
|---|---|---|---|
| Packages (`apt`, `opkg`) | Replace packages one by one | Small downloads | Boards drift apart; a power cut mid-update can break the system |
| Image, A/B (symmetric) | Two root slots: write the inactive one, switch, fall back if it doesn't boot | Atomic, automatic rollback | Twice the space |
| Image, recovery (asymmetric) | A small recovery system writes the main one | Less space | No service and no fallback during the update |
| File-based (OSTree) | Versioned file tree deployed with hard links | Small downloads, several versions kept | Complexity, layout constraints |
| Application containers | Fixed base system, applications as container images | Independent application updates | Container runtime, storage, and still a base system to update |

**A/B on this board.** Partition 1 FAT (`MLO`, `u-boot.img`, U-Boot environment), partitions 2 and 3 root filesystems A and B, partition 4 `/data`. Each root slot carries its own kernel and DTB in `/boot`, so kernel and modules always come from the same build. U-Boot chooses the slot and counts failed boots ([bootloader note](../02-bootloader/bootloader_v1.2_2026-12-02.md), section 9):

1. The update tool writes the new image to the inactive slot and checks it.
2. It tells the bootloader to try that slot (`fw_setenv`), with limited attempts.
3. The board reboots into it. If the system is healthy, a service confirms the slot and resets the counter.
4. Otherwise (panic, failing `init`, watchdog), the counter runs out and the bootloader returns to the old slot.

"Healthy" is product-defined: application started, network up, server answered. Confirming too early defeats the rollback.

| Tool | Model | Notes |
|---|---|---|
| SWUpdate | Images or files, described by `sw-description` | Very flexible; signed and encrypted updates; Buildroot and Yocto support |
| RAUC | Signed X.509 bundles, slots in `system.conf` | U-Boot and systemd integration; delta downloads with adaptive updates |
| Mender | Client and server, A/B | Open-source client and server, hosted service |
| OSTree | File-based, content-addressed | Fedora's immutable editions, some embedded distributions |

Writing a slot safely, verifying signatures, talking to the bootloader and surviving power cuts at every step is what these tools do: don't rewrite them in scripts. **Updates are signed** and verified before anything is written; an unsigned update lets anyone on the network replace the system.

## 14. Security

| Area | Development | Product |
|---|---|---|
| Root password | Empty | Locked (`*` or `!` in `/etc/shadow`) or a strong hash; never one shared hash for every board if it's used |
| Serial console | `respawn` shell, no login | A login, or no `getty`; console only in a signed debug image |
| SSH | Anything | Keys only, no root password login |
| SSH host keys | Anything | **Generated on each board at first boot**, never in the image: otherwise every board shares a key, and one leaked image impersonates them all |
| Per-device secrets | | Never in the image: provisioned per board, ideally in a secure element or the SoC's key storage |
| Services | Whatever BusyBox `defconfig` has | Only what the product uses: no `telnetd`, `httpd`, `ftpd`, `tftpd` in the configuration |
| Users | Everything as root | The application as its own user, with only the capabilities it needs (`CAP_NET_BIND_SERVICE`...), or systemd `User=` and `AmbientCapabilities=` |
| Mount options | Defaults | `nosuid,nodev` on `/tmp`, `/run`, `/data`; `noexec` where nothing should run |
| Root filesystem | Read-write | Read-only, checked by dm-verity |
| Debug tools | `gdbserver`, `strace` | Removed |

**dm-verity** checks each block of a read-only root as it's read, against a hash tree whose top hash (root hash) is trusted; a modified block returns an I/O error instead of modified data. It is only as trustworthy as the command line carrying the root hash: that must itself be verified, in a signed FIT image checked by a verified bootloader ([bootloader note](../02-bootloader/bootloader_v1.2_2026-12-02.md), section 9, and its limits on this SoC). Setup in [Lab 11](#lab-11-dm-verity).

**Licenses.** A root filesystem is other people's software under their licenses. BusyBox, the kernel and many tools are GPLv2: shipping them means providing source, configurations and modifications. glibc is LGPL: dynamic linking is fine, static linking brings obligations. Keep the list of components and licenses; Buildroot (`make legal-info`) and Yocto (license manifests, SPDX) produce it.

**Vulnerabilities.** Every component gets CVEs; BusyBox regularly in `ash`, `httpd` and other applets. Keep exact versions of what's in the image, follow their advisories, and plan the update path before the first vulnerability. Buildroot (`make pkg-stats`) and Yocto (`cve-check`) list known CVEs for what they build.

## 15. Size

| Item | Typical size | Reduce by |
|---|---|---|
| Kernel modules, all of `omap2plus_defconfig` (~860) | By far the largest part | Only the modules this board loads ([Lab 12](#lab-12-only-the-needed-modules)), or a board-specific kernel configuration ([kernel note](../03-kernel/kernel_v1.2_2026-12-02.md), section 13) |
| glibc: loader, `libc.so.6`, `libm.so.6`, `libresolv.so.2`, stripped | About 2 MiB | Only the libraries used; musl for under 1 MiB |
| BusyBox, `defconfig`, dynamic, stripped | About 1 MiB | Disable unused applets: a few hundred KiB for a small set |
| `/etc` | Tens of KiB | |
| Your programs and libraries | Varies | `-Os`, `strip`, `-ffunction-sections -fdata-sections -Wl,--gc-sections`, LTO |
| Headers, static libraries, man pages, docs | Often several MiB after adding packages | Don't copy them |
| Debug symbols | Several times the code | `strip --strip-unneeded`; keep unstripped copies on the host |

**Compression** is a filesystem property: squashfs and EROFS compress, ext4 doesn't. A squashfs root is often a third to half the ext4 size of the same tree, at some CPU cost when reading. On the board, `free` and `df` give real numbers, including tmpfs contents, which live in RAM. On the host: `du -sh target/*`, `du -a target | sort -n | tail -20`.

## 16. arm64 and the Raspberry Pi 4

| | BeagleBone Black | Raspberry Pi 4, 64-bit |
|---|---|---|
| Toolchain | `arm-none-linux-gnueabihf-` | `aarch64-none-linux-gnu-` |
| Loader | `/lib/ld-linux-armhf.so.3` | `/lib/ld-linux-aarch64.so.1` |
| Library directory | `/lib` | glibc's default for aarch64 is `/lib64` and `/usr/lib64`: copy libraries where the sysroot has them, or make `/lib64` a link to `lib`, as Buildroot does |
| Serial console | `ttyS0` | `ttyS0` (mini UART on GPIO 14/15, with `enable_uart=1`) by default; `ttyAMA0` (PL011) when Bluetooth is moved off it (`dtoverlay=disable-bt` or `miniuart-bt`). Use the real name in `inittab`: `serial0` is a udev link existing only on Raspberry Pi OS |
| Boot partition | `MLO`, `u-boot.img`, kernel, DTB | Firmware (`start4.elf`, `fixup4.dat`), `config.txt`, `cmdline.txt`, `kernel8.img`, DTBs, `overlays/` |
| Kernel command line | U-Boot (`extlinux.conf`) | `cmdline.txt`, one line, unless U-Boot is used |
| Root device | `mmcblk0p2` | Depends on kernel and device tree: use `root=PARTUUID=...` |
| Firmware in the root filesystem | None for a basic system | Wi-Fi and Bluetooth: `/lib/firmware/brcm/` (`brcmfmac43455-sdio.*`) |
| Debian architecture | `armhf` | `arm64` |

BusyBox, `/dev`, `init`, configuration, images and updates are the same with `CROSS_COMPILE=aarch64-none-linux-gnu-`. 32-bit armhf programs run on a 64-bit kernel with `CONFIG_COMPAT` if the 32-bit loader and libraries are also present: possible, rarely worth it on a new system.

---

# Lab

## Lab 0: Toolchain, workspace and skeleton

Install the [Arm GNU Toolchain](https://developer.arm.com/downloads/-/arm-gnu-toolchain-downloads) 15.2.Rel1 for x86_64 hosts, target `arm-none-linux-gnueabihf`:

```bash
mkdir -p ~/embedded-linux/toolchains
cd ~/embedded-linux/toolchains
tar xf ~/Downloads/arm-gnu-toolchain-15.2.rel1-x86_64-arm-none-linux-gnueabihf.tar.xz
export PATH=$HOME/embedded-linux/toolchains/arm-gnu-toolchain-15.2.rel1-x86_64-arm-none-linux-gnueabihf/bin:$PATH
arm-none-linux-gnueabihf-gcc -print-sysroot
```

The `PATH` line is needed in each new shell. `-print-sysroot` shows the target's C library and headers: the `arm-none-linux-gnueabihf/libc` directory of the installation. The board's libraries are copied from there.

Host tools used in the labs:

```bash
sudo apt install fakeroot e2fsprogs squashfs-tools cpio mtd-utils genimage \
    nfs-kernel-server cryptsetup-bin qemu-user-static binfmt-support
```

The tree:

```bash
mkdir -p ~/embedded-linux/rootfs/target ~/embedded-linux/rootfs/images
cd ~/embedded-linux/rootfs/target
mkdir -p bin sbin usr/bin usr/sbin lib usr/lib \
         etc/init.d etc/network dev proc sys tmp run var/log root home mnt
ln -s ../run var/run
chmod 1777 tmp
chmod 0700 root
```

The tree belongs to your host user; ownership on the board is handled at copy or image time ([section 7](#7-users-logins-and-file-ownership)).

## Lab 1: BusyBox

```bash
cd ~/embedded-linux/rootfs
wget https://busybox.net/downloads/busybox-1.37.0.tar.bz2
wget https://busybox.net/downloads/busybox-1.37.0.tar.bz2.sha256
sha256sum -c busybox-1.37.0.tar.bz2.sha256
tar xf busybox-1.37.0.tar.bz2
cd busybox-1.37.0
mkdir -p ../busybox-build
make O=../busybox-build defconfig          # nearly every applet
make O=../busybox-build menuconfig         # adjust (section 3)
```

Disable `tc` ([section 3](#3-busybox)):

```bash
sed -i 's/^CONFIG_TC=y/# CONFIG_TC is not set/' ../busybox-build/.config
make O=../busybox-build oldconfig
```

Build and install into the tree:

```bash
make O=../busybox-build CROSS_COMPILE=arm-none-linux-gnueabihf- -j$(nproc)
make O=../busybox-build CROSS_COMPILE=arm-none-linux-gnueabihf- CONFIG_PREFIX=$HOME/embedded-linux/rootfs/target install
```

`install` copies `busybox` to `target/bin/` and creates one link per applet in `bin`, `sbin`, `usr/bin`, `usr/sbin` (list in `busybox-build/busybox.links`), plus `linuxrc` at the top, used only by the old initrd mechanism (delete it). Without `CONFIG_PREFIX`, BusyBox installs into `busybox-build/_install`.

Check the result on the host (the binary can't run there):

```bash
cd ~/embedded-linux/rootfs/target
file bin/busybox
arm-none-linux-gnueabihf-readelf -d bin/busybox | grep NEEDED
arm-none-linux-gnueabihf-readelf -l bin/busybox | grep interpreter
ls -l sbin/init
```

`file` reports `ELF 32-bit LSB ..., ARM, EABI5 version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux-armhf.so.3`: a 32-bit hard-float binary. `NEEDED` lists `libm.so.6`, `libresolv.so.2` and `libc.so.6` (BusyBox's link script drops libraries the configuration doesn't use), and `sbin/init` is a link to `../bin/busybox`. Those libraries and the loader are what Lab 2 copies.

## Lab 2: Shared libraries

`~/embedded-linux/rootfs/needed-libs.sh` follows `NEEDED` entries recursively in the toolchain's sysroot:

```sh
#!/bin/sh
# needed-libs.sh FILE...: shared libraries the files need, recursively,
# looked up in the toolchain sysroot. Prints "name path" per library.
READELF=arm-none-linux-gnueabihf-readelf
SYSROOT=$(arm-none-linux-gnueabihf-gcc -print-sysroot)
todo="$*"; seen=""
while [ -n "$todo" ]; do
    set -- $todo; f=$1; shift; todo="$*"
    for lib in $($READELF -d "$f" 2>/dev/null |
                 sed -n 's/.*Shared library: \[\(.*\)\]/\1/p'); do
        case " $seen " in *" $lib "*) continue ;; esac
        seen="$seen $lib"
        path=$(find "$SYSROOT/lib" "$SYSROOT/usr/lib" -maxdepth 1 -name "$lib" 2>/dev/null | head -n 1)
        echo "$lib ${path:-NOT-FOUND}"
        [ -n "$path" ] && todo="$todo $path"
    done
done
```

```bash
cd ~/embedded-linux/rootfs
chmod +x needed-libs.sh
./needed-libs.sh target/bin/busybox
find target -type f -exec file {} + | grep ELF      # every ELF file to check
```

The script doesn't print the loader: add the one `readelf -l ... | grep interpreter` names. Copy the libraries:

```bash
cd $(arm-none-linux-gnueabihf-gcc -print-sysroot)/lib
cp -L ld-linux-armhf.so.3 libc.so.6 libm.so.6 libresolv.so.2 ~/embedded-linux/rootfs/target/lib/
arm-none-linux-gnueabihf-strip --strip-unneeded ~/embedded-linux/rootfs/target/lib/*.so*
```

- **`cp -L`** follows links, so a link in the sysroot becomes a real file under the name programs ask for: the **soname** (`libc.so.6`). The unnumbered development link (`libc.so`) is only for linking.
- **Use the cross `strip`**: the host's may not understand Arm objects. Keep the unstripped sysroot for GDB.
- For a development system, copying all of the sysroot's `lib/*.so*` avoids chasing libraries, for a few more MiB. For a product, copy only what the script lists.

## Lab 3: /etc

Run from `~/embedded-linux/rootfs/target`. Make scripts executable with `chmod 755 etc/init.d/rc* etc/init.d/S*`. Two rules prevent most startup-script failures: **Unix line endings** (a CRLF script asks for interpreter `/bin/sh\r`, which doesn't exist) and **`#!/bin/sh`**, not `#!/bin/bash` unless bash is installed.

**`etc/inittab`**:

```
# /etc/inittab - BusyBox init
::sysinit:/etc/init.d/rcS

# login prompt on the serial console (J1, 115200 8N1)
ttyS0::respawn:/sbin/getty -L ttyS0 115200 vt100

::ctrlaltdel:/sbin/reboot
::shutdown:/etc/init.d/rcK
::shutdown:/bin/umount -a -r
::restart:/sbin/init
```

- `ttyS0`: UART0 with the 8250 driver. `ttyO0` was the old `omap-serial` driver's name, unused by mainline configurations. A `getty` on a nonexistent terminal respawns and fails in a loop.
- `getty -L`: local line, no modem control signals.
- **Development shortcut**: `ttyS0::respawn:-/bin/sh` gives a root shell on the serial console, with job control since `ttyS0` is a real terminal. Keep it out of products.

**`etc/init.d/rcS`**:

```sh
#!/bin/sh
# /etc/init.d/rcS - run once at boot by init

# filesystems from /etc/fstab: /proc, /sys, /dev/pts, /dev/shm, /tmp, /run
mkdir -p /dev/pts /dev/shm
mount -a
mkdir -p /run/lock

hostname -F /etc/hostname

# devices: hotplug daemon first, then existing devices, then their modules
mdev -d
mdev -s
find /sys/devices -name modalias | while read f; do modprobe -q "$(cat "$f")"; done 2>/dev/null

# keep kernel messages off the console once userspace runs (still in dmesg)
dmesg -n 1

# services, in name order: S01syslog, S05modules, S10network, ...
for s in /etc/init.d/S[0-9][0-9]*; do
    [ -x "$s" ] && "$s" start
done
```

**`etc/init.d/rcK`**, services stopped in reverse order:

```sh
#!/bin/sh
# /etc/init.d/rcK - run at shutdown by init
for s in $(ls -r /etc/init.d/S[0-9][0-9]* 2>/dev/null); do
    [ -x "$s" ] && "$s" stop
done
```

Service scripts follow the `S<two digits><name>` convention, as in Buildroot.

**`etc/init.d/S01syslog`**:

```sh
#!/bin/sh
# /etc/init.d/S01syslog - system and kernel logs
case "$1" in
    start) syslogd -C64; klogd ;;
    stop)  killall klogd syslogd ;;
    *)     echo "usage: $0 start|stop"; exit 1 ;;
esac
```

**`etc/init.d/S05modules`**:

```sh
#!/bin/sh
# /etc/init.d/S05modules - load the modules listed in /etc/modules
[ "$1" = start ] || exit 0
sed 's/#.*//' /etc/modules 2>/dev/null | while read mod args; do
    [ -n "$mod" ] && modprobe "$mod" $args
done
```

**`etc/init.d/S10network`**:

```sh
#!/bin/sh
# /etc/init.d/S10network
case "$1" in
    start) ifup -a ;;
    stop)  ifdown -a ;;
esac
```

**`etc/network/interfaces`**:

```
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.168.0.50
    netmask 255.255.255.0
    gateway 192.168.0.1

# or, with a DHCP server:
# iface eth0 inet dhcp
```

For DHCP, install the `udhcpc` script ([section 8](#8-system-configuration)):

```bash
mkdir -p usr/share/udhcpc
cp ../busybox-1.37.0/examples/udhcp/simple.script usr/share/udhcpc/default.script
chmod 755 usr/share/udhcpc/default.script
```

For a static setup, `etc/resolv.conf` holds `nameserver 192.168.0.1`.

**`etc/mdev.conf`**:

```
# <device regex>  <uid>:<gid> <mode>  [>link or =newname]  [@cmd on creation, $cmd on removal, *cmd both]
null              0:0   666
zero              0:0   666
full              0:0   666
random            0:0   666
urandom           0:0   666
tty               0:5   666
ttyS[0-9]*        0:20  660
mmcblk[0-9].*     0:6   660
rtc0              0:0   644   >rtc
$MODALIAS=.*      0:0   660   @modprobe "$MODALIAS"
```

Group numbers match `etc/group` (`tty` 5, `disk` 6, `dialout` 20). `>rtc` creates a `/dev/rtc` link to `rtc0`.

**Users** — `etc/passwd`, `etc/group`, `etc/shadow`, `etc/shells`:

```
# /etc/passwd   name:password:UID:GID:comment:home:shell
root:x:0:0:root:/root:/bin/sh
daemon:x:1:1:daemon:/usr/sbin:/bin/false
nobody:x:65534:65534:nobody:/nonexistent:/bin/false
```

```
# /etc/group    name:password:GID:members
root:x:0:
daemon:x:1:
tty:x:5:
disk:x:6:
dialout:x:20:
nogroup:x:65534:
```

```
# /etc/shadow   name:hash:last change:min:max:warn:inactive:expire:
root::20400:0:99999:7:::
```

```
/bin/sh
/bin/ash
```

The empty root hash is for development only ([section 14](#14-security)). To set a password, paste the output of `openssl passwd -6` (run on the host) into the second field.

**`etc/fstab`**:

```
# <file system>  <mount point>  <type>   <options>                     <dump> <pass>
proc             /proc          proc     defaults                       0      0
sysfs            /sys           sysfs    defaults                       0      0
devpts           /dev/pts       devpts   gid=5,mode=620,ptmxmode=666    0      0
tmpfs            /dev/shm       tmpfs    mode=1777,nosuid,nodev         0      0
tmpfs            /tmp           tmpfs    mode=1777,nosuid,nodev         0      0
tmpfs            /run           tmpfs    mode=0755,nosuid,nodev         0      0
```

`gid=5` is the `tty` group, so terminals belong to it.

**`etc/nsswitch.conf`**:

```
passwd: files
group:  files
shadow: files
hosts:  files dns
```

**`etc/profile`**:

```sh
# /etc/profile
export PATH=/usr/sbin:/usr/bin:/sbin:/bin
export PS1='\u@\h:\w\$ '
export TZ=UTC0
umask 022
```

**Name, hosts, mtab:**

```bash
echo bbb > etc/hostname
printf '127.0.0.1\tlocalhost\n127.0.1.1\tbbb\n' > etc/hosts
ln -s /proc/self/mounts etc/mtab
touch etc/modules
chmod 755 etc/init.d/rc* etc/init.d/S*
```

**Summary of `/etc`:**

| File | Role |
|---|---|
| `inittab`, `init.d/rcS`, `rcK`, `S01syslog`, `S05modules`, `S10network` | Startup and shutdown |
| `fstab`, `mtab` | Mounts |
| `mdev.conf` | Device nodes |
| `passwd`, `group`, `shadow`, `shells` | Users |
| `hostname`, `hosts`, `profile`, `network/interfaces`, `resolv.conf` | Identity, shell, network |
| `nsswitch.conf` | Lookup order |
| `modules`, `modprobe.d/` | Modules at boot and their options |

The system, at boot and at `reboot`:

```
[    ...] Run /sbin/init as init process

bbb login: root
Password:
~ #
```

```
The system is going down NOW!
Sent SIGTERM to all processes
Sent SIGKILL to all processes
Requesting system reboot
[    ...] reboot: Restarting system
```

## Lab 4: Kernel modules

From the kernel build of the [kernel note](../03-kernel/kernel_v1.2_2026-12-02.md):

```bash
cd ~/embedded-linux/kernel/linux
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- O=../build-bbb \
    INSTALL_MOD_PATH=$HOME/embedded-linux/rootfs/target INSTALL_MOD_STRIP=1 modules_install
ls ~/embedded-linux/rootfs/target/lib/modules/
```

`ls` shows one directory named after the kernel's release string (`make -s O=../build-bbb kernelrelease` prints the same name; with the kernel note's fragment it starts with `7.1.0-rc1-bbb`). It must equal `uname -r` on the board; a kernel with a new release string needs its modules installed again. Remove the `build` link, which points into the host:

```bash
rm ~/embedded-linux/rootfs/target/lib/modules/*/build
```

## Lab 5: Images

**ext4**, filled from the directory without mounting (`mkfs.ext4 -d`, e2fsprogs 1.43 and later), inside one `fakeroot` session so files belong to root:

```bash
cd ~/embedded-linux/rootfs
fakeroot sh -c "
    chown -R 0:0 target
    chmod 4755 target/bin/busybox
    chmod 0600 target/etc/shadow
    mkfs.ext4 -q -L rootfs -d target images/rootfs.ext4 256M
"
```

Given a size, `mkfs.ext4` creates the file. Write it to partition 2 and grow it to the partition:

```bash
sudo dd if=images/rootfs.ext4 of=/dev/sdX2 bs=4M conv=fsync status=progress
sudo e2fsck -f /dev/sdX2
sudo resize2fs /dev/sdX2
```

**squashfs** (`-all-root`: no `fakeroot` needed; use `fakeroot` without it to keep some files owned by other users):

```bash
mksquashfs target images/rootfs.squashfs -comp xz -all-root -noappend
```

Written to partition 2, it boots with `root=/dev/mmcblk0p2 rootfstype=squashfs ro rootwait`.

**initramfs loaded by U-Boot.** Add `/init` and make `rcS` mount devtmpfs when the kernel hasn't (the same script keeps working on a disk root):

```bash
ln -s sbin/init target/init
sed -i '/^mkdir -p \/dev\/pts/i mountpoint -q /dev || mount -t devtmpfs devtmpfs /dev' target/etc/init.d/rcS
cd target
find . | cpio -o -H newc -R 0:0 | gzip -9 > ../images/initramfs.cpio.gz
```

`-R 0:0` makes every file root's. The kernel unpacks gzip itself (`CONFIG_RD_GZIP`). Pass it with the `initrd` line of `extlinux.conf`, or by hand: `bootz ${kernel_addr_r} ${ramdisk_addr_r}:${filesize} ${fdt_addr_r}`.

**initramfs built into the kernel**, one file to boot. In the kernel fragment:

```
CONFIG_INITRAMFS_SOURCE="/home/me/embedded-linux/rootfs/target /home/me/embedded-linux/rootfs/initramfs-extra.txt"
CONFIG_INITRAMFS_ROOT_UID=1000
CONFIG_INITRAMFS_ROOT_GID=1000
```

Files owned by UID/GID 1000 (your user) are stored as root. The directory source replaces the default list, so `initramfs-extra.txt`, in `usr/gen_init_cpio` format, adds the console node:

```
dir /dev 0755 0 0
nod /dev/console 0600 0 0 c 5 1
```

**UBIFS** (raw NAND, not on this board). For 2 KiB pages and 128 KiB erase blocks without subpages:

```bash
mkfs.ubifs -r target -m 2048 -e 126976 -c 2048 -o images/rootfs.ubifs
```

`images/ubinize.cfg`:

```
[rootfs]
mode=ubi
image=rootfs.ubifs
vol_id=0
vol_type=dynamic
vol_name=rootfs
vol_flags=autoresize
```

```bash
cd images
ubinize -o rootfs.ubi -m 2048 -p 128KiB -s 2048 ubinize.cfg
```

`-e` is the logical erase block: 128 KiB minus two pages of UBI headers. `-c` is the maximum number of logical erase blocks the filesystem may grow to. Mounted with `ubi.mtd=<partition> root=ubi0:rootfs rootfstype=ubifs`.

## Lab 6: SD card, whole-card image and eMMC

**Copy the tree to partition 2**, simpler than an image while developing:

```bash
cd ~/embedded-linux/rootfs
sudo mkdir -p /mnt/rootfs
sudo mount /dev/sdX2 /mnt/rootfs
sudo cp -a target/. /mnt/rootfs/
sudo chown -R 0:0 /mnt/rootfs
sudo chmod 0600 /mnt/rootfs/etc/shadow
sudo chmod 4755 /mnt/rootfs/bin/busybox        # only for setuid applets
sudo umount /mnt/rootfs
```

The `extlinux.conf` of the [kernel note](../03-kernel/kernel_v1.2_2026-12-02.md) (Lab 3) boots it: `append console=ttyS0,115200n8 root=/dev/mmcblk0p2 rw rootfstype=ext4 rootwait`.

**Partition UUID instead of numbering.** `mmcblk0` is the SD card and `mmcblk1` the eMMC because of the `mmc0` alias; `PARTUUID` doesn't depend on it. On an MBR disk it's the disk identifier plus the partition number:

```console
$ sudo blkid -s PARTUUID -o value /dev/sdX2
1a2b3c4d-02
```

Then `root=PARTUUID=1a2b3c4d-02`.

**A whole-card image** for several boards or the eMMC, with `genimage` (Pengutronix, used by Buildroot). `~/embedded-linux/rootfs/genimage.cfg`, matching the series layout:

```
image boot.vfat {
    vfat {
        files = { "MLO", "u-boot.img", "zImage", "am335x-boneblack.dtb" }
        file extlinux/extlinux.conf { image = "extlinux.conf" }
    }
    size = 256M
}

image sdcard.img {
    hdimage { }

    partition boot {
        partition-type = 0xC
        bootable = "true"
        offset = 1M
        image = "boot.vfat"
    }

    partition rootfs {
        partition-type = 0x83
        image = "rootfs.ext4"
    }
}
```

Put `MLO`, `u-boot.img`, `zImage`, the DTB, `extlinux.conf` and `rootfs.ext4` in `images/`, then:

```bash
cd ~/embedded-linux/rootfs
mkdir -p /tmp/genimage
genimage --config genimage.cfg --inputpath images --outputpath images \
         --rootpath target --tmppath /tmp/genimage
sudo dd if=images/sdcard.img of=/dev/sdX bs=4M conv=fsync status=progress
```

**On the eMMC.** Boot from the SD card, put `sdcard.img` on the board, and on the board:

```console
# cat /sys/block/mmcblk1/device/type
MMC
# dd if=/root/sdcard.img of=/dev/mmcblk1 bs=4M conv=fsync
```

`MMC` confirms `mmcblk1` is the eMMC (an SD card reports `SD`). Without S2 held at power-on, the ROM then boots from the eMMC. The image's `root=` must name `mmcblk1p2`, or better a `PARTUUID`, which is right on either device.

## Lab 7: NFS root

The root filesystem is a directory on the host: changes there are visible on the board without copying. On the host:

```bash
sudo mkdir -p /srv/nfs/bbb
sudo rsync -a --chown=0:0 ~/embedded-linux/rootfs/target/ /srv/nfs/bbb/
echo '/srv/nfs/bbb 192.168.0.50(rw,sync,no_subtree_check,no_root_squash)' | sudo tee -a /etc/exports
sudo exportfs -ra
```

- `no_root_squash` lets the board's root act as root on the export; otherwise root becomes `nobody` and the system can't write its own files.
- `rsync --chown=0:0` (rsync 3.1+) copies with root ownership: rerun it after each change. `--delete` makes an exact copy but also deletes what the board wrote (logs, keys).

Kernel command line, with `CONFIG_ROOT_NFS`, `CONFIG_IP_PNP` and the Ethernet driver built in ([bootloader note](../02-bootloader/bootloader_v1.2_2026-12-02.md), Lab 8):

```
root=/dev/nfs nfsroot=192.168.0.10:/srv/nfs/bbb,vers=3,tcp ip=192.168.0.50:192.168.0.10::255.255.255.0::eth0:off rw
```

On the root filesystem side:

- **Leave `eth0` alone**: `iface eth0 inet manual` in `/etc/network/interfaces`, or leave it out ([section 8](#8-system-configuration)).
- **No `fsck`**, and no `/` line in `/etc/fstab`.
- **Clock**: files written by the board carry its clock, years behind without NTP; host tools then warn about clock skew.

## Lab 8: A Debian root filesystem

```bash
sudo apt install mmdebstrap qemu-user-static binfmt-support arch-test
cd ~/embedded-linux/rootfs
sudo mmdebstrap --architectures=armhf --variant=minbase \
    --include=systemd-sysv,udev,kmod,iproute2,openssh-server \
    trixie debian-target http://deb.debian.org/debian
sudo chroot debian-target passwd root
echo bbb | sudo tee debian-target/etc/hostname
```

Install the kernel modules into it ([Lab 4](#lab-4-kernel-modules), with `INSTALL_MOD_PATH` pointing at `debian-target` and `sudo make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- ...`) and copy it to the card like the BusyBox tree. The kernel stays the one from the kernel note; Debian's kernel packages aren't installed. systemd starts a serial login on the `console=` device by itself.

## Lab 9: Adding software

**Your own program:**

```bash
arm-none-linux-gnueabihf-gcc -O2 -Wall -o myapp myapp.c
install -D -m 0755 myapp ~/embedded-linux/rootfs/target/usr/bin/myapp
arm-none-linux-gnueabihf-strip ~/embedded-linux/rootfs/target/usr/bin/myapp
```

**An Autotools package:**

```bash
./configure --build=x86_64-linux-gnu --host=arm-none-linux-gnueabihf --prefix=/usr --sysconfdir=/etc
make -j$(nproc)
make DESTDIR=$HOME/embedded-linux/rootfs/target install
```

**A library and a program using it**: the library goes to the staging tree first (`make DESTDIR=$HOME/embedded-linux/rootfs/staging install`), then:

```bash
export PKG_CONFIG_SYSROOT_DIR=$HOME/embedded-linux/rootfs/staging
export PKG_CONFIG_LIBDIR=$HOME/embedded-linux/rootfs/staging/usr/lib/pkgconfig:$HOME/embedded-linux/rootfs/staging/usr/share/pkgconfig
./configure --build=x86_64-linux-gnu --host=arm-none-linux-gnueabihf --prefix=/usr \
    CPPFLAGS=-I$HOME/embedded-linux/rootfs/staging/usr/include \
    LDFLAGS=-L$HOME/embedded-linux/rootfs/staging/usr/lib
make -j$(nproc)
make DESTDIR=$HOME/embedded-linux/rootfs/target install
cp -a ~/embedded-linux/rootfs/staging/usr/lib/libfoo.so.* ~/embedded-linux/rootfs/target/usr/lib/
arm-none-linux-gnueabihf-strip --strip-unneeded ~/embedded-linux/rootfs/target/usr/lib/libfoo.so.*.*
```

Then delete `.la` files in the staging tree, run `needed-libs.sh` on the new programs, and drop headers, docs and static libraries from the target tree ([section 11](#11-adding-software)).

**An SSH server: Dropbear**, a small alternative to OpenSSH, as one binary with links:

```bash
cd ~/embedded-linux/rootfs/src/dropbear-<version>
./configure --build=x86_64-linux-gnu --host=arm-none-linux-gnueabihf --prefix=/usr --disable-zlib
make PROGRAMS="dropbear dbclient dropbearkey scp" MULTI=1 -j$(nproc)
make PROGRAMS="dropbear dbclient dropbearkey scp" MULTI=1 DESTDIR=$HOME/embedded-linux/rootfs/target install
mkdir -p ~/embedded-linux/rootfs/target/etc/dropbear
```

Run it from `inittab`, in the foreground (`-F`), creating host keys on first use (`-R`):

```
::respawn:/usr/sbin/dropbear -F -R
```

It needs `/dev/pts` mounted, the user's shell in `/etc/shells`, and for password logins a `crypt()`. The toolchain's glibc has no `libcrypt` ([section 4](#4-the-dynamic-loader-and-the-c-library)); depending on the version, `configure` then disables password logins or the build fails. Build `libxcrypt` into the staging tree first, or use key logins only, which is better anyway: the public key in `/root/.ssh/authorized_keys`, mode `0600`, in a `0700` directory owned by root. Dropbear refuses password logins for accounts with an empty password, so the development `root` can only log in with a key.

## Lab 10: Read-only root

**Data partition** (partition 3, ext4). In `/etc/fstab`:

```
/dev/mmcblk0p3   /data   ext4   defaults,noatime   0   2
```

and `ro` instead of `rw` in the `append` line of `extlinux.conf`.

**Overlay on `/etc`**, early in `rcS`, after `/data` is mounted:

```sh
mkdir -p /data/etc.upper /data/etc.work
mount -t overlay overlay -o lowerdir=/etc,upperdir=/data/etc.upper,workdir=/data/etc.work /etc
```

**Overlay on the whole root**, as the `/init` of a small initramfs, run before the real `init`:

```sh
#!/bin/sh
# /init: read-only root + writable overlay, then the real init
mount -t proc proc /proc
mount -t sysfs sysfs /sys
mount -t devtmpfs devtmpfs /dev
while [ ! -b /dev/mmcblk0p2 ]; do sleep 1; done          # what rootwait does
mkdir -p /ro /rw /newroot
mount -o ro /dev/mmcblk0p2 /ro
mount /dev/mmcblk0p3 /rw              # or: mount -t tmpfs tmpfs /rw, to discard changes at reboot
mkdir -p /rw/upper /rw/work
mount -t overlay overlay -o lowerdir=/ro,upperdir=/rw/upper,workdir=/rw/work /newroot
mkdir -p /newroot/ro /newroot/rw
mount --move /ro /newroot/ro
mount --move /rw /newroot/rw
mount --move /dev /newroot/dev
umount /proc /sys
exec switch_root /newroot /sbin/init
```

`switch_root` deletes the initramfs's files to free RAM, makes `/newroot` the root and executes `init` there as PID 1. It must run as PID 1 (`exec`) on a mount point.

## Lab 11: dm-verity

Example layout: partition 2 holds a squashfs root, partition 3 its hash tree. On the host:

```console
$ cd ~/embedded-linux/rootfs/images
$ veritysetup format rootfs.squashfs rootfs.hashtree
...
Root hash:      <64 hexadecimal digits>
```

Write `rootfs.squashfs` to partition 2 and `rootfs.hashtree` to partition 3. Without an initramfs, the kernel creates the mapping from its command line (`CONFIG_DM_INIT`, `CONFIG_DM_VERITY` built in; `Documentation/admin-guide/device-mapper/dm-init.rst`):

```
dm-mod.waitfor=/dev/mmcblk0p2,/dev/mmcblk0p3 dm-mod.create="vroot,,,ro,0 <sectors> verity 1 /dev/mmcblk0p2 /dev/mmcblk0p3 4096 4096 <blocks> 1 sha256 <root hash> <salt>" root=/dev/dm-0 rootfstype=squashfs ro
```

- `<sectors>`: image size in 512-byte sectors; `<blocks>`: in 4096-byte blocks.
- The `1` before `sha256` is the hash start block: it skips the superblock `veritysetup` writes at the start of the hash device.
- Root hash and salt come from the `format` output.
- **`dm-mod.waitfor`** is required here: MMC devices are probed asynchronously, and without it dm-init may run before `mmcblk0p2` exists. `rootwait` doesn't help, because the mapping is created before the root is mounted.

## Lab 12: Only the needed modules

Keep a full `modules_install` on the host, in `~/embedded-linux/rootfs/staging-modules` ([Lab 4](#lab-4-kernel-modules) with that `INSTALL_MOD_PATH`). On a booted development board with all its hardware in use, save `lsmod > lsmod.txt` and copy it to `~/embedded-linux/rootfs/`. On the host, kmod's `modprobe` resolves dependencies against the staging copy (`-d` expects `lib/modules/<release>/` under it):

```bash
cd ~/embedded-linux/rootfs
KREL=$(ls staging-modules/lib/modules)
for m in $(awk 'NR > 1 {print $1}' lsmod.txt); do
    modprobe -d staging-modules -S $KREL --show-depends $m
done | awk '/^insmod/ {print $2}' | sort -u > modules.list
```

`KREL` holds the release string, read from the only directory under `lib/modules`, so it can't drift from the build. `awk 'NR > 1'` skips the header line of `lsmod` and keeps the module names. Copy the files in `modules.list`, plus `modules.order` and `modules.builtin*`, into `target/lib/modules/$KREL/`, then rebuild the indexes:

```bash
depmod -b target $KREL
```

Devices plugged in later (USB) need their modules too: add them to the list.

## Lab 13: When init doesn't start

**Find the stage.** If the console stops before `Run /sbin/init as init process`, it's the kernel's problem ([kernel note](../03-kernel/kernel_v1.2_2026-12-02.md), section 12 and Troubleshooting); after it, the root filesystem's.

| Kernel message (`init/main.c`) | Meaning |
|---|---|
| `Starting init: /sbin/init exists but couldn't execute it (error -8)` | `ENOEXEC`: not a program for this CPU (x86, aarch64, corrupt file) |
| `... (error -2)` | `ENOENT`: the file exists, so its **loader** (`/lib/ld-linux-armhf.so.3`) or a script's interpreter doesn't |
| `... (error -13)` | `EACCES`: not executable, or a `noexec` filesystem |
| `Kernel panic - not syncing: No working init found.` | None of `/sbin/init`, `/etc/init`, `/bin/init`, `/bin/sh` could run |
| `Kernel panic - not syncing: Requested init /sbin/xyz failed (error -2).` | The `init=` program or its loader is missing |
| `Kernel panic - not syncing: Attempted to kill init! exitcode=0x00000100` | `init` exited: `0x00000100` is exit status 1. `0x0000000b` is signal 11 (`SIGSEGV`), a crash, often libraries from another toolchain |

**Check binaries on the host** before copying:

```bash
cd ~/embedded-linux/rootfs/target
file bin/busybox
arm-none-linux-gnueabihf-readelf -h bin/busybox | grep -E 'Class|Machine|Flags'
arm-none-linux-gnueabihf-readelf -l bin/busybox | grep interpreter
ls -l lib/ld-linux-armhf.so.3        # present, not a dangling link
find . -xtype l                      # dangling links
find . -type l -lname "$HOME/*"      # absolute links into the host
```

Usual causes: missing loader; libraries from another toolchain; a soft-float (`armel`, loader `/lib/ld-linux.so.3`) binary on this hard-float system; an aarch64 binary on the 32-bit Cortex-A8; **an absolute link into the host** (`bin/sh -> /home/me/embedded-linux/rootfs/target/bin/busybox`), which `find -xtype l` misses because the path exists on the host.

**A shell without startup scripts**: `init=/bin/sh` on the kernel command line. The shell runs as PID 1 with only `/` and `/dev` mounted; run the startup by hand with tracing:

```bash
mount -t proc proc /proc
mount -t sysfs sysfs /sys
sh -x /etc/init.d/rcS
```

The last line `sh -x` prints is the one that hangs or fails. Don't `exit` this shell: it's PID 1 and the kernel panics. To fix files, `mount -o remount,rw /`, then `sync` and reset. For an initramfs, use `rdinit=/bin/sh`.

**Tools:**

- **Logs**: `dmesg`, `logread` or `/var/log/messages`; `dmesg -n 8` puts kernel messages back on the console.
- **`strace`** (cross-built, or from a Buildroot build): every system call, e.g. which file fails to open, which `exec` returns `ENOENT`.
- **`gdbserver`**: the Arm GNU Toolchain ships one for the target (`find $(arm-none-linux-gnueabihf-gcc -print-sysroot) -name gdbserver`). Debug from the host with unstripped binaries and `set sysroot` to the toolchain sysroot ([toolchain note](../01-cross-compilation-toolchain/cross-compilation-toolchain_v1.2_2026-12-02.md), Lab 7).
- **Boot time**: BusyBox `bootchartd` (`init=/sbin/bootchartd`) records which processes ran when.
- **Without a board**: `sudo chroot ~/embedded-linux/rootfs/target /bin/sh` runs the tree's programs through QEMU user-mode emulation (`qemu-user-static`, `binfmt-support`). No kernel involved, but it catches missing loaders and libraries.

---

## Troubleshooting

Read the console from `Run /sbin/init as init process` on; before that line, see the [kernel note](../03-kernel/kernel_v1.2_2026-12-02.md).

**Building**

| Symptom | Likely cause | Action |
|---|---|---|
| BusyBox fails in `networking/tc.c` (`TCA_CBQ_...` undeclared) | Kernel headers 6.8+ | Disable `CONFIG_TC` ([Lab 1](#lab-1-busybox)) |
| BusyBox installs into `_install` | No `CONFIG_PREFIX` | [Lab 1](#lab-1-busybox) |
| `mkfs.ext4: invalid option -- 'd'` | e2fsprogs older than 1.43 | Update, or copy the tree to a mounted partition ([Lab 6](#lab-6-sd-card-whole-card-image-and-emmc)) |
| Files on the board owned by UID 1000 | Tree copied without changing owners | `chown` on the copy, or `fakeroot` ([section 7](#7-users-logins-and-file-ownership)) |
| A target program links against host libraries | `--prefix=<tree>/usr`, `.la` files, or host `.pc` files found | `--prefix=/usr` with `DESTDIR`; delete `.la`; `PKG_CONFIG_LIBDIR` ([section 11](#11-adding-software)) |

**First boot**

| Symptom | Likely cause | Action |
|---|---|---|
| `devtmpfs: error mounting -2` | No `/dev` directory | `mkdir target/dev` |
| `/sbin/init exists but couldn't execute it (error -2)` | Missing loader, or a link into the host | `readelf -l`, `find -lname` ([Lab 13](#lab-13-when-init-doesnt-start)) |
| `... (error -8)` | Wrong architecture | `file` |
| `Attempted to kill init! exitcode=0x0000000b` | `init` crashed: libraries from another toolchain | Copy the sysroot libraries again ([Lab 2](#lab-2-shared-libraries)) |
| `can't run '/etc/init.d/rcS': No such file or directory`, file present | CRLF line endings, or `#!` names a missing shell | `file rcS` says "with CRLF line terminators" |
| `can't run '/etc/init.d/rcS': Permission denied` | Not executable | `chmod 755` |
| `Please press Enter to activate this console.` and no login | No `/etc/inittab`: BusyBox defaults | Write `inittab` ([Lab 3](#lab-3-etc)) |
| Boot hangs in `rcS` | A command waiting: `ifup` with DHCP and no server, `ntpd` without network | `init=/bin/sh`, then `sh -x /etc/init.d/rcS` |
| `mount: mounting devpts on /dev/pts failed: No such file or directory` | `/dev/pts` not created before `mount -a` | `mkdir -p /dev/pts /dev/shm` in `rcS` |

**Login and shell**

| Symptom | Likely cause | Action |
|---|---|---|
| Kernel messages, then nothing on the serial port | `getty` on `ttyO0` or another wrong name | `ttyS0` in `inittab` |
| `getty` messages repeating, `init` reporting a process respawning too fast | Terminal in `inittab` doesn't exist | `ls /dev/ttyS*` from `init=/bin/sh` |
| `Login incorrect` with the right password | Unsupported hash, bad `/etc/shadow` format or mode, shell not in `/etc/shells` | `$6$` needs `CONFIG_USE_BB_CRYPT_SHA` ([section 7](#7-users-logins-and-file-ownership)) |
| `can't access tty; job control turned off` | Shell on `/dev/console` (`askfirst`, or no `inittab`) | `ttyS0::` in `inittab` |
| Kernel messages mixed into the shell | Console log level | `dmesg -n 1` in `rcS` |
| `su: must be suid to work properly` | `busybox` not setuid | `chmod 4755` after `chown` |

**Devices and modules**

| Symptom | Likely cause | Action |
|---|---|---|
| Node with wrong owner or mode | No rule, or `mdev` not started | `/etc/mdev.conf`; `mdev -s` in `rcS` ([section 5](#5-dev-devtmpfs-mdev-and-udev)) |
| Module not loaded for a device present at boot | Its event came before `mdev -d` started | The `modalias` loop in `rcS` |
| `modprobe: can't change directory to '7.1.0-...': No such file or directory` | Modules not installed for this release | `ls /lib/modules/`; `uname -r` ([Lab 4](#lab-4-kernel-modules)) |
| Firmware `failed to load` with error -2 | File missing, or driver probed before the root was mounted | `/lib/firmware/`; built-in firmware or a module |
| SSH connects, then fails with a pseudo-terminal error | `/dev/pts` not mounted | `fstab` |

**Network**

| Symptom | Likely cause | Action |
|---|---|---|
| `ifup: can't open '/var/run/ifstate'` | No writable `/var/run` | Link to the `/run` tmpfs |
| `udhcpc` gets a lease, interface has no address | No `/usr/share/udhcpc/default.script` | Install `simple.script` there ([Lab 3](#lab-3-etc)) |
| System freezes when the network starts, NFS root | `ifup`, DHCP or a network manager reconfiguring `eth0` | `iface eth0 inet manual` ([Lab 7](#lab-7-nfs-root)) |
| Names don't resolve | No `/etc/resolv.conf`, no `hosts` line in `nsswitch.conf` | [Lab 3](#lab-3-etc) |
| TLS errors, `make` clock-skew warnings | Clock in 2000 | `ntpd -q` ([section 8](#8-system-configuration)) |

**Programs**

| Symptom | Likely cause | Action |
|---|---|---|
| `not found` for an existing program | Loader missing: wrong toolchain or C library | `readelf -l` ([section 4](#4-the-dynamic-loader-and-the-c-library)) |
| `error while loading shared libraries: libfoo.so.1: ...` | Library not copied, or not in `/lib` or `/usr/lib` | `needed-libs.sh` ([Lab 2](#lab-2-shared-libraries)) |
| ``version `GLIBC_2.xx' not found`` | Program built with a newer glibc than the board's | Same toolchain for programs and libraries |
| `Illegal instruction` | Built for a newer CPU (ARMv8, NEON flags the Cortex-A8 lacks) | [Toolchain note](../01-cross-compilation-toolchain/cross-compilation-toolchain_v1.2_2026-12-02.md), section 5 |
| A program can't write its settings | Read-only root | `/data`, overlay ([section 12](#12-read-only-root-and-persistent-data)) |

**Filesystems**

| Symptom | Likely cause | Action |
|---|---|---|
| `VFS: Unable to mount root fs` | Kernel side: driver, `root=`, `rootfstype=` | [Kernel note](../03-kernel/kernel_v1.2_2026-12-02.md), section 10 |
| Root mounted read-only, `Read-only file system` errors | `ro` on the command line, or ext4 errors forced a read-only remount | `dmesg \| grep EXT4`; `rw` |
| Board-side `e2fsck` refuses the filesystem | Features from a newer `mkfs.ext4` | `-O ^metadata_csum` and friends ([section 9](#9-filesystem-images-and-storage)) |
| initramfs boots but `/dev` is empty | devtmpfs not mounted by the initramfs | `mount -t devtmpfs` in `rcS` ([Lab 5](#lab-5-images)) |
| `switch_root: ...` error | `/newroot` not a mount point, or `switch_root` not PID 1 | `exec switch_root` ([Lab 10](#lab-10-read-only-root)) |
| dm-verity: `dm-mod.create` fails, root not found | Mapping created before the MMC device appeared | `dm-mod.waitfor=` ([Lab 11](#lab-11-dm-verity)) |

## Related notes

- Mounting the root, `root=`, `rootwait`, initramfs unpacking, `init` search: [kernel note](../03-kernel/kernel_v1.2_2026-12-02.md), section 10.
- Loading kernel, initramfs and DTB; environment; boot counting: [bootloader note](../02-bootloader/bootloader_v1.2_2026-12-02.md).
- Toolchains and cross builds: [toolchain note](../01-cross-compilation-toolchain/cross-compilation-toolchain_v1.2_2026-12-02.md).
- [Buildroot](../../linux-build-systems/buildroot/), [Yocto](../../linux-build-systems/yocto/); networking beyond `ifup`: [networking notes](../../../networking/).
- Not covered: systemd in depth (units, targets, journald, networkd); graphics, audio and UIs (Wayland, Qt, ALSA); containers; full-disk encryption.

## References

- BusyBox ([busybox.net](https://busybox.net)), in its source: `INSTALL`, `docs/mdev.txt`, `examples/inittab`, `examples/udhcp/simple.script`
- Kernel documentation ([docs.kernel.org](https://docs.kernel.org)): `filesystems/ramfs-rootfs-initramfs.rst`, `admin-guide/init.rst`, `admin-guide/nfs/nfsroot.rst`, `filesystems/overlayfs.rst`, `filesystems/squashfs.rst`, `filesystems/ubifs.rst`, `filesystems/erofs.rst`, `admin-guide/device-mapper/verity.rst`, [`admin-guide/device-mapper/dm-init.rst`](https://docs.kernel.org/admin-guide/device-mapper/dm-init.html), `driver-api/firmware/fw_search_path.rst`
- [FHS 3.0](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/index.html); manuals: [`ld.so(8)`](https://man7.org/linux/man-pages/man8/ld.so.8.html), `mke2fs(8)`, `mksquashfs(1)`, `fakeroot(1)`, `cpio(1)`, `mmdebstrap(1)`, `veritysetup(8)`
- [UBI and UBIFS](http://www.linux-mtd.infradead.org/doc/ubifs.html), [genimage](https://github.com/pengutronix/genimage)
- [Buildroot manual](https://buildroot.org/downloads/manual/manual.html), [Yocto documentation](https://docs.yoctoproject.org), [SWUpdate](https://sbabic.github.io/swupdate/), [RAUC](https://rauc.io), [Mender](https://mender.io), [Dropbear](https://matt.ucc.asn.au/dropbear/dropbear.html), [systemd](https://systemd.io) (`README` for kernel requirements)
- Chris Simmonds, *Mastering Embedded Linux Programming* (root filesystem, init and storage chapters); [Bootlin embedded Linux training materials](https://bootlin.com/training/embedded-linux/)

---

Version 1.2 · 2026-12-02
