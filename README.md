# Engineering Notes

Public notes I keep while building things: embedded Linux, networking, and whatever I'm digging into at the time.
Every note aims to be practical, so you'll find configs and commands you can reuse rather than theory.

## Topics

| Folder | What's inside |
|---|---|
| [linux-general-usage/](os-and-firmware/linux-general-usage/) | Day-to-day Linux: shell, files, users, packages, services |
| [embedded-linux/](os-and-firmware/embedded-linux/) | [Fundamentals](os-and-firmware/embedded-linux/fundamentals/) (toolchain, bootloader, kernel, rootfs) and [build systems](os-and-firmware/embedded-linux/linux-build-systems/) (Yocto, Buildroot) |
| [linux-kernel-device-driver-development/](os-and-firmware/embedded-linux/linux-kernel-device-driver-development/) | Kernel modules, character devices, platform, I2C and SPI drivers, the device tree, debugging |
| [networking/](os-and-firmware/networking/) | [Networking basics](os-and-firmware/networking/networking-basics/) (OSI, IP, DHCP, DNS, architectures), [Linux networking](os-and-firmware/networking/linux-networking-fundamentals/), routing, firewalls, home and lab network setups |
| [wireless-protocols-and-connectivity/](wireless-protocols-and-connectivity/) | [Wi-Fi](wireless-protocols-and-connectivity/wifi/), [Bluetooth](wireless-protocols-and-connectivity/bluetooth/), [Cellular](wireless-protocols-and-connectivity/cellular/), [LoRa](wireless-protocols-and-connectivity/lora/), [Zigbee and 802.15.4](wireless-protocols-and-connectivity/802-15-4-zigbee-thread/), [SatCom and NTN](wireless-protocols-and-connectivity/satcom-ntn/) (satellite communications, non-terrestrial networks), [UWB](wireless-protocols-and-connectivity/uwb/) (ultra-wideband ranging and positioning), [V2X](wireless-protocols-and-connectivity/v2x/) (vehicle-to-everything), [Sub-GHz wireless](wireless-protocols-and-connectivity/sub-ghz-metering/) (packet radios and metering), [NFC and RFID](wireless-protocols-and-connectivity/nfc-rfid/) (LF, HF, NFC and UHF RAIN), [Proprietary ISM radios](wireless-protocols-and-connectivity/proprietary-ism-radios/) ([nRF24 and ESB](wireless-protocols-and-connectivity/proprietary-ism-radios/nrf24-esb/), [Z-Wave](wireless-protocols-and-connectivity/proprietary-ism-radios/z-wave/), [EnOcean](wireless-protocols-and-connectivity/proprietary-ism-radios/enocean/), [SiK and XBee](wireless-protocols-and-connectivity/proprietary-ism-radios/sik-xbee/), [ANT](wireless-protocols-and-connectivity/proprietary-ism-radios/ant/), [remote controls and keyboards](wireless-protocols-and-connectivity/proprietary-ism-radios/remote-controls-and-keyboards/)) |
| [linux-systems-programming/](os-and-firmware/linux-systems-programming/) | System calls, processes, threads, IPC, file and socket I/O |
| [software/](software/) | Language notes: [C](software/c/), [Bash](software/bash/) |
| [hardware/](hardware/) | Electronics, boards, buses and peripherals: [analog](hardware/analog/), [digital](hardware/digital/), [signal processing](hardware/signal-processing/), [baseband](hardware/baseband/) (modulation, IQ, coding), [RF](hardware/rf/), [SDR](hardware/sdr/) |
| [ai/](ai/) | |

## Latest notes

- [Math Foundations for Machine Learning](ai/math-foundations/math-foundations_v1_2026-12-10.md)
- [Proprietary ISM Radios for Embedded Linux Engineers](wireless-protocols-and-connectivity/proprietary-ism-radios/proprietary-ism-radios_v1.1_2026-12-07.md) (overview)
- [Nordic nRF24L01+ and Enhanced ShockBurst on Linux](wireless-protocols-and-connectivity/proprietary-ism-radios/nrf24-esb/nrf24-esb_v1_2026-12-07.md)
- [Z-Wave on Linux](wireless-protocols-and-connectivity/proprietary-ism-radios/z-wave/z-wave_v1_2026-12-07.md)
- [EnOcean on Linux](wireless-protocols-and-connectivity/proprietary-ism-radios/enocean/enocean_v1_2026-12-07.md)
- [SiK and XBee Telemetry Radios on Linux](wireless-protocols-and-connectivity/proprietary-ism-radios/sik-xbee/sik-xbee_v1_2026-12-07.md)
- [ANT and ANT+ on Linux](wireless-protocols-and-connectivity/proprietary-ism-radios/ant/ant_v1_2026-12-07.md)
- [Remote Controls, Rolling Codes and Wireless Keyboards](wireless-protocols-and-connectivity/proprietary-ism-radios/remote-controls-and-keyboards/remote-controls-and-keyboards_v1_2026-12-07.md)
- [Zigbee and IEEE 802.15.4 for Embedded Linux Engineers](wireless-protocols-and-connectivity/802-15-4-zigbee-thread/zigbee_v1_2026-12-01.md)
- [NFC and RFID for Embedded Linux Engineers](wireless-protocols-and-connectivity/nfc-rfid/nfc-rfid_v1_2026-11-29.md)
- [Sub-GHz Wireless for Embedded Linux Engineers](wireless-protocols-and-connectivity/sub-ghz-metering/sub-ghz-wireless_v1_2026-11-28.md)
- [V2X for Embedded Linux Engineers](wireless-protocols-and-connectivity/v2x/v2x_v1_2026-11-27.md)
- [Ultra-Wideband (UWB) for Embedded Linux Engineers](wireless-protocols-and-connectivity/uwb/uwb_v1_2026-11-26.md)
- [Bash: A Quick Reference](software/bash/bash_v1_2026-11-25.md)
- [Satellite Communications and NTN for Embedded Linux Engineers](wireless-protocols-and-connectivity/satcom-ntn/satcom-ntn_v1_2026-11-24.md)
- [LoRa and LoRaWAN for Embedded Linux Engineers](wireless-protocols-and-connectivity/lora/lora_v1_2026-11-22.md)
- [Bluetooth for Embedded Linux Engineers](wireless-protocols-and-connectivity/bluetooth/bluetooth_v1_2026-11-21.md)
- [Networking Basics: How Networks Work](os-and-firmware/networking/networking-basics/networking-basics_v1_2026-11-20.md)
- [Linux Kernel Device Drivers for Embedded Linux](os-and-firmware/embedded-linux/linux-kernel-device-driver-development/device-drivers_v1_2026-11-19.md)
- [Everyday Linux: The Shell, Files, Users, Packages and Services](os-and-firmware/linux-general-usage/everyday-linux/everyday-linux_v1_2026-11-16.md)
- [Buildroot for Embedded Linux](os-and-firmware/embedded-linux/linux-build-systems/buildroot/buildroot_v1_2026-11-15.md)
- [The Yocto Project for Embedded Linux](os-and-firmware/embedded-linux/linux-build-systems/yocto/yocto_v1_2026-11-14.md)
- [Software-Defined Radio: Theory, Hardware and GNU Radio](hardware/sdr/sdr_v1.1_2026-12-08.md)
- [Root Filesystems](os-and-firmware/embedded-linux/fundamentals/04-rootfs/rootfs_v1.2_2026-12-02.md)
- [The Linux Kernel](os-and-firmware/embedded-linux/fundamentals/03-kernel/kernel_v1.2_2026-12-02.md)
- [Bootloaders: U-Boot](os-and-firmware/embedded-linux/fundamentals/02-bootloader/bootloader_v1.2_2026-12-02.md)
- [Cross-Compilation and Toolchains](os-and-firmware/embedded-linux/fundamentals/01-cross-compilation-toolchain/cross-compilation-toolchain_v1.2_2026-12-02.md)
- [Cellular Protocols: LTE, 5G NR and Cellular IoT](wireless-protocols-and-connectivity/cellular/cellular_v1_2026-11-02.md)
- [Wi-Fi for Embedded Linux Engineers](wireless-protocols-and-connectivity/wifi/wifi_v1_2026-11-01.md)
- [Linux Networking Fundamentals for Embedded Engineers](os-and-firmware/networking/linux-networking-fundamentals/linux-networking-fundamentals_v1_2026-10-29.md)
- [Networking on OpenWrt](os-and-firmware/networking/openwrt/openwrt_v1_2026-10-29.md)
- [Building a Home Gateway on Linux](os-and-firmware/networking/gateway/gateway_v1_2026-10-26.md)

## Conventions

- One topic per folder, one note per Markdown file.
- Commands assume a Debian/Ubuntu-like system unless a note says otherwise.
- Example addresses, interface names and passwords are placeholders. Adapt them to your setup.
