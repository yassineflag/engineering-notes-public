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
| Z-Wave controller | USB stick with a Silicon Labs 800-series Z-Wave chip, Serial API firmware, region Europe | 868.40, 868.42 and 869.85 MHz | Controller (node 1), driven by Z-Wave JS UI (section 17) |
| Door lock | Z-Wave Plus door lock | S2 Access Control | Node 2 |
| Plug | Z-Wave Plus plug with metering | S2 Authenticated, repeater | Node 3 |
| EnOcean gateway | EnOcean USB 300 (TCM 310 module) | 868.3 MHz, ESP3 at 57600 bit/s | Receives and sends EnOcean telegrams (section 17) |
| Rocker switch | Battery-less rocker (PTM 215 class), kinetic energy harvester | EEP F6-02-01, sender ID `05 1A 2B 3C` (placeholder) | Turns the greenhouse light on and off through the gateway |
| Window contact | Solar-powered contact (STM 3xx class) | EEP D5-00-01, sender ID `04 10 AA 01` (placeholder) | Greenhouse vent open or closed |
| Air temperature sensor | Solar-powered room sensor | EEP A5-02-05, sender ID `04 10 AA 02` (placeholder) | Greenhouse air temperature |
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
| Z-Wave | 868.42 MHz (9.6 kb/s), 868.40 MHz (40 kb/s), 869.85 MHz (100 kb/s) | 908.42 and 908.40 MHz, 916 MHz; Long Range at 912 and 920 MHz | The controller's region setting must match the country (section 9); each sub-band has its own power and duty cycle conditions |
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

The greenhouse is 18 m from the board through an outside wall and a window: that is outside the 10 m of the last line, so the example setup either moves the receiver, adds a directional antenna on the board's side, or accepts more retries. Section 15 measures it (lost counters at the gateway, retry counts from a test transmitter) instead of guessing.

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

## 8. Other 2.4 GHz engines: nRF5 ESB and Gazell, CC2500, SX1280, ANT

### ESB on nRF5 SoCs

Nordic's nRF51, nRF52, nRF53 and nRF54 radios have no ESB hardware block: the **ESB library** (in the nRF5 SDK, and in the nRF Connect SDK under `subsys/esb`) builds the same packets with the general-purpose radio, a timer and PPI/DPPI channels. What carries over and what doesn't (normative where it comes from the SDK documentation, vendor-dependent in details):

| Item | nRF24L01+ | ESB library on nRF5 |
|---|---|---|
| Rates | 250 kb/s, 1, 2 Mb/s | 1 and 2 Mb/s on all; 250 kb/s only on radios that still have it; BLE-shaped modes and higher rates on newer radios |
| Payload | Up to 32 bytes | Configurable, longer than 32 bytes possible; an nRF24L01+ only receives up to 32 |
| Pipes | 6 | 8; addresses as two 4-byte **base addresses** (pipe 0, pipes 1 to 7) plus a 1-byte **prefix** per pipe |
| Turnaround | 130 µs | Shorter with fast ramp-up; mixed networks need the nRF24-compatible timing so the nRF24 PTX is listening when the ACK arrives |
| Protocol variants | Dynamic or static payload length | `ESB_PROTOCOL_ESB_DPL` (dynamic, nRF24 compatible), `ESB_PROTOCOL_ESB` (static) |
| What else the chip does | Nothing | BLE, 802.15.4, a USB device, your application, all on one chip, with timeslots to share the radio |

To talk to an nRF24L01+, give the ESB library the nRF24's address split as the **prefix** (the byte the nRF24 sends last on air: its least significant byte, written first over SPI) and the **base address** (the other four). The library handles the bit order of the nRF5 radio. Check against a known-good nRF24 pair before suspecting anything else (section 21).

**Why use an nRF5 instead of an nRF24L01+:** it runs the protocol itself, with microsecond timing, so the host only exchanges whole packets (section 16); it's a genuine Nordic part on modules with certifications; it can also do BLE for configuration from a phone.

### Gazell

Gazell is Nordic's protocol on top of ESB for a **host** (a USB dongle) and up to 8 **devices** (keyboard, mouse, presenter), used in many Nordic-based HID products:

- The host listens all the time; devices start every exchange and get downstream data in ACK payloads.
- **Channel hopping**: both sides share a channel table (a few channels spread over the band). A device that doesn't get an ACK retries on the next channel; the host follows a timeslot schedule, and devices that lost sync try all channels. This is what keeps a mouse working next to a busy Wi-Fi access point.
- A **pairing** library hands the host's address and, optionally, a key to a device at very low transmit power when both are close together, and can encrypt payloads. It predates modern pairing schemes: treat it as a convenience, and see section 12 for what went wrong in this class of devices.
- Gazell is in the nRF Connect SDK (`subsys/gazell`) and the older nRF5 SDK.

### TI CC2500 and its SoCs

The CC2500 is the 2.4 GHz sibling of the CC1101 described in the [sub-GHz note](../sub-ghz-metering/sub-ghz-wireless_v1_2026-11-28.md#bare-spi-packet-radio), with the same register model (configuration registers exported from TI's SmartRF Studio, command strobes, 64-byte FIFOs). Differences from the nRF24L01+ that change how you use it (normative, from the CC2500 data sheet):

| Feature | CC2500 | nRF24L01+ |
|---|---|---|
| Modulation and rate | 2-FSK, GFSK, MSK, OOK; 1.2 to 500 kBaud, programmable deviation and channel spacing | GFSK, three fixed rates |
| Packet | Programmable 16 or 32-bit sync word, fixed or variable length up to 255 bytes, 1-byte address filter, CRC-16, optional whitening | ESB format, 32-byte payloads |
| ACK and retries | None in hardware: firmware | In hardware |
| Channel assessment | Clear channel assessment modes (RSSI threshold, packet being received), so it can listen before talk | None |
| Link quality | RSSI and LQI appended to each packet | `RPD` only |
| Low-power listening | Wake-on-radio: the chip wakes itself periodically to check for a signal | Host-driven |

Its SoC versions (CC2510 and CC2511 with an 8051 core, CC2511 with USB; CC2543 to CC2545 for HID and remote controls) carried TI's **SimpliciTI** star network, now legacy. You meet the CC2500 today mainly in RC receivers and old remote controls; for a new 2.4 GHz proprietary design TI points to its newer multiprotocol SoCs.

### Semtech SX1280 and SX1281

A 2.4 GHz transceiver with three modems: **LoRa** (chirp spread spectrum as in the [LoRa note](../lora/lora_v1_2026-11-22.md), bandwidths of 203 to 1625 kHz), **FLRC** (fast long range communication: GFSK-like with coding, 260 kb/s to 1.3 Mb/s) and **GFSK** (125 kb/s to 2 Mb/s, BLE-compatible framing possible). The SX1280 adds a time-of-flight **ranging** engine. Up to 12.5 dBm output. With LoRa at its narrowest it reaches sensitivities around −130 dBm, kilometers at 2.4 GHz in line of sight, which is why long-range RC control links (the open-source ExpressLRS project, for one) use it. LoRa at 2.4 GHz is not LoRaWAN: there is no network server ecosystem for it, the link protocol is yours.

### ANT and ANT+

**ANT** is a 2.4 GHz protocol from Dynastream (part of Garmin since 2006), in its own chips and as a stack on Nordic SoCs. **ANT+** is the interoperability layer on top: a managed network and **device profiles** (heart rate, bike speed and cadence, power, fitness equipment and others) that let a Garmin watch read a strap from another maker.

The ANT model (normative, from the *ANT Message Protocol and Usage* document):

| Concept | Meaning |
|---|---|
| Channel | A logical link: one master and one or more slaves on an RF frequency, with a period and a channel ID |
| RF frequency | 2400 + n MHz; ANT+ uses **2457 MHz** (n = 57) |
| Channel period | Time between master messages in units of 1/32768 s: a period of 8070 is 32768 / 8070 ≈ 4.06 messages per second (the heart rate profile) |
| Channel ID | Device number (16 bits), device type (8 bits, top bit is a pairing flag), transmission type (8 bits) |
| Network key | 8 bytes shared by all devices of a network. The **ANT+ network key** is provided by ANT Wireless to adopters who accept its terms: software asks the user for it; don't publish it |
| Messages | 8-byte payloads: **broadcast** (no ACK, repeated every period), **acknowledged**, **burst** (several packets back to back) |
| Slave search and pairing | A slave with wildcards (device number 0) finds any master of the right type on the frequency, then remembers the device number it found |

The master transmits once per period on a precise schedule; the slave synchronizes to it and only turns its receiver on around the expected time, which is how a watch reads three sensors for months on a small battery. Two channels with nearly equal periods drift into each other periodically; ANT handles this with channel-level collision avoidance, and the ANT+ profiles allow several periods per device type.

**An ANT+ heart rate page** (device type 120, period 8070, 8 bytes; normative from the ANT+ Heart Rate device profile):

| Byte | Content |
|---|---|
| 0 | Data page number (bits 6:0) and page change toggle (bit 7) |
| 1 to 3 | Page-specific data (manufacturer, serial, battery... depending on the page) |
| 4, 5 | Heart beat event time, little-endian, units of 1/1024 s |
| 6 | Heart beat count, wraps at 256 |
| 7 | Computed heart rate, beats per minute |

Byte 7 is enough for a display. Beat-to-beat intervals for heart rate variability come from the difference of event times between pages whose beat count increased by one. Section 18 reads this page from Linux.

**Privacy:** ANT+ broadcasts are not encrypted, and the device number stays the same for the life of the sensor. Anybody with a receiver nearby reads your heart rate and can recognize your strap again later. ANT supports encrypted channels for applications that need them; ANT+ fitness profiles generally don't use them.

---

## 9. Z-Wave

Z-Wave is a sub-GHz mesh for home automation: locks, plugs, thermostats, sensors, blinds. Created by the Danish company Zensys around 2001, owned by Sigma Designs and then by **Silicon Labs** (2018), which still makes most Z-Wave chips. The **Z-Wave Alliance** certifies devices and, since the end of 2020, publishes the specifications: the PHY and MAC are standardized as **ITU-T G.9959**, the layers above in the Alliance's Z-Wave specifications (application layer, command classes, security, Serial API documentation). It is "proprietary" in history and supply, open in documentation.

| Generation | Years | What changed |
|---|---|---|
| 100 to 400 series chips | 2003 to 2012 | 9.6 and 40 kb/s, S0 security added in 2008 |
| 500 series, **Z-Wave Plus** | 2013 | 100 kb/s, better range, Network-Wide Inclusion, Z-Wave Plus Info, more consistent device types |
| S2 security mandatory | 2017 | All new certified devices support S2 (below) |
| 700 series, Z-Wave Plus v2 | 2019 | ARM Cortex-M SoCs, **SmartStart**, lower power |
| **Z-Wave Long Range** | 2020 | A star network with much longer range, in the US first |
| 800 series | 2022 | Higher power, lower power consumption, LR and mesh on one chip |

### The radio and MAC

| Rate (G.9959) | Coding | Europe | US |
|---|---|---|---|
| R1, 9.6 kb/s | FSK, Manchester | 868.42 MHz | 908.42 MHz |
| R2, 40 kb/s | FSK, NRZ | 868.40 MHz | 908.40 MHz |
| R3, 100 kb/s | GFSK, NRZ | 869.85 MHz | 916 MHz |
| Long Range, 100 kb/s | DSSS O-QPSK | Check the Alliance's region list | 912 and 920 MHz |

Other regions (Australia and New Zealand, Japan, Korea, India, China, Israel, Russia, Hong Kong) have their own frequencies. A controller's **region** is a setting; devices are sold per region. A European device doesn't join a US network: different frequencies, not just different rules.

A classic Z-Wave MAC frame (simplified):

```text
 Home ID (4) │ Source node ID (1) │ Frame control (2) │ Length (1) │ Destination node ID (1) │ Payload │ Check
                                    header type, ack request,                                          R1, R2: 1-byte XOR checksum
                                    routed, sequence number                                            R3: CRC-16
```

- The **Home ID** (32 bits) identifies the network; the controller chooses it. Node IDs are 1 to 232 (the controller is usually 1), 255 is broadcast. Long Range uses 12-bit node IDs (up to about 4000 nodes, starting at 256).
- Frames to a node are acknowledged and retried by the MAC; transmitters listen before talking.
- **Routing**: the controller knows every node's neighbor list and computes **source routes** of up to **4 repeaters**; the route is in the frame. When a route fails, **explorer frames** search for a new path. Always-listening (mains powered) nodes repeat; battery nodes don't.

### Node types and sleep

| Kind | Listening | Reached by | Examples |
|---|---|---|---|
| Always listening | All the time | Any frame, routed or direct | Plugs, wall switches, repeaters |
| **FLiRS** (frequently listening routing slave) | Wakes every 250 ms or 1000 ms to check | A "beam" of wake-up frames sent before the command, then the frame | Door locks, thermostat valves |
| Sleeping | Only at its **Wake Up** interval (minutes to hours), or when a sensor event happens | The controller queues commands until the node's **Wake Up Notification** | Battery sensors, contacts |

This is the reason why configuring a battery sensor "doesn't work" until you wake it up (press its button) or wait for its interval, and why the Wake Up interval is a battery life setting (section 20).

### Inclusion and exclusion

- **Inclusion** adds a node to the network: the controller enters inclusion mode, the user presses the device's button, the controller assigns a node ID, reads the **node information frame** (NIF: device class and supported command classes), runs the security bootstrapping, and asks the device about its capabilities (Z-Wave JS calls this the **interview**).
- **Exclusion** removes it; excluding a device that belongs to another controller also resets it, which is how you take over a used device. **Remove failed node** deletes a dead node from the controller's tables without its cooperation.
- **SmartStart** (700 series and later): the device's QR code holds its **DSK** (below). Scan it into the controller's provisioning list; when the device is powered, it announces itself periodically, and the controller includes it with the right keys without any button press.
- **Network-Wide Inclusion**: inclusion through repeaters, so the device doesn't need to be next to the controller.

### Security: S0 and S2

| | S0 (legacy) | S2 (since 2017) |
|---|---|---|
| Encryption | AES-128 (an OFB/CBC-MAC construction) | AES-128 CCM |
| Key exchange | The network key is sent encrypted with a **temporary key of all zeros**: whoever captures the inclusion has the key | **ECDH on Curve25519**; the device's public key is authenticated with its **DSK** |
| Nonces | One nonce request and report per encrypted frame: three frames per command, more battery | Synchronized pseudo-random nonces (SPAN) after a first exchange |
| Classes | One network key | **S2 Unauthenticated**, **S2 Authenticated**, **S2 Access Control** (locks, garage doors), each with its own key; plus S0 for old devices |

The **DSK** (device-specific key) is 40 decimal digits derived from the device's public key, printed on the device and in its QR code. The first five digits are the **PIN** the user types (or the controller reads from the QR code) to confirm that the key exchanged is the device's own and not a man in the middle's. Unauthenticated means no PIN check.

Known weaknesses (rule of thumb: check the device's and controller's firmware):
- S0 key capture at inclusion; any S0 network whose inclusion was recorded is open.
- **Downgrade at inclusion**: an attacker who interferes with inclusion makes an S2-capable lock fall back to S0 (shown by Pen Test Partners in 2018 as "Z-Shave"). Controllers should refuse S0 for S2-capable devices and show the granted class; check it after including a lock.
- Unencrypted devices: anything included without security can be controlled by anyone who knows the Home ID and node ID, which are sent in clear in every frame.

### The application layer: command classes

Everything above the network is a **command class** (CC): a numbered set of commands. A command on the air is `[CC] [command] [parameters]`:

| CC | Name | Used for |
|---|---|---|
| `20` | Basic | Generic on/off/level; mapped to the device's main function |
| `25` | Switch Binary | Plugs, relays: `25 01 FF` = set on, `25 01 00` = off, `25 02` = get, `25 03` = report |
| `26` | Switch Multilevel | Dimmers, blinds |
| `31` | Sensor Multilevel | Temperature, humidity, luminance |
| `32` | Meter | Energy (kWh), power (W), voltage, current |
| `5B` | Central Scene | Button presses on scene controllers |
| `5E` | Z-Wave Plus Info | Role type and icons |
| `60` | Multi Channel | Endpoints of a multi-function device (a double plug) |
| `62` | Door Lock | Locks |
| `6C` | Supervision | Confirms that a command was applied, not just received |
| `70` | Configuration | Device-specific parameters (numbered, documented by the maker) |
| `71` | Notification | Events: door open, water leak, tamper, lock jammed |
| `72` | Manufacturer Specific | Manufacturer, product type and ID: how host software finds the device's configuration file |
| `7A` | Firmware Update Meta Data | OTA updates |
| `80` | Battery | Level and low-battery warning |
| `84` | Wake Up | Interval and notifications of sleeping nodes |
| `85` | Association | Where the device sends its reports: group 1, the **Lifeline**, points to the controller |
| `86` | Version | Library and command class versions |
| `98`, `9F` | Security (S0), Security 2 | Encapsulation: secured commands travel inside these |

### The Serial API: how a host talks to the controller

The USB stick is a Z-Wave SoC running the **Serial API** firmware, exposed as a serial port (a USB CDC device or a USB-UART bridge, 115200 bit/s 8N1). The host software (Z-Wave JS, section 17) does everything else. Frames (normative, from the Serial API host application programming guide):

```text
Data frame:  01 │ LEN │ TYPE │ FUNC │ data ... │ CHK
             SOF   │     00 = request, 01 = response
                   └── number of bytes from LEN to the last data byte (excludes SOF and CHK)
             CHK = FF XOR every byte from LEN to the last data byte
Single bytes: 06 ACK (frame received, checksum good), 15 NAK (checksum bad), 18 CAN (collision: resend)
```

Every data frame is acknowledged with `06`. Some requests get a **response** (same function ID, type `01`), and commands that take time also get a **callback** later (type `00`, same function ID, with the callback ID the host chose).

| FUNC | Name | Purpose |
|---|---|---|
| `02` | `SerialApiGetInitData` | Node list of the network |
| `04` | `ApplicationCommandHandler` | **Unsolicited**: a command received from a node |
| `07` | `SerialApiGetCapabilities` | Firmware version, manufacturer, supported functions |
| `13` | `SendData` | Send a command to a node |
| `15` | `GetVersion` | Library version string |
| `20` | `MemoryGetId` | The controller's Home ID and node ID |
| `4A`, `4B` | `AddNodeToNetwork`, `RemoveNodeFromNetwork` | Inclusion, exclusion |

Two examples, computed by hand (illustrative):

```text
MemoryGetId request:      01 03 00 20 DC                    (FF ^ 03 ^ 00 ^ 20 = DC)

SendData, node 3, Switch Binary Set on:
  host → stick:   01 0A 00 13 03 03 25 01 FF 25 01 19
                  │  │  │  │  │  │  └──┬───┘ │  │  └ checksum
                  │  │  │  │  │  │     │     │  └ callback ID 01
                  │  │  │  │  │  │     │     └ TX options 25: ACK | AUTO_ROUTE | EXPLORE
                  │  │  │  │  │  │     └ command: CC 25, Set (01), value FF
                  │  │  │  │  │  └ data length 3
                  │  │  │  │  └ node ID 3
                  │  │  │  └ SendData
                  │  │  └ request
  stick → host:   06                                 ACK of the frame
  stick → host:   01 04 01 13 01 E8                  response: accepted
  host → stick:   06
  stick → host:   01 05 00 13 01 00 E8               callback 01: transmit complete, OK
                                                     (newer firmware appends a transmission report)
```

The plug of the example setup is included with **S2**: it ignores this unencrypted Set. Real host software wraps the command in Security 2 encapsulation (CC `9F`), which needs the network keys, the nonce state and the CCM computation: one more reason not to write your own controller (section 17).

---

## 10. EnOcean

EnOcean makes radios for **energy harvesting** devices: a light switch whose rocker drives a small electromagnetic generator, a window contact or room sensor powered by a solar cell, a thermostat valve powered by a thermoelectric generator. One press produces on the order of 100 µJ, enough for a few telegrams of about a millisecond each. That constraint shapes everything: short telegrams, no listen-before-talk, mostly unidirectional sensors, repetition instead of acknowledgment.

The radio protocol is standardized as **ISO/IEC 14543-3-10**; the **EnOcean Alliance** publishes the **EnOcean Equipment Profiles (EEP)**, which say what the data bytes mean. Chips and modules come from EnOcean GmbH.

### The radio

| Region | Frequency | Modulation | Rate |
|---|---|---|---|
| Europe and others | 868.3 MHz | ASK | 125 kb/s |
| North America | 902.875 MHz | FSK | 125 kb/s |
| Japan | 928.35 MHz | FSK | 125 kb/s |
| Older North American devices | 315 MHz | ASK | 125 kb/s |

- A telegram is sent as up to **three sub-telegrams** at random intervals within a few tens of milliseconds; the receiver keeps the first good one. That is the reliability mechanism.
- **Repeaters** (level 1 or 2) retransmit telegrams once or twice; the status byte counts repetitions.
- **Line-powered actuators** (relays, dimmers) listen all the time and can send; battery-less sensors can't receive. Bidirectional battery devices (thermostat valves) receive in a short window after they transmit, like ESB's ACK payloads.

### ERP1 telegrams and profiles

An ERP1 radio telegram (the classic format; ERP2 is a later, more compact one) carries:

```text
 RORG (1) │ Data (1 to 14) │ Sender ID (4) │ Status (1) │ (CRC or checksum on the air, checked by the module)
```

| RORG | Name | Data | Typical device |
|---|---|---|---|
| `F6` | RPS, repeated switch communication | 1 byte | Rocker switches, key cards |
| `D5` | 1BS, 1-byte communication | 1 byte | Contacts |
| `A5` | 4BS, 4-byte communication | 4 bytes | Temperature, humidity, occupancy, light sensors |
| `D2` | VLD, variable length data | 1 to 14 bytes | Actuators, newer devices |
| `D4` | UTE, universal teach-in | 7 bytes | Bidirectional teach-in |
| `30`, `31`, `35` | Secure telegrams and secure teach-in | | Devices with security |

The **sender ID** is a 32-bit identifier, unique per chip (or one of the 128 IDs of a gateway's **base ID** range, below). There is no network: any receiver hears any sender, and each receiver keeps its own list of senders it was **taught in** to.

An **EEP** is written `RORG-FUNC-TYPE`. Three used in the example setup (normative, from the EEP specification):

| EEP | Device | Decoding |
|---|---|---|
| **F6-02-01** | Rocker switch, 2 rockers | Data bits 7:5 `R1` = button (0 = AI, 1 = A0, 2 = BI, 3 = B0), bit 4 `EB` = 1 pressed, 0 released, bits 3:1 `R2` second button, bit 0 `SA` second action valid. Status bits 5 `T21` and 4 `NU`: `30` for a press with a button number, `20` for a release |
| **D5-00-01** | Single input contact | Data bit 3 `LRN` (0 = teach-in telegram, 1 = data), bit 0 contact (0 open, 1 closed): `09` closed, `08` open |
| **A5-02-05** | Temperature sensor, 0 to 40 °C | Data `DB3 DB2 DB1 DB0`: `DB1` is the temperature, **inverted**: T = (255 − DB1) × 40 / 255 °C; `DB0` bit 3 = LRN |

**Teach-in** is how a receiver learns a sender: for RPS switches, put the receiver in learn mode and press the rocker; for 1BS and 4BS sensors, a telegram with the LRN bit at 0 (some carry the EEP in it, "teach-in with profile"); for bidirectional devices, the UTE exchange. A Linux gateway's teach-in is just a table of sender IDs and EEPs (section 17).

### ESP3: the serial protocol of the gateways

USB gateways (USB 300 and others built on the TCM 310 module) speak **ESP3** (EnOcean Serial Protocol 3) at **57600 bit/s 8N1**. Every packet (normative, from the ESP3 specification):

```text
 55 │ Data length (2, MSB first) │ Optional length (1) │ Packet type (1) │ CRC8H │ Data │ Optional data │ CRC8D
 sync  └──────────────────── header ──────────────────────────────────┘
 CRC8: polynomial x⁸ + x² + x + 1 (07), initial value 00, over the header (CRC8H) and over data + optional data (CRC8D)
```

| Packet type | Name |
|---|---|
| `01` | `RADIO_ERP1`: a received or transmitted ERP1 telegram |
| `02` | `RESPONSE`: answer to a command; first data byte is the return code (`00` OK, `01` error, `02` not supported, `03` wrong parameter, `04` operation denied) |
| `03` | `RADIO_SUB_TEL` |
| `04` | `EVENT` |
| `05` | `COMMON_COMMAND`: commands to the module itself |
| `06` | `SMART_ACK_COMMAND` |
| `09`, `0A` | `RADIO_MESSAGE`, `RADIO_ERP2` |

For a received `RADIO_ERP1`, the optional data (7 bytes) is: number of sub-telegrams (1), destination ID (4, `FFFFFFFF` for broadcast), signal strength as a positive number of −dBm (1), security level (1).

**The rocker press of the example setup** (sender `05 1A 2B 3C`, button A0 pressed, received at −45 dBm; CRCs computed by hand, illustrative):

```text
55                     sync
00 07                  data length 7
07                     optional length 7
01                     RADIO_ERP1
7A                     CRC8H over 00 07 07 01
F6 30 05 1A 2B 3C 30   data: RORG F6, data 30 (R1 = 1: A0, EB = 1: pressed), sender ID, status 30
01 FF FF FF FF 2D 00   optional: 1 sub-telegram, broadcast, 2D = 45 → −45 dBm, not secure
A3                     CRC8D over the 14 bytes of data and optional data
```

The release follows as `F6 00 05 1A 2B 3C 20`. Two common commands the gateway script of section 17 sends:

```text
CO_RD_VERSION:  55 00 01 00 05 70 03 09     (common command 03)
CO_RD_IDBASE:   55 00 01 00 05 70 08 38     (common command 08: the module's base ID)
```

**The base ID.** To send telegrams that actuators accept, the gateway uses one of 128 consecutive sender IDs starting at its **base ID** (in the range `FF800000` to `FFFFFF80`), or its chip ID. Actuators are taught in to that ID. The base ID can be changed only a limited number of times (10, normative): don't write it in a script that runs at every start.

### Security

Classic EnOcean telegrams are neither encrypted nor authenticated: a captured switch press can be replayed, and a fake telegram from a known sender ID is accepted. The **security** extension adds AES-128 encryption, a **rolling code** and a CMAC on each telegram, with keys exchanged at a secure teach-in (RORG `35`). Use secure devices for anything that opens a door or a window; for a greenhouse light, a replayed rocker press is a nuisance, not a breach (section 13).

---

## 11. Telemetry and serial-link radios: SiK and XBee

These modules hide the radio behind a serial port: on one side a UART, on the other side the same UART somewhere else. They are the quickest way to get a link of hundreds of meters to kilometers, and their firmware is the protocol.

### SiK

**SiK** is open-source firmware for radios built on the Silicon Labs **Si1000** (an 8051 with a sub-GHz radio): the "3DR radio" and HopeRF HM-TRP modules and their copies, and with a fork the RFDesign RFD900 family. It came out of the drone world and is still the default telemetry link for ArduPilot and PX4 ground stations, but it carries any byte stream.

- **Frequency hopping** between `MIN_FREQ` and `MAX_FREQ` over `NUM_CHANNELS`, with **TDM**: the two radios take turns, and each knows when the other transmits.
- **Golay error correction** (optional, halves the throughput) and **MAVLink framing** (optional: packets aligned on MAVLink messages, and a `RADIO_STATUS` message injected with RSSI, noise and buffer state, which ground stations use for flow control).
- European builds add **duty cycle** and **listen before talk** parameters.

Parameters (normative for SiK 2.x; read your module's list with `ATI5`, some forks differ):

| Register | Name | Meaning | Example setup |
|---|---|---|---|
| S1 | `SERIAL_SPEED` | UART rate in kbaud (57 = 57600) | 57 |
| S2 | `AIR_SPEED` | Air data rate in kb/s (2 to 250) | 64 |
| S3 | `NETID` | Network ID: both ends must match | 25 (placeholder) |
| S4 | `TXPOWER` | Output power in dBm | 10, for the 433 MHz SRD band with a 0 dBi antenna |
| S5 | `ECC` | Golay error correction | 0 |
| S6 | `MAVLINK` | 0 raw, 1 MAVLink framing, 2 low latency | 0 |
| S8, S9 | `MIN_FREQ`, `MAX_FREQ` | Hopping range in kHz | 433050, 434790 |
| S10 | `NUM_CHANNELS` | Hopping channels | 10 |
| S11 | `DUTY_CYCLE` | Maximum transmit percentage | 10 |
| S12 | `LBT_RSSI` | Listen-before-talk threshold, 0 = off | 0 |
| S14 | `RTSCTS` | Hardware flow control | 0 |
| S15 | `MAX_WINDOW` | Maximum TDM window in ms | 131 |

Both ends must match `NETID`, `AIR_SPEED`, frequencies, channels and `ECC`. The **433 MHz SRD band** in Europe allows 10 mW ERP with a duty cycle of 10 % over the whole band (section 4): a continuous telemetry stream doesn't fit, a pump controller that reports once a minute does. Many SiK radios ship at 20 dBm (100 mW), which is legal at 915 MHz in the US, not at 433 MHz in Europe: set `TXPOWER` before the first transmission. Section 18 configures a pair over the serial port.

### XBee

**Digi XBee** modules exist in many radio variants with one serial interface style:

| Family | Band | Protocols (firmware) |
|---|---|---|
| XBee 3 | 2.4 GHz | Zigbee, 802.15.4, DigiMesh (a firmware choice), BLE for configuration, MicroPython |
| XBee SX 868, XBee 868LP | 863 to 870 MHz, Europe | DigiMesh, point-to-multipoint, with the European duty cycle handled by the firmware |
| XBee-PRO 900HP, XBee SX | 902 to 928 MHz, Americas | DigiMesh, point-to-multipoint, FHSS |

**DigiMesh** is Digi's own mesh: all nodes are the same type (no coordinator), any node can sleep in a synchronized schedule, routes are discovered on demand. Two interface modes:

- **Transparent mode** (`AP=0`): bytes in, bytes out, to the destination in `DH`/`DL`. Configure with AT commands after the `+++` escape (one second of silence before and after).
- **API mode** (`AP=1`, or `AP=2` with escaping): framed packets with addresses, delivery status and received signal strength. Use API mode for anything with more than two nodes.

```text
API frame:   7E │ Length (2, MSB first) │ Frame data (frame type + fields) │ Checksum
             Checksum = FF − (sum of frame data bytes & FF)
             AP=2 escapes 7E, 7D, 11, 13 in everything after the start byte as 7D, (byte XOR 20)
```

| Frame type | Name |
|---|---|
| `08` | AT command (to the local module) |
| `88` | AT command response |
| `10` | Transmit request: frame ID, 64-bit destination, 16-bit destination (`FFFE` unknown), broadcast radius, options, data |
| `8B` | Transmit status: delivery status, retries, discovery status |
| `90` | Receive packet: 64-bit source, 16-bit source, options, data |
| `8A` | Modem status |

The classic example from Digi's documentation, a query of the node identifier: `7E 00 04 08 01 4E 49 5F` (frame type `08`, frame ID `01`, command `NI`; 08 + 01 + 4E + 49 = A0, FF − A0 = 5F). Section 18 reads and writes frames from Python.

Useful AT commands: `ID` (network ID), `CH` or the channel mask (radio-dependent), `SH`/`SL` (the module's 64-bit address), `DH`/`DL` (destination), `NI` (node name), `AP` (API mode), `WR` (save), `CN` (leave command mode). The 64-bit address is the identity; node names are labels.

---

## 12. Remote controls, rolling codes and wireless keyboards

Three device classes that show what happens when a proprietary link carries something that matters, and that a Linux engineer meets in a security review or with an SDR on the desk.

### Fixed-code remotes

The cheapest 433.92 MHz remotes (sockets, gates, doorbells, alarm sensors) use encoder chips such as the **EV1527** or the older **PT2262** with OOK:

- **EV1527:** a 20-bit ID programmed at the factory plus 4 data bits (the buttons), preceded by a sync pulse. Each bit is a pulse and a gap in a 1:3 or 3:1 ratio (a `0` is short high and long low, a `1` long high and short low), with a basic period of a few hundred microseconds set by a resistor. The word repeats for as long as the button is held.
- **PT2262:** address pins wired to high, low or floating (three states), so 8 address pins give 3⁸ = 6561 codes; often set with DIP switches or solder pads, often left at the factory default.

The code never changes. **A recording is the key**: any SDR replays it, and with 6561 or even 2²⁰ codes, trying them all over the air is a matter of minutes to hours. `rtl_433` decodes most of these (see the [SDR note](../../hardware/sdr/sdr_v1_2026-11-12.md) and the [sub-GHz note](../sub-ghz-metering/sub-ghz-wireless_v1_2026-11-28.md#sdr-on-the-bench)). Use them for doorbells and sockets, not for doors.

### Rolling codes: KeeLoq and what followed

A rolling-code remote encrypts a **counter** with a key the receiver knows, so every press sends a different code. Microchip's **KeeLoq** encoders (HCS200, HCS301 and others), introduced in the 1990s, are the classic example and are still in gate and garage remotes. An HCS301 transmission is 66 bits (normative, from the data sheet):

```text
 ┌──────────── 32 bits, encrypted ("hopping code") ─────────────┐┌──────────── 34 bits, in clear ──────────────┐
 │ button status (4) │ overflow (2) │ discrimination (10) │ counter (16) ││ serial number (28) │ buttons (4) │ VLOW │ RPT │
```

The receiver keeps, for each learned remote, the device key (derived from a **manufacturer key** and the serial number, or from a seed) and the last counter. It decrypts the hopping code, checks that the discrimination bits match the serial number, and compares the counter with the stored one:

| Counter ahead of the stored value by | Receiver action |
|---|---|
| 1 to a small window (16 for example) | Accept, store the new counter |
| More, up to a large window (32 768) | Accept only if **two consecutive** codes arrive (resynchronization after presses out of range) |
| Zero or behind | Reject: a replay |

What broke, and why it matters for your own designs:
- **Replay with jamming** (RollJam, Samy Kamkar, 2015): jam the receiver while recording the first press, so it doesn't arrive; the user presses again; jam and record the second, and replay the first. The receiver opens, the attacker keeps the second code, still unused and valid. A counter check alone can't detect it; a receiver that expects codes to be used **within seconds** of generation (a time component, or a challenge-response with a two-way remote) can.
- **Resynchronization abuse**: windows that accept old sequences after resync (the "RollBack" attack on several car makers' keyless systems, 2022) turn a few recorded presses into a reusable unlock.
- **Weak cipher and shared secrets**: KeeLoq's 64-bit key and its structure fell to cryptanalysis (slide and meet-in-the-middle attacks published in 2007 and 2008), and **power analysis** of a receiver recovered a manufacturer key (Eisenbarth et al., CRYPTO 2008), from which every remote of that maker can be cloned after eavesdropping one transmission. A secret shared by a whole product line is one extraction away from total failure.

Modern rolling-code chips use AES and longer counters, and car keys moved to two-way challenge-response, then to UWB distance bounding against relay attacks (see the [UWB note](../uwb/uwb_v1_2026-11-26.md)).

### Wireless keyboards and mice

Many 2.4 GHz keyboards and mice of the 2000s and 2010s were built on nRF24L01+-class radios and the nRF24LU1+ USB receiver (an nRF24 with an 8051 and USB), running ESB-derived protocols; Logitech **Unifying** (up to 6 devices on one receiver) is the best known. Their history is a list of what goes wrong:

| Year | Finding | Cause |
|---|---|---|
| 2009 to 2010 | Keystrokes of 27 MHz keyboards, then of 2.4 GHz Microsoft keyboards decoded (KeyKeriki, Dreamlab) | No encryption, or XOR with the device address |
| 2011 | Promiscuous sniffing of the nRF24L01+ (Travis Goodspeed) | Not a vulnerability: a trick that lets a cheap radio see unknown ESB addresses (section 19) |
| 2015 | KeySweeper: a phone charger that logs Microsoft keyboard keystrokes (Samy Kamkar) | Same as above |
| 2016 | **MouseJack** (Bastille): keystroke injection into receivers of many brands, from about 100 m with a USB dongle; forced pairing of a new device | Mice sent unencrypted packets, and receivers accepted unencrypted keyboard packets on a mouse's address |
| 2016 | **KeySniffer** (Bastille): cheap keyboards sending keystrokes in clear | No encryption at all |
| 2019 | Unifying key extraction from a recorded pairing, and injection on encrypted devices (Marcus Mengs and others) | Pairing that exposes the key material on the air; weak handling of encrypted reports |

Fixes and what to do from Linux:
- Unifying receivers with Nordic chips can be updated. **fwupd** knows them: `fwupdmgr get-devices` lists the receiver and its firmware, `fwupdmgr update` installs fixes from LVFS. Receivers built on other chips couldn't be updated: replace them.
- The kernel's `hid-logitech-dj` and `hid-logitech-hidpp` drivers expose the receiver and its paired devices; **Solaar** shows them, pairs and unpairs, and warns about receivers with old firmware. Unpair devices that are no longer used.
- Logitech's newer **Bolt** receivers use Bluetooth LE with security; Bluetooth keyboards with LE Secure Connections pairing ([Bluetooth note](../bluetooth/bluetooth_v1_2026-11-21.md)) or a cable are the choice for an administrator's desk.
- In an audit, a 2.4 GHz HID receiver is a USB keyboard that anybody within range may be able to type on: treat unknown receivers on servers and kiosks as findings.

The common lessons for section 13: **authenticate every packet**, never let a device class (mouse) do what another class (keyboard) may do, and don't send keys over the air during pairing.

---

## 13. Securing a proprietary link

### What the chip gives you

An address and a CRC. The address filters packets; it is sent in clear in every packet and found by sniffing in minutes (section 19). The CRC detects noise; anybody can compute it. With no further work, a proprietary link has these properties:

| Threat | Possible? | What it takes |
|---|---|---|
| **Eavesdropping** | Yes | The same chip, the channel and the address; or an SDR |
| **Replay** | Yes | A recording |
| **Injection and spoofing** | Yes | The same chip, the address and the payload format |
| **Jamming** | Always, on any radio | A transmitter on the channel (illegal) |
| **Cloning a device** | Yes | Read the firmware or the keys out of one device |
| **Battery drain** | Often | Packets that make a device wake up, answer or retry |

The goal is not to make attacks impossible (jamming never is) but to make them **detectable** and **local**: an injected or replayed packet is rejected, a jammed sensor raises an alarm, and a key extracted from one sensor opens nothing else.

### Design goals for the greenhouse link

1. **Integrity and authenticity of every packet** (mandatory): a MIC computed with a key the attacker doesn't have.
2. **Freshness**: a counter that never repeats, checked by the receiver.
3. **Confidentiality** of the readings (cheap once you have an AEAD cipher; useful for occupancy-like data).
4. **One key per device**, so extracting one sensor's key exposes one sensor.
5. **Recovery** after a battery change or a reset, without manual resynchronization.
6. Fit in **32 bytes** with the nRF24L01+, on a small MCU, without draining the battery.

### The frame

**AES-128 in CCM mode** fits these constraints: the same construction as Bluetooth LE and IEEE 802.15.4 (CCM*), an AES engine in almost every radio MCU, standard implementations (PSA Crypto or mbedTLS on the MCU, the Python `cryptography` package on the gateway). It encrypts the payload and authenticates the payload plus a header sent in clear (the **associated data**).

```text
 0      1            5            9                         17          21
 ┌──────┬────────────┬────────────┬─────────────────────────┬───────────┐
 │ 11   │ node ID    │ counter    │ encrypted readings (8)  │ MIC (4)   │
 └──────┴────────────┴────────────┴─────────────────────────┴───────────┘
 └─────── associated data: authenticated, in clear ─┘
 Nonce (13 bytes) = node ID (4) │ counter (4) │ version and type (1) │ 00 00 00 00
```

- **The MIC length** is a trade-off with the 32-byte payload: 4 bytes means an attacker has a 1 in 2³² chance per forged packet. At the link's best rate (a packet every millisecond), that is on average 25 days of continuous transmission per success, which the gateway notices long before (it logs every MIC failure). Use **8 bytes** for commands to actuators.
- **The nonce must never repeat with the same key**, or CCM leaks the XOR of two plaintexts and allows forgeries. The node ID and the counter make it unique per node; the key per node makes it unique even if two nodes shared an ID by mistake.
- **The header is authenticated**: changing the node ID or the counter in transit breaks the MIC.

### Counters that survive a reset

A counter in RAM restarts at zero after a battery change, and the gateway would then reject everything (or worse, a careless gateway would accept old values). Keep it in flash without writing flash for every packet:

```text
At boot:   stored = read_flash()                  # e.g. 3072
           write_flash(stored + 1024)             # reserve the next block before using it
           counter = stored                       # use 3072 to 4095
Each frame: counter += 1
           if counter == reserved limit: write_flash(limit + 1024)
```

A reset skips at most 1024 values: harmless with a 32-bit counter (four billion values, more than a thousand years at one frame a minute). Flash wear: one write per 1024 frames or per boot. Never derive a nonce from a random 32-bit number (two frames share one after about 65 000 frames, by the birthday bound) or from a clock alone.

### Keys

- **Diversify**: the gateway holds a **master key**; each node holds only `K_node = AES-CMAC(master, "greenhouse-node-key" ‖ node ID)`, computed at production. The gateway recomputes it from the node ID it reads in the header.
- **Provision by wire or by proximity** (a programming cable, NFC, a QR code read by the installer's phone), never in clear over the air: that is the S0 lesson of section 9 and the Unifying lesson of section 12. If you need over-the-air pairing, use an authenticated key exchange (ECDH with an out-of-band check, as Z-Wave S2 and BLE LE Secure Connections do).
- Store the master key on the gateway readable only by the gateway service (`0600`, its own user), or in a TPM or secure element when the board has one.
- Reserve bits for a **key version** in the header so keys can be rotated.
- **Debug ports**: a key in a sensor's flash is as safe as the MCU's read-out protection. Enable it in production (section 20).

### Commands to actuators

A sensor report going stale is harmless; a command replayed to a valve or a lock is not. For downlink:
- Send commands in **ACK payloads** (section 7), with the gateway's own counter per node, and the node rejecting any counter that is not higher than the last one it accepted.
- For anything that opens, unlocks or starts a motor, use **challenge-response**: the node includes a fresh random value in its uplink, and the command must carry it inside the authenticated data. A recorded command is then useless a second later, which also defeats the RollJam pattern of section 12.
- Relay attacks (forwarding a whole exchange to a device far away) need distance bounding: see the [UWB note](../uwb/uwb_v1_2026-11-26.md).

### Jamming and silence

You can't prevent jamming, but you can notice it:
- **Supervision**: the gateway knows each node's period (60 s) and raises an alarm after, for example, 5 missing reports. Alarm systems call this supervision; it also catches flat batteries and fallen antennas.
- **Energy without packets**: an `RPD` that stays set (or an RSSI that stays high on a smarter radio) while no valid packet arrives points to interference or jamming, not to a dead node.
- Log MIC failures and counter rejections per node: a steady trickle is a bug, a burst is somebody trying.

### Reference code: the gateway's side of the frame

Illustrative Python 3, using the `cryptography` package (`apt install python3-cryptography`). The node does the same with its MCU's crypto library (for example `psa_aead_encrypt()` with `PSA_ALG_AEAD_WITH_SHORTENED_TAG(PSA_ALG_CCM, 4)` in PSA Crypto):

```python
#!/usr/bin/env python3
"""greenhouse_frame.py: encode and verify the greenhouse sensor frame (illustrative)."""
import struct

from cryptography.exceptions import InvalidTag
from cryptography.hazmat.primitives.ciphers import algorithms
from cryptography.hazmat.primitives.ciphers.aead import AESCCM
from cryptography.hazmat.primitives.cmac import CMAC

VTYPE_MEASUREMENT = 0x11                # version 1, type 1
HEADER = struct.Struct("<BII")          # version/type, node ID, counter: 9 bytes
READING = struct.Struct("<hHHH")        # 0.01 °C, 0.01 %, soil raw, battery mV: 8 bytes
MIC_LEN = 4
FRAME_LEN = HEADER.size + READING.size + MIC_LEN   # 21


def node_key(master_key: bytes, node_id: int) -> bytes:
    """Per-node key: AES-CMAC(master, label || node ID)."""
    mac = CMAC(algorithms.AES(master_key))
    mac.update(b"greenhouse-node-key" + struct.pack("<I", node_id))
    return mac.finalize()


def _nonce(vtype: int, node_id: int, counter: int) -> bytes:
    return struct.pack("<IIB", node_id, counter, vtype) + bytes(4)   # 13 bytes


def encode(key: bytes, node_id: int, counter: int,
           temp_c: float, hum_pct: float, soil: int, batt_mv: int) -> bytes:
    """What the node sends. Used here for tests and for a node simulator."""
    header = HEADER.pack(VTYPE_MEASUREMENT, node_id, counter)
    plain = READING.pack(round(temp_c * 100), round(hum_pct * 100), soil, batt_mv)
    sealed = AESCCM(key, tag_length=MIC_LEN).encrypt(
        _nonce(VTYPE_MEASUREMENT, node_id, counter), plain, header)
    return header + sealed                 # ciphertext followed by the MIC


class FrameError(Exception):
    pass


def decode(frame: bytes, master_key: bytes, last_counter: dict[int, int]) -> dict:
    """Verify and decrypt one frame. last_counter maps node ID -> last accepted counter
    and is updated only for a frame that passes every check."""
    if len(frame) != FRAME_LEN:
        raise FrameError(f"length {len(frame)}")
    vtype, node_id, counter = HEADER.unpack_from(frame)
    if vtype != VTYPE_MEASUREMENT:
        raise FrameError(f"version/type {vtype:#04x}")
    if node_id not in last_counter:
        raise FrameError(f"unknown node {node_id:#010x}")
    if counter <= last_counter[node_id]:
        raise FrameError(f"replay or old frame from {node_id:#010x}: {counter}")
    try:
        plain = AESCCM(node_key(master_key, node_id), tag_length=MIC_LEN).decrypt(
            _nonce(vtype, node_id, counter), frame[HEADER.size:], frame[:HEADER.size])
    except InvalidTag:
        raise FrameError(f"bad MIC from {node_id:#010x}") from None
    last_counter[node_id] = counter        # persist this before acting on the data
    t, h, soil, batt = READING.unpack(plain)
    return {"node": f"{node_id:08x}", "counter": counter, "temperature_c": t / 100,
            "humidity_pct": h / 100, "soil_raw": soil, "battery_mv": batt}


if __name__ == "__main__":
    master = bytes.fromhex("000102030405060708090a0b0c0d0e0f")   # placeholder: never use
    node = 0x4E520001
    counters = {node: 3071}
    f = encode(node_key(master, node), node, 3072, 21.37, 64.5, 512, 2950)
    print(len(f), f.hex(" "))
    print(decode(f, master, counters))
    try:
        decode(f, master, counters)                 # the same frame again
    except FrameError as e:
        print("rejected:", e)
```

Expected shape of the output (the ciphertext bytes depend on the key):

```text
21 11 01 00 52 4e 00 0c 00 00 ...
{'node': '4e520001', 'counter': 3072, 'temperature_c': 21.37, 'humidity_pct': 64.5, 'soil_raw': 512, 'battery_mv': 2950}
rejected: replay or old frame from 0x4e520001: 3072
```

The order of checks matters: cheap checks first (length, type, known node, counter), the MIC next, and the counter is **updated only after the MIC verified**, otherwise an attacker could push a node's counter to the maximum with forged packets and lock it out.

### Checklist

| Check | Why |
|---|---|
| Every packet carries a MIC over header and payload | Authenticity; the CRC is not one |
| Counter in the nonce, checked and stored by the receiver after verification | Replay protection without locking out a node |
| Counter persisted in blocks on the node | Survives resets without reusing nonces |
| One key per device, diversified from a master on the gateway | One extracted device is one compromised device |
| Keys provisioned by wire or proximity, or by an authenticated key exchange | Pairing in clear is the most attacked moment |
| Commands use a stronger MIC and challenge-response | Recorded commands are useless |
| Supervision of silent nodes, logging of MIC failures | Jamming and attacks become visible |
| Read-out protection on, debug port locked in production | Keys stay in the device |
| A version field | Change the format or the keys later |

---

## 14. Host architectures: SPI transceiver, co-processor, module or SDR

### Four ways to put the radio on the board

| Architecture | Examples | Who runs the protocol's timing | Linux side | Good for | Weak at |
|---|---|---|---|---|---|
| **Bare transceiver on SPI** | nRF24L01+, CC2500, SX1280 | The chip for packets and ACKs; Linux for everything else | spidev + libgpiod from user space, or a kernel driver | Low-rate sensors to a gateway, prototypes, lowest cost | Microsecond scheduling, hopping, high packet rates |
| **Radio SoC as co-processor** | nRF52840 dongle with ESB firmware, Z-Wave stick, EnOcean USB 300, ANT stick | The SoC's firmware | A serial port (USB CDC or UART) with a framed protocol | Anything with timing, a vendor ecosystem, robustness | Firmware to build, update and keep compatible |
| **Module with its own link** | SiK, XBee | The module | A serial port: transparent bytes or API frames | Range, quick results, certified modules | Flexibility, cost per node |
| **SDR** | RTL-SDR, HackRF | The host's DSP | librtlsdr, SoapySDR, GNU Radio, URH | Analysis, reverse engineering, receiving many protocols | Power, cost, transmit legality; not a product radio |

### What the kernel provides

Little, and that is normal for this note:
- **No subsystem** for nRF24, CC2500 or SX1280 packet radios in mainline. The kernel's IEEE 802.15.4 subsystem ([Zigbee note, section 13](../802-15-4-zigbee-thread/zigbee_v1_2026-12-01.md#13-linux-and-802154-the-kernel-subsystem-adapters-and-host-stacks)) is for 802.15.4 transceivers only. Out-of-tree drivers for the nRF24L01+ exist; user space over spidev is the usual path and the one used here.
- **USB serial drivers** for the co-processors and modules: `cdc_acm` (most modern sticks, the nRF52840 dongle, 800-series Z-Wave sticks), `cp210x`, `ftdi_sio` and `ch341` for sticks with a USB-UART bridge.
- **HID drivers** for wireless keyboard receivers (`hid-logitech-dj` and friends, section 12).
- `spidev`, the GPIO character device (libgpiod), and for SDRs the `dvb_usb_rtl28xxu` driver that must be kept away from the RTL-SDR (blacklist it, as the [SDR note](../../hardware/sdr/sdr_v1_2026-11-12.md) shows).

### Serial devices: names, permissions and ModemManager

Every co-processor and module in the example setup is a serial port; four of them on one board means `/dev/ttyACM0` and `/dev/ttyUSB0` will change with the order of enumeration. Use the stable links in `/dev/serial/by-id/`, or add your own:

```text
# /etc/udev/rules.d/60-ism-radios.rules   (illustrative: read the IDs with `udevadm info /dev/ttyACM0`)
# Z-Wave controller (CDC ACM)
SUBSYSTEM=="tty", ATTRS{idVendor}=="xxxx", ATTRS{idProduct}=="yyyy", SYMLINK+="zwave", GROUP="dialout", MODE="0660", ENV{ID_MM_DEVICE_IGNORE}="1"
# EnOcean USB 300 (FTDI bridge: match its serial number too)
SUBSYSTEM=="tty", ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6001", ATTRS{serial}=="<serial>", SYMLINK+="enocean", GROUP="dialout", MODE="0660", ENV{ID_MM_DEVICE_IGNORE}="1"
# SiK radio (FTDI or CP210x bridge, depending on the module)
SUBSYSTEM=="tty", ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6015", ATTRS{serial}=="<serial>", SYMLINK+="sik", GROUP="dialout", MODE="0660", ENV{ID_MM_DEVICE_IGNORE}="1"
# nRF52840 ESB co-processor (your firmware's own VID:PID, section 16)
SUBSYSTEM=="tty", ATTRS{idVendor}=="xxxx", ATTRS{idProduct}=="zzzz", SYMLINK+="esb", GROUP="dialout", MODE="0660", ENV{ID_MM_DEVICE_IGNORE}="1"
```

```bash
# udevadm control --reload && udevadm trigger --subsystem-match=tty
# ls -l /dev/zwave /dev/enocean /dev/sik /dev/esb
```

- **ModemManager** probes new serial ports with AT commands to find modems. A probe sent to a Z-Wave stick, an EnOcean gateway or a SiK radio is at best ignored, at worst changes a setting (`+++` and `AT` are SiK's own command syntax). `ID_MM_DEVICE_IGNORE` keeps it away; on a board without modems, disable ModemManager.
- Generic FTDI or CP210x bridges share vendor and product IDs between unrelated products: match the serial number too.
- One serial port, **one program**: the Z-Wave stick belongs to Z-Wave JS, the EnOcean gateway to its gateway service. Stop the service before poking at the port by hand (sections 17 and 18).

### Timing in user space

A Linux process wakes up on an interrupt in tens to hundreds of microseconds, with occasional delays of milliseconds under load (rule of thumb on a non-RT kernel). What that means for an nRF24L01+ PRX:
- The **ACK is sent by the chip**, 130 µs after the packet, whatever Linux is doing. User-space latency doesn't break the link protocol.
- The **RX FIFO holds 3 packets**. With auto-acknowledgment on, a PRX whose FIFO is full doesn't acknowledge, so the PTX retries: a slow host costs retries and battery, not silent loss, until the PTX runs out of retries.
- At three sensors and one packet a minute each, none of this matters. At 200 sensors or a stream, the board needs a co-processor (section 16).
- Things user space can't do well: frequency hopping in step with a transmitter, answering within a fixed slot, ACK payloads that depend on the packet just received.

---

## 15. An nRF24L01+ gateway in user space

### Wiring

| Module pin | Board | Notes |
|---|---|---|
| VCC | 3.3 V | Not 5 V. Add 10 µF and 100 nF at the module's pins; PA+LNA modules need their own 3.3 V regulator (section 5) |
| GND | GND | |
| CSN | SPI0 CS0 | Handled by the SPI controller |
| SCK, MOSI, MISO | SPI0 | Short wires; 4 MHz is plenty for this traffic |
| CE | A GPIO (line 25 of `gpiochip0` in the examples) | Output, driven by the gateway |
| IRQ | A GPIO (line 24 of `gpiochip0`) | Input, falling edge |

Declare the SPI device as in the [UWB note's wiring section](../uwb/uwb_v1_2026-11-26.md): a node with a placeholder compatible under the SPI controller, then `spidev` bound with `driver_override` (**Illustrative**):

```dts
&spi0 {
	status = "okay";

	radio@0 {
		compatible = "example,nrf24l01p";	/* placeholder: spidev attached through driver_override */
		reg = <0>;
		spi-max-frequency = <4000000>;
	};
};
```

```bash
# echo spidev > /sys/bus/spi/devices/spi0.0/driver_override
# echo spi0.0 > /sys/bus/spi/drivers/spidev/bind
# ls -l /dev/spidev0.0
# gpioinfo gpiochip0 | grep -E 'line +2[45]:'      # the CE and IRQ lines are free
```

Give the gateway's user access to the SPI device and the GPIO chip through a group instead of running it as root:

```text
# /etc/udev/rules.d/61-nrf24.rules
SUBSYSTEM=="spidev", KERNEL=="spidev0.0", GROUP="radio", MODE="0660"
SUBSYSTEM=="gpio", KERNEL=="gpiochip0", GROUP="radio", MODE="0660"
```

### A minimal driver

Illustrative Python 3 with `python3-spidev` and the libgpiod 2.x bindings (`python3-libgpiod` or `pip install gpiod`). It implements only what the gateway needs: probe, PRX configuration, receive, a PTX send for link tests, and an energy scan.

```python
#!/usr/bin/env python3
"""nrf24.py: minimal nRF24L01+ driver over spidev and libgpiod (illustrative)."""
import time
from datetime import timedelta

import gpiod
import spidev
from gpiod.line import Direction, Edge, Value

# Registers (section 7)
CONFIG, EN_AA, EN_RXADDR, SETUP_AW, SETUP_RETR, RF_CH, RF_SETUP, STATUS = range(8)
OBSERVE_TX, RPD, RX_ADDR_P0, RX_ADDR_P1, TX_ADDR = 0x08, 0x09, 0x0A, 0x0B, 0x10
FIFO_STATUS, DYNPD, FEATURE = 0x17, 0x1C, 0x1D
# Commands
R_REGISTER, W_REGISTER, R_RX_PAYLOAD, W_TX_PAYLOAD = 0x00, 0x20, 0x61, 0xA0
FLUSH_TX, FLUSH_RX, R_RX_PL_WID, NOP = 0xE1, 0xE2, 0x60, 0xFF
# STATUS bits
RX_DR, TX_DS, MAX_RT = 0x40, 0x20, 0x10

RATE_1M, RATE_2M, RATE_250K = 0x00, 0x08, 0x20
PWR_0DBM = 0x06


class NRF24Error(Exception):
    pass


class NRF24:
    def __init__(self, bus=0, dev=0, chip="/dev/gpiochip0", ce=25, irq=24, hz=4_000_000):
        self.spi = spidev.SpiDev()
        self.spi.open(bus, dev)
        self.spi.mode = 0
        self.spi.max_speed_hz = hz
        self._ce = ce
        self._irq = irq
        self.ce = gpiod.request_lines(chip, consumer="nrf24-ce", config={
            ce: gpiod.LineSettings(direction=Direction.OUTPUT, output_value=Value.INACTIVE)})
        self.irq = gpiod.request_lines(chip, consumer="nrf24-irq", config={
            irq: gpiod.LineSettings(direction=Direction.INPUT, edge_detection=Edge.FALLING)})

    # --- SPI primitives: one xfer2() keeps CSN low for the whole command -----------
    def _xfer(self, data):
        return self.spi.xfer2(list(data))

    def read_reg(self, reg, n=1):
        r = self._xfer([R_REGISTER | reg] + [NOP] * n)
        return r[1] if n == 1 else bytes(r[1:])

    def write_reg(self, reg, value):
        data = [value] if isinstance(value, int) else list(value)
        self._xfer([W_REGISTER | reg] + data)

    def write_check(self, reg, value):
        """Write, read back, and fail loudly: the cheapest test of wiring and power."""
        self.write_reg(reg, value)
        n = 1 if isinstance(value, int) else len(value)
        got = self.read_reg(reg, n)
        if got != (value if n == 1 else bytes(value)):
            raise NRF24Error(f"register {reg:#04x}: wrote {value!r}, read {got!r}")

    def command(self, cmd):
        return self._xfer([cmd])[0]            # every command returns STATUS

    def set_ce(self, on):
        self.ce.set_value(self._ce, Value.ACTIVE if on else Value.INACTIVE)

    # --- Bring-up ----------------------------------------------------------------
    def probe(self):
        """True if a chip answers. All 00 or all FF means no chip, no power or no MISO."""
        try:
            self.write_check(SETUP_AW, 0x01)
            self.write_check(SETUP_AW, 0x03)
        except NRF24Error:
            return False
        return True

    def _common(self, channel, rate):
        if not 0 <= channel <= 82:
            raise ValueError("stay inside 2400 to 2483.5 MHz (section 4)")
        self.set_ce(False)
        self.write_check(CONFIG, 0x0E)         # CRC on, 2 bytes, PWR_UP, PTX for now
        time.sleep(0.002)                      # 1.5 ms crystal start-up
        self.write_check(SETUP_AW, 0x03)       # 5-byte addresses
        self.write_check(RF_CH, channel)
        self.write_check(RF_SETUP, rate | PWR_0DBM)
        self.write_check(FEATURE, 0x04)        # EN_DPL
        self.write_reg(STATUS, RX_DR | TX_DS | MAX_RT)
        self.command(FLUSH_RX)
        self.command(FLUSH_TX)

    def configure_prx(self, channel, address, rate=RATE_1M):
        """Listen on pipe 1. address: 5 bytes in SPI order (least significant byte first)."""
        self._common(channel, rate)
        self.write_check(RX_ADDR_P1, address)
        self.write_check(EN_RXADDR, 0x02)
        self.write_check(EN_AA, 0x02)
        self.write_check(DYNPD, 0x02)
        self.write_check(CONFIG, 0x0F)         # PRIM_RX
        self.set_ce(True)                      # listening 130 µs later

    def configure_ptx(self, channel, address, rate=RATE_1M, ard=1, arc=15):
        """Send to address with auto-ACK: pipe 0 receives the ACK on the same address."""
        self._common(channel, rate)
        self.write_check(TX_ADDR, address)
        self.write_check(RX_ADDR_P0, address)
        self.write_check(EN_RXADDR, 0x01)
        self.write_check(EN_AA, 0x01)
        self.write_check(DYNPD, 0x01)
        self.write_check(SETUP_RETR, (ard << 4) | arc)   # (ard + 1) × 250 µs, arc retries

    # --- Data ----------------------------------------------------------------------
    def wait_irq(self, timeout_s):
        if self.irq.wait_edge_events(timedelta(seconds=timeout_s)):
            self.irq.read_edge_events()
            return True
        return False

    def receive(self):
        """Drain the RX FIFO. Yields (pipe, payload). Also called after a timeout,
        so a missed edge only delays packets."""
        while True:
            status = self.command(NOP)
            pipe = (status >> 1) & 0x07
            if pipe == 0x07:                   # RX FIFO empty
                break
            width = self._xfer([R_RX_PL_WID, NOP])[1]
            if width == 0 or width > 32:       # > 32: the data sheet says flush; this protocol never sends 0
                self.command(FLUSH_RX)
                break
            data = bytes(self._xfer([R_RX_PAYLOAD] + [NOP] * width)[1:])
            yield pipe, data
        self.write_reg(STATUS, RX_DR)

    def send(self, payload, timeout_s=0.1):
        """PTX: send one payload, return the retry count. Raises on MAX_RT."""
        self._xfer([W_TX_PAYLOAD] + list(payload))
        self.set_ce(True)
        time.sleep(0.00002)                    # CE pulse > 10 µs
        self.set_ce(False)
        self.wait_irq(timeout_s)
        status = self.command(NOP)
        retries = self.read_reg(OBSERVE_TX) & 0x0F
        self.write_reg(STATUS, RX_DR | TX_DS | MAX_RT)
        if status & MAX_RT:
            self.command(FLUSH_TX)             # otherwise the chip never sends again
            raise NRF24Error(f"no ACK after {retries} retries")
        if not status & TX_DS:
            self.command(FLUSH_TX)
            raise NRF24Error("no TX interrupt: check CE and IRQ wiring")
        return retries

    def scan(self, channels=range(0, 83), samples=200):
        """Energy scan: fraction of samples with RPD set (> -64 dBm), per channel."""
        self.write_reg(CONFIG, 0x0F)
        result = {}
        for ch in channels:
            self.set_ce(False)
            self.write_reg(RF_CH, ch)
            self.set_ce(True)
            time.sleep(0.0002)                 # settle
            hits = 0
            for _ in range(samples):
                hits += self.read_reg(RPD) & 1
                time.sleep(0.0005)
            result[ch] = hits / samples
        self.set_ce(False)
        return result

    def close(self):
        self.set_ce(False)
        self.write_reg(CONFIG, 0x08)           # power down
        self.ce.release()
        self.irq.release()
        self.spi.close()
```

### First contact

```bash
$ python3 -c 'import nrf24; r = nrf24.NRF24(); print("chip:", r.probe()); r.close()'
chip: True
$ python3 - <<'PY'
import nrf24
r = nrf24.NRF24()
r.probe()
r._common(78, nrf24.RATE_1M)
busy = r.scan(range(0, 83), samples=100)
for ch, f in busy.items():
    if f > 0.05:
        print(f"{2400 + ch} MHz  {f:.0%}")
r.close()
PY
```

`False` at the first command with both `00` or both `FF` read back points to wiring (MISO, CSN), power or the wrong SPI device; a value that reads back with some bits wrong points to a marginal supply or too long wires at too high a clock. The scan prints the busy channels; repeat it at different times of day before trusting channel 78 (section 6).

### The gateway service

The gateway ties sections 13 and 15 together: receive, verify, store counters, publish to MQTT, watch for silent nodes. Illustrative, with `paho-mqtt` 2.x:

```python
#!/usr/bin/env python3
"""nrf24-gateway.py: greenhouse sensors -> MQTT (illustrative)."""
import json
import logging
import os
import signal
import time
from pathlib import Path

import paho.mqtt.client as mqtt

import greenhouse_frame as gf
import nrf24

CHANNEL = 78
ADDRESS = bytes.fromhex("b4d2f0a1c3")        # SPI order; on air C3 A1 F0 D2 B4 (placeholder)
KEY_FILE = Path("/etc/nrf24-gateway/master.key")          # 16 bytes, mode 0600
STATE = Path("/var/lib/nrf24-gateway/counters.json")      # {"4e520001": 3072, ...}
NODE_PERIOD_S = 60
OFFLINE_AFTER = 5 * NODE_PERIOD_S

log = logging.getLogger("nrf24-gateway")


def load_state():
    data = json.loads(STATE.read_text())
    return {int(k, 16): v for k, v in data.items()}


def save_state(counters):
    tmp = STATE.with_suffix(".tmp")
    with open(tmp, "w") as f:
        json.dump({f"{k:08x}": v for k, v in counters.items()}, f)
        f.flush()
        os.fsync(f.fileno())
    os.replace(tmp, STATE)                      # atomic: never a half-written file


def main():
    logging.basicConfig(level=logging.INFO, format="%(levelname)s %(message)s")
    master = KEY_FILE.read_bytes()
    counters = load_state()                     # the nodes taught in at production
    last_seen = {n: 0.0 for n in counters}
    online = {n: False for n in counters}
    stats = {"frames": 0, "rejected": 0}

    client = mqtt.Client(mqtt.CallbackAPIVersion.VERSION2, client_id="nrf24-gateway")
    client.will_set("greenhouse/gateway/status", "offline", qos=1, retain=True)
    client.connect("localhost", 1883)
    client.loop_start()
    client.publish("greenhouse/gateway/status", "online", qos=1, retain=True)

    radio = nrf24.NRF24()
    if not radio.probe():
        raise SystemExit("nRF24L01+ not responding")
    radio.configure_prx(CHANNEL, ADDRESS)

    running = True
    def stop(*_):
        nonlocal running
        running = False
    signal.signal(signal.SIGTERM, stop)
    signal.signal(signal.SIGINT, stop)

    next_check = time.monotonic()
    while running:
        radio.wait_irq(1.0)
        for pipe, payload in radio.receive():
            stats["frames"] += 1
            try:
                reading = gf.decode(payload, master, counters)
            except gf.FrameError as e:
                stats["rejected"] += 1
                log.warning("pipe %d: %s", pipe, e)
                continue
            save_state(counters)                # before publishing: no replay after a crash
            node = int(reading["node"], 16)
            last_seen[node] = time.monotonic()
            if not online[node]:
                online[node] = True
                client.publish(f"greenhouse/{reading['node']}/availability", "online",
                               qos=1, retain=True)
            client.publish(f"greenhouse/{reading['node']}/state", json.dumps(reading), qos=1)

        now = time.monotonic()
        if now >= next_check:                   # supervision (section 13)
            next_check = now + 30
            for node, seen in last_seen.items():
                if online[node] and now - seen > OFFLINE_AFTER:
                    online[node] = False
                    client.publish(f"greenhouse/{node:08x}/availability", "offline",
                                   qos=1, retain=True)
            client.publish("greenhouse/gateway/stats", json.dumps(stats))

    radio.close()
    client.publish("greenhouse/gateway/status", "offline", qos=1, retain=True)
    client.loop_stop()
    client.disconnect()


if __name__ == "__main__":
    main()
```

Watch it:

```bash
$ mosquitto_sub -h 192.168.10.21 -t 'greenhouse/#' -v
greenhouse/gateway/status online
greenhouse/4e520001/availability online
greenhouse/4e520001/state {"node": "4e520001", "counter": 3072, "temperature_c": 21.37, ...}
```

**Measuring the link without guessing** (section 5):
- **Lost frames** after all retries: gaps in a node's counter sequence. Count them per node per day; the counter increments for every attempt the node makes, so a gap of one is one frame that never got through.
- **Retries**: the PRX can't see them. Put a second module on the laptop in PTX mode (`configure_ptx()` and `send()` above, with the PRX's address), place it where the sensor is, and log the retry count of a few hundred packets. Mostly 0 is a good link; regular retries mean the sensor's battery pays for it. A v2 frame could carry the node's own `ARC_CNT` of its previous packet.
- **Energy**: rerun the scan near the sensor's location.

### Running it as a service

```ini
# /etc/systemd/system/nrf24-gateway.service
[Unit]
Description=nRF24L01+ greenhouse gateway
After=network-online.target mosquitto.service
Wants=network-online.target

[Service]
Type=simple
User=nrf24gw
Group=nrf24gw
SupplementaryGroups=radio
ExecStartPre=+/bin/sh -c 'echo spidev > /sys/bus/spi/devices/spi0.0/driver_override; echo spi0.0 > /sys/bus/spi/drivers/spidev/bind || true'
ExecStart=/usr/bin/python3 /opt/nrf24-gateway/nrf24-gateway.py
WorkingDirectory=/opt/nrf24-gateway
StateDirectory=nrf24-gateway
ConfigurationDirectory=nrf24-gateway
Restart=on-failure
RestartSec=5
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
DeviceAllow=/dev/spidev0.0 rw
DeviceAllow=/dev/gpiochip0 rw
DevicePolicy=closed
RestrictAddressFamilies=AF_INET AF_INET6 AF_UNIX

[Install]
WantedBy=multi-user.target
```

The `+` in front of `ExecStartPre` runs that line as root (the service user can't write to sysfs); a udev rule that binds `spidev` when the SPI device appears does the same without it. `StateDirectory` gives the service `/var/lib/nrf24-gateway` writable under `ProtectSystem=strict`.

**Alternatives to this driver:** the **RF24** C++ library (with its Linux SPIDEV or other drivers) and its Python wrapper **pyRF24** are complete and widely used, with network and mesh layers on top (RF24Network, RF24Mesh). Their defaults (5-byte addresses, channel 76, 1 Mb/s, CRC-16, 32-byte static payloads) differ from this note's settings: configure both ends explicitly.

---

## 16. An ESB co-processor on USB

### Why move the radio to a microcontroller

When the gateway needs microsecond timing (hopping, slot schedules, ACK payloads built from the packet just received), high packet rates, or a radio that isn't a clone of unknown quality, put an nRF52840 (a USB dongle costs little more than a module) between the board and the air. The dongle runs ESB; the board exchanges **whole packets** over USB.

```mermaid
flowchart LR
    s["Sensors<br/>nRF24L01+ PTX"] -.ESB, ch 78.-> d["nRF52840 dongle<br/>ESB PRX firmware<br/>queue, timestamps, RSSI"]
    d -- "USB CDC ACM<br/>COBS frames" --> g["Board: gateway<br/>same decode and MQTT<br/>as section 15"]
```

### A host protocol for the dongle

Design it once, carefully: it will outlive several firmware versions.

```text
Frame on the wire:   COBS( type │ seq │ body │ CRC-16 ) 00
  COBS (consistent overhead byte stuffing) removes every 00 byte, so 00 marks the end of a frame:
  a lost byte costs one frame, and the reader resynchronizes at the next 00.
  The CRC (CRC-16/CCITT over type, seq and body) catches what USB doesn't: a UART variant, firmware bugs.
```

| Type | Direction | Body |
|---|---|---|
| `01` HELLO | Dongle → host | Protocol version, firmware version, radio settings: sent at start and on request |
| `02` CONFIG | Host → dongle | Channel, rate, addresses, pipes; answered by a HELLO |
| `10` RX | Dongle → host | Pipe, RSSI (−dBm), PID, timestamp (µs, 32 bits), length, payload |
| `11` RX_DROPPED | Dongle → host | Number of packets dropped because the host was slow |
| `20` TX | Host → dongle | Pipe, NO_ACK flag, payload (or an ACK payload to queue for a pipe) |
| `21` TX_RESULT | Dongle → host | `seq` of the TX, success or failure, retries |
| `7F` LOG | Dongle → host | Text, for debugging |

- A **version** in HELLO lets the host refuse a dongle it doesn't understand.
- **Timestamps from the dongle**, not from the host's reception time: USB batches packets.
- Counting **drops** on the dongle side makes a slow host visible.

### The firmware, in outline

Illustrative C for the nRF Connect SDK (Zephyr) and its ESB library; it is the shape of the program, not a complete project (the high-frequency clock start, USB device initialization and the COBS encoder depend on the SDK version and are left out):

```c
/* main.c: ESB PRX that forwards packets to the host (illustrative outline). */
#include <zephyr/kernel.h>
#include <zephyr/drivers/uart.h>
#include <esb.h>

K_MSGQ_DEFINE(rx_q, sizeof(struct esb_payload), 32, 4);
static atomic_t dropped;

static void esb_handler(const struct esb_evt *evt)
{
	struct esb_payload rx;

	if (evt->evt_id == ESB_EVENT_RX_RECEIVED) {
		while (esb_read_rx_payload(&rx) == 0) {
			if (k_msgq_put(&rx_q, &rx, K_NO_WAIT) != 0) {
				atomic_inc(&dropped);	/* host too slow: count, don't block */
			}
		}
	}
}

static int radio_init(void)
{
	/* nRF24 address on air C3 A1 F0 D2 B4: prefix = B4 (the byte the nRF24 sends last),
	 * base = the other four. Check the byte order against a known nRF24 (section 8). */
	static const uint8_t base0[4] = {0xE7, 0xE7, 0xE7, 0xE7};	/* pipe 0 unused */
	static const uint8_t base1[4] = {0xD2, 0xF0, 0xA1, 0xC3};
	static const uint8_t prefixes[2] = {0xE7, 0xB4};
	struct esb_config cfg = ESB_DEFAULT_CONFIG;
	int err;

	cfg.protocol = ESB_PROTOCOL_ESB_DPL;	/* dynamic payload length, nRF24 compatible */
	cfg.mode = ESB_MODE_PRX;
	cfg.bitrate = ESB_BITRATE_1MBPS;
	cfg.crc = ESB_CRC_16BIT;
	cfg.event_handler = esb_handler;
	cfg.selective_auto_ack = true;

	err = esb_init(&cfg);
	if (!err) err = esb_set_base_address_0(base0);
	if (!err) err = esb_set_base_address_1(base1);
	if (!err) err = esb_set_prefixes(prefixes, ARRAY_SIZE(prefixes));
	if (!err) err = esb_set_rf_channel(78);
	if (!err) err = esb_start_rx();
	return err;
}

int main(void)
{
	struct esb_payload rx;

	/* start the HF crystal, enable USB, send HELLO: see the SDK's ESB and CDC ACM samples */
	if (radio_init()) {
		return 0;
	}
	for (;;) {
		k_msgq_get(&rx_q, &rx, K_FOREVER);
		/* frame: type 0x10, seq, pipe, rssi, pid, timestamp, length, data; CRC; COBS; 00 */
		send_rx_frame(&rx, k_cyc_to_us_floor32(k_cycle_get_32()));
		send_drop_count_if_changed(atomic_get(&dropped));
	}
}
```

Build it from the nRF Connect SDK's ESB sample (`samples/esb/prx`) and a CDC ACM sample. Give the USB device **your own VID:PID or a product string** the udev rule can match: Zephyr's samples use a test VID:PID meant only for development. Update the dongle's firmware with its bootloader (the nRF52840 dongle has a USB DFU bootloader; production designs use MCUboot): keep the update path part of the design.

### The host side

The gateway of section 15 only changes its radio backend. Illustrative, with `pyserial`:

```python
#!/usr/bin/env python3
"""esb_dongle.py: read RX frames from the ESB co-processor (illustrative)."""
import struct

import serial

T_HELLO, T_RX, T_RX_DROPPED, T_LOG = 0x01, 0x10, 0x11, 0x7F
RX_HEAD = struct.Struct("<BBBIB")        # pipe, rssi, pid, timestamp_us, length


def cobs_decode(data: bytes) -> bytes:
    out = bytearray()
    i = 0
    while i < len(data):
        code = data[i]
        if code == 0 or i + code > len(data):      # a block can't run past the frame
            raise ValueError("bad COBS frame")
        out += data[i + 1:i + code]
        i += code
        if code < 0xFF and i < len(data):
            out.append(0)
    return bytes(out)


def crc16_ccitt(data: bytes, crc: int = 0xFFFF) -> int:
    for b in data:
        crc ^= b << 8
        for _ in range(8):
            crc = ((crc << 1) ^ 0x1021) & 0xFFFF if crc & 0x8000 else (crc << 1) & 0xFFFF
    return crc


class EsbDongle:
    def __init__(self, port="/dev/esb"):
        self.ser = serial.Serial(port, 115200, timeout=1.0)   # the rate is ignored by CDC ACM
        self.buf = bytearray()

    def frames(self):
        """Yield (type, seq, body) for every valid frame; drop corrupt ones."""
        while True:
            chunk = self.ser.read(256)
            if not chunk:
                yield None                  # timeout: lets the caller do supervision
                continue
            self.buf += chunk
            while (end := self.buf.find(0)) >= 0:
                raw, self.buf = bytes(self.buf[:end]), self.buf[end + 1:]
                try:
                    frame = cobs_decode(raw)
                except ValueError:
                    continue
                if len(frame) < 4 or crc16_ccitt(frame[:-2]) != int.from_bytes(frame[-2:], "little"):
                    continue
                yield frame[0], frame[1], frame[2:-2]

    def receive(self):
        """Same interface as NRF24.receive(), plus RSSI and the dongle's timestamp."""
        for item in self.frames():
            if item is None:
                return
            ftype, _seq, body = item
            if ftype == T_RX:
                pipe, rssi, pid, ts_us, length = RX_HEAD.unpack_from(body)
                yield pipe, body[RX_HEAD.size:RX_HEAD.size + length], -rssi, ts_us
            elif ftype == T_RX_DROPPED:
                print("dongle dropped", int.from_bytes(body[:4], "little"), "packets")
            elif ftype == T_HELLO:
                print("dongle:", body.hex(" "))
```

The CRC's byte order and the COBS details are part of the protocol definition: write them in the protocol document, and test the encoder in the firmware against the decoder on the host with fixed vectors (the empty frame, a frame full of `00`, a frame of 254 and 255 non-zero bytes).

---

## 17. Z-Wave JS and EnOcean ESP3 on Linux

### Z-Wave: run Z-Wave JS UI

Don't write a Z-Wave controller: inclusion, S2 key exchange, nonce handling, routing, retries, sleeping nodes and thousands of device quirks are a lot of code. **Z-Wave JS** (a Node.js driver) is the open-source host stack on Linux; **Z-Wave JS UI** wraps it with a web interface, an MQTT gateway and the WebSocket server that Home Assistant's Z-Wave integration connects to. Run it in a container next to Mosquitto (**Illustrative**; pin the image to the version you tested):

```yaml
# /opt/zwave/compose.yaml
services:
  zwave-js-ui:
    image: zwavejs/zwave-js-ui:<version>
    restart: unless-stopped
    environment:
      - TZ=Europe/Paris
      - SESSION_SECRET=<random string>
    devices:
      - /dev/zwave:/dev/zwave             # the udev symlink of section 14
    volumes:
      - ./store:/usr/src/app/store         # settings, keys, node names, NVM backups
    ports:
      - "8091:8091"                        # web interface
      - "127.0.0.1:3000:3000"              # Z-Wave JS server (Home Assistant), local only
```

```bash
# cd /opt/zwave && docker compose up -d && docker compose logs -f
```

First configuration, in the web interface on port 8091 (Settings):

| Setting | Value | Why |
|---|---|---|
| Serial port | `/dev/zwave` | The stable name, not `/dev/ttyACM0` |
| Security keys | S0 Legacy, S2 Unauthenticated, S2 Authenticated, S2 Access Control (and the Long Range keys) | Generate random 16-byte keys **once**; they are the network. Copy them to a password manager now |
| RF region | Europe | Must match the controller hardware and the devices (section 9) |
| MQTT gateway | Broker `192.168.10.21:1883`, prefix `zwave`, node names in topics | For the automation below |
| Authentication of the web interface | On | The interface can unlock the door |

**Including the lock and the plug:**
1. Controller → **Include** → default (S2 when supported). Put the device in inclusion mode (its button sequence, from the manual).
2. The interface shows the requested security classes; grant **S2 Access Control** to the lock, **S2 Authenticated** to the plug.
3. Enter the **DSK PIN**: the first five digits printed on the device or its QR code. With **SmartStart**, scan the QR code into the provisioning list instead, and power the device.
4. Wait for the **interview** to finish (battery devices: wake them up repeatedly).
5. Check the node's **security class** in the node list: a lock that ended up with S0 or none is the downgrade of section 9. Exclude it and include it again.

**MQTT.** Topics follow the gateway settings; with node names and command class names in topics, the plug's switch is something like:

```bash
$ mosquitto_sub -h 192.168.10.21 -t 'zwave/#' -v
zwave/greenhouse_plug/switch_binary/endpoint_0/currentValue {"time":1796342400000,"value":false}
$ mosquitto_pub -h 192.168.10.21 -t 'zwave/greenhouse_plug/switch_binary/endpoint_0/targetValue/set' -m true
```

With numeric topics the same value is `zwave/3/37/0/currentValue` (node 3, command class `0x25` = 37, endpoint 0). Read the gateway's documentation for your version: the topic shape is configurable.

**What to back up:**
- The **store** directory: settings, **security keys**, node names and locations.
- An **NVM backup** of the controller (Controller → Backup NVM): Home ID, node table and routes live in the stick, not on the board. With both, a new stick of a compatible series restores the network without including the devices again; Z-Wave JS converts NVM formats between series where it can.
- Without the keys, every S2 device has to be excluded and included again.

**Talking to the stick by hand** is for debugging only, with Z-Wave JS UI stopped (one program per port). Illustrative Python, reading the Home ID with `MemoryGetId` (section 9):

```python
#!/usr/bin/env python3
"""zw_memory_get_id.py: read the Home ID and node ID of a Z-Wave controller (illustrative)."""
import serial

SOF, ACK, NAK, CAN = 0x01, 0x06, 0x15, 0x18


def checksum(body: bytes) -> int:
    c = 0xFF
    for b in body:
        c ^= b
    return c


def frame(func: int, data: bytes = b"") -> bytes:
    body = bytes([len(data) + 3, 0x00, func]) + data      # LEN, REQUEST, FUNC, data
    return bytes([SOF]) + body + bytes([checksum(body)])


def read_frame(ser) -> bytes:
    while (b := ser.read(1)) and b[0] != SOF:
        pass                                              # skip stray ACKs and noise
    length = ser.read(1)[0]
    rest = ser.read(length)                               # TYPE, FUNC, data, CHK
    body = bytes([length]) + rest[:-1]
    if checksum(body) != rest[-1]:
        ser.write(bytes([NAK]))
        raise IOError("bad checksum")
    ser.write(bytes([ACK]))
    return rest[:-1]                                      # TYPE, FUNC, data


with serial.Serial("/dev/zwave", 115200, timeout=2) as ser:
    ser.write(bytes([NAK]))                               # resynchronize a confused stick
    ser.write(frame(0x20))                                # 01 03 00 20 DC
    if ser.read(1) != bytes([ACK]):
        raise SystemExit("no ACK: wrong port, wrong rate, or another program owns it")
    resp = read_frame(ser)                                # 01 20 <home id 4> <node id>
    print(f"Home ID {resp[2:6].hex()}, controller node {resp[6]}")
```

### EnOcean: a gateway in Python

Home Assistant, openHAB and FHEM have EnOcean integrations, and the Python `enocean` package parses ESP3. A small gateway of your own is also reasonable: ESP3 is simple, and you control the teach-in table. Illustrative, with `pyserial` and `paho-mqtt` 2.x:

```python
#!/usr/bin/env python3
"""enocean-gateway.py: EnOcean ESP3 -> MQTT for taught-in senders (illustrative)."""
import json

import paho.mqtt.client as mqtt
import serial


def _crc8_table():
    table = []
    for i in range(256):
        c = i
        for _ in range(8):
            c = ((c << 1) ^ 0x07) & 0xFF if c & 0x80 else (c << 1) & 0xFF
        table.append(c)
    return table


CRC8 = _crc8_table()


def crc8(data: bytes) -> int:
    c = 0
    for b in data:
        c = CRC8[c ^ b]
    return c


def esp3(ptype: int, data: bytes, opt: bytes = b"") -> bytes:
    header = len(data).to_bytes(2, "big") + bytes([len(opt), ptype])
    return b"\x55" + header + bytes([crc8(header)]) + data + opt + bytes([crc8(data + opt)])


def read_packets(ser):
    """Yield (packet type, data, optional data). Resynchronize on any CRC error."""
    buf = bytearray()
    while True:
        buf += ser.read(64)
        while True:
            start = buf.find(0x55)
            if start < 0:
                buf.clear()
                break
            del buf[:start]
            if len(buf) < 6:
                break
            header = bytes(buf[1:5])
            if crc8(header) != buf[5]:
                del buf[0]                     # not a real sync byte
                continue
            dlen, olen, ptype = int.from_bytes(header[:2], "big"), header[2], header[3]
            total = 6 + dlen + olen + 1
            if len(buf) < total:
                break
            body = bytes(buf[6:6 + dlen + olen])
            if crc8(body) == buf[total - 1]:
                yield ptype, body[:dlen], body[dlen:]
            del buf[:total]


# Teach-in table: sender ID -> (EEP, name). Filled when a device is taught in.
TAUGHT = {
    "051a2b3c": ("F6-02-01", "greenhouse_rocker"),
    "0410aa01": ("D5-00-01", "greenhouse_vent"),
    "0410aa02": ("A5-02-05", "greenhouse_air"),
}
ROCKER = {0: "AI", 1: "A0", 2: "BI", 3: "B0"}


def decode(eep: str, rorg: int, payload: bytes, status: int):
    if eep == "F6-02-01" and rorg == 0xF6:
        d = payload[0]
        if d & 0x10:                           # EB: energy bow pressed
            return {"button": ROCKER[d >> 5], "pressed": True}
        return {"pressed": False}
    if eep == "D5-00-01" and rorg == 0xD5:
        if not payload[0] & 0x08:
            return {"teach_in": True}
        return {"contact": "closed" if payload[0] & 0x01 else "open"}
    if eep == "A5-02-05" and rorg == 0xA5:
        db3, db2, db1, db0 = payload
        if not db0 & 0x08:
            return {"teach_in": True}
        return {"temperature_c": round((255 - db1) * 40 / 255, 1)}
    return None


def main():
    client = mqtt.Client(mqtt.CallbackAPIVersion.VERSION2, client_id="enocean-gateway")
    client.connect("localhost", 1883)
    client.loop_start()
    with serial.Serial("/dev/enocean", 57600, timeout=0.1) as ser:
        ser.write(esp3(0x05, b"\x08"))         # CO_RD_IDBASE: 55 00 01 00 05 70 08 38
        for ptype, data, opt in read_packets(ser):
            if ptype == 0x02 and len(data) >= 5:
                print("response", data[0], "base ID", data[1:5].hex())
                continue
            if ptype != 0x01 or len(data) < 6:  # RADIO_ERP1 only
                continue
            rorg, payload, sender, status = data[0], data[1:-5], data[-5:-1].hex(), data[-1]
            dbm = -opt[5] if len(opt) >= 6 else None
            if sender not in TAUGHT:
                print(f"unknown sender {sender} RORG {rorg:02X} {payload.hex()} {dbm} dBm")
                continue                       # the teach-in step: add it to TAUGHT by hand
            eep, name = TAUGHT[sender]
            value = decode(eep, rorg, payload, status)
            if value is not None:
                value["rssi_dbm"] = dbm
                client.publish(f"enocean/{name}/state", json.dumps(value), qos=1)


if __name__ == "__main__":
    main()
```

**The rocker drives the Z-Wave plug.** The automation can live anywhere that speaks MQTT; for this setup, a few lines (illustrative):

```python
import json
import paho.mqtt.client as mqtt

TARGET = "zwave/greenhouse_plug/switch_binary/endpoint_0/targetValue/set"

def on_message(client, userdata, msg):
    ev = json.loads(msg.payload)
    if ev.get("pressed") and ev.get("button") in ("AI", "A0"):
        client.publish(TARGET, "true" if ev["button"] == "AI" else "false", qos=1)

c = mqtt.Client(mqtt.CallbackAPIVersion.VERSION2, client_id="greenhouse-light")
c.on_message = on_message
c.connect("localhost", 1883)
c.subscribe("enocean/greenhouse_rocker/state", qos=1)
c.loop_forever()
```

A battery-less switch, an EnOcean receiver, MQTT and an S2-secured Z-Wave plug: three vendors and two radios, and the weakest link is the first one, a rocker telegram anybody can replay (section 10). For a light, accept it; for a door, use secure EnOcean devices.

**Sending to EnOcean actuators.** To switch an EnOcean relay from the gateway, teach the relay to one of the gateway's base IDs (read with `CO_RD_IDBASE`), then send an ERP1 telegram from that ID: `esp3(0x01, bytes([0xF6, 0x30]) + base_id + bytes([0x30]), bytes([0x03, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0x00]))` for a press, followed by the release. The optional data of a transmitted telegram is the number of sub-telegrams (3), the destination (broadcast), `FF` for the signal strength and the security level.

---

## 18. SiK, XBee and ANT from Linux

### SiK: configure the pair, then use it as a serial port

Stop whatever uses the port, then talk to the local radio with a terminal (`picocom -b 57600 /dev/sik`). The escape sequence `+++` must be surrounded by about one second of silence and is typed without Enter:

```text
+++                         → OK                              (command mode)
ATI                         → SiK 2.x on HM-TRP               (firmware and board)
ATI5                        → S0:FORMAT=25 S1:SERIAL_SPEED=57 S2:AIR_SPEED=64 S3:NETID=25 S4:TXPOWER=20 ...
RTI5                        → the same for the remote radio, over the air
RTS4=10                     → OK   remote first: change it while the link still works
RTS11=10                    → OK   duty cycle 10 %
RT&W                        → OK   save on the remote
RTZ                                reboot the remote
ATS4=10                     → OK
ATS11=10                    → OK
AT&W                        → OK
ATZ                                reboot the local radio; the link comes back with the new settings
```

Change parameters that the two ends must share (`NETID`, `AIR_SPEED`, frequencies, channels, `ECC`) on the **remote first**, then locally: the other way round loses the remote until someone walks to it. `AT&T=RSSI` prints RSSI reports while linked; `ATI7` shows link statistics on recent firmware.

**Using the link.** It is a serial port with a few properties that break some protocols:
- **Timing is not preserved.** SiK packetizes bytes. **Modbus RTU**, which frames messages by 3.5 character times of silence, breaks across it; use Modbus ASCII, a length-prefixed framing, or a protocol with its own delimiters.
- **Throughput** is below the air rate: TDM, half duplex, ECC and the duty cycle take their share. At 64 kb/s air rate and a 10 % duty cycle, plan for a few hundred bytes per second.
- **No security** in the classic firmware (some forks and commercial versions add AES): authenticate the pump commands at the application level as in section 13.

A line protocol for the pump controller with a CRC, read in Python (illustrative):

```python
import binascii
import serial

with serial.Serial("/dev/sik", 57600, timeout=5) as link:
    msg = b"GET STATUS"
    link.write(msg + b"*" + b"%08x" % binascii.crc32(msg) + b"\n")
    line = link.readline().rstrip(b"\n")                 # b'STATUS pump=off level=37*9a3c...'
    body, _, crc = line.rpartition(b"*")
    if crc and int(crc, 16) == binascii.crc32(body):
        print(body.decode())
```

### XBee: API frames with digi-xbee

Put the modules in API mode (`AP=1`) with XCTU or AT commands, then use Digi's Python library (`pip install digi-xbee`), which builds and parses frames (illustrative):

```python
from digi.xbee.devices import XBeeDevice

dev = XBeeDevice("/dev/xbee", 9600)
dev.open()
print("local:", dev.get_64bit_addr(), dev.get_node_id())

def on_data(msg):
    print(msg.remote_device.get_64bit_addr(), msg.timestamp, msg.data)

dev.add_data_received_callback(on_data)
dev.send_data_broadcast(b"hello from the board")
input("receiving, press Enter to stop\n")
dev.close()
```

Or build frames yourself; the checksum and the escaping are the parts that go wrong:

```python
def xbee_frame(frame_data: bytes, escaped: bool = False) -> bytes:
    raw = len(frame_data).to_bytes(2, "big") + frame_data + bytes([0xFF - (sum(frame_data) & 0xFF)])
    if escaped:                                          # AP=2
        out = bytearray()
        for b in raw:
            if b in (0x7E, 0x7D, 0x11, 0x13):
                out += bytes([0x7D, b ^ 0x20])
            else:
                out.append(b)
        raw = bytes(out)
    return b"\x7e" + raw

assert xbee_frame(bytes([0x08, 0x01]) + b"NI") == bytes.fromhex("7e 00 04 08 01 4e 49 5f")
```

### ANT+: read a heart rate strap

An ANT USB-m or USB2 stick (vendor ID `0fcf`) is driven over libusb by the `openant` Python package. Allow the gateway's user to open it:

```text
# /etc/udev/rules.d/62-ant.rules
SUBSYSTEM=="usb", ATTRS{idVendor}=="0fcf", ATTRS{idProduct}=="1008|1009", GROUP="plugdev", MODE="0660"
```

A channel for the heart rate profile (section 8), illustrative with `openant`'s "easy" API. The ANT+ network key is supplied by you, from your ANT+ adopter account:

```python
from openant.easy.channel import Channel
from openant.easy.node import Node

ANTPLUS_KEY = [0x00] * 8                 # placeholder: the real key comes from ANT Wireless

def on_data(data):                       # 8-byte broadcast page
    print(f"heart rate {data[7]} bpm, beat count {data[6]}, "
          f"event time {int.from_bytes(data[4:6], 'little') / 1024:.3f} s")

node = Node()
node.set_network_key(0x00, ANTPLUS_KEY)
channel = node.new_channel(Channel.Type.BIDIRECTIONAL_RECEIVE)
channel.on_broadcast_data = on_data
channel.on_burst_data = on_data
channel.set_period(8070)                 # 4.06 Hz
channel.set_rf_freq(57)                  # 2457 MHz
channel.set_id(0, 120, 0)                # any device number, type 120 (heart rate), any transmission type
try:
    channel.open()
    node.start()                         # blocks; Ctrl-C to stop
finally:
    node.stop()
```

`set_id(0, ...)` is a wildcard search: the channel pairs with the first strap it hears, which may be your neighbor's at a gym. Read the device number from the channel ID once paired, and use it explicitly afterwards. `openant` also has device classes (`openant.devices`) that decode the pages of common profiles.

---

## 19. Sniffing and analysis: promiscuous ESB, Zniffer, SDR and URH

Every technique here is for **your own devices**: checking that your encryption works, that a replay is rejected, that your firmware sends what you think it sends, or reverse engineering a device you own to integrate it. Receiving is legal in most places; transmitting, replaying and injecting toward devices you don't own is not.

### Promiscuous ESB with an nRF24

An nRF24L01+ only reports packets whose address it knows. In 2011 Travis Goodspeed showed a way around it, using settings the data sheet doesn't allow:
1. Set the address width register to `00`: an **illegal value** that makes the chip use a 2-byte address.
2. Set that address to `00 AA` or `00 55`: the chip now "finds" an address in the preamble of other packets, or in noise.
3. Disable the CRC and use the maximum fixed payload width.
4. The chip now delivers 32 bytes after every such match: mostly noise, sometimes the address, control field, payload and CRC of a real packet. Software tries each candidate address length, parses the 9-bit control field, and keeps candidates whose CRC is right.

Bastille's **nrf-research-firmware** for the **Crazyradio PA** (an nRF24LU1+ USB dongle) implements this as a scanner, then a sniffer that follows a known address across channels, and injection. MouseJack's tools were built on it. With it on the laptop, check that the greenhouse sensors are found (the address is not a secret), that their payload is unreadable, and that the gateway rejects what the dongle replays.

Checking a candidate is CRC arithmetic over bits that are not byte-aligned (the control field is 9 bits). Illustrative:

```python
def bits(data: bytes):
    for byte in data:
        for i in range(7, -1, -1):
            yield (byte >> i) & 1


def crc16_bits(bit_iter, crc=0xFFFF):
    """ESB CRC-16 (x^16 + x^12 + x^5 + 1, initial FFFF), fed MSB first, bit by bit."""
    for b in bit_iter:
        crc ^= b << 15
        crc = ((crc << 1) ^ 0x1021) & 0xFFFF if crc & 0x8000 else (crc << 1) & 0xFFFF
    return crc


def parse_esb(raw: bytes, addr_len: int = 5):
    """raw: bytes after the preamble, as captured (address first). Returns
    (address, pid, no_ack, payload) if the CRC-16 checks, else None."""
    b = list(bits(raw))
    a = addr_len * 8
    if len(b) < a + 9 + 16:
        return None
    length = int("".join(map(str, b[a:a + 6])), 2)
    pid = int("".join(map(str, b[a + 6:a + 8])), 2)
    no_ack = b[a + 8]
    end = a + 9 + 8 * length
    if length > 32 or len(b) < end + 16:
        return None
    crc_rx = int("".join(map(str, b[end:end + 16])), 2)
    if crc16_bits(b[:end]) != crc_rx:
        return None
    payload = bytes(int("".join(map(str, b[a + 9 + 8 * i:a + 17 + 8 * i])), 2) for i in range(length))
    return raw[:addr_len].hex(), pid, no_ack, payload
```

The address here is in **on-air order** (most significant byte first), the reverse of what the nRF24's registers take over SPI (section 7).

### With an SDR

| Tool | Use |
|---|---|
| **URH** (Universal Radio Hacker) | Record, find the modulation, symbol rate and deviation automatically, demodulate, then label fields and compare messages; a fuzzing and simulation mode for your own devices |
| **inspectrum** | Measure symbol timing and frequencies on a recording by eye |
| **rtl_433** | Hundreds of known OOK and FSK sensor decoders; `-A` analyzes unknown pulses ([SDR note](../../hardware/sdr/sdr_v1_2026-11-12.md), [sub-GHz note](../sub-ghz-metering/sub-ghz-wireless_v1_2026-11-28.md#sdr-on-the-bench)) |
| **GNU Radio** | Your own demodulator; Bastille's `gr-nordic` blocks for ESB |

An RTL-SDR tunes up to about 1.7 GHz: fine for 433 and 868 MHz, useless at 2.4 GHz. For ESB, ANT or CC2500 traffic use a HackRF or another SDR that covers 2.4 GHz, with a sample rate of at least twice the signal width (4 Msps or more for 2 Mb/s ESB).

**Method for an unknown sub-GHz device you own** (the pump controller's original remote, say): record a few presses of each button at a known center frequency; in URH, let it estimate the modulation (OOK or FSK), the symbol rate and the center; demodulate; align the messages and look for what changes between buttons and between presses of the same button. Fields that change at every press of the same button are a counter or a rolling code (section 12); fields that never change are an ID. Write the result down as a frame format before writing a decoder.

### Z-Wave, EnOcean and ANT

- **Z-Wave:** Silicon Labs' **Zniffer** (a PC tool) with a development board or stick flashed with Zniffer firmware captures every frame on the region's channels. Recent Z-Wave JS versions can drive a Zniffer device too and decrypt S2 traffic of their own network, with their keys. Use it to see routes, retries and whether a node really uses S2.
- **EnOcean:** any ESP3 gateway hears every telegram in range; the gateway of section 17 printing unknown senders is already a sniffer. You'll see the neighbors' switches too: that's the point of section 10's security discussion.
- **ANT:** ANT sticks have a continuous scanning mode that reports every master in range with its channel ID. Running it once in a gym shows section 8's privacy remark better than any argument.

### A test plan for the greenhouse link

| Test | Expected at the gateway |
|---|---|
| Capture a frame with the sniffer, replay it | `replay or old frame`; no MQTT message |
| Flip one byte of the ciphertext or the header, send | `bad MIC` |
| Send a valid-looking frame from an unknown node ID | `unknown node` |
| Power-cycle a sensor | Counter jumps by up to 1024, frames accepted |
| Restore the gateway's counter file from an old backup | Old frames would be accepted again until the counters catch up: restore the file with a margin, or accept the risk for sensor data |
| Unplug a sensor's battery for 6 minutes | `availability` goes `offline` after 5 missed periods |
| Read a sensor's flash with a debugger | Fails: read-out protection is on (section 20) |

---

## 20. Designing your own link: packet, battery, production and regulation

### Before you start

Go back to the table at the end of section 3. A proprietary link is the right choice when you own both ends **and** a standard costs you something measurable (battery life, latency, unit cost, range), not because a module is cheap. Count the work: firmware on both sides, the security of section 13, provisioning, a gateway, updates, radio tests. A BLE or Thread module comes with most of that done.

### The packet

| Decision | Recommendation |
|---|---|
| Version and type | First byte, always: the only way to change the format later |
| Addressing | One radio address per network, a node ID in the payload (section 7's pipes are too few for a fleet) |
| Byte order | Little-endian, stated in the format document, as in most radio specifications |
| Freshness and integrity | Counter and MIC (section 13); don't count on the radio's CRC for anything but noise |
| Size | Fit one packet: 32 bytes on an nRF24L01+. Fragmentation is a protocol of its own |
| Acknowledgment | Hardware ACK for the link; an application-level acknowledgment only where the application needs to know (commands) |
| Downlink | ACK payloads for battery nodes (section 7), so nodes never listen on their own |
| Timing | Jitter on every periodic transmission (section 6) |
| Diagnostics | A spare field or a periodic status packet: battery, retries of the previous packet, firmware version, reset reason |

Write the format in a document with a **golden frame** in hex (header, plaintext, key, expected ciphertext and MIC) that the firmware's and the gateway's tests both check, as the [sub-GHz note](../sub-ghz-metering/sub-ghz-wireless_v1_2026-11-28.md) recommends for its packet links.

### Battery budget

The greenhouse sensor, per report (illustrative, from the data sheet values of section 7 and rule-of-thumb MCU values):

| Phase | Time | Current | Charge |
|---|---|---|---|
| Radio crystal start-up | 1.5 ms | about 0.4 mA | 0.6 µC |
| TX settling | 130 µs | about 8 mA | 1.0 µC |
| Packet, 21 bytes at 1 Mb/s | 241 µs | 11.3 mA | 2.7 µC |
| Turnaround and ACK | about 200 µs | 13.1 mA | 2.6 µC |
| MCU awake: sensors, AES-CCM, SPI | about 5 ms | about 2 mA | 10 µC |
| **Total** | | | **about 17 µC** |

One report a minute is 17 µC / 60 s ≈ **0.3 µA** on average. The sleep current is larger: the nRF24L01+ in power down (0.9 µA), the MCU in its lowest mode with an RTC running (1 to 3 µA), the sensors and regulators (1 µA or more): call it **4 µA**. Two AA alkaline cells (about 2000 mAh usable to the radio's 1.9 V minimum) would last for decades at 4.3 µA, so the cells' shelf life sets the limit, not the radio. Conclusions that hold for most such designs (rule of thumb):
- **Sleep current dominates** below a report every few seconds: measure it with a meter that resolves microamps, on the finished board, in every state the firmware can sleep in.
- Retries cost about 5 µC each: a bad link (section 15) halves the radio budget, not the battery life.
- **Clone modules** often draw tens of microamps in power down, which then dominates everything.
- A **coin cell** (CR2032) can't deliver 13 mA peaks without a voltage drop that resets the radio near the end of its life: add a 100 µF low-leakage capacitor and measure the voltage during the ACK window at the cell's end-of-life voltage.
- The same arithmetic for a Z-Wave sleeping sensor: its **Wake Up interval** and its reporting thresholds are the battery knobs (section 9).

### Production

| Step | What it checks or does |
|---|---|
| Program firmware and a **unique node ID** | From the MCU's factory ID or a serial number database |
| Inject the **node key** (diversified from the master, section 13) and the initial counter | In the fixture, from a key server that logs which ID got which key version; never in the firmware image |
| **Frequency**: carrier test in a shielded box or by cable | Crystal and load capacitors (section 5) |
| **Conducted or coupled power** | PA, matching, antenna connection |
| **Functional radio test**: 100 packets to a golden receiver | Packet error rate and RSSI inside a window |
| **Sleep current** | The battery budget above |
| Enable **read-out protection**, lock debug | Keys stay in the device |
| Print the ID (and a QR code for the installer) | Teach-in on site |
| Record the results by serial number | Traceability for returns |

### Firmware updates

A sensor on an nRF24L01+ with a small MCU usually can't be updated in the field: ship it right or plan a cable. A design on an nRF5 SoC can take updates over BLE (with a bootloader such as MCUboot and signed images) or over ESB through the gateway. Either way, **sign** the images, refuse older versions (rollback protection), and keep the update path tested in production. In the EU, the **Cyber Resilience Act** (Regulation (EU) 2024/2847, vulnerability reporting obligations from September 2026, the rest from December 2027) expects security updates for the support period of products with digital elements; a gateway that can't be updated is a problem there.

### Regulation and certification

| Market | What the product needs (summary; the gateway and the sensor each need their own) |
|---|---|
| EU | RED: EN 300 328 (2.4 GHz) or EN 300 220 (sub-GHz) radio tests, EN 301 489-1 and -3 or -17 EMC, EN 62368-1 safety, RF exposure; EN 18031 for internet-connected radio equipment (the gateway clearly; whether a sensor that only talks to the gateway is in scope is a question for the standard and your notified body); declaration of conformity and technical file; CE marking |
| US | FCC Part 15 subpart C certification by a TCB (FCC ID), Part 15 subpart B for the digital circuits |
| Canada | ISED RSS-247 or RSS-210, RSS-Gen |
| Japan | MIC technical conformity certification |
| Ecosystems | Z-Wave Alliance certification for Z-Wave products; EnOcean Alliance and ANT+ certification for their logos and interoperability claims; nothing for your own link |

A **pre-certified module** (radio, crystal, shield, antenna) used within its conditions saves most of the radio tests, not the product-level ones. The EN 300 328 tests that surprise first-time designs: receiver blocking (since V2.2.1), adaptivity once the EIRP exceeds 10 dBm, and spurious emissions from a PA module on a long cable.

---

## 21. Troubleshooting

### Method

Work up from the host interface and don't go further until a step passes:

```mermaid
flowchart TD
    A{"Host talks to the radio?<br/>register read-back, version reply,<br/>Serial API ACK, ESP3 response"} -->|no| H["Wiring, power, SPI device,<br/>serial path, baud rate, permissions,<br/>another program on the port, ModemManager"]
    A -->|yes| B{"Radios configured the same?<br/>channel, rate, address or network ID,<br/>CRC, payload mode, region"}
    B -->|no| C["Read back both ends' settings<br/>and compare field by field"]
    B -->|yes| D{"Packets on the air?<br/>sniffer, SDR, energy scan"}
    D -->|no| T["Transmitter: CE pulse, MAX_RT stuck,<br/>supply droop, antenna"]
    D -->|yes| E{"Receiver accepts them?"}
    E -->|no| R["Address byte order, clone differences,<br/>frequency error, interference"]
    E -->|yes| F{"Application accepts them?"}
    F -->|no| S["Keys, nonce, counters, format version,<br/>teach-in tables, security class"]
    F -->|yes| G["Reliability: collisions, Wi-Fi,<br/>range, battery, host latency"]
```

### Symptoms

| Symptom | Where to look first |
|---|---|
| nRF24L01+ registers read `00` or `FF` | MISO not connected, CSN on the wrong line, no 3.3 V, wrong `spidev` device, SPI mode not 0 |
| Registers read back mostly right, with flipped bits | Wires too long for the SPI clock, marginal supply: lower the clock to 1 MHz, add decoupling |
| Both ends configured, nothing received | Channel, rate (`RF_DR_LOW` and `RF_DR_HIGH`), address **byte order** (section 7), address width, CRC length, dynamic against static payload, `EN_AA` on one side only |
| The PTX reports `MAX_RT`, but the PRX receives the data (and drops duplicates) | The PTX doesn't get the ACK: `RX_ADDR_P0` not equal to `TX_ADDR`, `ARD` too short for an ACK payload, a clone with the inverted `NO_ACK` bit |
| The transmitter sends one packet, then nothing | `MAX_RT` not cleared in `STATUS` (section 7) |
| Works from a bench supply, fails from the board or batteries | Supply droop at TX or RX peaks: PA+LNA modules, missing capacitor, coin cell at end of life |
| Works at 1 m, fails at 5 m | Detuned antenna (enclosure, battery behind it), crystal error, a PA module without its shield, channel on top of a Wi-Fi network: run the energy scan (section 15) |
| Losses at certain hours | Wi-Fi traffic peaks, a microwave oven, a neighbor's new access point on channel 13 |
| nRF52 ESB and nRF24L01+ don't talk | Base address and prefix split or order (section 8), `ESB_PROTOCOL_ESB_DPL` against static, bit rate, CRC length, turnaround timing |
| Gateway: every frame has a bad MIC | Key diversification label or node ID byte order, nonce layout, associated data range, tag length: check against the golden frame (section 20) |
| Gateway: replay errors after a sensor's battery change | The node didn't persist or reserve its counter before using it (section 13) |
| Gateway: CPU busy, packets late or lost | Polling instead of waiting on the IRQ edge, logging every packet to a slow SD card, a co-processor needed (section 16) |
| Z-Wave device doesn't include | Still in another network (exclude it first), region mismatch, out of range (Network-Wide Inclusion, move it closer), wrong DSK PIN |
| Z-Wave interview never ends | Sleeping device: wake it up repeatedly or wait for its interval |
| Lock included with S0 or no security | The downgrade of section 9, or a controller without S2 keys set: exclude and include again |
| Z-Wave commands slow or lost | Dead nodes in routes, a repeater moved or switched off, FLiRS beams: heal or rebuild routes, check the Zniffer |
| Z-Wave stick not found after a reboot | `/dev/ttyACM0` changed: use the by-id or udev name (section 14) |
| EnOcean gateway receives nothing | Wrong frequency variant (868 against 902 MHz), baud rate other than 57600, another program on the port |
| EnOcean switch works, solar sensor silent | Not enough light to charge it; a first teach-in telegram missing (LRN bit) |
| EnOcean actuator ignores the gateway | Not taught in to the gateway's base ID; sending from the chip ID instead |
| SiK radios don't link | `NETID`, air speed, frequencies, channels or `ECC` differ; one end changed locally before the remote |
| SiK link drops under load | Duty cycle reached, buffer overflow without flow control, `MAX_WINDOW` |
| Modbus over SiK times out | RTU framing by silence doesn't survive packetization (section 18) |
| XBee doesn't answer `+++` | It is in API mode: use API frames; guard times not respected |
| XBee frames ignored | Checksum, length, or escaping with `AP=2` (section 18) |
| ANT channel never receives | Network key, RF frequency 57, period, device type; the stick held by another program |
| A device misbehaves right after being plugged in | ModemManager probing it with AT commands: `ID_MM_DEVICE_IGNORE` (section 14) |

### A useful bug report

For your own link: both ends' firmware versions and full register or parameter dumps, the golden frame result, the gateway's counters (frames, rejected by reason, offline events), an energy scan of the channel, and if possible a capture of the failure. For an ecosystem: the host software and version, the stick's model and firmware, the device's model and firmware, the debug log of the minutes of the problem, and a Zniffer capture or the raw ESP3 packets.

---

## 22. Not covered here

Topics for other notes:

- **Standard stacks:** [Wi-Fi](../wifi/wifi_v1_2026-11-01.md), [Bluetooth](../bluetooth/bluetooth_v1_2026-11-21.md), [Zigbee and 802.15.4](../802-15-4-zigbee-thread/zigbee_v1_2026-12-01.md), Thread and Matter (a later note), [LoRa and LoRaWAN](../lora/lora_v1_2026-11-22.md).
- **Sub-GHz packet radios and metering:** CC1101-class transceivers, OOK sensors, Wireless M-Bus and OMS, Wi-SUN ([Sub-GHz Wireless](../sub-ghz-metering/sub-ghz-wireless_v1_2026-11-28.md)).
- **DECT ULE**, in the 1.9 GHz DECT band, and other licence-exempt bands outside ISM.
- **Vendor proprietary stacks** on 802.15.4 radios: Silicon Labs Connect, TI 15.4-Stack, Microchip MiWi.
- **Hobby RC protocols** in depth, ExpressLRS and CRSF; drone telemetry beyond SiK.
- **Car keys**, passive keyless entry and relay attacks ([UWB note](../uwb/uwb_v1_2026-11-26.md) for distance bounding).
- **RF design**: matching networks, antenna design and radiated tests ([hardware/rf/](../../hardware/rf/)); SDR techniques in depth ([SDR note](../../hardware/sdr/sdr_v1_2026-11-12.md)).
- **A kernel driver** for a packet transceiver ([device drivers note](../../os-and-firmware/embedded-linux/linux-kernel-device-driver-development/device-drivers_v1_2026-11-19.md)).

---

## References

Data sheets and specifications:

| Topic | Document |
|---|---|
| nRF24L01+ | Nordic Semiconductor, *nRF24L01+ Single Chip 2.4GHz Transceiver Product Specification v1.0* |
| ESB and Gazell on nRF5 | nRF Connect SDK documentation: Enhanced ShockBurst (`subsys/esb`) and Gazell (`subsys/gazell`); nRF5 SDK documentation for older projects; <https://docs.nordicsemi.com> |
| CC2500 | Texas Instruments, *CC2500 Low-Cost Low-Power 2.4 GHz RF Transceiver* data sheet; SmartRF Studio |
| SX1280 | Semtech, *SX1280/SX1281 Long Range, Low Power, 2.4 GHz Transceiver* data sheet |
| ANT and ANT+ | ANT Wireless, *ANT Message Protocol and Usage*; ANT+ device profiles (heart rate and others) after registration: <https://www.thisisant.com> |
| Z-Wave | ITU-T Recommendation G.9959 (PHY and MAC); Z-Wave Alliance specifications (application layer, command classes, security S2, Serial API host application programming guide): <https://z-wavealliance.org> |
| EnOcean | ISO/IEC 14543-3-10; EnOcean Serial Protocol 3 (ESP3) specification; EnOcean Equipment Profiles (EEP): <https://www.enocean-alliance.org> |
| SiK | SiK firmware and its documentation: <https://github.com/ArduPilot/SiK>; ArduPilot's SiK radio pages |
| XBee | Digi XBee user guides for the module family (API frames, AT commands); XCTU |
| KeeLoq | Microchip HCS301 data sheet |

Linux and host software:

- spidev: <https://docs.kernel.org/spi/spidev.html>; libgpiod: <https://git.kernel.org/pub/scm/libs/libgpiod/libgpiod.git>
- RF24 and pyRF24: <https://github.com/nRF24/RF24>, <https://github.com/nRF24/pyRF24>
- Z-Wave JS and Z-Wave JS UI: <https://zwave-js.github.io>, <https://github.com/zwave-js/zwave-js-ui>
- Python `enocean` package: <https://github.com/kipe/enocean>
- digi-xbee: <https://github.com/digidotcom/xbee-python>
- openant: <https://github.com/Tigge/openant>
- Solaar: <https://pwr-solaar.github.io/Solaar/>; fwupd and LVFS: <https://fwupd.org>
- python-cryptography (AESCCM, CMAC): <https://cryptography.io>; paho-mqtt: <https://eclipse.dev/paho/>; pyserial: <https://pyserial.readthedocs.io>
- Universal Radio Hacker: <https://github.com/jopohl/urh>; inspectrum: <https://github.com/miek/inspectrum>; rtl_433: <https://github.com/merbanan/rtl_433>
- Bastille nrf-research-firmware and gr-nordic: <https://github.com/BastilleResearch>; Crazyradio PA: Bitcraze documentation

Security research:

- Travis Goodspeed, *Promiscuity is the nRF24L01+'s Duty* (blog post, 2011)
- Bastille Networks, *MouseJack* and *KeySniffer* advisories and white papers (2016)
- Samy Kamkar, *Drive It Like You Hacked It* (DEF CON 23, 2015: RollJam), and KeySweeper (2015)
- Thomas Eisenbarth, Timo Kasper, Amir Moradi, Christof Paar, Mahmoud Salmasizadeh, Mohammad T. Manzuri Shalmani, *On the Power of Power Analysis in the Real World: A Complete Break of the KeeLoq Code Hopping Scheme* (CRYPTO 2008)
- Sebastiaan Indesteege, Nathan Keller, Orr Dunkelman, Eli Biham, Bart Preneel, *A Practical Attack on KeeLoq* (EUROCRYPT 2008)
- Pen Test Partners, *Z-Shave: exploiting Z-Wave downgrade attacks* (2018)
- Marcus Mengs, Logitech Unifying vulnerabilities (2019, the "MouseJack follow-ups")

Regulation (check for amendments before relying on values):

- EU: Radio Equipment Directive 2014/53/EU; Commission Implementing Decision (EU) 2025/105 (short range devices); ETSI EN 300 328, EN 300 440, EN 300 220; EN 301 489-1, -3, -17; EN 18031 series; Cyber Resilience Act (Regulation (EU) 2024/2847)
- US: 47 CFR §15.231, §15.247, §15.249
- Japan: ARIB STD-T66 (2.4 GHz), ARIB STD-T108 (920 MHz)

---

Version 1 · 2026-12-03
