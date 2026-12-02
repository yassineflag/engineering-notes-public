# Bootloaders: U-Boot

From power-on to a running kernel: what a bootloader does, how each board boots, U-Boot's environment and boot commands, and how to build and install U-Boot for QEMU, a BeagleBone Black and a Raspberry Pi 4. Second note of the Embedded Linux fundamentals series, after [cross-compilation](../01-cross-compilation-toolchain/cross-compilation-toolchain_v1.2_2026-12-02.md); the [kernel](../03-kernel/) and [root filesystem](../04-rootfs/) notes reuse its SD card.

**Reference environment**

| | |
|---|---|
| Host | Ubuntu 22.04, cross compilers `arm-linux-gnueabihf-` and `aarch64-linux-gnu-` ([toolchain note](../01-cross-compilation-toolchain/cross-compilation-toolchain_v1.2_2026-12-02.md), Lab 0), QEMU 6.2 |
| U-Boot | v2026.10 |
| Targets | QEMU `virt` (32-bit and 64-bit Arm), BeagleBone Black, Raspberry Pi 4 |
| Serial cable | 3.3 V USB-to-serial (for the boards) |
| Workspace | `~/embedded-linux/boot/` |

## Contents

**Lesson**
1. [What a bootloader does](#1-what-a-bootloader-does)
2. [Vocabulary](#2-vocabulary)
3. [Boot chains](#3-boot-chains)
4. [The environment](#4-the-environment)
5. [Starting the kernel: commands and image formats](#5-starting-the-kernel-commands-and-image-formats)
6. [Memory and load addresses](#6-memory-and-load-addresses)
7. [Booting automatically](#7-booting-automatically)
8. [The device tree in the bootloader](#8-the-device-tree-in-the-bootloader)
9. [Products: environment from Linux, A/B updates, verified boot](#9-products-environment-from-linux-ab-updates-verified-boot)

**Lab**
- [Lab 0: Build U-Boot for QEMU](#lab-0-build-u-boot-for-qemu)
- [Lab 1: First boot and the command line](#lab-1-first-boot-and-the-command-line)
- [Lab 2: The environment](#lab-2-the-environment)
- [Lab 3: Boot Linux over TFTP](#lab-3-boot-linux-over-tftp)
- [Lab 4: Boot automatically](#lab-4-boot-automatically)
- [Lab 5: Image formats and a FIT image](#lab-5-image-formats-and-a-fit-image)
- [Lab 6: BeagleBone Black](#lab-6-beaglebone-black)
- [Lab 7: Raspberry Pi 4](#lab-7-raspberry-pi-4)
- [Lab 8: Network boot with an NFS root](#lab-8-network-boot-with-an-nfs-root)
- [Lab 9: The environment from Linux](#lab-9-the-environment-from-linux)
- [Lab 10: Debugging U-Boot with GDB](#lab-10-debugging-u-boot-with-gdb)

[Troubleshooting](#troubleshooting) · [Related notes](#related-notes) · [References](#references)

---

# Lesson

## 1. What a bootloader does

At power-on, DRAM isn't initialized and nothing knows where Linux is stored. The kernel can't start itself. The bootloader:

| Step | Purpose | In U-Boot |
|---|---|---|
| 1. Bring up the hardware | Clocks, DRAM controller, a serial port for messages | The SPL on the BeagleBone Black; the firmware on the Raspberry Pi |
| 2. Load the files | Kernel, device tree, optional initramfs, from SD, eMMC, USB or the network | `load`, `tftp` |
| 3. Prepare the hand-off | Write the command line, RAM size and initramfs location into the device tree | Automatic, from `bootargs` |
| 4. Jump to the kernel | CPU in the state the kernel's boot protocol requires | `bootz`, `booti`, `bootm`, `bootefi` |

After the jump the bootloader is gone; the kernel owns all of RAM, including where U-Boot was.

The bootloader is the first stage you can change on most boards. A silent serial console or a hang right after `Starting kernel ...` is very often a bootloader problem. It is also how you test a kernel without rewriting the SD card, boot over the network, and recover a board. U-Boot is the bootloader of most embedded Linux boards, including both boards here.

## 2. Vocabulary

| Term | Meaning |
|---|---|
| Boot ROM | Code in the SoC, fixed at manufacture. Runs first; loads a small program from a few fixed places |
| SPL | Secondary program loader: a small first stage of U-Boot that fits in on-chip SRAM, initializes DRAM, then loads full U-Boot |
| MLO | File name the AM335x boot ROM looks for on an SD card; contains the SPL |
| U-Boot proper | Full U-Boot with drivers and a command line |
| Firmware (Raspberry Pi) | Closed-source programs from Raspberry Pi Ltd that run before U-Boot or Linux |
| Serial console | The board's UART, reached with a USB-to-serial cable. Usually the only way to talk to the bootloader |
| Environment | U-Boot's `name=value` variables, savable to storage |
| `bootcmd` | Variable run when the autoboot countdown ends |
| `bootargs` | Kernel command line; Linux shows it in `/proc/cmdline` |
| Device tree | Hardware description for the kernel. Source `.dts`, compiled `.dtb` |
| Load address | RAM address a file is copied to before use |
| zImage / Image | Kernel image: self-decompressing on 32-bit Arm, uncompressed `Image` on 64-bit Arm |
| initramfs (initrd) | Small filesystem loaded into RAM with the kernel, used before or instead of a disk root |
| TFTP | Minimal file transfer protocol; U-Boot loads files from the PC with it |
| defconfig | U-Boot configuration for one board, e.g. `am335x_evm_defconfig` |

## 3. Boot chains

```
BeagleBone Black              Raspberry Pi 4                  QEMU virt
────────────────              ──────────────                  ─────────
Boot ROM in the AM3358        Boot ROM in the BCM2711         QEMU puts u-boot.bin in
  │ finds MLO on SD or eMMC     │ runs the bootloader stored    emulated flash, a device
  ▼                             │ in an EEPROM on the board     tree in RAM, and starts
SPL (MLO), in on-chip SRAM      ▼                               the CPU at address 0
  │ initializes DRAM          EEPROM bootloader                    │
  │ loads u-boot.img            │ reads the SD card's              │
  ▼                             │ FAT partition                    │
U-Boot                          ▼                                  │
  │ loads kernel and DTB      GPU firmware (start4.elf)            │
  ▼                             │ reads config.txt, cmdline.txt    │
Linux                           │ loads the DTB and the kernel     ▼
                                ▼                               U-Boot
                              Linux, or U-Boot then Linux          │
                                                                   ▼
                                                                Linux
```

| | BeagleBone Black | Raspberry Pi 4 | QEMU `virt` |
|---|---|---|---|
| First replaceable code | `MLO` (SPL) | `config.txt` and the kernel file | `u-boot.bin` |
| DRAM initialized by | The SPL | The firmware | Nobody: emulated RAM works at once |
| U-Boot stored as | `MLO` + `u-boot.img` on the SD card's FAT partition, or in eMMC | `u-boot.bin` on the FAT boot partition, loaded by the firmware as if it were the kernel | Emulated flash |
| Device tree from | A `.dtb` file U-Boot loads | The firmware: `bcm2711-rpi-4-b.dtb` plus overlays | Generated by QEMU |
| U-Boot defconfig | `am335x_evm_defconfig` | `rpi_4_defconfig` | `qemu_arm_defconfig` / `qemu_arm64_defconfig` |
| Kernel start command | `bootz` | `booti` | `bootz` (32-bit) / `booti` (64-bit) |
| Serial console | J1 header, 115200 baud | GPIO 14/15 (pins 8/10), 115200 baud | The terminal |

**The Raspberry Pi 4 doesn't need U-Boot**: its firmware starts Linux directly, and Raspberry Pi OS does that by default. U-Boot adds a command line, network boot, boot scripts, A/B updates, and the same boot flow as other boards.

**QEMU `virt` is a generic Arm machine**, not an emulated AM3358 or BCM2711. It shows U-Boot's commands, environment and kernel hand-off. It can't test a board's SPL, DRAM, SD card or serial wiring.

## 4. The environment

U-Boot's variables control everything it does. They live in RAM and can be saved to storage: a file on the boot FAT partition (`uboot.env`), a raw area of eMMC or flash, or, in QEMU, a second emulated flash.

| Command | Effect |
|---|---|
| `printenv [name ...]` | Show all variables, or the ones named |
| `setenv name value` | Set a variable. **With no value, delete it** |
| `run name` | Execute the commands stored in a variable |
| `saveenv` | Save all variables to storage |
| `env default -a` | Back to the built-in defaults (in RAM until `saveenv`) |
| `env import -t ADDR SIZE` | Import `name=value` text from memory (used for `uEnv.txt`) |

- **Quoting.** `setenv a 'echo ${kernel_addr_r}'` stores the text `${kernel_addr_r}`, expanded when `a` runs. Without single quotes it's expanded immediately.
- **Shell.** U-Boot's shell (hush) is a small `sh`: `;`, `&&`, `||`, `if test ...; then ...; fi`, `for`.
- **Numbers are hexadecimal**, with or without `0x`: `md 1000` reads address `0x1000`.
- **First boot** prints `*** Warning - bad CRC, using default environment`: nothing saved yet. Normal.
- **Power loss during `saveenv`** corrupts the saved copy and U-Boot falls back to defaults. `CONFIG_ENV_REDUNDANT` (`CONFIG_SYS_REDUNDAND_ENVIRONMENT` in older releases) keeps two copies written alternately. Products should enable it.

## 5. Starting the kernel: commands and image formats

| Command | Boots |
|---|---|
| `bootz KERNEL INITRD:SIZE FDT` | 32-bit Arm zImage |
| `booti KERNEL INITRD:SIZE FDT` | 64-bit Arm Image (or `Image.gz` when `kernel_comp_addr_r` and `kernel_comp_size` are set) |
| `bootm ADDR` | Legacy uImage, or a FIT image |
| `bootefi ADDR [FDT]` | An EFI program: GRUB, or a kernel through its EFI stub |

`-` in the `INITRD` position means no initramfs. The initramfs needs its size (`${ramdisk_addr_r}:${filesize}`) unless it has a legacy U-Boot header. `filesize` is set by the last `load` or `tftp`, which is why the initramfs is loaded last.

Before jumping, `bootz` and `booti` check the image header, relocate the device tree and initramfs to a safe area, write `bootargs` and the initramfs location into the device tree's `/chosen` node, and shut down U-Boot's devices.

| Format | Identified by | Command | Produced by |
|---|---|---|---|
| zImage | 32-bit Arm; bytes `18 28 6f 01` at offset `0x24` | `bootz` | Kernel build: `arch/arm/boot/zImage` |
| Image | 64-bit Arm; text `ARMd` at offset `0x38` | `booti` | Kernel build: `arch/arm64/boot/Image` |
| Image.gz | Compressed Image | `booti` with `kernel_comp_addr_r`, `kernel_comp_size` | Kernel build |
| uImage | 64-byte U-Boot header, starts with `27 05 19 56` | `bootm` | `mkimage -T kernel`; older guides |
| FIT (`.itb`) | A device tree containing files; starts with `d0 0d fe ed` | `bootm` | `mkimage -f` |

**FIT** (flattened image tree) packs kernel, one or more device trees and initramfs in one file, with a hash per part and optional signatures. It's the format for products: the parts can't get mixed up and the file can be verified ([section 9](#9-products-environment-from-linux-ab-updates-verified-boot), [Lab 5](#lab-5-image-formats-and-a-fit-image)).

## 6. Memory and load addresses

Each default environment defines safe load addresses (`_r`: in RAM). Values from U-Boot v2026.10:

| Variable | Use | QEMU `virt` | BeagleBone Black | Raspberry Pi 4 |
|---|---|---|---|---|
| RAM start | | `0x40000000` | `0x80000000` | `0x00000000` |
| `kernel_addr_r` | Kernel | `0x40400000` | `0x82000000` | `0x00080000` |
| `fdt_addr_r` | DTB loaded from a file | not set | `0x88000000` | `0x05600000` |
| `fdt_addr` | DTB provided by a previous stage | `0x40000000` (QEMU) | not set | set at boot (firmware) |
| `ramdisk_addr_r` | initramfs | `0x44000000` | `0x88080000` | `0x05700000` |
| `scriptaddr` | Boot script | `0x40200000` | `0x80000000` | `0x05400000` |

- **Loads aren't checked against each other.** On the BeagleBone Black the DTB slot at `0x88000000` has 512 KiB before the initramfs, plenty for a `.dtb`. A file larger than the gap to the next address is silently overwritten by the next load: compare `filesize` with the gap.
- **The kernel isn't at the start of RAM** because a zImage decompresses itself near the start of RAM; `0x82000000` leaves 32 MiB below it.
- **U-Boot relocates itself to the top of RAM** and refuses loads over that area (`** Reading file would overwrite reserved memory **`).
- **`bootm_size`** bounds where the DTB and initramfs are relocated before the jump: the BeagleBone's `0x10000000` keeps them in the first 256 MiB (below `0x90000000`), reachable early by the kernel.

## 7. Booting automatically

| Method | Where the commands live | Change by |
|---|---|---|
| `bootcmd` | The environment | `setenv` + `saveenv` |
| Boot script `boot.scr` | A file: commands wrapped by `mkimage` with a checksum header | Edit `boot.cmd`, rerun `mkimage` |
| Standard boot | Files that distributions and build systems install | Editing those files |

**Standard boot** is the default `bootcmd` (`bootflow scan -lb`): U-Boot scans the devices in `boot_targets` and boots the first thing it recognizes:

| It looks for | Written by |
|---|---|
| `extlinux/extlinux.conf` in `/` or `/boot/` | Distributions, Buildroot, Yocto (format from Syslinux) |
| `boot.scr` | You |
| An EFI program, e.g. `EFI/BOOT/BOOTAA64.EFI` | UEFI-booting distributions |

Some boards, including `am335x_evm`, still start the older `run distro_bootcmd`, which searches for the same files.

`extlinux.conf`:

```
label linux
    kernel /zImage
    fdt /am335x-boneblack.dtb
    initrd /initrd.gz
    append console=ttyS0,115200n8 root=/dev/mmcblk0p2 rw rootwait
```

`fdtoverlays /my-overlay.dtbo` adds overlays; several `label` blocks give a boot menu.

**`uEnv.txt`.** Many BeagleBone guides and BeagleBoard.org's images use a `uEnv.txt` file with a `uenvcmd` variable. Mainline `am335x_evm` in v2026.10 doesn't read it. Use `extlinux.conf` or `boot.scr`, or import it explicitly: `load mmc 0:1 ${loadaddr} uEnv.txt; env import -t ${loadaddr} ${filesize}; run uenvcmd`.

## 8. The device tree in the bootloader

U-Boot edits the DTB before starting the kernel: `bootargs` and the initramfs location in `/chosen`, the real RAM size in `/memory`, MAC addresses. The `fdt` command reads and changes it:

```
=> fdt addr ${fdt_addr}
=> fdt print /chosen
chosen {
	...
	stdout-path = "/pl011@9000000";
};
```

`stdout-path` names the console UART; a bare `earlycon` on the kernel command line uses it ([kernel note](../03-kernel/), early console).

**Overlays** are device tree fragments applied on top of the board's tree, for a cape or a sensor:

```
load mmc 0:1 ${fdt_addr_r} am335x-boneblack.dtb
fdt addr ${fdt_addr_r}
fdt resize 8192
load mmc 0:1 ${fdtoverlay_addr_r} my-sensor.dtbo
fdt apply ${fdtoverlay_addr_r}
```

`fdt resize` makes room for new nodes. The base `.dtb` and the overlay must both be compiled with symbols (`dtc -@`), or `fdt apply` fails. On the Raspberry Pi, keep using `dtoverlay=` in `config.txt`: the firmware applies overlays before U-Boot runs, and U-Boot passes the result on.

## 9. Products: environment from Linux, A/B updates, verified boot

**The environment from Linux.** `fw_printenv` and `fw_setenv` (package `libubootenv-tool`, `u-boot-tools` on older releases) read and write the saved environment. `/etc/fw_env.config` gives its location and size, and **the size must equal U-Boot's `CONFIG_ENV_SIZE`** (`0x4000` in `rpi_4_defconfig`, `0x20000` for `am335x_evm`), or the CRC doesn't match ([Lab 9](#lab-9-the-environment-from-linux)).

**Falling back after a bad update.** `bootcount` increases at every boot; Linux resets it once the system is known good. Above `bootlimit`, U-Boot runs `altbootcmd` instead of `bootcmd`. With two system copies, A and B, an update writes the inactive one and switches `bootcmd`; if the new system fails to reset `bootcount` several times, `altbootcmd` boots the old one. RAUC, SWUpdate and Mender drive U-Boot this way. On the BeagleBone Black, `bootcount` is kept in an RTC scratch register, which survives a reset. The A/B layout itself is in the [root filesystem note](../04-rootfs/).

**Verified boot.** U-Boot can refuse a FIT image not signed with your key: the image is signed with a private key, and U-Boot checks it against the public key in its own control device tree (`CONFIG_FIT_SIGNATURE`; check it in `.config`). U-Boot documents a [complete BeagleBone Black example](https://docs.u-boot.org/en/latest/usage/fit/beaglebone_vboot.html).

It only protects anything if U-Boot itself can't be replaced, which requires the boot ROM to verify the first stage. The general-purpose AM3358 on the BeagleBone Black doesn't; TI's high-security parts do, and the Raspberry Pi 4 has its own signed-boot scheme. In a product, also prevent interrupting autoboot: `CONFIG_AUTOBOOT_KEYED` requires a secret string, and disabling `CONFIG_CMDLINE` removes the command line.

---

# Lab

## Lab 0: Build U-Boot for QEMU

On the host:

```bash
sudo apt install bc bison flex device-tree-compiler libssl-dev libgnutls28-dev \
    python3-dev python3-setuptools python3-pyelftools swig uuid-dev \
    u-boot-tools qemu-system-arm wget
mkdir -p ~/embedded-linux/boot
cd ~/embedded-linux/boot
git clone --depth 1 -b v2026.10 https://git.u-boot-project.org/u-boot/u-boot.git
```

U-Boot releases every three months; v2026.10 is from October 2026. The project's repository moved from `source.denx.de` to `git.u-boot-project.org` in 2026, and older guides still give the old address. `qemu-system-arm` installs both `qemu-system-arm` and `qemu-system-aarch64`.

Build for the 32-bit QEMU machine:

```bash
cd ~/embedded-linux/boot/u-boot
make CROSS_COMPILE=arm-linux-gnueabihf- O=../build-qemu-arm qemu_arm_defconfig
make CROSS_COMPILE=arm-linux-gnueabihf- O=../build-qemu-arm -j$(nproc)
```

And for the 64-bit one:

```bash
make CROSS_COMPILE=aarch64-linux-gnu- O=../build-qemu-arm64 qemu_arm64_defconfig
make CROSS_COMPILE=aarch64-linux-gnu- O=../build-qemu-arm64 -j$(nproc)
```

| Part | Role |
|---|---|
| `CROSS_COMPILE=` | Toolchain prefix, as for the kernel. The defconfig selects the architecture |
| `qemu_arm_defconfig` | Writes `.config` with this board's options |
| `O=../build-qemu-arm` | Output directory: the source stays clean, one directory per configuration |

| Output | What it is |
|---|---|
| `u-boot.bin` | Raw binary the machine runs. **This is what you install** |
| `u-boot` | Same program as an ELF file with symbols, for GDB ([Lab 10](#lab-10-debugging-u-boot-with-gdb)) |

`make CROSS_COMPILE=arm-linux-gnueabihf- O=../build-qemu-arm menuconfig` changes options, with the same menus as the kernel.

**U-Boot doesn't use a C library.** It runs before any operating system, so the glibc rule of the toolchain note doesn't apply: any recent cross compiler for the right architecture builds it.

## Lab 1: First boot and the command line

`~/embedded-linux/boot/run-qemu-arm.sh`:

```sh
#!/bin/sh
# U-Boot on QEMU's 32-bit virt machine; extra QEMU options are passed through
cd ~/embedded-linux/boot
[ -f envstore-arm.img ] || truncate -s 64M envstore-arm.img
mkdir -p tftp-arm
exec qemu-system-arm -M virt -m 1G -nographic \
    -bios build-qemu-arm/u-boot.bin \
    -drive if=pflash,format=raw,index=1,file=envstore-arm.img \
    -nic user,model=e1000,tftp=tftp-arm "$@"
```

`~/embedded-linux/boot/run-qemu-arm64.sh` is the same with `qemu-system-aarch64 -M virt -cpu cortex-a72`, `build-qemu-arm64`, `envstore-arm64.img` and `tftp-arm64`.

| Option | Role |
|---|---|
| `-M virt` | QEMU's generic Arm machine |
| `-cpu cortex-a72` | 64-bit only: `qemu-system-aarch64` otherwise starts a 32-bit Cortex-A15. The 32-bit `virt` machine can't emulate the BeagleBone's Cortex-A8 and keeps its Cortex-A15 default |
| `-m 1G` | 1 GiB of RAM |
| `-nographic` | The serial port is the terminal. **Ctrl-A, then X, quits** |
| `-bios u-boot.bin` | Puts U-Boot in emulated flash at address 0 and starts the CPU there, like a boot ROM |
| `-drive if=pflash,index=1,...` | Second flash chip backed by `envstore-arm.img`, where `saveenv` writes |
| `-nic user,model=e1000,tftp=tftp-arm` | Network card; QEMU's built-in DHCP server and a TFTP server for the `tftp-arm` directory |

```bash
chmod +x ~/embedded-linux/boot/run-qemu-arm.sh
~/embedded-linux/boot/run-qemu-arm.sh
```

Press a key during the countdown to reach the prompt:

```
U-Boot 2026.10 (...)

DRAM:  1 GiB
...
Loading Environment from Flash... *** Warning - bad CRC, using default environment
...
Hit any key to stop autoboot:  0
=>
```

If the countdown is missed, U-Boot finds nothing to boot and shows the prompt anyway.

| Command | Shows |
|---|---|
| `version` | U-Boot version and the toolchain that built it |
| `bdinfo` | Board information: DRAM starts at `0x40000000` on `virt`; `relocaddr` is where U-Boot moved itself, near the top of RAM |
| `md.b 40000000 4` | Memory display: `d0 0d fe ed`, the magic of the device tree QEMU placed at the start of RAM |
| `help`, `help bootz` | Command list, help for one command |
| `reset` | Restart |

## Lab 2: The environment

In QEMU (32-bit):

```
=> printenv kernel_addr_r fdt_addr ramdisk_addr_r
kernel_addr_r=0x40400000
fdt_addr=0x40000000
ramdisk_addr_r=0x44000000
=> printenv bootcmd
bootcmd=bootflow scan -lb
=> setenv hello 'echo kernel goes to ${kernel_addr_r}'
=> run hello
kernel goes to 0x40400000
=> setenv hello
=> setenv bootdelay 5
=> saveenv
Saving Environment to Flash... ... OK
```

Quit (Ctrl-A, X) and start again: `Loading Environment from Flash... OK`, and a 5-second countdown. Delete `envstore-arm.img` to start over.

## Lab 3: Boot Linux over TFTP

Until the [kernel note](../03-kernel/) builds a kernel, use Debian's installer kernel and initramfs, which support QEMU `virt` and the BeagleBone Black:

```bash
cd ~/embedded-linux/boot
wget -O tftp-arm/kernel https://deb.debian.org/debian/dists/trixie/main/installer-armhf/current/images/netboot/vmlinuz
wget -O tftp-arm/initrd.gz https://deb.debian.org/debian/dists/trixie/main/installer-armhf/current/images/netboot/initrd.gz
mkdir -p tftp-arm64
wget -O tftp-arm64/kernel https://deb.debian.org/debian/dists/trixie/main/installer-arm64/current/images/netboot/debian-installer/arm64/linux
wget -O tftp-arm64/initrd.gz https://deb.debian.org/debian/dists/trixie/main/installer-arm64/current/images/netboot/debian-installer/arm64/initrd.gz
```

Start `run-qemu-arm.sh`, stop the countdown, and:

```
=> setenv autoload no
=> dhcp
DHCP client bound to address 10.0.2.15 (...)
=> setenv serverip 10.0.2.2
=> tftp ${kernel_addr_r} kernel
Load address: 0x40400000
Loading: ####...
Bytes transferred = ...
=> tftp ${ramdisk_addr_r} initrd.gz
=> setenv bootargs console=ttyAMA0
=> bootz ${kernel_addr_r} ${ramdisk_addr_r}:${filesize} ${fdt_addr}
...
Starting kernel ...

[    0.000000] Booting Linux on physical CPU 0x0
```

The Debian installer then asks for a language. For the 64-bit machine (`run-qemu-arm64.sh`), use `booti` instead of `bootz`.

| Step | Role |
|---|---|
| `setenv autoload no` | Otherwise `dhcp` also downloads a file named by the DHCP server |
| `dhcp` | QEMU's DHCP server: the guest is `10.0.2.15`, the host `10.0.2.2` |
| `setenv serverip 10.0.2.2` | QEMU's TFTP server, serving `tftp-arm/` |
| `tftp ADDR FILE` | Copy a file to RAM; sets `filesize` |
| `console=ttyAMA0` | Linux's name for `virt`'s PL011 serial port |
| `${fdt_addr}` | The device tree QEMU generated |

## Lab 4: Boot automatically

### bootcmd

```
=> setenv netboot 'setenv autoload no; dhcp; setenv serverip 10.0.2.2; tftp ${kernel_addr_r} kernel; tftp ${ramdisk_addr_r} initrd.gz; setenv bootargs console=ttyAMA0; bootz ${kernel_addr_r} ${ramdisk_addr_r}:${filesize} ${fdt_addr}'
=> setenv bootcmd 'run netboot'
=> saveenv
=> reset
```

Linux now starts after the countdown. To undo: `env default -a`, `saveenv`.

### Boot script

`~/embedded-linux/boot/tftp-arm/boot.cmd`:

```sh
echo "== boot.cmd: loading Linux over TFTP"
setenv bootargs console=ttyAMA0
tftp ${kernel_addr_r} kernel
tftp ${ramdisk_addr_r} initrd.gz
bootz ${kernel_addr_r} ${ramdisk_addr_r}:${filesize} ${fdt_addr}
```

Wrap it on the host:

```bash
cd ~/embedded-linux/boot/tftp-arm
mkimage -A arm -O linux -T script -C none -n "QEMU netboot" -d boot.cmd boot.scr
```

`mkimage` reports `Image Type: ARM Linux Script (uncompressed)`. Then in U-Boot:

```
=> setenv bootcmd 'setenv autoload no; dhcp; setenv serverip 10.0.2.2; tftp ${scriptaddr} boot.scr; source ${scriptaddr}'
=> saveenv
=> reset
...
## Executing script at 40200000
== boot.cmd: loading Linux over TFTP
```

Edit `boot.cmd`, rerun `mkimage`, restart: no `saveenv`. For 64-bit, write `booti` in `boot.cmd` and use `mkimage -A arm64`.

### Standard boot

```
=> printenv boot_targets
boot_targets=qfw usb scsi virtio nvme dhcp
```

The BeagleBone Black boots this way from an `extlinux.conf` in [Lab 6](#lab-6-beaglebone-black).

## Lab 5: Image formats and a FIT image

Check the kernels from Lab 3:

```console
$ cd ~/embedded-linux/boot
$ od -A x -t x1z -j 0x24 -N 4 tftp-arm/kernel
000024 18 28 6f 01                                      >.(o.<
000028
$ od -A x -t x1z -j 0x38 -N 4 tftp-arm64/kernel
000038 41 52 4d 64                                      >ARMd<
00003c
```

A FIT image for the BeagleBone Black, `bbb.its`, in a directory holding `kernel`, `am335x-boneblack.dtb` and `initrd.gz`:

```dts
/dts-v1/;

/ {
    description = "BeagleBone Black: kernel, device tree, initramfs";
    #address-cells = <1>;

    images {
        kernel {
            data = /incbin/("kernel");
            type = "kernel_noload";
            arch = "arm";
            os = "linux";
            compression = "none";
            load = <0>;
            entry = <0>;
            hash { algo = "sha256"; };
        };
        fdt {
            data = /incbin/("am335x-boneblack.dtb");
            type = "flat_dt";
            arch = "arm";
            compression = "none";
            hash { algo = "sha256"; };
        };
        initrd {
            data = /incbin/("initrd.gz");
            type = "ramdisk";
            arch = "arm";
            os = "linux";
            compression = "none";
            hash { algo = "sha256"; };
        };
    };

    configurations {
        default = "bbb";
        bbb {
            kernel = "kernel";
            fdt = "fdt";
            ramdisk = "initrd";
        };
    };
};
```

`kernel_noload` runs the zImage where it sits in the loaded file: a zImage runs from any address.

```bash
mkimage -f bbb.its bbb.itb
mkimage -l bbb.itb
```

In U-Boot:

```
=> load mmc 0:1 ${loadaddr} bbb.itb
=> setenv bootargs console=ttyS0,115200n8
=> bootm ${loadaddr}
```

## Lab 6: BeagleBone Black

### Serial console

Use a USB-to-serial cable with **3.3 V** signals (e.g. FTDI TTL-232R-3V3). **A 5 V or RS-232 cable can damage the board.** Connect GND to GND, cable TX to board RX, cable RX to board TX; leave the cable's power wire unconnected.

| | BeagleBone Black | Raspberry Pi 4 |
|---|---|---|
| Header | J1, 6 pins, next to P9 | 40-pin header |
| GND | Pin 1 (dot) | Pin 6 |
| Board RX (cable TX) | Pin 4 | Pin 10, GPIO 15 |
| Board TX (cable RX) | Pin 5 | Pin 8, GPIO 14 |

On the host:

```bash
sudo apt install picocom
sudo usermod -aG dialout $USER      # log out and in again
picocom -b 115200 /dev/ttyUSB0      # Ctrl-A, Ctrl-X quits
```

### Build

```bash
cd ~/embedded-linux/boot/u-boot
make CROSS_COMPILE=arm-linux-gnueabihf- O=../build-bbb am335x_evm_defconfig
make CROSS_COMPILE=arm-linux-gnueabihf- O=../build-bbb -j$(nproc)
ls ../build-bbb/MLO ../build-bbb/u-boot.img
```

`MLO` is the SPL with the header the boot ROM expects. `u-boot.img` is U-Boot proper, with the device trees of the supported BeagleBones so one build runs on all of them.

### The SD card

This layout is used by the whole series: partition 1 for the bootloader, kernel and DTB, partition 2 for the root filesystem ([kernel](../03-kernel/) and [root filesystem](../04-rootfs/) notes).

| Partition | Start | Size | Type | Content |
|---|---|---|---|---|
| 1 | 1 MiB (sector 2048) | 256 MiB | FAT32 (`0x0c`), bootable flag | `MLO`, `u-boot.img`, kernel, DTB, `extlinux/`, `uboot.env` |
| 2 | after p1 | rest of the card | Linux (`0x83`), ext4 | Root filesystem |

The AM335x boot ROM looks for `MLO` on a FAT partition with the bootable flag set. **Everything on the card is erased.** Find its device name with `lsblk` (here `/dev/sdX`):

```bash
sudo sfdisk /dev/sdX <<'EOF'
label: dos
start=2048, size=256MiB, type=c, bootable
type=83
EOF
sudo mkfs.vfat -F 32 -n BOOT /dev/sdX1
sudo mkfs.ext4 -L rootfs /dev/sdX2
```

Copy U-Boot, plus Debian's installer kernel, initramfs and BeagleBone device tree for a first test:

```bash
cd ~/embedded-linux/boot
wget https://deb.debian.org/debian/dists/trixie/main/installer-armhf/current/images/device-tree/am335x-boneblack.dtb
sudo mkdir -p /mnt/boot
sudo mount /dev/sdX1 /mnt/boot
sudo cp build-bbb/MLO /mnt/boot/
sudo cp build-bbb/u-boot.img /mnt/boot/
sudo cp tftp-arm/kernel tftp-arm/initrd.gz am335x-boneblack.dtb /mnt/boot/
sudo umount /mnt/boot
```

Copying `MLO` first is a habit from older TI chips whose ROM needed it early in the FAT; it costs nothing.

### Boot from the card

The board boots from eMMC by default. **Hold S2** (the button near the microSD slot) while applying power, then release it. In picocom:

```
U-Boot SPL 2026.10 (...)
...
U-Boot 2026.10 (...)
...
Model: TI AM335x BeagleBone Black
DRAM:  512 MiB
...
Hit any key to stop autoboot:  2
=>
```

The `U-Boot SPL` line proves the boot ROM found `MLO`. An older version or date means the board booted from eMMC: hold S2 again.

Boot by hand:

```
=> run findfdt
=> printenv board_name fdtfile
board_name=A335BNLT
fdtfile=am335x-boneblack.dtb
=> ls mmc 0:1
=> load mmc 0:1 ${kernel_addr_r} kernel
=> load mmc 0:1 ${fdt_addr_r} ${fdtfile}
=> load mmc 0:1 ${ramdisk_addr_r} initrd.gz
=> setenv bootargs console=ttyS0,115200n8
=> bootz ${kernel_addr_r} ${ramdisk_addr_r}:${filesize} ${fdt_addr_r}
...
Starting kernel ...
```

| Detail | Why |
|---|---|
| `run findfdt` | Sets `fdtfile` from the board ID in the board's EEPROM. The default `bootcmd` runs it, so it's unset after stopping the countdown |
| `mmc 0:1` | Device 0, partition 1. MMC 0 is the SD card, MMC 1 the eMMC |
| `${fdt_addr_r}` | Here the DTB comes from a file, unlike QEMU |
| `ttyS0` | Linux's name for UART0 with the 8250 driver. U-Boot's `console` variable still says `ttyO0`, the name of the old `omap-serial` driver |

### Boot automatically

`/extlinux/extlinux.conf` on partition 1:

```
label debian-installer
    kernel /kernel
    fdt /am335x-boneblack.dtb
    initrd /initrd.gz
    append console=ttyS0,115200n8
```

At the next boot the default `bootcmd` finds it:

```
Found /extlinux/extlinux.conf
Retrieving file: /extlinux/extlinux.conf
1:	debian-installer
Retrieving file: /kernel
...
Starting kernel ...
```

`saveenv` on this board writes `uboot.env` on the FAT partition.

## Lab 7: Raspberry Pi 4

Build on the host and copy to Raspberry Pi OS (set up in the [toolchain note](../01-cross-compilation-toolchain/cross-compilation-toolchain_v1.2_2026-12-02.md), Lab 1):

```bash
cd ~/embedded-linux/boot/u-boot
make CROSS_COMPILE=aarch64-linux-gnu- O=../build-pi4 rpi_4_defconfig
make CROSS_COMPILE=aarch64-linux-gnu- O=../build-pi4 -j$(nproc)
scp ../build-pi4/u-boot.bin <user>@raspberrypi.local:
```

On the Pi (the FAT boot partition is mounted at `/boot/firmware`):

```bash
sudo cp u-boot.bin /boot/firmware/
sudo cp /boot/firmware/config.txt /boot/firmware/config.txt.orig
```

Append to `/boot/firmware/config.txt`:

```ini
[all]
enable_uart=1
arm_64bit=1
kernel=u-boot.bin
```

`kernel=u-boot.bin` makes the firmware start U-Boot instead of Linux; `enable_uart=1` enables the serial port on pins 8 and 10; `arm_64bit=1` starts the CPU in 64-bit mode, which `rpi_4_defconfig` needs. `sudo reboot`, then in picocom stop the countdown. This build's prompt is `U-Boot>`.

```
U-Boot> fatls mmc 0:1
U-Boot> load mmc 0:1 ${kernel_addr_r} kernel8.img
U-Boot> booti ${kernel_addr_r} - ${fdt_addr}
```

Raspberry Pi OS boots to its login prompt.

| Detail | Why |
|---|---|
| `kernel8.img` | Raspberry Pi OS's 64-bit kernel. If compressed, `booti` decompresses it using `kernel_comp_addr_r` and `kernel_comp_size`, set in the Pi's default environment |
| `-` | No initramfs: the kernel mounts the SD card itself |
| `${fdt_addr}` | The DTB prepared by the **firmware**, with overlays and `cmdline.txt`. With `bootargs` empty, U-Boot keeps that command line |

Make it automatic with a boot script, which standard boot finds on the boot partition. On the host, `boot.cmd`:

```sh
load mmc 0:1 ${kernel_addr_r} kernel8.img
booti ${kernel_addr_r} - ${fdt_addr}
```

```bash
mkimage -A arm64 -O linux -T script -C none -d boot.cmd boot.scr
scp boot.scr <user>@raspberrypi.local:
ssh <user>@raspberrypi.local sudo cp boot.scr /boot/firmware/
```

Kernel updates from Raspberry Pi OS replace `kernel8.img`, and the script loads the new one. **To undo**, restore `config.txt.orig`, from the PC by mounting the card's first partition if the Pi no longer boots.

## Lab 8: Network boot with an NFS root

The board loads kernel and DTB over TFTP, and the kernel mounts its root filesystem from the PC over NFS: no SD card rewriting while iterating. On the host:

```bash
sudo apt install tftpd-hpa nfs-kernel-server
sudo cp zImage am335x-boneblack.dtb /srv/tftp/
sudo mkdir -p /srv/nfs/bbb
echo '/srv/nfs/bbb *(rw,sync,no_subtree_check,no_root_squash)' | sudo tee -a /etc/exports
sudo exportfs -ra
```

`/srv/tftp` is the directory `tftpd-hpa` serves. `zImage` comes from the [kernel note](../03-kernel/) and the contents of `/srv/nfs/bbb` from the [root filesystem note](../04-rootfs/).

The BeagleBone's default environment has a `netboot` variable: `dhcp`, `tftp` of `${bootfile}` and `${fdtfile}`, then `bootz` with an NFS root. With the Ethernet port on the network and the PC at `192.168.0.10`:

```
=> run findfdt
=> setenv console ttyS0,115200n8
=> setenv serverip 192.168.0.10
=> setenv bootfile zImage
=> setenv rootpath /srv/nfs/bbb
=> run netboot
Booting from network ...
```

The kernel needs the Ethernet driver and NFS root support built in (`=y`), since it mounts the root before any module can load. A DHCP server that announces another TFTP server replaces `serverip`: check with `printenv serverip`.

## Lab 9: The environment from Linux

On a Raspberry Pi running U-Boot (environment in `uboot.env` on the boot partition), `/etc/fw_env.config`:

```
# File or device          Offset    Size
/boot/firmware/uboot.env  0x0000    0x4000
```

```bash
sudo apt install libubootenv-tool
fw_printenv bootdelay
sudo fw_setenv bootdelay 5
```

Find the size in the U-Boot build: `grep CONFIG_ENV_SIZE ~/embedded-linux/boot/build-pi4/.config`.

## Lab 10: Debugging U-Boot with GDB

**More messages.** Add `#define DEBUG` at the top of a source file, before its `#include` lines, and rebuild: that file's `debug()` calls print.

**GDB on QEMU.** `-s` starts QEMU's GDB server on port 1234; `-S` holds the CPU until the debugger continues. On the host (`sudo apt install gdb-multiarch`):

```bash
# terminal 1
~/embedded-linux/boot/run-qemu-arm.sh -s -S
# terminal 2
cd ~/embedded-linux/boot
gdb-multiarch build-qemu-arm/u-boot -ex 'target remote :1234'
```

**U-Boot relocates itself** early in boot, so after relocation the ELF symbols no longer match the running addresses. Get the new base from `relocaddr` (`bdinfo`), or from global data, pointed to by `r9` on 32-bit Arm (`x18` on 64-bit), then reload the symbols there:

```
(gdb) p/x (*(struct global_data *)$r9)->relocaddr
$1 = 0x7f...
(gdb) symbol-file
(gdb) add-symbol-file build-qemu-arm/u-boot 0x7f...
```

Breakpoints and backtraces then work. Details in U-Boot's [GDB guide](https://docs.u-boot.org/en/latest/develop/gdb.html).

---

## Troubleshooting

Find the last stage that worked: nothing at all, the `U-Boot SPL` line, the U-Boot prompt, or `Starting kernel ...`.

| Symptom | Likely cause | Action |
|---|---|---|
| Nothing on the serial console | TX/RX not crossed, GND missing, wrong speed, wrong `/dev/ttyUSB*` | Swap TX and RX; `-b 115200`; `dmesg` after plugging the cable |
| Pi: no serial output, HDMI shows the rainbow screen | `enable_uart=1` missing, or `kernel=` names a missing file | Check `config.txt` from the PC |
| BBB: U-Boot banner with an old version or date | Booted from eMMC | Hold S2 while applying power |
| BBB: nothing at all, even with S2 | `MLO` not found: partition not FAT or not bootable | `sudo fdisk -l /dev/sdX`: `*` under Boot |
| BBB: `U-Boot SPL` line, then an error | SPL can't find `u-boot.img` | File name; both files from the same build |
| `Unknown command 'bootz' - try 'help'` | Command not enabled in this configuration | `menuconfig`, or a command `help` lists |
| `zimage: Bad magic!` | Not a zImage at that address: failed load, wrong file, or a 64-bit Image | Check `filesize`; `booti` for 64-bit |
| `Bad Linux ARM64 Image magic!` | zImage, compressed Image without `kernel_comp_addr_r`, or wrong file | Matching command and file ([section 5](#5-starting-the-kernel-commands-and-image-formats)) |
| `Wrong Ramdisk Image Format` | initramfs passed without its size | `${ramdisk_addr_r}:${filesize}`, `filesize` from the initramfs load |
| `Starting kernel ...` then nothing | Wrong `console=` for this kernel, wrong DTB | `ttyAMA0` on QEMU, `ttyS0` on the BBB; add `earlycon` ([kernel note](../03-kernel/)) |
| `Kernel panic - not syncing: VFS: Unable to mount root fs` | No initramfs and wrong or missing `root=`, or no driver for the disk | `bootargs`; [kernel note](../03-kernel/) |
| `*** Warning - bad CRC, using default environment` | Nothing saved yet, or saved copy erased | Normal on first boot; `saveenv` |
| `saveenv` fails in QEMU | Started without `-drive if=pflash,index=1` | Use `run-qemu-arm.sh` |
| `Retry count exceeded; starting again` in `tftp`/`dhcp` | No answer from the server | `printenv serverip ipaddr`; cable; host firewall |
| `TFTP error: 'File not found' (1)` | File not in the TFTP directory, or name differs | Names are case-sensitive |
| `** Reading file would overwrite reserved memory **` | Load address inside U-Boot's relocated area | Use the `*_addr_r` variables ([section 6](#6-memory-and-load-addresses)) |
| `** Bad device specification mmc 2 **` | No such device or partition | `mmc list`, `part list mmc 0` |
| BBB: `WARNING: Could not determine device tree to use` | `fdtfile` is `undefined` | `run findfdt`, or `setenv fdtfile am335x-boneblack.dtb` |
| BBB: `uEnv.txt` ignored | Mainline U-Boot doesn't read it | [Section 7](#7-booting-automatically) |
| Reboot loop | `bootcmd` fails or boots a crashing kernel | Stop the countdown; fix or reset the variables |

## Related notes

- Building the kernel and device trees (`zImage`, `Image`, `.dtb`), the command line, early console: [kernel](../03-kernel/).
- Root filesystems, initramfs, NFS root, A/B layout: [root filesystem](../04-rootfs/).
- U-Boot built as part of a whole system: [Buildroot](../../linux-build-systems/buildroot/), [Yocto](../../linux-build-systems/yocto/).
- Not covered: Trusted Firmware-A and OP-TEE (run before U-Boot on many 64-bit SoCs), UEFI boot with GRUB, barebox, porting U-Boot to a new board.

## References

- U-Boot: [documentation](https://docs.u-boot.org/en/latest/), [source](https://git.u-boot-project.org/u-boot/u-boot), [building with GCC](https://docs.u-boot.org/en/latest/build/gcc.html)
- U-Boot boards: [QEMU Arm](https://docs.u-boot.org/en/latest/board/emulation/qemu-arm.html), [AM335x](https://docs.u-boot.org/en/latest/board/ti/am335x_evm.html), [Raspberry Pi](https://docs.u-boot.org/en/latest/board/broadcom/raspberrypi.html)
- U-Boot usage: [environment](https://docs.u-boot.org/en/latest/usage/environment.html), [standard boot](https://docs.u-boot.org/en/latest/develop/bootstd/index.html), [extlinux.conf](https://docs.u-boot.org/en/latest/usage/pxe.html), [bootz](https://docs.u-boot.org/en/latest/usage/cmd/bootz.html), [booti](https://docs.u-boot.org/en/latest/usage/cmd/booti.html), [source](https://docs.u-boot.org/en/latest/usage/cmd/source.html), [fdt](https://docs.u-boot.org/en/latest/usage/cmd/fdt.html), [FIT](https://docs.u-boot.org/en/latest/usage/fit/index.html), [overlays](https://docs.u-boot.org/en/latest/usage/fdt_overlays.html), [boot count](https://docs.u-boot.org/en/latest/api/bootcount.html), [GDB](https://docs.u-boot.org/en/latest/develop/gdb.html)
- Linux boot protocols: [32-bit Arm](https://docs.kernel.org/arch/arm/booting.html), [64-bit Arm](https://docs.kernel.org/arch/arm64/booting.html); [NFS root](https://docs.kernel.org/admin-guide/nfs/nfsroot.html)
- Debian installer images: [armhf](https://deb.debian.org/debian/dists/trixie/main/installer-armhf/current/images/), [arm64](https://deb.debian.org/debian/dists/trixie/main/installer-arm64/current/images/)
- QEMU: [`virt` machine](https://www.qemu.org/docs/master/system/arm/virt.html), [network emulation](https://www.qemu.org/docs/master/system/devices/net.html)
- BeagleBone Black: [documentation](https://docs.beagleboard.org/boards/beaglebone/black/index.html), [AM335x TRM](https://www.ti.com/lit/pdf/spruh73) (chapter "Initialization")
- Raspberry Pi 4: [config.txt](https://www.raspberrypi.com/documentation/computers/config_txt.html), [boot sequence and EEPROM](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html), [UARTs](https://www.raspberrypi.com/documentation/computers/configuration.html)

---

Version 1.2 · 2026-12-02
