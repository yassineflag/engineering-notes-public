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

## 4. Bands and rules: 2.4 GHz, sub-GHz and remote controls

A licence-exempt band is not a rule-free band. Every product sold must meet the conditions of the band it uses, and the person who changes the frequency, the power or the antenna of a certified product takes on that responsibility. The values below are the ones that drive design decisions; check the current texts before relying on them (they are amended often).

### 2.4 GHz

**2400 to 2483.5 MHz** is ISM in every ITU region, which is why the same 2.4 GHz chip sells everywhere. The chips tune further: the nRF24L01+ goes to 2525 MHz (RF channel 125). **Channels above 2483.5 MHz are outside the band.** Hobby tutorials that recommend channel 100 or 108 "to stay away from Wi-Fi" put the transmitter at 2500 or 2508 MHz, in spectrum allocated to other services. Keep the whole signal inside the band: at 2 Mb/s the signal is about 2 MHz wide, so RF channel 82 (2482 MHz) is the last safe one, and channel 0 (2400 MHz) is already half outside.

**Europe.** The SRD decision (the sub-GHz note cites the [2025 consolidated version](https://eur-lex.europa.eu/eli/dec_impl/2025/105/oj/eng)) opens 2400 to 2483.5 MHz to two families of equipment, each with a harmonised standard that gives presumption of conformity under the Radio Equipment Directive:

| Route | Harmonised standard | Limits (normative, summarized) | Fits |
|---|---|---|---|
| Wideband data transmission | ETSI EN 300 328 | 20 dBm (100 mW) EIRP; for modulations other than FHSS a power spectral density of 10 dBm/MHz EIRP. Above 10 dBm EIRP, equipment must be **adaptive** (listen before talk or detect and avoid), or non-adaptive with a **medium utilisation** of at most 10 %, where MU = (P / 100 mW) × duty cycle. Receiver blocking requirements since V2.2.1 | Almost every 2.4 GHz packet radio, including nRF24, ESB, ANT, Wi-Fi, BLE |
| Non-specific SRD | ETSI EN 300 440 | 10 mW EIRP | Simple narrowband devices |

What it means for the radios of this note (rule of thumb on top of the normative text): a module at 0 dBm EIRP (1 mW) is far below the 10 dBm threshold, so the adaptivity and medium utilisation requirements don't constrain it. A **PA/LNA module** at +20 dBm (the nRF24L01+ "PA+LNA" boards with an RFX2401C front-end) is above it, so a non-adaptive design must keep its duty cycle at or below 10 %, and the PCB antenna replaced by a 2 dBi dipole pushes it over 20 dBm EIRP. Add the RED's other essential requirements: EMC (EN 301 489-1 and -17), safety (EN 62368-1), RF exposure (EN 62311 or EN 62479), and since 1 August 2025 cybersecurity for internet-connected radio equipment (EN 18031-1, section 20).

**United States.** Part 15 of 47 CFR gives three routes at 2.4 GHz:

| Rule | Limits (normative, summarized) | Fits |
|---|---|---|
| §15.249 | Field strength of the fundamental 50 mV/m at 3 m (average), about −1.2 dBm EIRP; peak 20 dB above the average limit | Low-power links: an nRF24 at 0 dBm with a small antenna, measured with its duty cycle |
| §15.247, frequency hopping | At least 15 hopping channels in 2400 to 2483.5 MHz, average occupancy of 0.4 s per channel in a period of 0.4 s × the number of channels; 1 W conducted with at least 75 channels, 125 mW otherwise | Gazell-style hopping, SiK in 902 to 928 MHz (with its own channel rules), RC links |
| §15.247, digital modulation (DTS) | 6 dB bandwidth of at least 500 kHz; 1 W conducted, 8 dBm in any 3 kHz | Wider GFSK modes; measure the 6 dB bandwidth of your mode before choosing this route |

An antenna gain above 6 dBi reduces the allowed conducted power. The equipment authorization (FCC ID) covers the module with its listed antennas only.

**Japan.** 2.4 GHz equipment follows ARIB STD-T66 and needs a technical conformity certification (the "giteki" mark). A certified module keeps its certification only in the configuration certified.

### Sub-GHz

The sub-GHz bands, their sub-bands and the power units are in the [sub-GHz note, section 3](../sub-ghz-metering/sub-ghz-wireless_v1_2026-11-28.md#3-bands-and-regional-rules). The radios of Part 2 sit here:

| Radio | Europe | US | What to check |
|---|---|---|---|
| Z-Wave | 868.42 MHz (9.6 and 40 kb/s) and 869.85 MHz (100 kb/s) | 908.42 MHz and 916 MHz; Long Range at 912 and 920 MHz | The controller's region setting must match the country (section 9); each sub-band has its own power and duty cycle conditions |
| EnOcean | 868.3 MHz, in the 868.0 to 868.6 MHz sub-band (1 % duty cycle alternative) | 902.875 MHz | Telegrams are about a millisecond each, so duty cycle is rarely the limit |
| SiK, XBee 868LP and 900HP | 433.05 to 434.79 MHz (10 mW ERP with a duty cycle limit, or lower power without), 863 to 870 MHz sub-bands, 869.4 to 869.65 MHz (500 mW ERP, 10 %) | 902 to 928 MHz under §15.247 hopping or DTS | A firmware built for 915 MHz is not legal in Europe at 868 MHz by changing the frequency limits; set duty cycle and LBT parameters for the sub-band (section 11) |
| Remote controls | 433.92 MHz in 433.05 to 434.79 MHz; 868.x MHz | 315 and 433.92 MHz under §15.231 | See below |

### Remote controls in the US: §15.231

§15.231 covers **periodic** transmitters above 70 MHz: a remote control, an alarm sensor. A manually operated transmitter must stop within 5 s of release; an automatically activated one within 5 s of activation. Continuous data, voice and radio control of toys are excluded; periodic polling and supervision transmissions are limited (one per hour each, at most 2 s in total). The allowed field strength depends on frequency (higher at 433 MHz than at 315 MHz). §15.231(e) allows any kind of data at a lower field strength, with transmissions of at most 1 s and a silent period of at least 30 times the transmission and at least 10 s. A "433 MHz data module" in the US therefore lives under (e), or under §15.249 elsewhere in the spectrum.

### What a design decision looks like

| Decision | Consequence |
|---|---|
| Buy a certified module (radio, crystal, antenna or connector, shield) | You inherit its radio test reports, in the configuration certified; you still owe EMC, safety and the product-level tests (section 20) |
| Put a bare transceiver on your own board | The whole radio test campaign is yours: conducted and radiated power, spurious emissions, bandwidth, receiver tests |
| Add a power amplifier or a gain antenna | Recheck EIRP, PSD, duty cycle or adaptivity (EU), the antenna clause and the field strength (US) |
| Ship one firmware worldwide | Region-dependent frequencies, power and hopping tables, chosen at production (not by the end user) |

---

## 5. The physical layer: GFSK rates, sensitivity, range and crystals

### GFSK at 2.4 GHz

The 2.4 GHz packet radios use binary GFSK. The receiver needs the same bit rate, roughly the same **deviation** and the same pulse shaping as the transmitter. Two chips that both "do GFSK at 1 Mb/s" are not compatible unless these match, and unless the framing (preamble, address or sync word, length, CRC, whitening) also matches:

| Mode | Bit rate | Deviation | Modulation index | Normative source |
|---|---|---|---|---|
| nRF24L01+ 250 kb/s | 250 kb/s | ±160 kHz | 1.28 | nRF24L01+ product specification |
| nRF24L01+ 1 Mb/s, nRF5 "Nrf_1Mbit" | 1 Mb/s | ±160 kHz | 0.32 | nRF24L01+ and nRF5 specifications |
| nRF24L01+ 2 Mb/s, nRF5 "Nrf_2Mbit" | 2 Mb/s | ±320 kHz | 0.32 | Same |
| Bluetooth LE 1M | 1 Mb/s | ±250 kHz nominal | 0.45 to 0.55 | Bluetooth Core specification |
| ANT | 1 Mb/s | Vendor-specified | | ANT message protocol and chip data sheets |

This table is why an nRF52 can talk to an nRF24L01+ (same modes, section 8) and why it can't receive a BLE packet in ESB mode (different index, access address, whitening and CRC).

### Sensitivity, rate and range

Lower rates gather more energy per bit: the noise in the receiver's bandwidth grows with the rate. The nRF24L01+ data sheet gives (at 0.1 % bit error rate, normative):

| Rate | Sensitivity | RX current | Air time of a 21-byte ESB packet (5-byte address, CRC-16) |
|---|---|---|---|
| 250 kb/s | −94 dBm | 12.6 mA | 964 µs |
| 1 Mb/s | −85 dBm | 13.1 mA | 241 µs |
| 2 Mb/s | −82 dBm | 13.5 mA | 121 µs |

The air time formula is in section 7. The step from 2 Mb/s to 250 kb/s is a factor of 8 in rate (9 dB) and gives 12 dB here. Shorter air time also means less exposure to collisions and less charge per packet (section 20), so the slowest rate is not automatically the best.

**A link budget** (illustrative, 1 Mb/s, 0 dBm transmit power, 0 dBi antennas):

```text
Free-space path loss at 2440 MHz:  FSPL(dB) = 20·log10(d in m) + 20·log10(2440) − 27.55
                                            = 20·log10(d) + 40.2
Maximum path loss with −85 dBm sensitivity:  0 − (−85) = 85 dB

Free space, no margin:                   20·log10(d) = 44.8   →  d ≈ 170 m
Indoors, path loss exponent 3 (rule of thumb):   40.2 + 30·log10(d) = 85   →  d ≈ 31 m
Indoors with a 15 dB fade margin:        40.2 + 30·log10(d) = 70   →  d ≈ 10 m
```

The greenhouse is 18 m from the board through an outside wall and a window: that is outside the 10 m of the last line, so the example setup either moves the receiver, adds a directional antenna on the board's side, or accepts more retries. Section 15 measures it with the retry counters instead of guessing.

At 868 MHz the same calculation starts 9 dB lower (20·log10(868) − 27.55 = 31.2 dB at 1 m) with antennas of the same gain, and walls and vegetation absorb less. This is why Z-Wave, EnOcean and the telemetry radios live below 1 GHz.

### Antennas and front-ends

- A quarter wave at 2.44 GHz is about 31 mm; at 868 MHz 86 mm; at 433 MHz 173 mm. A module's PCB antenna (meander or inverted-F) is tuned for the module on its own; a metal enclosure, a battery or a ground plane underneath detunes it. Keep the antenna end outside the enclosure's metal and away from the battery.
- **PA+LNA modules** add about 20 dB of transmit power and a low-noise amplifier on receive. They draw more than 100 mA peaks on transmit; the 3.3 V pin of a development board often can't supply them. Symptoms of a weak supply: the module works at −18 dBm and fails at 0 dBm, or works on a bench supply and not on the board (section 21).
- Two radios on the same board (the Zigbee adapter and the nRF24 module) desensitize each other when one transmits close to the other's antenna: keep 10 cm or more between 2.4 GHz antennas, or a USB extension cable for the dongles.

### Crystals and frequency error

The radio's frequency is derived from its crystal. The nRF24L01+ needs a 16 MHz crystal with a tolerance of ±60 ppm (normative) for the link to work at all; 60 ppm at 2440 MHz is 146 kHz, close to the 160 kHz deviation. Each end can be off in the opposite direction. Rules of thumb:
- Use ±20 ppm crystals (49 kHz at 2440 MHz) with the load capacitance the crystal's data sheet asks for. Wrong load capacitors shift the frequency by tens of ppm.
- Temperature moves cheap crystals by ±10 to 30 ppm over −20 to +70 °C. A greenhouse goes through that range in a day: test at both ends.
- Measure it: the nRF24L01+ can transmit an unmodulated carrier (`CONT_WAVE` and `PLL_LOCK` in `RF_SETUP`, section 7). Do this into a spectrum analyzer through a cable and an attenuator, not on the air, and read the offset from the nominal channel frequency.

### Address and preamble

ESB has no separate sync word: the receiver correlates on the preamble and the address. The preamble is one byte, `AA` if the first address bit is 1 and `55` otherwise, so the alternation continues into the address. The data sheet's advice (normative intent, rule of thumb in practice):
- Don't use addresses that continue the preamble (`AA AA ...` or `55 55 ...`) or that have few level changes (`00 00 0F FF FF`): noise and the preamble itself then match the address more often.
- Use 5-byte addresses where you can: with 3 bytes, random noise matches an address often enough to produce packets that only the CRC rejects. With CRC-8 some of those pass.
- The address is not a secret (section 13).

---

## 6. Sharing the band: Wi-Fi, Bluetooth, channels, hopping and collisions

### Who else is in the band

```text
MHz   2400      2410      2420      2430      2440      2450      2460      2470      2480    2483.5
       |---------|---------|---------|---------|---------|---------|---------|---------|-----|
Wi-Fi  [====== ch 1 ======]
                            [====== ch 6 ======]
                                                  [====== ch 11 =====]
                                                            [====== ch 13 (EU) ==]
BLE adv  37 (2402)                 38 (2426)                                           39 (2480)
Zigbee      11 (2405) ... 5 MHz steps ...                          ... 25 (2475) 26 (2480)
nRF24  RF_CH 0 ......................................................... 78 (2478) .. 83 (2483)
```

| Neighbor | Behavior that matters | Consequence for a proprietary link |
|---|---|---|
| Wi-Fi | 20 or 40 MHz wide, up to 20 dBm, bursts of hundreds of µs to a few ms, high occupancy when streaming | Packets sent during a burst are lost. Wi-Fi only defers to a non-Wi-Fi signal above its energy detection threshold (about −62 dBm in 20 MHz), so it mostly doesn't hear your 1 MHz signal |
| Bluetooth Classic and LE | Hops over 79 or 40 channels (LE data channels adaptively) | Occasional hits on any channel; short |
| Zigbee and Thread | 2 MHz wide channels at 5 MHz spacing, CSMA-CA | Avoid their channel; they back off when they sense your carrier |
| Microwave ovens | Strong emission around 2440 to 2460 MHz, pulsed at mains frequency | Losses in the middle of the band while the oven runs |
| USB 3 ports and cables | Broadband noise around 2.4 GHz | Desensitizes receivers near USB 3 ports (the Zigbee note's section 18 applies to every radio here) |

The nRF24L01+ has **no clear channel assessment** before transmitting: the PTX transmits when told to, and relies on retransmissions. The receiver's `RPD` bit (received power detector, section 7) reports whether something above −64 dBm was present on the channel while listening, which is enough for a crude energy scan.

### Choosing a fixed channel

1. List the Wi-Fi channels in use (`iw dev wlan0 scan | grep -E 'freq|SSID'` from the board), the Zigbee channel, and whether anybody uses Wi-Fi channel 13 nearby.
2. Do an energy scan with the module itself (section 15 has a script that listens on each channel and counts how often `RPD` is set) at several times of day.
3. Prefer the gaps: below Wi-Fi channel 1 is too close to the band edge for 2 Mb/s; between Wi-Fi channels 1, 6 and 11 there are about 3 MHz gaps; above Wi-Fi channel 11 (2473 to 2483 MHz) is the widest gap where channel 13 is not in use. Avoid 2402, 2426 and 2480 MHz, where every BLE device advertises.
4. Make the channel a configuration value on both ends, with a way to change it in the field (a button sequence, a command from the gateway, a fallback channel).

### Frequency hopping and agility

A fixed channel fails the day a neighbor sets up a Wi-Fi access point on it. Two mitigations:
- **Frequency agility:** stay on one channel, but move both ends to another one when the loss rate goes up. The gateway decides, tells the nodes on the old channel, and nodes that miss the message search the channel list. Simple, slow to react.
- **Frequency hopping:** both ends change channel on a schedule (Gazell, SiK, RC links). The packet is sent on channel `k`; if it fails, the retry is on channel `k+1` of a table. A receiver that has lost synchronization listens on one channel for longer than a full hop cycle to catch the transmitter. Hopping spreads losses evenly and is required for some regulatory routes (section 4), at the cost of synchronization logic in both firmwares.

In both cases choose the channel table to avoid the BLE advertising channels and the Zigbee channel, and keep the signal inside the band.

### Collisions between your own devices

ESB sensors that send on a timer without listening first behave like **pure ALOHA**: a packet is lost if any other transmission overlaps it. With `N` nodes each sending a packet of air time `τ` every `T` seconds, the offered load is `G = N·τ / T`, and the probability that a given packet collides is about `1 − e^(−2G)`:

| Nodes | Period | Air time (packet + ACK) | G | Collision probability |
|---|---|---|---|---|
| 3 (the greenhouse) | 60 s | 0.31 ms | 0.000016 | 0.003 % |
| 200 | 10 s | 0.31 ms | 0.0062 | 1.2 % |
| 200 | 1 s | 0.31 ms | 0.062 | 12 % |

Rules of thumb:
- **Add jitter** to the period (a random ±10 %). Nodes that start at the same time with the same period otherwise collide at every transmission, forever.
- Retries with the same fixed delay collide again; ESB's auto-retransmit delay (`ARD`) is fixed, so set different `ARD` values on different nodes, or retry from firmware with a random delay.
- The **capture effect** helps: a packet 10 dB stronger than the interferer usually survives. The near node wins, the far node loses: losses concentrate on the weakest links.
- Collisions on the ACK count too: the PRX acknowledges on the same channel, and a PTX that misses the ACK retransmits a packet that was already received (the PID check of section 7 removes the duplicate).

---

## 7. Nordic Enhanced ShockBurst and the nRF24L01+

The nRF24L01+ (2008, successor of the nRF2401 and nRF24L01) is the reference for this note because it is cheap, everywhere, and its packet format lives on in Nordic's nRF5 SoCs. Everything in this section is **normative** from the *nRF24L01+ Single Chip 2.4GHz Transceiver Product Specification v1.0* unless marked otherwise.

### The chip

| Item | Value |
|---|---|
| Supply | 1.9 to 3.6 V; inputs 5 V tolerant |
| Host interface | SPI mode 0, up to 10 Mb/s, with CSN; plus `CE` (chip enable, an input) and `IRQ` (active-low output) |
| Rates and power | 250 kb/s, 1 Mb/s, 2 Mb/s; output power 0, −6, −12, −18 dBm |
| Current | TX 11.3 mA at 0 dBm; RX 12.6 to 13.5 mA; standby-I 26 µA; power down 900 nA |
| FIFOs | 3 TX and 3 RX levels of 32 bytes |
| Receive addresses | 6 pipes, 3 to 5-byte addresses |
| Channels | 126, at 2400 + `RF_CH` MHz (only 0 to 83 are inside the band) |

### Operating modes

```mermaid
stateDiagram-v2
    [*] --> PowerDown: power on (100 ms)
    PowerDown --> StandbyI: PWR_UP = 1 (1.5 ms crystal start-up)
    StandbyI --> PowerDown: PWR_UP = 0
    StandbyI --> RX: PRIM_RX = 1, CE = 1 (130 µs settling)
    RX --> StandbyI: CE = 0
    StandbyI --> TX: PRIM_RX = 0, CE = 1, TX FIFO not empty (130 µs)
    TX --> StandbyII: TX FIFO empty, CE still 1
    StandbyII --> TX: new payload written (130 µs)
    TX --> StandbyI: CE = 0 after the packet
    StandbyII --> StandbyI: CE = 0
```

- **CE** is the host's real-time lever: high in RX mode means listening, a pulse of at least 10 µs in TX mode sends one packet (or more if the FIFO holds more and CE stays high).
- The **130 µs** settling time happens on every switch between RX and TX, including for the ACK. It is the main fixed cost of a short packet.
- Standby-II draws more than standby-I: don't leave CE high in TX mode with an empty FIFO.

### The packet

```text
 ┌──────────┬───────────────┬────────────────────────────┬───────────────┬─────────┐
 │ Preamble │ Address       │ Packet control field (9 b) │ Payload       │ CRC     │
 │ 1 byte   │ 3 to 5 bytes  │ length 6 b │ PID 2 b │NO_ACK│ 0 to 32 bytes │ 1 or 2  │
 └──────────┴───────────────┴────────────┴─────────┴──────┴───────────────┴─────────┘
             ◄──────────────────────── covered by the CRC ─────────────────────────►
```

- **Preamble:** `AA` or `55` (section 5).
- **Address:** what the receiver matches. Sent most significant byte first on air; written **least significant byte first** over SPI, so the last byte you write is the first one on air.
- **Packet control field:** only in Enhanced ShockBurst, and **9 bits**, so everything after it is not byte-aligned on air. The 6-bit length (0 to 32) is used with dynamic payload length; the 2-bit **PID** increments with each new payload so the receiver can drop retransmitted duplicates; **NO_ACK** asks the receiver not to acknowledge this packet.
- **Payload:** 0 to 32 bytes, fixed per pipe (`RX_PW_Px`) or dynamic (`DYNPD` and `FEATURE`).
- **CRC:** CRC-8 (polynomial x⁸ + x² + x + 1, initial value `FF`) or CRC-16 (x¹⁶ + x¹² + x⁵ + 1, initial value `FFFF`), over address, control field and payload. No whitening.

The original **ShockBurst** (without "Enhanced") has no packet control field: fixed length, no PID, no ACK. The nRF24L01+ speaks it when auto-acknowledgment is disabled on all pipes, which is how it talks to older nRF2401-era devices.

**Air time** of one packet (address width `AW`, payload `PL`, CRC length `C`, all in bytes, rate `R`):

```text
T_OA = (8 · (1 + AW + PL + C) + 9) / R

Greenhouse frame, 1 Mb/s:  (8 · (1 + 5 + 21 + 2) + 9) / 1e6 = 241 µs
Empty ACK, 1 Mb/s:          (8 · (1 + 5 + 0 + 2) + 9) / 1e6 =  73 µs
One transaction:  130 µs TX settling + 241 µs + 130 µs turnaround + 73 µs ACK ≈ 574 µs
```

### Auto-acknowledgment and retransmission

```mermaid
sequenceDiagram
    participant PTX as Sensor (PTX)
    participant PRX as Board (PRX)
    PTX->>PRX: Packet, PID = 2, payload 21 bytes
    Note over PRX: Address and CRC match:<br/>RX_DR interrupt, payload in RX FIFO
    PRX-->>PTX: ACK (empty, or with an ACK payload)
    Note over PTX: TX_DS interrupt, payload removed from TX FIFO
    PTX->>PRX: Packet, PID = 3
    PRX--xPTX: ACK lost
    Note over PTX: No ACK within ARD
    PTX->>PRX: Retransmission, PID = 3
    Note over PRX: Same PID and CRC as the last packet:<br/>ACK again, discard the duplicate
    PRX-->>PTX: ACK
    Note over PTX: TX_DS. After ARC failed retries: MAX_RT instead
```

- `SETUP_RETR` sets the **auto retransmit delay** `ARD` (250 µs to 4000 µs in 250 µs steps, measured from the end of one transmission to the start of the next) and the **count** `ARC` (0 to 15).
- The PTX must receive the ACK on its own **pipe 0**, with `RX_ADDR_P0` equal to `TX_ADDR`.
- `ARD` must cover the turnaround and the ACK. An empty ACK at 1 Mb/s takes 130 + 73 = 203 µs, so 250 µs works. A 32-byte **ACK payload** takes 130 + 329 = 459 µs: set `ARD` to 500 µs or more. At 250 kb/s use at least 500 µs in all cases (the data sheet says so).
- After `MAX_RT`, the payload stays in the TX FIFO and **the chip stops transmitting** until the host clears `MAX_RT` in `STATUS`. Forgetting to clear it is the classic "it sends one packet and then never again" bug. Flush the FIFO or retry with `REUSE_TX_PL`.
- `OBSERVE_TX` counts retransmissions of the last packet (`ARC_CNT`) and lost packets (`PLOS_CNT`, saturating at 15, reset by writing `RF_CH`). These counters are the link quality measurement section 15 logs.
- **ACK payloads:** the PRX preloads up to 32 bytes per pipe with `W_ACK_PAYLOAD`; they go out with the next ACK on that pipe. This is the only way to send data to a sleeping sensor without making it listen: it gets the data right after its own transmission. Needs dynamic payload length on both sides.
- The PID check is per pipe and compares PID and CRC with the last packet: a sensor that reboots and starts again with the same PID and the same payload can see its first packet dropped as a duplicate. Make the payload differ (a counter does it).

### Pipes and addresses

The PRX listens on up to six addresses at once:

| Pipe | Address register | Width | Default (reset value) |
|---|---|---|---|
| 0 | `RX_ADDR_P0` (0x0A) | Full 3 to 5 bytes | `E7 E7 E7 E7 E7` |
| 1 | `RX_ADDR_P1` (0x0B) | Full 3 to 5 bytes | `C2 C2 C2 C2 C2` |
| 2 to 5 | `RX_ADDR_P2` to `P5` (0x0C to 0x0F) | 1 byte: the least significant byte; the upper bytes are shared with pipe 1 | `C3`, `C4`, `C5`, `C6` |

So six senders can be told apart by pipe, but a design with more nodes either shares a pipe and puts the node ID in the payload (the greenhouse frame does, section 2), or uses one address per node on a PRX that changes its addresses. Change the **defaults**: every module out of the box listens on `E7E7E7E7E7` and `C2C2C2C2C2`.

### Registers

| Address | Name | Reset | What it controls |
|---|---|---|---|
| 0x00 | `CONFIG` | `08` | bit 6 `MASK_RX_DR`, 5 `MASK_TX_DS`, 4 `MASK_MAX_RT` (1 = don't drive IRQ), 3 `EN_CRC`, 2 `CRCO` (0 = 1 byte, 1 = 2 bytes), 1 `PWR_UP`, 0 `PRIM_RX` |
| 0x01 | `EN_AA` | `3F` | Auto-acknowledgment per pipe |
| 0x02 | `EN_RXADDR` | `03` | Enabled receive pipes |
| 0x03 | `SETUP_AW` | `03` | Address width: `01` = 3, `10` = 4, `11` = 5 bytes |
| 0x04 | `SETUP_RETR` | `03` | bits 7:4 `ARD` ((n + 1) × 250 µs), bits 3:0 `ARC` |
| 0x05 | `RF_CH` | `02` | Channel, 2400 + n MHz |
| 0x06 | `RF_SETUP` | `0E` | bit 7 `CONT_WAVE`, 5 `RF_DR_LOW`, 4 `PLL_LOCK`, 3 `RF_DR_HIGH`, bits 2:1 `RF_PWR` (`11` = 0 dBm ... `00` = −18 dBm). Rate: `RF_DR_LOW` = 1 → 250 kb/s; else `RF_DR_HIGH` = 1 → 2 Mb/s, 0 → 1 Mb/s |
| 0x07 | `STATUS` | `0E` | bit 6 `RX_DR`, 5 `TX_DS`, 4 `MAX_RT` (write 1 to clear), bits 3:1 `RX_P_NO` (pipe of the payload at the head of the RX FIFO, `111` = empty), bit 0 `TX_FULL` |
| 0x08 | `OBSERVE_TX` | `00` | bits 7:4 `PLOS_CNT`, bits 3:0 `ARC_CNT` |
| 0x09 | `RPD` | `00` | bit 0: a signal above −64 dBm was present while in RX |
| 0x0A to 0x0F | `RX_ADDR_P0` to `P5` | | Section above |
| 0x10 | `TX_ADDR` | `E7E7E7E7E7` | Destination address |
| 0x11 to 0x16 | `RX_PW_P0` to `P5` | `00` | Static payload width per pipe |
| 0x17 | `FIFO_STATUS` | `11` | bit 6 `TX_REUSE`, 5 `TX_FULL`, 4 `TX_EMPTY`, 1 `RX_FULL`, 0 `RX_EMPTY` |
| 0x1C | `DYNPD` | `00` | Dynamic payload length per pipe |
| 0x1D | `FEATURE` | `00` | bit 2 `EN_DPL`, 1 `EN_ACK_PAY`, 0 `EN_DYN_ACK` (allows `W_TX_PAYLOAD_NOACK`) |

### SPI commands

Every transaction starts with a command byte; the chip shifts `STATUS` out during that byte, for free.

| Command | Byte | Data |
|---|---|---|
| `R_REGISTER` | `000A AAAA` (`00` + register) | 1 to 5 bytes out, LSB first |
| `W_REGISTER` | `001A AAAA` (`20` + register) | 1 to 5 bytes in, LSB first; only in power down or standby |
| `R_RX_PAYLOAD` | `61` | Payload bytes; removes it from the RX FIFO |
| `W_TX_PAYLOAD` | `A0` | 1 to 32 bytes |
| `FLUSH_TX`, `FLUSH_RX` | `E1`, `E2` | |
| `REUSE_TX_PL` | `E3` | Resend the last payload |
| `R_RX_PL_WID` | `60` | Width of the payload at the head of the RX FIFO; **flush the RX FIFO if it reads more than 32** |
| `W_ACK_PAYLOAD` | `1010 1PPP` (`A8` + pipe) | ACK payload for pipe `PPP` |
| `W_TX_PAYLOAD_NOACK` | `B0` | Payload sent with `NO_ACK` set |
| `NOP` | `FF` | Read `STATUS` |

### Typical sequences

**PRX (the board)**, once:

```text
CONFIG      = 0E | (masks)  # CRC on, 2 bytes, PWR_UP, PRIM_RX = 0 for now → wait 1.5 ms
SETUP_AW    = 03            # 5-byte addresses
RF_CH       = 4E            # 78 → 2478 MHz
RF_SETUP    = 06            # 1 Mb/s, 0 dBm
RX_ADDR_P1  = <5 bytes>     # the sensors' address, LSB first
EN_RXADDR   = 02            # pipe 1 only
EN_AA       = 02            # ACK on pipe 1
FEATURE     = 04            # EN_DPL
DYNPD       = 02            # dynamic length on pipe 1
CONFIG      = 0F            # PRIM_RX = 1
STATUS      = 70            # clear all interrupts
FLUSH_RX
CE = 1                      # listen (130 µs later)
```

then on each falling edge of `IRQ`: read `STATUS`; while `RX_P_NO` is not `111`, read `R_RX_PL_WID`, then `R_RX_PAYLOAD`; write `40` to `STATUS` to clear `RX_DR`.

**PTX (the sensor)**, per transmission: power up (1.5 ms), `W_TX_PAYLOAD`, pulse `CE` for 10 µs or more, wait for `IRQ`, read `STATUS`: `TX_DS` is success, `MAX_RT` is failure (clear it, `FLUSH_TX`), then `OBSERVE_TX` for the retry count, then power down.

### Clones and the original nRF24L01

Most cheap modules don't carry a Nordic chip (vendor-dependent, rule of thumb): Si24R1, BK2421/BK2425 and others, sometimes a blob of epoxy with no marking. Reported differences:
- Some clones set the **NO_ACK** bit with the opposite meaning, so a clone PTX and a genuine PRX (or an nRF52 running ESB) don't acknowledge each other while two clones work together.
- Different output power steps (the Si24R1 goes to +7 dBm), different sensitivity, a missing or different `RPD`, higher sleep current.
- Variable quality crystals and missing decoupling on the module.

The original **nRF24L01** (without "+") has no 250 kb/s mode and needs the `ACTIVATE` command (`50 73`) before `FEATURE` and `DYNPD` are writable. A host can tell a "+" from it by writing `RF_SETUP` with `RF_DR_LOW` set and reading it back (the RF24 library's `isPVariant()` does this). A test that tells a clone from a genuine "+" is harder; the only reliable check is a link test against a known genuine part (section 21).

---
