# Cross-Compilation and Toolchains

How a C program built on an x86_64 PC runs on an Arm board: what the toolchain contains, what must match the target, and how Make, CMake, Meson and Autotools are pointed at it. First note of the Embedded Linux fundamentals series: [bootloader](../02-bootloader/), [kernel](../03-kernel/), [root filesystem](../04-rootfs/).

**Reference environment**

| | |
|---|---|
| Host | Ubuntu 22.04, x86_64: GCC 11.4 cross compilers, glibc 2.35, QEMU 6.2, CMake 3.22, Meson 0.61, pkg-config 0.29 |
| Target 1 | BeagleBone Black: 32-bit Arm, `arm-linux-gnueabihf` |
| Target 2 | Raspberry Pi 4: 64-bit Arm, `aarch64-linux-gnu` |
| Target 3 | QEMU user-mode emulation on the host: no board needed |
| Workspace | `~/embedded-linux/cross/` |

Command outputs below come from this host. Other versions print slightly different text.

## Contents

**Lesson**
1. [What must match](#1-what-must-match)
2. [Toolchain vocabulary](#2-toolchain-vocabulary)
3. [Build time and run time: the target's userspace](#3-build-time-and-run-time-the-targets-userspace)
4. [glibc and kernel header compatibility](#4-glibc-and-kernel-header-compatibility)
5. [CPU, ABI and data model](#5-cpu-abi-and-data-model)
6. [Sysroots, staging and host leaks](#6-sysroots-staging-and-host-leaks)
7. [Build systems in cross mode](#7-build-systems-in-cross-mode)
8. [Choosing a toolchain](#8-choosing-a-toolchain)

**Lab**
- [Lab 0: Install and check the toolchains](#lab-0-install-and-check-the-toolchains)
- [Lab 1: Hello world on QEMU and on the board](#lab-1-hello-world-on-qemu-and-on-the-board)
- [Lab 2: A shared library](#lab-2-a-shared-library)
- [Lab 3: Make](#lab-3-make)
- [Lab 4: CMake and a staging directory](#lab-4-cmake-and-a-staging-directory)
- [Lab 5: Meson and Autotools](#lab-5-meson-and-autotools)
- [Lab 6: Reproducing the classic failures](#lab-6-reproducing-the-classic-failures)
- [Lab 7: Debugging with GDB](#lab-7-debugging-with-gdb)

[Troubleshooting](#troubleshooting) · [Related notes](#related-notes) · [References](#references)

---

# Lesson

## 1. What must match

Cross-compiling means building on one machine (the PC) a program that runs on another (the board). The result can't run where it was built, and the PC's own headers and libraries are the wrong ones for the board. Three things must match the target:

| Must match | Meaning | Symptom when it doesn't |
|---|---|---|
| **CPU** | The instruction set the processor executes | `Exec format error`, `Illegal instruction` |
| **ABI** | Binary rules: calling convention, type sizes, float passing, program start-up | The program doesn't start |
| **Libraries** | Every library the program needs exists on the target, in a compatible version | `error while loading shared libraries`, ``version `GLIBC_2.34' not found`` |

Almost every cross-compilation problem is one of these three, or a file from the PC that leaked into the target build ([section 6](#6-sysroots-staging-and-host-leaks)).

## 2. Toolchain vocabulary

| Term | Meaning |
|---|---|
| Build machine | Where the compiler runs. Here x86_64 |
| Target | Where the program runs. Here an Arm board |
| Toolchain | Compiler, assembler, linker, binutils, and the target's C library and headers |
| Cross compiler | Runs on the build machine, generates code for the target |
| Architecture | CPU family: `arm` (32-bit), `aarch64` (64-bit) |
| C library | `printf`, file access, threads, the dynamic loader. On both boards: glibc |
| ABI | Application binary interface: how compiled pieces call each other and are laid out |
| Userspace | Everything above the kernel: programs and libraries, including the C library |
| Sysroot | A directory laid out like the target's `/`, holding its headers and libraries ([section 6](#6-sysroots-staging-and-host-leaks)) |

A toolchain is named by its **triplet**, the prefix of every tool:

```
arm-linux-gnueabihf-gcc                 aarch64-linux-gnu-gcc
│    │     │                            │       │     │
│    │     └─ glibc, Arm EABI,          │       │     └─ glibc
│    │        hard-float                │       └─────── Linux
│    └─────── Linux                     └─────────────── 64-bit Arm
└──────────── 32-bit Arm
```

`CROSS_COMPILE=arm-linux-gnueabihf-` is the conventional variable holding that prefix: Make-based projects, the Linux kernel and U-Boot build `$(CROSS_COMPILE)gcc`, `$(CROSS_COMPILE)ld` and so on from it.

**"Host" means different things.** In Autotools and Meson, the *host* is the machine that runs the program (the board) and the *build* machine is the PC. In CMake and the Linux kernel, the *host* is the PC. These notes say **build machine** (or host PC) and **target**.

## 3. Build time and run time: the target's userspace

A dynamically linked program uses two copies of the C library, at two different times:

```
On the PC, at build time                 On the board, at run time
────────────────────────                 ─────────────────────────
hello.c                                  hello
  + the toolchain's headers                + the board's libc.so.6
  + the toolchain's C library              + the board's dynamic loader
        │                                        │
        └── produces ──► hello ── copied ────────┘
```

The toolchain's C library must be compatible with the board's. Before choosing a toolchain, find out which CPU and C library the board runs:

| | BeagleBone Black | Raspberry Pi 4 |
|---|---|---|
| SoC, core | TI AM3358, Cortex-A8 | Broadcom BCM2711, Cortex-A72 |
| Architecture used | 32-bit Arm, ARMv7-A | 64-bit Arm, AArch64 |
| Triplet | `arm-linux-gnueabihf` | `aarch64-linux-gnu` |
| Operating system | [BeagleBoard Debian 12 IoT image](https://www.beagleboard.org/distros) for AM335x | [Raspberry Pi OS Lite 64-bit](https://www.raspberrypi.com/software/operating-systems/), Debian 13 based |
| C library | glibc 2.36 | glibc 2.41 |
| Dynamic loader | `/lib/ld-linux-armhf.so.3` | `/lib/ld-linux-aarch64.so.1` |
| QEMU CPU model | `cortex-a8` | `cortex-a72` |

**The PC's distribution fixes the toolchain's glibc.** Debian and Ubuntu cross compilers come with the glibc of that release, and it must not be newer than the board's ([section 4](#4-glibc-and-kernel-header-compatibility)):

| Build machine | Toolchain glibc | BeagleBone Black (2.36) | Raspberry Pi OS (2.41) |
|---|---|---|---|
| Ubuntu 22.04 | 2.35 | Yes | Yes |
| Debian 12 | 2.36 | Yes | Yes |
| Ubuntu 24.04 | 2.39 | **No** | Yes |
| Debian 13 | 2.41 | **No** | Yes |

With a "No", build inside a Debian 12 container ([Lab 0](#lab-0-install-and-check-the-toolchains)).

**QEMU user mode** runs a single target program on the PC by translating its instructions. It proves that the program is built for the right CPU and ABI and that it starts. It doesn't test the real kernel, devices, memory limits or timing: those need the board.

## 4. glibc and kernel header compatibility

**glibc symbol versions.** glibc labels each exported function with the version that introduced (or last changed) it, for example `__libc_start_main@GLIBC_2.34`. A program records the labels it was linked against, and the loader refuses to start it if the installed glibc lacks one:

```
./app: /lib/arm-linux-gnueabihf/libc.so.6: version `GLIBC_2.38' not found (required by ./app)
```

Compatibility goes one way:

- Built against an **older** glibc: runs on a newer one.
- Built against a **newer** glibc: may refuse to start on an older one.

Every dynamically linked program built against glibc 2.34 or later needs at least 2.34, because its start-up code calls `__libc_start_main@GLIBC_2.34` ([Lab 6](#glibc-version-required-by-a-program)). The same rule applies to `libstdc++` for C++ (``version `GLIBCXX_3.4.x' not found``).

**Rule: build against a C library no newer than the target's.**

`-static` copies the C library into the program and avoids the problem at the cost of size. glibc's name lookups (users, hosts) still load shared NSS libraries at run time, so a static glibc program can behave differently on the target. Prefer a matching toolchain.

**Kernel headers.** The toolchain contains the kernel's UAPI headers (system call numbers, ioctl structures). [Programs built with older headers run on newer kernels, not always the reverse](https://docs.kernel.org/kbuild/headers_install.html): keep the toolchain's headers the same as or older than the oldest kernel the programs will run on.

`FATAL: kernel too old` came from glibc's start-up check of the running kernel against its configured minimum. [glibc 2.36 removed that check](https://sourceware.org/git/?p=glibc.git;a=blob_plain;f=NEWS;hb=HEAD); only older glibc versions print it.

## 5. CPU, ABI and data model

**CPU selection flags.** Debian and Ubuntu cross compilers generate code for the distribution's baseline CPU (ARMv7-A with VFPv3-D16 for armhf, ARMv8-A for arm64), which runs on both boards. Flags raise that baseline:

| Flag | Effect |
|---|---|
| `-mcpu=` | Instructions allowed **and** tuning for this CPU |
| `-march=` | Instructions allowed for this architecture version |
| `-mtune=` | Tuning only; required instructions unchanged |

Board values: `-mcpu=cortex-a8 -mfpu=neon -mfloat-abi=hard` for the BeagleBone Black, `-mcpu=cortex-a72` for the Raspberry Pi 4.

Building for a newer CPU than the target's gives `Illegal instruction` at run time, only when the offending instruction is reached. Example: Cortex-A7 has a hardware divide (`sdiv`) that Cortex-A8 lacks ([Lab 6](#illegal-instruction-built-for-a-newer-cpu)). QEMU without `-cpu` enables every feature it knows and hides this bug. `-march=native` means *the build machine's* CPU: remove it from any target build.

**Differences that compile silently:**

| | x86_64 PC | Pi 4 (AArch64) | BBB (32-bit Arm) | Risk |
|---|---|---|---|---|
| `long`, pointers | 8 bytes | 8 bytes | 4 bytes | File formats, network messages, structure layout |
| Plain `char` | Signed | **Unsigned** | **Unsigned** | `char c = getchar(); if (c == EOF)` is never true |

Use fixed-size types (`uint32_t`, `int64_t`) for anything stored or transmitted.

**Float ABI (32-bit Arm).** `gnueabihf` passes floating-point arguments in FPU registers (`-mfloat-abi=hard`). All objects in a program must agree. Asking a hard-float toolchain for another ABI fails at compile time with `gnu/stubs-soft.h: No such file or directory`, or at link time with `uses VFP register arguments, X does not`.

**64-bit `time_t` (32-bit Arm).** A 32-bit `time_t` overflows in January 2038. On 32-bit glibc the size depends on build flags and on the distribution: [Debian 13 moved its 32-bit Arm packages to 64-bit `time_t`](https://www.debian.org/releases/trixie/release-notes/whats-new.html); Debian 12, on the BeagleBone Black, didn't. `-D_FILE_OFFSET_BITS=64 -D_TIME_BITS=64` selects 64-bit `time_t` and `off_t` ([Lab 6](#64-bit-time_t-on-32-bit-arm)). These flags change structure layouts and function signatures, so a program and all the libraries it exchanges time values with must use the same setting.

## 6. Sysroots, staging and host leaks

**Sysroot.** `--sysroot=DIR` makes the compiler and linker look for headers and libraries under `DIR/usr/include`, `DIR/usr/lib`, and so on, instead of `/`. The cross packages install a minimal sysroot: `/usr/arm-linux-gnueabihf` and `/usr/aarch64-linux-gnu` hold the target's glibc, loader and headers. The Arm GNU Toolchain carries its own; `arm-none-linux-gnueabihf-gcc -print-sysroot` prints its location.

**Staging directory.** Where your builds are installed, laid out like the target's filesystem (`DESTDIR=staging`, `--prefix=/usr`). It holds headers, `.so` links and `.pc` files that later builds compile against, plus the files to deploy.

**Host leaks.** Ubuntu 22.04's cross compilers also search the PC's `/usr/include` (check yours with `arm-linux-gnueabihf-gcc -E -v - </dev/null`). A header installed on the PC, such as `zlib.h`, is then used silently for an Arm build, and the link fails later or, worse, succeeds with the wrong declarations ([Lab 6](#host-header-leak)). Building with a sysroot that contains only target files turns this into a clear `No such file or directory`.

**A sysroot from a running board.** With the `-dev` packages installed on the board (and `rsync` on both sides):

```bash
mkdir -p ~/embedded-linux/cross/sysroot-bbb
cd ~/embedded-linux/cross
rsync -aR debian@192.168.6.2:/lib debian@192.168.6.2:/usr/include debian@192.168.6.2:/usr/lib sysroot-bbb/
sudo apt install symlinks
symlinks -rc sysroot-bbb
arm-linux-gnueabihf-gcc --sysroot=sysroot-bbb app.c -lz -o app
```

`symlinks -rc` converts absolute links (`/lib/...`), which would otherwise point into the PC, into relative ones. Ubuntu 22.04's cross compiler keeps its own glibc headers ahead of the sysroot's, so use a sysroot from the same distribution release as the toolchain. Buildroot and Yocto generate matching toolchain and sysroot pairs, which avoids the problem.

**pkg-config** prints the compiler and linker flags for a library from its `.pc` file, and by default reads the PC's files:

| Variable | Effect |
|---|---|
| `PKG_CONFIG_LIBDIR` | **Replaces** the search path. Use it for cross builds |
| `PKG_CONFIG_PATH` | **Adds to** the search path: the PC's libraries stay visible. Avoid it for cross builds |
| `PKG_CONFIG_SYSROOT_DIR` | Prefixed to `-I` and `-L` paths in the output |

The two implementations differ for a library installed with `prefix=/usr` in a staging directory:

| Implementation | `--cflags --libs chk` output |
|---|---|
| `pkgconf` 1.8.0 | `-I<staging>/usr/include -L<staging>/usr/lib -lchk` |
| `pkg-config` 0.29.2 | `-lchk` |

`pkg-config` 0.29 treats `/usr/include` and `/usr/lib` as system paths and drops them before adding the sysroot prefix. That's correct with a real `--sysroot`; with a separate staging directory the compiler then can't find the headers. `PKG_CONFIG_ALLOW_SYSTEM_CFLAGS=1` and `PKG_CONFIG_ALLOW_SYSTEM_LIBS=1` keep them.

## 7. Build systems in cross mode

| Build system | Target described by | Key point |
|---|---|---|
| Make | `CROSS_COMPILE` or `CC` on the command line | Use one output directory per target ([Lab 3](#lab-3-make)) |
| CMake | Toolchain file, `-DCMAKE_TOOLCHAIN_FILE=` | Read only on the first configure of a build directory: new target, new build directory. `CMAKE_FIND_ROOT_PATH_MODE_*` stops searches on the PC ([Lab 4](#lab-4-cmake-and-a-staging-directory)) |
| Meson | Cross file, `--cross-file` | `[host_machine]` describes the target ([Lab 5](#meson)) |
| Autotools | `--build=` and `--host=` | Give both (below, and [Lab 5](#autotools)) |

Autotools details:

- With `--host` alone, `configure` runs a test program to decide whether it's cross-compiling. When `qemu-user-static` has registered automatic emulation (binfmt_misc), that program runs and `configure` concludes it isn't cross-compiling. `--build=x86_64-linux-gnu --host=arm-linux-gnueabihf` avoids the guess.
- A check that must run target code stops with `cannot run test program while cross compiling`. Find its cache variable in `configure.ac`, decide the answer for the target, and pass it on the command line (`ac_cv_...=yes`).
- A project that builds a helper tool and runs it during the build needs a compiler for the build machine too, usually `HOSTCC` or `CC_FOR_BUILD`. Otherwise the build fails midway with `Exec format error`.

**`--prefix` and `DESTDIR`.** `--prefix=/usr` (`CMAKE_INSTALL_PREFIX`, Meson `--prefix`) is where files live **on the target**; `DESTDIR=<staging>` is where `make install` puts them **now**. Never use the staging path as the prefix: it gets recorded inside programs and `.pc` files.

## 8. Choosing a toolchain

**Rule: use the toolchain of whoever built the target's userspace.**

| Target software | Toolchain |
|---|---|
| Built with Buildroot | Its toolchain (`output/host/bin`), or the SDK from `make sdk` |
| Built with Yocto | Its SDK (`bitbake <image> -c populate_sdk`) |
| A Debian or Ubuntu release | Cross packages of the same release, plus a sysroot from that release |
| A vendor image | The vendor's SDK |
| None of these | A toolchain whose glibc isn't newer than the target's: [Arm GNU Toolchain](https://developer.arm.com/downloads/-/arm-gnu-toolchain-downloads), [Bootlin](https://toolchains.bootlin.com), or one built with [crosstool-NG](https://crosstool-ng.github.io/docs/) |

For a product, freeze one toolchain per release: a compiler update changes every binary. `clang --target=arm-linux-gnueabihf` is one compiler for every architecture, but still needs a target C library and sysroot.

---

# Lab

## Lab 0: Install and check the toolchains

On the host:

```bash
sudo apt install gcc-arm-linux-gnueabihf gcc-aarch64-linux-gnu \
    qemu-user-static make cmake meson pkg-config gdb-multiarch
mkdir -p ~/embedded-linux/cross
cd ~/embedded-linux/cross
```

Some distributions name the emulators `qemu-arm` and `qemu-aarch64`, without `-static`.

Commands are written for the BeagleBone Black. For the Raspberry Pi 4, substitute:

| | BeagleBone Black | Raspberry Pi 4 |
|---|---|---|
| Compiler prefix | `arm-linux-gnueabihf-` | `aarch64-linux-gnu-` |
| QEMU | `qemu-arm-static -cpu cortex-a8 -L /usr/arm-linux-gnueabihf` | `qemu-aarch64-static -cpu cortex-a72 -L /usr/aarch64-linux-gnu` |
| SSH login | `debian@192.168.6.2` | `<user>@raspberrypi.local` |
| CMake processor | `arm` | `aarch64` |
| Meson `cpu_family`, `cpu` | `arm`, `cortex-a8` | `aarch64`, `cortex-a72` |
| CPU flags | `-mcpu=cortex-a8 -mfpu=neon -mfloat-abi=hard` | `-mcpu=cortex-a72` |

Check the compiler and the glibc it builds against:

```console
$ arm-linux-gnueabihf-gcc --version | head -1
arm-linux-gnueabihf-gcc (Ubuntu 11.4.0-1ubuntu1~22.04.3) 11.4.0
$ arm-linux-gnueabihf-gcc -dumpmachine
arm-linux-gnueabihf
$ arm-linux-gnueabihf-gcc -dM -E -include features.h -x c /dev/null | grep -E '__GLIBC(_MINOR)?__ '
#define __GLIBC__ 2
#define __GLIBC_MINOR__ 35
```

This toolchain builds against glibc 2.35, compatible with both boards ([section 3](#3-build-time-and-run-time-the-targets-userspace)).

**Host newer than the board** (Ubuntu 24.04, Debian 13 targeting the BeagleBone Black): work in a Debian 12 container instead.

```bash
docker run --rm -it -v ~/embedded-linux:/root/embedded-linux debian:12
apt update
apt install gcc-arm-linux-gnueabihf qemu-user-static make cmake
```

## Lab 1: Hello world on QEMU and on the board

`~/embedded-linux/cross/hello/hello.c` prints the glibc version it runs with:

```c
#include <stdio.h>
#include <gnu/libc-version.h>

int main(void)
{
    printf("hello from glibc %s\n", gnu_get_libc_version());
    return 0;
}
```

### Build and inspect

```console
$ cd ~/embedded-linux/cross/hello
$ arm-linux-gnueabihf-gcc -Wall -O2 hello.c -o hello
$ ./hello
./hello: Exec format error
```

The PC can't execute Arm code. If `qemu-user-static` registered automatic emulation (binfmt_misc), the error is instead QEMU's, about a missing `ld-linux` file: see `-L` below.

Inspect the binary without running it:

```console
$ file hello
hello: ELF 32-bit LSB pie executable, ARM, EABI5 version 1 (SYSV), dynamically linked,
interpreter /lib/ld-linux-armhf.so.3, for GNU/Linux 3.2.0, not stripped
$ readelf -d hello | grep NEEDED
 0x00000001 (NEEDED)                     Shared library: [libc.so.6]
```

Built with `aarch64-linux-gnu-gcc`, `file` reports `ELF 64-bit LSB pie executable, ARM aarch64` and the interpreter `/lib/ld-linux-aarch64.so.1`.

| Output | Meaning |
|---|---|
| `ARM` / `ARM aarch64` | Target architecture. Check it first |
| `interpreter /lib/ld-linux-armhf.so.3` | The dynamic loader, which starts the program and maps its libraries. It must exist at exactly this path on the target |
| `NEEDED libc.so.6` | A library the loader must find at start-up |

### Run in QEMU

```console
$ qemu-arm-static -cpu cortex-a8 -L /usr/arm-linux-gnueabihf ./hello
hello from glibc 2.35
```

The aarch64 build prints the same with `qemu-aarch64-static -cpu cortex-a72 -L /usr/aarch64-linux-gnu`.

| Option | Why |
|---|---|
| `-L /usr/arm-linux-gnueabihf` | Prefix for the target's loader and libraries: the PC's are x86. Without it: `Could not open '/lib/ld-linux-armhf.so.3'` |
| `-cpu cortex-a8` | Emulate the board's CPU exactly. Without it QEMU enables every feature it knows and hides `Illegal instruction` bugs ([Lab 6](#illegal-instruction-built-for-a-newer-cpu)) |

### Run on the board

**BeagleBone Black:**

1. Write the [Debian 12 IoT microSD image for AM335x](https://www.beagleboard.org/distros) to a card.
2. Hold the S2 button while powering on, so the board boots from the card instead of its eMMC.
3. Connect the board's USB client port to the PC: it appears as a network adapter.
4. Log in with `ssh debian@192.168.6.2`, password `temppwd`.

The [board's USB network address](https://docs.beagleboard.org/intro/support/getting-started.html) is `192.168.6.2` or `192.168.7.2`, depending on the USB network driver the PC uses. BeagleBoard documents `192.168.6.2` for Linux.

**Raspberry Pi 4:**

1. In [Raspberry Pi Imager](https://www.raspberrypi.com/software/), choose Raspberry Pi OS Lite (64-bit).
2. In the OS customisation settings, set the hostname to `raspberrypi`, a username and password, and enable SSH.
3. Boot the Pi on Ethernet and log in with `ssh <user>@raspberrypi.local`.

Check the board's architecture and glibc on the target:

```bash
uname -m
ldd --version | head -1
```

| | `uname -m` | glibc |
|---|---|---|
| BeagleBone Black, Debian 12 | `armv7l` | 2.36 |
| Raspberry Pi 4, Raspberry Pi OS 64-bit | `aarch64` | 2.41 |

The board's glibc must be the same as or newer than the toolchain's (2.35). Copy and run from the host:

```bash
cd ~/embedded-linux/cross/hello
scp hello debian@192.168.6.2:
ssh debian@192.168.6.2 ./hello
```

The program now reports the board's glibc version (2.36 on the BeagleBone Black, 2.41 on Raspberry Pi OS), where QEMU reported 2.35. It's the same file: the C library is the one installed where the program runs.

## Lab 2: A shared library

A library, `libchk`, and a program, `crcsum`, that uses it.

```bash
mkdir -p ~/embedded-linux/cross/project/lib ~/embedded-linux/cross/project/app
cd ~/embedded-linux/cross/project
```

`lib/chk.h`:

```c
#ifndef CHK_H
#define CHK_H
#include <stddef.h>
#include <stdint.h>
uint32_t chk_crc32(const void *data, size_t len);
const char *chk_version(void);
#endif
```

`lib/chk.c`:

```c
#include "chk.h"

uint32_t chk_crc32(const void *data, size_t len)
{
    const uint8_t *p = data;
    uint32_t crc = 0xffffffffu;

    while (len--) {
        crc ^= *p++;
        for (int i = 0; i < 8; i++)
            crc = (crc >> 1) ^ (0xedb88320u & -(crc & 1));
    }
    return ~crc;
}

const char *chk_version(void)
{
    return "1.0.0";
}
```

`app/crcsum.c`:

```c
#include <stdio.h>
#include <chk.h>

int main(void)
{
    static char buf[65536];
    size_t n = fread(buf, 1, sizeof(buf), stdin);

    printf("%08x  (libchk %s)\n", chk_crc32(buf, n), chk_version());
    return 0;
}
```

Build the library, then the program:

```console
$ mkdir out
$ arm-linux-gnueabihf-gcc -O2 -Wall -fPIC -shared -Wl,-soname,libchk.so.1 lib/chk.c -o out/libchk.so.1
$ arm-linux-gnueabihf-gcc -O2 -Wall -Ilib app/crcsum.c out/libchk.so.1 -o out/crcsum
$ readelf -d out/crcsum | grep NEEDED
 0x00000001 (NEEDED)                     Shared library: [libchk.so.1]
 0x00000001 (NEEDED)                     Shared library: [libc.so.6]
```

`-Wl,-soname,libchk.so.1` sets the library's **soname**. Programs linked against it record that name in `NEEDED`, and the loader looks for a file of that name on the target.

Run it in QEMU:

```console
$ echo -n 123456789 | qemu-arm-static -cpu cortex-a8 -L /usr/arm-linux-gnueabihf out/crcsum
out/crcsum: error while loading shared libraries: libchk.so.1: cannot open shared object file: No such file or directory
$ echo -n 123456789 | qemu-arm-static -cpu cortex-a8 -L /usr/arm-linux-gnueabihf -E LD_LIBRARY_PATH=out out/crcsum
cbf43926  (libchk 1.0.0)
```

`-E` sets an environment variable for the emulated program. `cbf43926` is the standard CRC-32 check value for `123456789`.

On the board, from the host:

```bash
scp out/libchk.so.1 out/crcsum debian@192.168.6.2:
echo -n 123456789 | ssh debian@192.168.6.2 'LD_LIBRARY_PATH=$HOME ./crcsum'
```

The single quotes make `$HOME` expand on the board. The output is the same `cbf43926  (libchk 1.0.0)`. To install the library permanently, on the board: `sudo cp libchk.so.1 /usr/local/lib/` then `sudo ldconfig`. The program then runs without `LD_LIBRARY_PATH` wherever `/usr/local/lib` is on the loader's path, as on Debian.

## Lab 3: Make

`~/embedded-linux/cross/project/Makefile`:

```make
CROSS_COMPILE ?= arm-linux-gnueabihf-
CC     := $(CROSS_COMPILE)gcc
CFLAGS := -O2 -Wall
OUT    := build/$(CROSS_COMPILE:-=)

all: $(OUT)/crcsum

$(OUT)/libchk.so.1: lib/chk.c lib/chk.h
	mkdir -p $(OUT)
	$(CC) $(CFLAGS) -fPIC -shared -Wl,-soname,libchk.so.1 $< -o $@

$(OUT)/crcsum: app/crcsum.c $(OUT)/libchk.so.1
	$(CC) $(CFLAGS) -Ilib $^ -o $@

clean:
	rm -rf build

.PHONY: all clean
```

The compiler comes from `CROSS_COMPILE`, and each target gets its own output directory (`build/arm-linux-gnueabihf`), so objects for one architecture never mix with another's.

```console
$ cd ~/embedded-linux/cross/project
$ make
mkdir -p build/arm-linux-gnueabihf
arm-linux-gnueabihf-gcc -O2 -Wall -fPIC -shared -Wl,-soname,libchk.so.1 lib/chk.c -o build/arm-linux-gnueabihf/libchk.so.1
arm-linux-gnueabihf-gcc -O2 -Wall -Ilib app/crcsum.c build/arm-linux-gnueabihf/libchk.so.1 -o build/arm-linux-gnueabihf/crcsum
$ echo -n 123456789 | qemu-arm-static -cpu cortex-a8 -L /usr/arm-linux-gnueabihf -E LD_LIBRARY_PATH=build/arm-linux-gnueabihf build/arm-linux-gnueabihf/crcsum
cbf43926  (libchk 1.0.0)
```

For the Raspberry Pi: `make CROSS_COMPILE=aarch64-linux-gnu-`, output in `build/aarch64-linux-gnu`.

## Lab 4: CMake and a staging directory

`~/embedded-linux/cross/project/CMakeLists.txt` contains nothing about cross-compiling:

```cmake
cmake_minimum_required(VERSION 3.16)
project(crcsum C)

add_library(chk SHARED lib/chk.c)
set_target_properties(chk PROPERTIES VERSION 1.0.0 SOVERSION 1)
target_include_directories(chk PUBLIC lib)

add_executable(crcsum app/crcsum.c)
target_link_libraries(crcsum PRIVATE chk)

install(TARGETS chk crcsum)
```

The target is described in a toolchain file, `~/embedded-linux/cross/bbb.cmake`:

```cmake
set(CMAKE_SYSTEM_NAME Linux)
set(CMAKE_SYSTEM_PROCESSOR arm)
set(CMAKE_C_COMPILER arm-linux-gnueabihf-gcc)

# Search libraries and headers only in the staging directory, never on the PC
set(CMAKE_FIND_ROOT_PATH ${CMAKE_CURRENT_LIST_DIR}/staging-bbb)
set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)
set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)
```

`PROGRAM NEVER`: tools run during the build are the PC's. `LIBRARY ONLY` and `INCLUDE ONLY`: libraries and headers come only from the staging directory. For the Raspberry Pi, `pi4.cmake` sets `aarch64`, `aarch64-linux-gnu-gcc` and `staging-pi4`.

Configure, build, and install into the staging directory, with `/usr` as the prefix on the target:

```console
$ cd ~/embedded-linux/cross/project
$ cmake -S . -B build-cmake-bbb -DCMAKE_TOOLCHAIN_FILE=$HOME/embedded-linux/cross/bbb.cmake
-- The C compiler identification is GNU 11.4.0
-- Check for working C compiler: /usr/bin/arm-linux-gnueabihf-gcc - skipped
$ cmake --build build-cmake-bbb
[100%] Built target crcsum
$ DESTDIR=$HOME/embedded-linux/cross/staging-bbb cmake --install build-cmake-bbb --prefix /usr
-- Installing: /home/me/embedded-linux/cross/staging-bbb/usr/bin/crcsum
-- Set runtime path of ".../usr/bin/crcsum" to ""
```

**Deploy from the staging directory, not the build directory.** A program in the build directory carries an RPATH pointing into the build tree so it can run there; installing removes it (`Set runtime path ... to ""`).

```bash
cd ~/embedded-linux/cross/staging-bbb
scp usr/bin/crcsum usr/lib/libchk.so.1 debian@192.168.6.2:
echo -n 123456789 | ssh debian@192.168.6.2 'LD_LIBRARY_PATH=$HOME ./crcsum'
```

`usr/lib/libchk.so.1` is a symbolic link to `libchk.so.1.0.0`; `scp` follows it, so the board receives a regular file named `libchk.so.1`.

## Lab 5: Meson and Autotools

### Meson

`~/embedded-linux/cross/bbb.ini`:

```ini
[binaries]
c = 'arm-linux-gnueabihf-gcc'
ar = 'arm-linux-gnueabihf-ar'
strip = 'arm-linux-gnueabihf-strip'
pkg-config = 'pkg-config'
pkgconfig = 'pkg-config'

[host_machine]
system = 'linux'
cpu_family = 'arm'
cpu = 'cortex-a8'
endian = 'little'
```

In a Meson project:

```bash
meson setup build-meson --cross-file ~/embedded-linux/cross/bbb.ini --prefix=/usr
meson compile -C build-meson
```

Both pkg-config keys are deliberate: [Meson 1.3 deprecated `pkgconfig` in favour of `pkg-config`](https://mesonbuild.com/Release-notes-for-1-3-0.html). Setting both to the same value works on old and new versions without a warning.

### Autotools

```bash
./configure --build=x86_64-linux-gnu --host=arm-linux-gnueabihf --prefix=/usr
make
make install DESTDIR=$HOME/embedded-linux/cross/staging-bbb
```

A check that needs to run target code, here a test check named `my_cv_mmap_ok`, and how to answer it:

```console
$ ./configure --host=aarch64-linux-gnu
checking whether mmap works here... configure: error: in `/home/me/runtest':
configure: error: cannot run test program while cross compiling

$ ./configure --host=aarch64-linux-gnu my_cv_mmap_ok=yes
checking whether mmap works here... (cached) yes
```

## Lab 6: Reproducing the classic failures

### glibc version required by a program

Use the `objdump` of the toolchain that built the binary: each one reads only its own architecture.

```console
$ cd ~/embedded-linux/cross/hello
$ aarch64-linux-gnu-gcc -Wall -O2 hello.c -o hello-arm64
$ aarch64-linux-gnu-objdump -T hello-arm64 | grep -o 'GLIBC_[0-9.]*' | sort -Vu | tail -1
GLIBC_2.34
```

The highest version listed is the oldest glibc the program can start with ([section 4](#4-glibc-and-kernel-header-compatibility)).

### Illegal instruction: built for a newer CPU

`div.c`:

```c
#include <stdio.h>
#include <stdlib.h>

int main(int argc, char **argv)
{
    if (argc < 3)
        return 1;
    printf("%d\n", atoi(argv[1]) / atoi(argv[2]));
    return 0;
}
```

Built for Cortex-A7, which has a hardware divide instruction that the BeagleBone's Cortex-A8 lacks:

```console
$ arm-linux-gnueabihf-gcc -O2 -mcpu=cortex-a7 -mfpu=neon-vfpv4 -mfloat-abi=hard div.c -o div-a7
$ arm-linux-gnueabihf-objdump -d div-a7 | grep -m1 -w sdiv
 45e:	fb94 f2f2 	sdiv	r2, r4, r2
$ qemu-arm-static -cpu cortex-a8 -L /usr/arm-linux-gnueabihf ./div-a7 7 2
qemu: uncaught target signal 4 (Illegal instruction) - core dumped
Illegal instruction (core dumped)
$ qemu-arm-static -L /usr/arm-linux-gnueabihf ./div-a7 7 2
3
```

The address and registers in the `objdump` line depend on the code. Without `-cpu`, QEMU's default CPU has the instruction and hides the bug.

### 64-bit time_t on 32-bit Arm

`t.c`:

```c
#include <stdio.h>
#include <sys/types.h>
#include <time.h>

int main(void)
{
    printf("time_t=%zu off_t=%zu\n", sizeof(time_t), sizeof(off_t));
    return 0;
}
```

```console
$ arm-linux-gnueabihf-gcc t.c -o t32
$ qemu-arm-static -cpu cortex-a8 -L /usr/arm-linux-gnueabihf ./t32
time_t=4 off_t=4
$ arm-linux-gnueabihf-gcc -D_FILE_OFFSET_BITS=64 -D_TIME_BITS=64 t.c -o t64
$ qemu-arm-static -cpu cortex-a8 -L /usr/arm-linux-gnueabihf ./t64
time_t=8 off_t=8
```

Ubuntu 22.04's armhf toolchain defaults to 32-bit `time_t` ([section 5](#5-cpu-abi-and-data-model)).

### Host header leak

With zlib's development package installed on the PC only:

```console
$ printf '#include <zlib.h>\nint main(void) { return 0; }\n' > z.c
$ arm-linux-gnueabihf-gcc -H -c z.c 2>&1 | head -1
. /usr/include/zlib.h
$ arm-linux-gnueabihf-gcc --sysroot=/nonexistent -c z.c 2>&1 | head -1
z.c:1:10: fatal error: zlib.h: No such file or directory
```

`-H` lists the headers used: the Arm build used the **PC's** `zlib.h` without any warning. With a sysroot, the missing target header is reported, which is the wanted failure ([section 6](#6-sysroots-staging-and-host-leaks)).

### pkg-config with a staging directory

The CMake install of Lab 4 doesn't write a `.pc` file. Add one to the staging directory, `~/embedded-linux/cross/staging-bbb/usr/lib/pkgconfig/chk.pc`:

```
prefix=/usr
libdir=${prefix}/lib
includedir=${prefix}/include

Name: chk
Description: CRC-32 helper library
Version: 1.0.0
Libs: -L${libdir} -lchk
Cflags: -I${includedir}
```

Then point pkg-config at the staging directory only:

```bash
export PKG_CONFIG_LIBDIR=$HOME/embedded-linux/cross/staging-bbb/usr/lib/pkgconfig
export PKG_CONFIG_SYSROOT_DIR=$HOME/embedded-linux/cross/staging-bbb
pkg-config --cflags --libs chk
```

With `pkg-config` 0.29.2 and a `chk.pc` using `prefix=/usr`, this prints only `-lchk`; `pkgconf` 1.8.0 prints the staging `-I` and `-L` paths too. Export `PKG_CONFIG_ALLOW_SYSTEM_CFLAGS=1` and `PKG_CONFIG_ALLOW_SYSTEM_LIBS=1` to keep them with `pkg-config` ([section 6](#6-sysroots-staging-and-host-leaks)).

## Lab 7: Debugging with GDB

QEMU has a built-in GDB server: `-g 1234` makes the program wait for a debugger on port 1234. With the Raspberry Pi toolchain (GDB's banner trimmed):

```console
$ cd ~/embedded-linux/cross/hello
$ aarch64-linux-gnu-gcc -g -O0 hello.c -o dbg
$ qemu-aarch64-static -cpu cortex-a72 -L /usr/aarch64-linux-gnu -g 1234 ./dbg &
$ gdb-multiarch -q -batch -ex 'set sysroot /usr/aarch64-linux-gnu' \
      -ex 'target remote :1234' -ex 'break main' -ex c -ex bt -ex c ./dbg
Breakpoint 1, main () at hello.c:5
5	    printf("hello from glibc %s\n", gnu_get_libc_version());
#0  main () at hello.c:5
[Inferior 1 (process 1) exited normally]
```

On a board, `gdbserver` replaces QEMU's server. Install `gdbserver` on the board and copy `dbg` there, then on the board:

```bash
gdbserver :2345 ./dbg
```

On the host, with a sysroot holding copies of the board's libraries ([section 6](#6-sysroots-staging-and-host-leaks)):

```bash
gdb-multiarch -q ./dbg -ex 'set sysroot ../sysroot-pi4' -ex 'target remote raspberrypi.local:2345'
```

`set sysroot` must point at the board's libraries; otherwise backtraces through them are unusable.

---

## Troubleshooting

First: did it fail on the host or on the target? Then run `file` on the binary.

| Symptom | Likely cause | Action |
|---|---|---|
| `Exec format error` on the host | A target binary run directly | Run it through QEMU ([Lab 1](#run-in-qemu)) |
| `Exec format error` on the target | Wrong architecture, or built with the host's `gcc` | `file` on it: is it `ARM`? |
| `Exec format error` in the middle of `make` | A helper tool built with the cross compiler must run on the host | Give the project a build-machine compiler: `HOSTCC`, `CC_FOR_BUILD` ([section 7](#7-build-systems-in-cross-mode)) |
| `Could not open '/lib/ld-linux-...'` from QEMU | QEMU can't find the target loader | Add `-L /usr/<triplet>` |
| `No such file or directory` for a file that exists | The **loader** named in the binary is missing on the target: other ABI or C library | `readelf -l` shows the path; compare with the target's `/lib` |
| `error while loading shared libraries: libX.so.1` | Library missing on the target or not on the loader's path | `readelf -d`; `LD_LIBRARY_PATH`; `ldconfig` ([Lab 2](#lab-2-a-shared-library)) |
| ``version `GLIBC_2.x' not found`` | Toolchain glibc newer than the target's | [Section 4](#4-glibc-and-kernel-header-compatibility) |
| `Illegal instruction` | Instructions the target CPU lacks | [Section 5](#5-cpu-abi-and-data-model); test with QEMU `-cpu` |
| `fatal error: foo.h: No such file or directory` | Library development files not where the compiler looks | [Section 6](#6-sysroots-staging-and-host-leaks) |
| `cannot find -lfoo` | Library not found at link time | Check `-L` and the sysroot |
| `skipping incompatible .../libfoo.so` | Library found, but for another architecture (often the host's) | `file` on it |
| `file in wrong format`, `Relocations in generic ELF (EM: 62)` | An object built by another compiler; `EM: 62` is x86_64 | Delete build outputs and rebuild; one build directory per target |
| `fatal error: gnu/stubs-soft.h` | Flags ask for a float ABI the toolchain has no C library for | [Section 5](#5-cpu-abi-and-data-model) |
| `cannot run test program while cross compiling` | `configure` wants to run target code | Pass the cache variable ([Lab 5](#autotools)) |
| Works in QEMU, fails on the board | Real kernel, devices, memory, or QEMU's CPU was too permissive | Test with `-cpu`, then debug on the board ([Lab 7](#lab-7-debugging-with-gdb)) |

## Related notes

- Cross-compiling U-Boot and the kernel (`ARCH=`, `CROSS_COMPILE=`): [bootloader](../02-bootloader/) and [kernel](../03-kernel/).
- Root filesystems, copying the C library to the target, full-system emulation: [root filesystem](../04-rootfs/).
- Toolchains and SDKs generated by build systems: [Buildroot](../../linux-build-systems/buildroot/), [Yocto](../../linux-build-systems/yocto/).
- Not covered: building a toolchain, bare-metal toolchains, Go and Rust cross builds.

## References

- GCC: [Arm options](https://gcc.gnu.org/onlinedocs/gcc/ARM-Options.html), [AArch64 options](https://gcc.gnu.org/onlinedocs/gcc/AArch64-Options.html), [directory options and `--sysroot`](https://gcc.gnu.org/onlinedocs/gcc/Directory-Options.html)
- [QEMU user-mode emulation](https://www.qemu.org/docs/master/user/main.html), [GDB remote debugging](https://sourceware.org/gdb/current/onlinedocs/gdb.html/Remote-Debugging.html)
- [glibc NEWS](https://sourceware.org/git/?p=glibc.git;a=blob_plain;f=NEWS;hb=HEAD) (kernel version check removed in 2.36); glibc in Debian [12](https://packages.debian.org/bookworm/libc6) and [13](https://packages.debian.org/trixie/libc6)
- [Kernel: exporting headers](https://docs.kernel.org/kbuild/headers_install.html); [Debian 13 release notes](https://www.debian.org/releases/trixie/release-notes/whats-new.html) (64-bit `time_t`)
- [CMake toolchains](https://cmake.org/cmake/help/latest/manual/cmake-toolchains.7.html), [Meson cross compilation](https://mesonbuild.com/Cross-compilation.html), [Autoconf manual](https://www.gnu.org/software/autoconf/manual/autoconf.html) ("Manual Configuration"), [Buildroot manual](https://buildroot.org/downloads/manual/manual.html)
- BeagleBone Black: [board](https://www.beagleboard.org/boards/beaglebone-black), [images](https://www.beagleboard.org/distros), [getting started](https://docs.beagleboard.org/intro/support/getting-started.html). Raspberry Pi 4: [specifications](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/specifications/), [operating systems](https://www.raspberrypi.com/software/operating-systems/)

---

Version 1.2 · 2026-12-02
