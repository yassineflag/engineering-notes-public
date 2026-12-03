# Proprietary ISM Radios for Embedded Linux Engineers

This note covers the radios that live in the licence-exempt ISM and SRD bands without a big open standard on top: the cheap 2.4 GHz packet transceivers, the vendor protocols built on them, and the closed or semi-closed ecosystems that a Linux gateway ends up talking to:

- **The radio:** the 2.4 GHz and sub-GHz bands and their rules, GFSK at 250 kb/s to 2 Mb/s, sensitivity and range, crystals, sharing the band with Wi-Fi and Bluetooth, channel hopping and collisions.
- **The 2.4 GHz packet engines:** Nordic Enhanced ShockBurst on the nRF24L01+ register by register, ESB and Gazell on nRF5 SoCs, TI CC2500, Semtech SX1280, ANT and ANT+.
- **The ecosystems:** Z-Wave, EnOcean, telemetry radios (SiK, XBee), remote controls with fixed and rolling codes, wireless keyboards and mice.
- **Security:** why most of these links can be replayed or injected, the known attacks, and how to build a link with authenticated encryption, counters and per-device keys.
- **On Linux:** where the radio sits (an SPI transceiver, a co-processor, a module, an SDR), an nRF24L01+ gateway in user space, an ESB co-processor on USB, Z-Wave JS, EnOcean ESP3, SiK, XBee and ANT, sniffing and analysis.
- **Shipping:** designing your own link, battery budget, production, regulation, troubleshooting.

A **proprietary ISM radio** is any link where one vendor (or one chip family) defines everything above the bare modulation: the packet, the addresses, the acknowledgments, sometimes the application. The two ends usually come from the same vendor; a Linux board joins in through the vendor's chip or the vendor's gateway. Standard alternatives have their own notes: [Wi-Fi](../wifi/wifi_v1_2026-11-01.md), [Bluetooth](../bluetooth/bluetooth_v1_2026-11-21.md), [Zigbee and 802.15.4](../802-15-4-zigbee-thread/zigbee_v1_2026-12-01.md), [LoRa and LoRaWAN](../lora/lora_v1_2026-11-22.md). Sub-GHz packet radios (CC1101-class transceivers, OOK weather sensors, Wireless M-Bus) are in [Sub-GHz Wireless](../sub-ghz-metering/sub-ghz-wireless_v1_2026-11-28.md); this note links to it instead of repeating it.

**Assumptions:**
- One example setup (section 2) is used throughout: the board of the Wi-Fi note receives battery sensors over an nRF24L01+ module, controls Z-Wave and EnOcean devices through USB gateways, and keeps a SiK serial link to a pump controller.
- Debian/Ubuntu-like Linux 6.x on the board, Python 3.11 or later, libgpiod 2.x and its Python bindings, Mosquitto as the MQTT broker.
- The setup is in France like the other notes, so European rules come first; US rules follow.
- Addresses, IDs, keys, network IDs and node names are placeholders.

**Conventions:**
- `$` is a shell on the dev laptop, `#` a root shell on the board, as stated next to each block.
- Bytes are written in hexadecimal without a prefix (`55 00 07 07 01`) in frames, and with `0x` in prose. Byte order is stated for each format: the nRF24L01+ shifts multi-byte addresses **least significant byte first** over SPI, the serial protocols of sections 9 to 11 send lengths **most significant byte first**.
- **Normative** values come from a regulation, a standard (ITU-T G.9959, ISO/IEC 14543-3-10) or a vendor's published specification or data sheet.
- **Rule of thumb** marks empirical values that depend on the environment, the antennas and the chips.
- **Vendor-dependent** or **firmware-dependent** marks behavior that varies between chips, clones, SDK versions and module firmware.
- **Illustrative** marks a file, script or output that shows the shape of a solution and needs adapting.

**Verification status:** nothing in this note was run for it. No source was downloaded, nothing was built, no transceiver, dongle, gateway, sniffer or SDR was used, nothing was transmitted. Values follow the vendors' data sheets and specifications (Nordic nRF24L01+ and ESB, TI CC2500, Semtech SX1280, ANT message protocol, ITU-T G.9959 and the Z-Wave specifications, EnOcean ESP3 and EEP), the regulations and the project documentation of the host software, as known in December 2026. Commands, code and outputs are generic, untested examples, abridged.

**The rule about transmitting and about other people's devices.** Transmit only with equipment you are allowed to operate, inside the band, power and duty cycle that apply where you are (section 4). Capture, replay, injection and jamming techniques (sections 12, 13 and 19) are described so you can test and secure **your own** devices; using them on devices you don't own or administer is illegal in most countries, and jamming is illegal everywhere.

**How to read it:**
- **To learn:** Part 1 (sections 1 to 8) in order, then the ecosystem you care about in Part 2.
- **To bring a radio up on Linux:** Part 3 (sections 14 to 19), with section 7 at hand for the nRF24L01+ and section 9 or 10 for Z-Wave or EnOcean.
- **To design a link or ship a device:** sections 5, 6, 13 and 20.
- **To debug:** section 21 first, then the section of the step that fails.

## Table of contents

**Part 1: How proprietary ISM radios work**

- [1. The mental model: two ends from one vendor in a shared band](#1-the-mental-model-two-ends-from-one-vendor-in-a-shared-band)
- [2. Example setup](#2-example-setup)
- [3. The landscape: chips, protocols and ecosystems](#3-the-landscape-chips-protocols-and-ecosystems)
- [4. Bands and rules: 2.4 GHz, sub-GHz and remote controls](#4-bands-and-rules-24-ghz-sub-ghz-and-remote-controls)
- [5. The physical layer: GFSK rates, sensitivity, range and crystals](#5-the-physical-layer-gfsk-rates-sensitivity-range-and-crystals)
- [6. Sharing the band: Wi-Fi, Bluetooth, channels, hopping and collisions](#6-sharing-the-band-wi-fi-bluetooth-channels-hopping-and-collisions)
- [7. Nordic Enhanced ShockBurst and the nRF24L01+](#7-nordic-enhanced-shockburst-and-the-nrf24l01)
- [8. Other 2.4 GHz engines: nRF5 ESB and Gazell, CC2500, SX1280, ANT](#8-other-24-ghz-engines-nrf5-esb-and-gazell-cc2500-sx1280-ant)

**Part 2: Ecosystems and security**

- [9. Z-Wave](#9-z-wave)
- [10. EnOcean](#10-enocean)
- [11. Telemetry and serial-link radios: SiK and XBee](#11-telemetry-and-serial-link-radios-sik-and-xbee)
- [12. Remote controls, rolling codes and wireless keyboards](#12-remote-controls-rolling-codes-and-wireless-keyboards)
- [13. Securing a proprietary link](#13-securing-a-proprietary-link)

**Part 3: On Linux**

- [14. Host architectures: SPI transceiver, co-processor, module or SDR](#14-host-architectures-spi-transceiver-co-processor-module-or-sdr)
- [15. An nRF24L01+ gateway in user space](#15-an-nrf24l01-gateway-in-user-space)
- [16. An ESB co-processor on USB](#16-an-esb-co-processor-on-usb)
- [17. Z-Wave JS and EnOcean ESP3 on Linux](#17-z-wave-js-and-enocean-esp3-on-linux)
- [18. SiK, XBee and ANT from Linux](#18-sik-xbee-and-ant-from-linux)
- [19. Sniffing and analysis: promiscuous ESB, Zniffer, SDR and URH](#19-sniffing-and-analysis-promiscuous-esb-zniffer-sdr-and-urh)

**Part 4: Products and debugging**

- [20. Designing your own link: packet, battery, production and regulation](#20-designing-your-own-link-packet-battery-production-and-regulation)
- [21. Troubleshooting](#21-troubleshooting)
- [22. Not covered here](#22-not-covered-here)
- [References](#references)

---

## 1. The mental model: two ends from one vendor in a shared band

A standard like Wi-Fi, Bluetooth or Zigbee lets any certified device talk to any other. A proprietary link only promises that **the two ends its vendor made** talk to each other:

```text
 Standard stack (Zigbee, BLE, Wi-Fi)        Proprietary link (nRF24 sensor, SiK, remote)
 ┌────────────────────────────────┐         ┌────────────────────────────────┐
 │ Application profile (ZCL, GATT)│ ◄─ any  │ Application bytes: the vendor's │ ◄─ only the same
 ├────────────────────────────────┤  vendor │ firmware, often undocumented   │    vendor's firmware
 │ Network, security, joining     │         ├────────────────────────────────┤
 ├────────────────────────────────┤         │ Link: address, length, CRC,    │ ◄─ the chip's packet
 │ MAC: frames, ACKs, CSMA        │         │ maybe ACK and retries          │    engine (section 7)
 ├────────────────────────────────┤         ├────────────────────────────────┤
 │ PHY: modulation, channels      │         │ PHY: GFSK, OOK, a channel      │ ◄─ the chip's radio
 └────────────────────────────────┘         └────────────────────────────────┘
        the same band: 2.4 GHz ISM, or 433, 868, 915 MHz
```

What makes them attractive:
- **Cost and simplicity.** An nRF24L01+ module costs about a euro, needs four SPI lines and two GPIOs, and sends a packet with a dozen register writes. No stack, no certification program, no pairing procedure unless you write one.
- **Latency and power.** No connection to maintain and no beacons: a sensor wakes, sends 20 bytes in well under a millisecond, gets an acknowledgment and sleeps. A mouse can report every 1 ms (1000 Hz polling) on links built for that.
- **Control.** You choose the packet, the channels, the retry policy, the payload format. Sometimes that is the point: telemetry links for drones, low-latency game controllers, battery-less switches.

What they cost:
- **No interoperability.** Your sensor talks to your gateway. Replacing either end means replacing both, or reverse engineering one.
- **No security unless you add it.** The chip gives you an address and a CRC. Neither is a secret or a signature: anybody with the same chip can receive, replay and inject (sections 12 and 13).
- **No ecosystem on Linux.** There is rarely a kernel subsystem; Linux talks to the radio through SPI from user space, or to a vendor's chip through its serial protocol (section 14).
- **All the hard parts are yours:** coexistence with Wi-Fi, duty cycle rules, addressing, pairing, firmware updates, key provisioning.

Between "bare chip" and "open standard" sit the **ecosystems**: Z-Wave, EnOcean, ANT+, the telemetry radios. Their devices interoperate inside the ecosystem, and a vendor's USB gateway gives Linux a documented serial protocol (Z-Wave Serial API, EnOcean ESP3, the ANT message protocol). Part 2 treats them one by one.

**Three ways Linux meets such a radio** (detailed in section 14):

```mermaid
flowchart LR
    subgraph L["Linux board"]
        app["Gateway service<br/>Python, MQTT"]
    end
    xcvr["Bare transceiver<br/>nRF24L01+, CC2500<br/>registers and FIFOs"]
    cop["Radio SoC as co-processor<br/>nRF52840 dongle, Z-Wave stick,<br/>EnOcean USB 300, ANT stick"]
    mod["Module with its own protocol<br/>SiK, XBee<br/>transparent or API frames"]
    app -- "SPI + GPIOs<br/>(spidev, libgpiod)" --- xcvr
    app -- "USB CDC or UART<br/>framed serial protocol" --- cop
    app -- "UART<br/>bytes or API frames" --- mod
```

**Vocabulary:**

| Term | Meaning |
|---|---|
| ISM | Industrial, Scientific and Medical bands (ITU Radio Regulations); 2400 to 2483.5 MHz is ISM worldwide, 902 to 928 MHz in ITU Region 2 (the Americas) |
| SRD | Short Range Device: the European category of licence-exempt radios (433, 863 to 870, 2400 MHz and more), with conditions per sub-band |
| Transceiver | A radio chip with a packet engine and FIFOs but no user CPU (nRF24L01+, CC2500, SX1280); a host drives it over SPI |
| Radio SoC | A radio and a microcontroller on one chip (nRF52840, CC2510, EFR32ZG23); runs the protocol itself |
| Packet engine | The chip's hardware that adds preamble, address or sync word, length and CRC, and filters received packets |
| ESB | Enhanced ShockBurst: Nordic's packet format with automatic acknowledgment and retransmission (section 7) |
| PTX, PRX | Primary transmitter and primary receiver in ESB: the PTX sends and waits for the ACK, the PRX listens and acknowledges |
| Pipe | One of the six receive addresses an nRF24L01+ listens on at once |
| GFSK | Gaussian frequency-shift keying: two frequencies with smoothed transitions; the modulation of almost all of these radios |
| Deviation, modulation index | How far the frequency moves from the carrier for a 1 or a 0; index h = 2 × deviation / bit rate |
| Sync word, address | The bit pattern a receiver looks for to detect a packet; in ESB the address plays this role |
| FHSS | Frequency hopping spread spectrum: changing channel on a schedule both ends know |
| Duty cycle | Fraction of time a transmitter may be on; a limit in some European sub-bands |
| LBT, AFA | Listen before talk and adaptive frequency agility: ways to share a channel instead of a duty cycle limit |
| ERP, EIRP | Radiated power referenced to a half-wave dipole or an isotropic antenna; EIRP = ERP + 2.15 dB |
| RSSI | Received signal strength indicator |
| Rolling code | A remote control code that changes at every press, so a recorded press can't simply be replayed (section 12) |
| MIC | Message integrity code: the authentication tag of an AEAD cipher such as AES-CCM |

---

## 2. Example setup

The LAN is the one of the [Wi-Fi note](../wifi/wifi_v1_2026-11-01.md#2-example-network), and the board is the one that already runs the Zigbee coordinator of the [Zigbee note](../802-15-4-zigbee-thread/zigbee_v1_2026-12-01.md#2-example-setup). It gains four more radios:

```mermaid
flowchart LR
    subgraph BOARD["Board 192.168.10.21"]
        nrf["nRF24L01+ module<br/>SPI0 CS0, CE and IRQ on GPIOs<br/>/dev/spidev0.0"]
        zw["Z-Wave USB controller<br/>800 series, EU region<br/>/dev/serial/by-id/...zwave..."]
        eo["EnOcean USB 300<br/>868.3 MHz, ESP3<br/>/dev/serial/by-id/...enocean..."]
        sik["SiK radio, 433 MHz<br/>/dev/serial/by-id/...sik..."]
        gw["nrf24-gateway.py<br/>Z-Wave JS UI<br/>enocean-gateway.py"]
        mq["Mosquitto :1883"]
        nrf --- gw
        zw --- gw
        eo --- gw
        sik --- gw
        gw --- mq
    end
    s1["Greenhouse sensors 1 to 3<br/>nRF24L01+ + MCU, 2 × AA<br/>channel 78, 1 Mb/s"]
    lock["Door lock<br/>Z-Wave S2 Access Control"]
    plug["Plug<br/>Z-Wave S2 Authenticated"]
    rocker["Battery-less rocker<br/>EnOcean F6-02-01"]
    win["Window contact<br/>EnOcean D5-00-01"]
    pump["Pump controller<br/>SiK radio, 433 MHz<br/>bottom of the garden"]
    laptop["Dev laptop<br/>Crazyradio PA, RTL-SDR,<br/>ANT USB-m stick, URH"]
    s1 -.-> nrf
    lock -.- zw
    plug -.- zw
    rocker -.-> eo
    win -.-> eo
    pump -.- sik
```

| Device | Hardware | Radio settings | Role |
|---|---|---|---|
| nRF24 receiver | nRF24L01+ module (genuine Nordic chip, PCB antenna) on the board's SPI0, CE and IRQ on two GPIOs (section 15) | RF channel 78 (2478 MHz), 1 Mb/s, 5-byte address, CRC-16, dynamic payload, auto-ACK, pipe 1 | PRX: receives the greenhouse sensors, publishes to MQTT |
| Greenhouse sensors 1 to 3 | nRF24L01+ with a low-power MCU, temperature, humidity and soil moisture, 2 × AA cells | Same channel, rate and address; one transmission every 60 s | PTX: sends a 21-byte authenticated frame (section 13) |
| nRF52840 USB dongle | Nordic nRF52840 dongle running an ESB receiver firmware (section 16) | Same settings as the nRF24 receiver | The replacement for the SPI module when the board's timing is not good enough |
| Z-Wave controller | USB stick with a Silicon Labs 800-series Z-Wave chip, Serial API firmware, region Europe | 868.42 and 869.85 MHz | Controller (node 1), driven by Z-Wave JS UI (section 17) |
| Door lock | Z-Wave Plus door lock | S2 Access Control | Node 2 |
| Plug | Z-Wave Plus plug with metering | S2 Authenticated, repeater | Node 3 |
| EnOcean gateway | EnOcean USB 300 (TCM 310 module) | 868.3 MHz, ESP3 at 57600 bit/s | Receives and sends EnOcean telegrams (section 17) |
| Rocker switch | Battery-less rocker (PTM 215 class), kinetic energy harvester | EEP F6-02-01, sender ID `05 1A 2B 3C` (placeholder) | Turns the greenhouse light on and off through the gateway |
| Window contact | Solar-powered contact (STM 3xx class) | EEP D5-00-01 | Greenhouse vent open or closed |
| SiK radios | A pair of SiK-firmware telemetry radios, 433 MHz European version, wire antennas | NET ID 25, 64 kb/s air rate, power and duty cycle set for the 433 MHz SRD band (section 11) | A transparent serial link to the pump controller 120 m away |
| Dev laptop | Crazyradio PA (nRF24LU1+ with a power amplifier), RTL-SDR, ANT USB-m stick | Research firmware on the Crazyradio for section 19 | Captures **our own** sensors, decodes our own heart rate strap (section 18) |

**Why channel 78 at 1 Mb/s.** The home's Wi-Fi uses channels 1 and 6 (2401 to 2448 MHz), the Zigbee network channel 25 (2475 MHz, 2474 to 2476 MHz), Bluetooth advertising uses 2402, 2426 and 2480 MHz. A 1 Mb/s nRF24 signal is about 1 MHz wide; at 2478 MHz it sits between Zigbee and the top advertising channel, well inside the 2483.5 MHz band edge. Section 6 explains the choice and its limits (a neighbor's Wi-Fi channel 13 would cover it).

**The greenhouse sensor's packet** (designed in section 13, decoded in section 15):

| Offset | Size | Field | Protected |
|---|---|---|---|
| 0 | 1 | Version and type: `11` = version 1, measurement | Authenticated |
| 1 | 4 | Node ID, little-endian (e.g. `0x4E520001`, placeholder) | Authenticated |
| 5 | 4 | Frame counter, little-endian, never repeats for a key | Authenticated |
| 9 | 8 | Temperature (int16, 0.01 °C), humidity (uint16, 0.01 %), soil moisture (uint16, raw), battery (uint16, mV), little-endian | Encrypted and authenticated |
| 17 | 4 | MIC: the AES-CCM tag | |

21 bytes, inside the nRF24L01+'s 32-byte payload limit. ESB adds the address, the packet control field and the CRC around it (section 7).

Placeholders: pipe addresses, node IDs, EnOcean sender IDs, Z-Wave Home IDs, SiK NET IDs and every key in this note are made up. Real keys must be random and never published.

---

## 3. The landscape: chips, protocols and ecosystems

**Bare transceivers and radio SoCs** (you write or buy the firmware; the protocol is the chip's packet engine plus your own bytes):

| Family | Band | PHY (normative, from the data sheets) | Where you meet it | Linux path |
|---|---|---|---|---|
| Nordic nRF24L01+ (and nRF24LE1, nRF24LU1+ with an 8051 core) | 2400 to 2525 MHz tuning range, use only 2400 to 2483.5 | GFSK 250 kb/s, 1 Mb/s, 2 Mb/s; ESB packets up to 32 bytes | Hobby sensors, older wireless mice and keyboards, toys, RC | SPI transceiver from user space (section 15) |
| Nordic nRF51, nRF52, nRF53, nRF54 | 2.4 GHz | BLE, 802.15.4 and proprietary modes including ESB, 1 and 2 Mb/s (newer radios add more) | Multiprotocol products, HID devices, low-latency links | USB or UART co-processor (section 16) |
| TI CC2500, CC2510/CC2511, CC2543/CC2544/CC2545 | 2.4 GHz | 2-FSK, GFSK, MSK, OOK, 1.2 to 500 kBaud, 64-byte FIFOs (CC2500) | RC receivers, remote controls, legacy SimpliciTI networks | SPI transceiver |
| TI CC1101, CC1310/CC1312, Silicon Labs EFR32 Flex | Sub-GHz (EFR32 also 2.4 GHz) | Configurable FSK, OOK and more | Meters, alarms, sensors | [Sub-GHz note](../sub-ghz-metering/sub-ghz-wireless_v1_2026-11-28.md) |
| Semtech SX1280, SX1281 | 2.4 GHz | LoRa, FLRC (up to about 1.3 Mb/s), GFSK, ranging (SX1280) | Long-range RC links, 2.4 GHz LoRa | SPI transceiver |
| Clones: Si24R1, BK2421/BK2425, XN297, LT8900 and others | 2.4 GHz | Close to or compatible with nRF24 ESB, with differences (section 7) | The cheapest modules and toys | Same as the chip they imitate, when they really are compatible |

**Protocols and ecosystems** (somebody defined the bytes above the radio; devices from different makers may interoperate):

| Name | Band | Owner and openness | Topology | Typical devices | Linux path |
|---|---|---|---|---|---|
| ESB, Gazell (section 8) | 2.4 GHz | Nordic; documented in the SDKs | Star (one host, up to 8 devices in Gazell) | Mice, keyboards, presenters, game controllers | nRF dongle as co-processor |
| ANT, ANT+ (section 8) | 2.4 GHz | Garmin (ANT Wireless); ANT+ device profiles after registration | Star, shared channels, broadcast | Heart rate straps, bike sensors, fitness equipment | USB stick, `openant` (section 18) |
| Z-Wave (section 9) | Sub-GHz (868, 908, 916 MHz and more by region; Long Range at 912 and 920 MHz in the US) | Z-Wave Alliance; PHY and MAC in ITU-T G.9959, specifications published since 2020 | Mesh with source routing; star for Long Range | Locks, plugs, thermostats, sensors | USB controller, Serial API, Z-Wave JS (section 17) |
| EnOcean (section 10) | 868.3 MHz (EU), 902.875 MHz (US), 928.35 MHz (Japan) | EnOcean GmbH and EnOcean Alliance; radio in ISO/IEC 14543-3-10, profiles (EEP) published | Star, often with repeaters; unidirectional sensors | Battery-less switches, contacts, room sensors | USB 300 gateway, ESP3 (section 17) |
| SiK (section 11) | 433, 868, 915 MHz | Open-source firmware for Si1000-based radios | Point to point, FHSS | Drone and rover telemetry | Transparent serial, AT commands (section 18) |
| XBee: DigiMesh, 868LP, 900HP, XBee 3 (section 11) | Sub-GHz and 2.4 GHz | Digi; documented API frames | Point to multipoint, mesh | Industrial telemetry, remote I/O | Serial API frames (section 18) |
| Fixed-code and rolling-code remotes (section 12) | 315, 433.92, 868 MHz | Chip vendors (EV1527, PT2262, Microchip KeeLoq) and gate makers | Unidirectional | Gates, garages, sockets, alarms | SDR or a receiver module; [sub-GHz note](../sub-ghz-metering/sub-ghz-wireless_v1_2026-11-28.md) |
| Wireless keyboards and mice (section 12) | 2.4 GHz | Each brand (Logitech Unifying, and others) | Star: one USB receiver, up to 6 devices for Unifying | Keyboards, mice, presenters | Kernel HID drivers (`hid-logitech-dj`), Solaar |
| Hobby RC links | 2.4 GHz, 868 and 915 MHz | Many closed protocols; open-source ExpressLRS on SX127x and SX128x | Point to point, FHSS | RC transmitters and receivers | CRSF or SBUS serial from the receiver; out of scope |

**Not in this note** (section 22): DECT ULE (1880 to 1900 MHz in Europe, a licence-exempt band but not ISM, and a standard from ETSI), proprietary Wi-Fi-based links, and the sub-GHz meter radios of the sub-GHz note.

**How to choose**, before writing a single register (rule of thumb):

| If you need | Look at first |
|---|---|
| Interoperability with consumer devices, a phone | [BLE](../bluetooth/bluetooth_v1_2026-11-21.md), Matter over Thread or Wi-Fi |
| A home automation network you don't develop yourself | [Zigbee](../802-15-4-zigbee-thread/zigbee_v1_2026-12-01.md), Z-Wave (section 9), EnOcean for battery-less switches (section 10) |
| Kilometers, few bytes per hour | [LoRaWAN](../lora/lora_v1_2026-11-22.md), a sub-GHz FSK link |
| A serial cable without the cable, hundreds of meters | A telemetry module: SiK, XBee (section 11) |
| The lowest cost, lowest latency or lowest power for your own devices at both ends | A 2.4 GHz packet engine: nRF24L01+ or nRF5 ESB (sections 7 and 8), with the security of section 13 |
| Sports and fitness sensors | ANT+ or BLE (both are common in the same sensor) |

The rest of this note assumes you have a reason for the last rows: you own both ends, or you have to talk to an ecosystem's devices from Linux.

---
