# Proprietary ISM Radios for Embedded Linux Engineers

This is the overview of a set of notes on the radios that live in the licence-exempt ISM and SRD bands without a big open standard on top: the cheap 2.4 GHz packet transceivers, the vendor protocols built on them, and the closed or semi-closed ecosystems that a Linux gateway ends up talking to. It covers what they share:

- **The radio:** the 2.4 GHz and sub-GHz bands and their rules, GFSK at 250 kb/s to 2 Mb/s, sensitivity and range, crystals, sharing the band with Wi-Fi and Bluetooth, channel hopping and collisions; the CC2500 and SX1280 transceivers.
- **Security:** what a bare link gives an attacker, and how to build one with authenticated encryption, counters and per-device keys (the greenhouse frame).
- **On Linux:** where the radio sits (an SPI transceiver, a co-processor, a module, an SDR), serial device names and permissions, timing in user space, analysis with an SDR.
- **Shipping:** designing your own link, battery budget, production, regulation, troubleshooting.

The protocols have their own notes, in subfolders of this one:

| Note | What's inside |
|---|---|
| [Nordic nRF24L01+ and Enhanced ShockBurst on Linux](nrf24-esb/nrf24-esb_v1_2026-12-07.md) | The nRF24L01+ register by register, ESB packets and ACKs, ESB on nRF5 SoCs and Gazell, a user-space gateway on spidev, an nRF52840 co-processor, promiscuous sniffing |
| [Z-Wave on Linux](z-wave/z-wave_v1_2026-12-07.md) | G.9959 radio and MAC, routing, sleeping nodes, inclusion and SmartStart, S0 and S2, command classes, the Serial API, Z-Wave JS UI, the Zniffer |
| [EnOcean on Linux](enocean/enocean_v1_2026-12-07.md) | Energy harvesting, ERP1 telegrams and profiles, teach-in, ESP3, a Python gateway |
| [SiK and XBee Telemetry Radios on Linux](sik-xbee/sik-xbee_v1_2026-12-07.md) | SiK hopping, parameters and duty cycle, XBee modes and API frames |
| [ANT and ANT+ on Linux](ant/ant_v1_2026-12-07.md) | Channels, periods, network keys, the heart rate profile, openant, privacy |
| [Remote Controls, Rolling Codes and Wireless Keyboards](remote-controls-and-keyboards/remote-controls-and-keyboards_v1_2026-12-07.md) | Fixed codes, KeeLoq and its attacks, MouseJack and the Unifying findings, lessons for your own designs |

A **proprietary ISM radio** is any link where one vendor (or one chip family) defines everything above the bare modulation: the packet, the addresses, the acknowledgments, sometimes the application. The two ends usually come from the same vendor; a Linux board joins in through the vendor's chip or the vendor's gateway. Standard alternatives have their own notes: [Wi-Fi](../wifi/wifi_v1_2026-11-01.md), [Bluetooth](../bluetooth/bluetooth_v1_2026-11-21.md), [Zigbee and 802.15.4](../802-15-4-zigbee-thread/zigbee_v1_2026-12-01.md), [LoRa and LoRaWAN](../lora/lora_v1_2026-11-22.md). Sub-GHz packet radios (CC1101-class transceivers, OOK weather sensors, Wireless M-Bus) are in [Sub-GHz Wireless](../sub-ghz-metering/sub-ghz-wireless_v1_2026-11-28.md).

**Assumptions:**
- One example setup (section 2) is used by all the notes of this set: the board of the Wi-Fi note receives battery sensors over an nRF24L01+ module, controls Z-Wave and EnOcean devices through USB gateways, and keeps a SiK serial link to a pump controller.
- Debian/Ubuntu-like Linux 6.x on the board, Python 3.11 or later, libgpiod 2.x and its Python bindings, Mosquitto as the MQTT broker.
- The setup is in France like the other notes, so European rules come first; US rules follow.
- Addresses, IDs, keys, network IDs and node names are placeholders.

**Conventions:**
- `$` is a shell on the dev laptop, `#` a root shell on the board, as stated next to each block.
- Bytes are written in hexadecimal without a prefix (`55 00 07 07 01`) in frames, and with `0x` in prose. Byte order is stated for each format: the nRF24L01+ shifts multi-byte addresses **least significant byte first** over SPI, the serial protocols of the Z-Wave, EnOcean and XBee notes send lengths **most significant byte first**.
- **Normative** values come from a regulation, a standard (ITU-T G.9959, ISO/IEC 14543-3-10) or a vendor's published specification or data sheet.
- **Rule of thumb** marks empirical values that depend on the environment, the antennas and the chips.
- **Vendor-dependent** or **firmware-dependent** marks behavior that varies between chips, clones, SDK versions and module firmware.
- **Illustrative** marks a file, script or output that shows the shape of a solution and needs adapting.

**Verification status:** nothing in this note was run for it. No source was downloaded, nothing was built, no transceiver, dongle, gateway, sniffer or SDR was used, nothing was transmitted. Values follow the vendors' data sheets and specifications (Nordic nRF24L01+, TI CC2500, Semtech SX1280), the regulations and the project documentation of the host software, as known in December 2026. Commands, code and outputs are generic, untested examples, abridged.

**The rule about transmitting and about other people's devices.** Transmit only with equipment you are allowed to operate, inside the band, power and duty cycle that apply where you are (section 4). Capture, replay, injection and jamming techniques (sections 8 and 10, and the sniffing sections of the protocol notes) are described so you can test and secure **your own** devices; using them on devices you don't own or administer is illegal in most countries, and jamming is illegal everywhere.

**How to read it:**
- **To learn:** sections 1 to 7 in order, then the protocol note you care about.
- **To bring a radio up on Linux:** section 9, then the protocol note.
- **To design a link or ship a device:** sections 5, 6, 8 and 11, with the [nRF24 note](nrf24-esb/nrf24-esb_v1_2026-12-07.md).
- **To debug:** section 12, then the troubleshooting section of the protocol note.

## Table of contents

**The radio**

- [1. The mental model: two ends from one vendor in a shared band](#1-the-mental-model-two-ends-from-one-vendor-in-a-shared-band)
- [2. Example setup](#2-example-setup)
- [3. The landscape: chips, protocols and ecosystems](#3-the-landscape-chips-protocols-and-ecosystems)
- [4. Bands and rules: 2.4 GHz, sub-GHz and remote controls](#4-bands-and-rules-24-ghz-sub-ghz-and-remote-controls)
- [5. The physical layer: GFSK rates, sensitivity, range and crystals](#5-the-physical-layer-gfsk-rates-sensitivity-range-and-crystals)
- [6. Sharing the band: Wi-Fi, Bluetooth, channels, hopping and collisions](#6-sharing-the-band-wi-fi-bluetooth-channels-hopping-and-collisions)
- [7. Other 2.4 GHz transceivers: CC2500 and SX1280](#7-other-24-ghz-transceivers-cc2500-and-sx1280)

**Building on it**

- [8. Securing a proprietary link](#8-securing-a-proprietary-link)
- [9. Host architectures: SPI transceiver, co-processor, module or SDR](#9-host-architectures-spi-transceiver-co-processor-module-or-sdr)
- [10. Analysis with an SDR](#10-analysis-with-an-sdr)
- [11. Designing your own link: packet, battery, production and regulation](#11-designing-your-own-link-packet-battery-production-and-regulation)

**Debugging and reference**

- [12. Troubleshooting](#12-troubleshooting)
- [13. Not covered here](#13-not-covered-here)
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
 │ MAC: frames, ACKs, CSMA        │         │ maybe ACK and retries          │    engine (nRF24 note)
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
- **No security unless you add it.** The chip gives you an address and a CRC. Neither is a secret or a signature: anybody with the same chip can receive, replay and inject (section 8 and the [remote controls note](remote-controls-and-keyboards/remote-controls-and-keyboards_v1_2026-12-07.md)).
- **No ecosystem on Linux.** There is rarely a kernel subsystem; Linux talks to the radio through SPI from user space, or to a vendor's chip through its serial protocol (section 9).
- **All the hard parts are yours:** coexistence with Wi-Fi, duty cycle rules, addressing, pairing, firmware updates, key provisioning.

Between "bare chip" and "open standard" sit the **ecosystems**: Z-Wave, EnOcean, ANT+, the telemetry radios. Their devices interoperate inside the ecosystem, and a vendor's USB gateway gives Linux a documented serial protocol (Z-Wave Serial API, EnOcean ESP3, the ANT message protocol). Each has its own note (see the table at the top).

**Three ways Linux meets such a radio** (detailed in section 9):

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
| ESB | Enhanced ShockBurst: Nordic's packet format with automatic acknowledgment and retransmission ([nRF24 note](nrf24-esb/nrf24-esb_v1_2026-12-07.md#1-enhanced-shockburst-and-the-nrf24l01)) |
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
| Rolling code | A remote control code that changes at every press, so a recorded press can't simply be replayed ([remote controls note](remote-controls-and-keyboards/remote-controls-and-keyboards_v1_2026-12-07.md)) |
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
| nRF24 receiver | nRF24L01+ module (genuine Nordic chip, PCB antenna) on the board's SPI0, CE and IRQ on two GPIOs ([nRF24 note, section 3](nrf24-esb/nrf24-esb_v1_2026-12-07.md#3-an-nrf24l01-gateway-in-user-space)) | RF channel 78 (2478 MHz), 1 Mb/s, 5-byte address, CRC-16, dynamic payload, auto-ACK, pipe 1 | PRX: receives the greenhouse sensors, publishes to MQTT |
| Greenhouse sensors 1 to 3 | nRF24L01+ with a low-power MCU, temperature, humidity and soil moisture, 2 × AA cells | Same channel, rate and address; one transmission every 60 s | PTX: sends a 21-byte authenticated frame (section 8) |
| nRF52840 USB dongle | Nordic nRF52840 dongle running an ESB receiver firmware ([nRF24 note, section 4](nrf24-esb/nrf24-esb_v1_2026-12-07.md#4-an-esb-co-processor-on-usb)) | Same settings as the nRF24 receiver | The replacement for the SPI module when the board's timing is not good enough |
| Z-Wave controller | USB stick with a Silicon Labs 800-series Z-Wave chip, Serial API firmware, region Europe | 868.40, 868.42 and 869.85 MHz | Controller (node 1), driven by Z-Wave JS UI ([Z-Wave note](z-wave/z-wave_v1_2026-12-07.md#2-z-wave-on-linux-with-z-wave-js-ui)) |
| Door lock | Z-Wave Plus door lock | S2 Access Control | Node 2 |
| Plug | Z-Wave Plus plug with metering | S2 Authenticated, repeater | Node 3 |
| EnOcean gateway | EnOcean USB 300 (TCM 310 module) | 868.3 MHz, ESP3 at 57600 bit/s | Receives and sends EnOcean telegrams ([EnOcean note](enocean/enocean_v1_2026-12-07.md#2-an-enocean-gateway-on-linux)) |
| Rocker switch | Battery-less rocker (PTM 215 class), kinetic energy harvester | EEP F6-02-01, sender ID `05 1A 2B 3C` (placeholder) | Turns the greenhouse light on and off through the gateway |
| Window contact | Solar-powered contact (STM 3xx class) | EEP D5-00-01, sender ID `04 10 AA 01` (placeholder) | Greenhouse vent open or closed |
| Air temperature sensor | Solar-powered room sensor | EEP A5-02-05, sender ID `04 10 AA 02` (placeholder) | Greenhouse air temperature |
| SiK radios | A pair of SiK-firmware telemetry radios, 433 MHz European version, wire antennas | NET ID 25, 64 kb/s air rate, power and duty cycle set for the 433 MHz SRD band ([SiK and XBee note](sik-xbee/sik-xbee_v1_2026-12-07.md)) | A transparent serial link to the pump controller 120 m away |
| Dev laptop | Crazyradio PA (nRF24LU1+ with a power amplifier), RTL-SDR, ANT USB-m stick | Research firmware on the Crazyradio ([nRF24 note, section 5](nrf24-esb/nrf24-esb_v1_2026-12-07.md#5-sniffing-esb-and-testing-the-link)) | Captures **our own** sensors, decodes our own heart rate strap ([ANT note](ant/ant_v1_2026-12-07.md)) |

**Why channel 78 at 1 Mb/s.** The home's Wi-Fi uses channels 1 and 6 (2401 to 2448 MHz), the Zigbee network channel 25 (2475 MHz, 2474 to 2476 MHz), Bluetooth advertising uses 2402, 2426 and 2480 MHz. A 1 Mb/s nRF24 signal is about 1 MHz wide; at 2478 MHz it sits between Zigbee and the top advertising channel, well inside the 2483.5 MHz band edge. Section 6 explains the choice and its limits (a neighbor's Wi-Fi channel 13 would cover it).

**The greenhouse sensor's packet** (designed in section 8, decoded in the [nRF24 note](nrf24-esb/nrf24-esb_v1_2026-12-07.md#3-an-nrf24l01-gateway-in-user-space)):

| Offset | Size | Field | Protected |
|---|---|---|---|
| 0 | 1 | Version and type: `11` = version 1, measurement | Authenticated |
| 1 | 4 | Node ID, little-endian (e.g. `0x4E520001`, placeholder) | Authenticated |
| 5 | 4 | Frame counter, little-endian, never repeats for a key | Authenticated |
| 9 | 8 | Temperature (int16, 0.01 °C), humidity (uint16, 0.01 %), soil moisture (uint16, raw), battery (uint16, mV), little-endian | Encrypted and authenticated |
| 17 | 4 | MIC: the AES-CCM tag | |

21 bytes, inside the nRF24L01+'s 32-byte payload limit. ESB adds the address, the packet control field and the CRC around it ([nRF24 note, section 1](nrf24-esb/nrf24-esb_v1_2026-12-07.md#1-enhanced-shockburst-and-the-nrf24l01)).

Placeholders: pipe addresses, node IDs, EnOcean sender IDs, Z-Wave Home IDs, SiK NET IDs and every key in this note are made up. Real keys must be random and never published.

---

## 3. The landscape: chips, protocols and ecosystems

**Bare transceivers and radio SoCs** (you write or buy the firmware; the protocol is the chip's packet engine plus your own bytes):

| Family | Band | PHY (normative, from the data sheets) | Where you meet it | Linux path |
|---|---|---|---|---|
| Nordic nRF24L01+ (and nRF24LE1, nRF24LU1+ with an 8051 core) | 2400 to 2525 MHz tuning range, use only 2400 to 2483.5 | GFSK 250 kb/s, 1 Mb/s, 2 Mb/s; ESB packets up to 32 bytes | Hobby sensors, older wireless mice and keyboards, toys, RC | SPI transceiver from user space ([nRF24 note](nrf24-esb/nrf24-esb_v1_2026-12-07.md#3-an-nrf24l01-gateway-in-user-space)) |
| Nordic nRF51, nRF52, nRF53, nRF54 | 2.4 GHz | BLE, 802.15.4 and proprietary modes including ESB, 1 and 2 Mb/s (newer radios add more) | Multiprotocol products, HID devices, low-latency links | USB or UART co-processor ([nRF24 note](nrf24-esb/nrf24-esb_v1_2026-12-07.md#4-an-esb-co-processor-on-usb)) |
| TI CC2500, CC2510/CC2511, CC2543/CC2544/CC2545 | 2.4 GHz | 2-FSK, GFSK, MSK, OOK, 1.2 to 500 kBaud, 64-byte FIFOs (CC2500) | RC receivers, remote controls, legacy SimpliciTI networks | SPI transceiver |
| TI CC1101, CC1310/CC1312, Silicon Labs EFR32 Flex | Sub-GHz (EFR32 also 2.4 GHz) | Configurable FSK, OOK and more | Meters, alarms, sensors | [Sub-GHz note](../sub-ghz-metering/sub-ghz-wireless_v1_2026-11-28.md) |
| Semtech SX1280, SX1281 | 2.4 GHz | LoRa, FLRC (up to about 1.3 Mb/s), GFSK, ranging (SX1280) | Long-range RC links, 2.4 GHz LoRa | SPI transceiver |
| Clones: Si24R1, BK2421/BK2425, XN297, LT8900 and others | 2.4 GHz | Close to or compatible with nRF24 ESB, with differences ([nRF24 note](nrf24-esb/nrf24-esb_v1_2026-12-07.md#1-enhanced-shockburst-and-the-nrf24l01)) | The cheapest modules and toys | Same as the chip they imitate, when they really are compatible |

**Protocols and ecosystems** (somebody defined the bytes above the radio; devices from different makers may interoperate):

| Name | Band | Owner and openness | Topology | Typical devices | Linux path |
|---|---|---|---|---|---|
| ESB, Gazell ([nRF24 note](nrf24-esb/nrf24-esb_v1_2026-12-07.md#2-esb-on-nrf5-socs-and-gazell)) | 2.4 GHz | Nordic; documented in the SDKs | Star (one host, up to 8 devices in Gazell) | Mice, keyboards, presenters, game controllers | nRF dongle as co-processor |
| ANT, ANT+ ([ANT note](ant/ant_v1_2026-12-07.md)) | 2.4 GHz | Garmin (ANT Wireless); ANT+ device profiles after registration | Star, shared channels, broadcast | Heart rate straps, bike sensors, fitness equipment | USB stick, `openant` |
| Z-Wave ([Z-Wave note](z-wave/z-wave_v1_2026-12-07.md)) | Sub-GHz (868, 908, 916 MHz and more by region; Long Range at 912 and 920 MHz in the US) | Z-Wave Alliance; PHY and MAC in ITU-T G.9959, specifications published since 2020 | Mesh with source routing; star for Long Range | Locks, plugs, thermostats, sensors | USB controller, Serial API, Z-Wave JS |
| EnOcean ([EnOcean note](enocean/enocean_v1_2026-12-07.md)) | 868.3 MHz (EU), 902.875 MHz (US), 928.35 MHz (Japan) | EnOcean GmbH and EnOcean Alliance; radio in ISO/IEC 14543-3-10, profiles (EEP) published | Star, often with repeaters; unidirectional sensors | Battery-less switches, contacts, room sensors | USB 300 gateway, ESP3 |
| SiK ([SiK and XBee note](sik-xbee/sik-xbee_v1_2026-12-07.md)) | 433, 868, 915 MHz | Open-source firmware for Si1000-based radios | Point to point, FHSS | Drone and rover telemetry | Transparent serial, AT commands |
| XBee: DigiMesh, 868LP, 900HP, XBee 3 ([SiK and XBee note](sik-xbee/sik-xbee_v1_2026-12-07.md)) | Sub-GHz and 2.4 GHz | Digi; documented API frames | Point to multipoint, mesh | Industrial telemetry, remote I/O | Serial API frames |
| Fixed-code and rolling-code remotes ([remote controls note](remote-controls-and-keyboards/remote-controls-and-keyboards_v1_2026-12-07.md)) | 315, 433.92, 868 MHz | Chip vendors (EV1527, PT2262, Microchip KeeLoq) and gate makers | Unidirectional | Gates, garages, sockets, alarms | SDR or a receiver module; [sub-GHz note](../sub-ghz-metering/sub-ghz-wireless_v1_2026-11-28.md) |
| Wireless keyboards and mice ([remote controls note](remote-controls-and-keyboards/remote-controls-and-keyboards_v1_2026-12-07.md)) | 2.4 GHz | Each brand (Logitech Unifying, and others) | Star: one USB receiver, up to 6 devices for Unifying | Keyboards, mice, presenters | Kernel HID drivers (`hid-logitech-dj`), Solaar |
| Hobby RC links | 2.4 GHz, 868 and 915 MHz | Many closed protocols; open-source ExpressLRS on SX127x and SX128x | Point to point, FHSS | RC transmitters and receivers | CRSF or SBUS serial from the receiver; out of scope |

**Not in these notes** (section 13): DECT ULE (1880 to 1900 MHz in Europe, a licence-exempt band but not ISM, and a standard from ETSI), proprietary Wi-Fi-based links, and the sub-GHz meter radios of the sub-GHz note.

**How to choose**, before writing a single register (rule of thumb):

| If you need | Look at first |
|---|---|
| Interoperability with consumer devices, a phone | [BLE](../bluetooth/bluetooth_v1_2026-11-21.md), Matter over Thread or Wi-Fi |
| A home automation network you don't develop yourself | [Zigbee](../802-15-4-zigbee-thread/zigbee_v1_2026-12-01.md), [Z-Wave](z-wave/z-wave_v1_2026-12-07.md), [EnOcean](enocean/enocean_v1_2026-12-07.md) for battery-less switches |
| Kilometers, few bytes per hour | [LoRaWAN](../lora/lora_v1_2026-11-22.md), a sub-GHz FSK link |
| A serial cable without the cable, hundreds of meters | A telemetry module: [SiK, XBee](sik-xbee/sik-xbee_v1_2026-12-07.md) |
| The lowest cost, lowest latency or lowest power for your own devices at both ends | A 2.4 GHz packet engine: [nRF24L01+ or nRF5 ESB](nrf24-esb/nrf24-esb_v1_2026-12-07.md), with the security of section 8 |
| Sports and fitness sensors | ANT+ or BLE (both are common in the same sensor) |

The rest of these notes assume you have a reason for the last rows: you own both ends, or you have to talk to an ecosystem's devices from Linux.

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

What it means for the radios of this note (rule of thumb on top of the normative text): a module at 0 dBm EIRP (1 mW) is far below the 10 dBm threshold, so the adaptivity and medium utilisation requirements don't constrain it. A **PA/LNA module** at +20 dBm (the nRF24L01+ "PA+LNA" boards with an RFX2401C front-end) is above it, so a non-adaptive design must keep its duty cycle at or below 10 %, and the PCB antenna replaced by a 2 dBi dipole pushes it over 20 dBm EIRP. Add the RED's other essential requirements: EMC (EN 301 489-1 and -17), safety (EN 62368-1), RF exposure (EN 62311 or EN 62479), and since 1 August 2025 cybersecurity for internet-connected radio equipment (EN 18031-1, section 11).

**United States.** Part 15 of 47 CFR gives three routes at 2.4 GHz:

| Rule | Limits (normative, summarized) | Fits |
|---|---|---|
| §15.249 | Field strength of the fundamental 50 mV/m at 3 m (average), about −1.2 dBm EIRP; peak 20 dB above the average limit | Low-power links: an nRF24 at 0 dBm with a small antenna, measured with its duty cycle |
| §15.247, frequency hopping | At least 15 hopping channels in 2400 to 2483.5 MHz, average occupancy of 0.4 s per channel in a period of 0.4 s × the number of channels; 1 W conducted with at least 75 channels, 125 mW otherwise | Gazell-style hopping, SiK in 902 to 928 MHz (with its own channel rules), RC links |
| §15.247, digital modulation (DTS) | 6 dB bandwidth of at least 500 kHz; 1 W conducted, 8 dBm in any 3 kHz | Wider GFSK modes; measure the 6 dB bandwidth of your mode before choosing this route |

An antenna gain above 6 dBi reduces the allowed conducted power. The equipment authorization (FCC ID) covers the module with its listed antennas only.

**Japan.** 2.4 GHz equipment follows ARIB STD-T66 and needs a technical conformity certification (the "giteki" mark). A certified module keeps its certification only in the configuration certified.

### Sub-GHz

The sub-GHz bands, their sub-bands and the power units are in the [sub-GHz note, section 3](../sub-ghz-metering/sub-ghz-wireless_v1_2026-11-28.md#3-bands-and-regional-rules). The radios of the protocol notes sit here:

| Radio | Europe | US | What to check |
|---|---|---|---|
| Z-Wave | 868.42 MHz (9.6 kb/s), 868.40 MHz (40 kb/s), 869.85 MHz (100 kb/s) | 908.42 and 908.40 MHz, 916 MHz; Long Range at 912 and 920 MHz | The controller's region setting must match the country ([Z-Wave note](z-wave/z-wave_v1_2026-12-07.md)); each sub-band has its own power and duty cycle conditions |
| EnOcean | 868.3 MHz, in the 868.0 to 868.6 MHz sub-band (1 % duty cycle alternative) | 902.875 MHz | Telegrams are about a millisecond each, so duty cycle is rarely the limit |
| SiK, XBee 868LP and 900HP | 433.05 to 434.79 MHz (10 mW ERP with a duty cycle limit, or lower power without), 863 to 870 MHz sub-bands, 869.4 to 869.65 MHz (500 mW ERP, 10 %) | 902 to 928 MHz under §15.247 hopping or DTS | A firmware built for 915 MHz is not legal in Europe at 868 MHz by changing the frequency limits; set duty cycle and LBT parameters for the sub-band ([SiK and XBee note](sik-xbee/sik-xbee_v1_2026-12-07.md)) |
| Remote controls | 433.92 MHz in 433.05 to 434.79 MHz; 868.x MHz | 315 and 433.92 MHz under §15.231 | See below |

### Remote controls in the US: §15.231

§15.231 covers **periodic** transmitters above 70 MHz: a remote control, an alarm sensor. A manually operated transmitter must stop within 5 s of release; an automatically activated one within 5 s of activation. Continuous data, voice and radio control of toys are excluded; periodic polling and supervision transmissions are limited (one per hour each, at most 2 s in total). The allowed field strength depends on frequency (higher at 433 MHz than at 315 MHz). §15.231(e) allows any kind of data at a lower field strength, with transmissions of at most 1 s and a silent period of at least 30 times the transmission and at least 10 s. A "433 MHz data module" in the US therefore lives under (e), or under §15.249 elsewhere in the spectrum.

### What a design decision looks like

| Decision | Consequence |
|---|---|
| Buy a certified module (radio, crystal, antenna or connector, shield) | You inherit its radio test reports, in the configuration certified; you still owe EMC, safety and the product-level tests (section 11) |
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

This table is why an nRF52 can talk to an nRF24L01+ (same modes, see the [nRF24 note](nrf24-esb/nrf24-esb_v1_2026-12-07.md#2-esb-on-nrf5-socs-and-gazell)) and why it can't receive a BLE packet in ESB mode (different index, access address, whitening and CRC).

### Sensitivity, rate and range

Lower rates gather more energy per bit: the noise in the receiver's bandwidth grows with the rate. The nRF24L01+ data sheet gives (at 0.1 % bit error rate, normative):

| Rate | Sensitivity | RX current | Air time of a 21-byte ESB packet (5-byte address, CRC-16) |
|---|---|---|---|
| 250 kb/s | −94 dBm | 12.6 mA | 964 µs |
| 1 Mb/s | −85 dBm | 13.1 mA | 241 µs |
| 2 Mb/s | −82 dBm | 13.5 mA | 121 µs |

The air time formula is in the [nRF24 note](nrf24-esb/nrf24-esb_v1_2026-12-07.md#1-enhanced-shockburst-and-the-nrf24l01). The step from 2 Mb/s to 250 kb/s is a factor of 8 in rate (9 dB) and gives 12 dB here. Shorter air time also means less exposure to collisions and less charge per packet (section 11), so the slowest rate is not automatically the best.

**A link budget** (illustrative, 1 Mb/s, 0 dBm transmit power, 0 dBi antennas):

```text
Free-space path loss at 2440 MHz:  FSPL(dB) = 20·log10(d in m) + 20·log10(2440) − 27.55
                                            = 20·log10(d) + 40.2
Maximum path loss with −85 dBm sensitivity:  0 − (−85) = 85 dB

Free space, no margin:                   20·log10(d) = 44.8   →  d ≈ 170 m
Indoors, path loss exponent 3 (rule of thumb):   40.2 + 30·log10(d) = 85   →  d ≈ 31 m
Indoors with a 15 dB fade margin:        40.2 + 30·log10(d) = 70   →  d ≈ 10 m
```

The greenhouse is 18 m from the board through an outside wall and a window: that is outside the 10 m of the last line, so the example setup either moves the receiver, adds a directional antenna on the board's side, or accepts more retries. The [nRF24 note](nrf24-esb/nrf24-esb_v1_2026-12-07.md#3-an-nrf24l01-gateway-in-user-space) measures it (lost counters at the gateway, retry counts from a test transmitter) instead of guessing.

At 868 MHz the same calculation starts 9 dB lower (20·log10(868) − 27.55 = 31.2 dB at 1 m) with antennas of the same gain, and walls and vegetation absorb less. This is why Z-Wave, EnOcean and the telemetry radios live below 1 GHz.

### Antennas and front-ends

- A quarter wave at 2.44 GHz is about 31 mm; at 868 MHz 86 mm; at 433 MHz 173 mm. A module's PCB antenna (meander or inverted-F) is tuned for the module on its own; a metal enclosure, a battery or a ground plane underneath detunes it. Keep the antenna end outside the enclosure's metal and away from the battery.
- **PA+LNA modules** add about 20 dB of transmit power and a low-noise amplifier on receive. They draw more than 100 mA peaks on transmit; the 3.3 V pin of a development board often can't supply them. Symptoms of a weak supply: the module works at −18 dBm and fails at 0 dBm, or works on a bench supply and not on the board (section 12).
- Two radios on the same board (the Zigbee adapter and the nRF24 module) desensitize each other when one transmits close to the other's antenna: keep 10 cm or more between 2.4 GHz antennas, or a USB extension cable for the dongles.

### Crystals and frequency error

The radio's frequency is derived from its crystal. The nRF24L01+ needs a 16 MHz crystal with a tolerance of ±60 ppm (normative) for the link to work at all; 60 ppm at 2440 MHz is 146 kHz, close to the 160 kHz deviation. Each end can be off in the opposite direction. Rules of thumb:
- Use ±20 ppm crystals (49 kHz at 2440 MHz) with the load capacitance the crystal's data sheet asks for. Wrong load capacitors shift the frequency by tens of ppm.
- Temperature moves cheap crystals by ±10 to 30 ppm over −20 to +70 °C. A greenhouse goes through that range in a day: test at both ends.
- Measure it: the nRF24L01+ can transmit an unmodulated carrier (`CONT_WAVE` and `PLL_LOCK` in `RF_SETUP`, see the [nRF24 note](nrf24-esb/nrf24-esb_v1_2026-12-07.md#1-enhanced-shockburst-and-the-nrf24l01)). Do this into a spectrum analyzer through a cable and an attenuator, not on the air, and read the offset from the nominal channel frequency.

### Address and preamble

ESB has no separate sync word: the receiver correlates on the preamble and the address. The preamble is one byte, `AA` if the first address bit is 1 and `55` otherwise, so the alternation continues into the address. The data sheet's advice (normative intent, rule of thumb in practice):
- Don't use addresses that continue the preamble (`AA AA ...` or `55 55 ...`) or that have few level changes (`00 00 0F FF FF`): noise and the preamble itself then match the address more often.
- Use 5-byte addresses where you can: with 3 bytes, random noise matches an address often enough to produce packets that only the CRC rejects. With CRC-8 some of those pass.
- The address is not a secret (section 8).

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

The nRF24L01+ has **no clear channel assessment** before transmitting: the PTX transmits when told to, and relies on retransmissions. The receiver's `RPD` bit (received power detector, see the [nRF24 note](nrf24-esb/nrf24-esb_v1_2026-12-07.md#1-enhanced-shockburst-and-the-nrf24l01)) reports whether something above −64 dBm was present on the channel while listening, which is enough for a crude energy scan.

### Choosing a fixed channel

1. List the Wi-Fi channels in use (`iw dev wlan0 scan | grep -E 'freq|SSID'` from the board), the Zigbee channel, and whether anybody uses Wi-Fi channel 13 nearby.
2. Do an energy scan with the module itself (the [nRF24 note](nrf24-esb/nrf24-esb_v1_2026-12-07.md#3-an-nrf24l01-gateway-in-user-space) has a script that listens on each channel and counts how often `RPD` is set) at several times of day.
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
- Collisions on the ACK count too: the PRX acknowledges on the same channel, and a PTX that misses the ACK retransmits a packet that was already received (the PID check of the [nRF24 note](nrf24-esb/nrf24-esb_v1_2026-12-07.md#1-enhanced-shockburst-and-the-nrf24l01) removes the duplicate).

---

## 7. Other 2.4 GHz transceivers: CC2500 and SX1280

Two transceivers that a 2.4 GHz design compares with the nRF24L01+ (whose own note is [the nRF24L01+ and ESB note](nrf24-esb/nrf24-esb_v1_2026-12-07.md)): one with a configurable packet engine and carrier sense, one with long-range modems.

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

---

## 8. Securing a proprietary link

### What the chip gives you

An address and a CRC. The address filters packets; it is sent in clear in every packet and found by sniffing in minutes ([nRF24 note, section 5](nrf24-esb/nrf24-esb_v1_2026-12-07.md#5-sniffing-esb-and-testing-the-link)). The CRC detects noise; anybody can compute it. With no further work, a proprietary link has these properties:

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
- **Provision by wire or by proximity** (a programming cable, NFC, a QR code read by the installer's phone), never in clear over the air: that is the S0 lesson of the [Z-Wave note](z-wave/z-wave_v1_2026-12-07.md) and the Unifying lesson of the [remote controls note](remote-controls-and-keyboards/remote-controls-and-keyboards_v1_2026-12-07.md). If you need over-the-air pairing, use an authenticated key exchange (ECDH with an out-of-band check, as Z-Wave S2 and BLE LE Secure Connections do).
- Store the master key on the gateway readable only by the gateway service (`0600`, its own user), or in a TPM or secure element when the board has one.
- Reserve bits for a **key version** in the header so keys can be rotated.
- **Debug ports**: a key in a sensor's flash is as safe as the MCU's read-out protection. Enable it in production (section 11).

### Commands to actuators

A sensor report going stale is harmless; a command replayed to a valve or a lock is not. For downlink:
- Send commands in **ACK payloads** ([nRF24 note](nrf24-esb/nrf24-esb_v1_2026-12-07.md#1-enhanced-shockburst-and-the-nrf24l01)), with the gateway's own counter per node, and the node rejecting any counter that is not higher than the last one it accepted.
- For anything that opens, unlocks or starts a motor, use **challenge-response**: the node includes a fresh random value in its uplink, and the command must carry it inside the authenticated data. A recorded command is then useless a second later, which also defeats the RollJam pattern of the [remote controls note](remote-controls-and-keyboards/remote-controls-and-keyboards_v1_2026-12-07.md).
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

## 9. Host architectures: SPI transceiver, co-processor, module or SDR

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
- **HID drivers** for wireless keyboard receivers (`hid-logitech-dj` and friends, [remote controls note](remote-controls-and-keyboards/remote-controls-and-keyboards_v1_2026-12-07.md)).
- `spidev`, the GPIO character device (libgpiod), and for SDRs the `dvb_usb_rtl28xxu` driver that must be kept away from the RTL-SDR (blacklist it, as the [SDR note](../../hardware/sdr/sdr_v1.1_2026-12-08.md) shows).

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
# nRF52840 ESB co-processor (your firmware's own VID:PID, see the nRF24 note)
SUBSYSTEM=="tty", ATTRS{idVendor}=="xxxx", ATTRS{idProduct}=="zzzz", SYMLINK+="esb", GROUP="dialout", MODE="0660", ENV{ID_MM_DEVICE_IGNORE}="1"
```

```bash
# udevadm control --reload && udevadm trigger --subsystem-match=tty
# ls -l /dev/zwave /dev/enocean /dev/sik /dev/esb
```

- **ModemManager** probes new serial ports with AT commands to find modems. A probe sent to a Z-Wave stick, an EnOcean gateway or a SiK radio is at best ignored, at worst changes a setting (`+++` and `AT` are SiK's own command syntax). `ID_MM_DEVICE_IGNORE` keeps it away; on a board without modems, disable ModemManager.
- Generic FTDI or CP210x bridges share vendor and product IDs between unrelated products: match the serial number too.
- One serial port, **one program**: the Z-Wave stick belongs to Z-Wave JS, the EnOcean gateway to its gateway service. Stop the service before poking at the port by hand (see the protocol notes).

### Timing in user space

A Linux process wakes up on an interrupt in tens to hundreds of microseconds, with occasional delays of milliseconds under load (rule of thumb on a non-RT kernel). What that means for an nRF24L01+ PRX:
- The **ACK is sent by the chip**, 130 µs after the packet, whatever Linux is doing. User-space latency doesn't break the link protocol.
- The **RX FIFO holds 3 packets**. With auto-acknowledgment on, a PRX whose FIFO is full doesn't acknowledge, so the PTX retries: a slow host costs retries and battery, not silent loss, until the PTX runs out of retries.
- At three sensors and one packet a minute each, none of this matters. At 200 sensors or a stream, the board needs a co-processor ([nRF24 note, section 4](nrf24-esb/nrf24-esb_v1_2026-12-07.md#4-an-esb-co-processor-on-usb)).
- Things user space can't do well: frequency hopping in step with a transmitter, answering within a fixed slot, ACK payloads that depend on the packet just received.

---

## 10. Analysis with an SDR

Every technique here is for **your own devices**: checking that your encryption works, that a replay is rejected, that your firmware sends what you think it sends, or reverse engineering a device you own to integrate it. Receiving is legal in most places; transmitting, replaying and injecting toward devices you don't own is not.

| Tool | Use |
|---|---|
| **URH** (Universal Radio Hacker) | Record, find the modulation, symbol rate and deviation automatically, demodulate, then label fields and compare messages; a fuzzing and simulation mode for your own devices |
| **inspectrum** | Measure symbol timing and frequencies on a recording by eye |
| **rtl_433** | Hundreds of known OOK and FSK sensor decoders; `-A` analyzes unknown pulses ([SDR note](../../hardware/sdr/sdr_v1.1_2026-12-08.md), [sub-GHz note](../sub-ghz-metering/sub-ghz-wireless_v1_2026-11-28.md#sdr-on-the-bench)) |
| **GNU Radio** | Your own demodulator; Bastille's `gr-nordic` blocks for ESB |

An RTL-SDR tunes up to about 1.7 GHz: fine for 433 and 868 MHz, useless at 2.4 GHz. For ESB, ANT or CC2500 traffic use a HackRF or another SDR that covers 2.4 GHz, with a sample rate of at least twice the signal width (4 Msps or more for 2 Mb/s ESB).

**Method for an unknown sub-GHz device you own** (the pump controller's original remote, say): record a few presses of each button at a known center frequency; in URH, let it estimate the modulation (OOK or FSK), the symbol rate and the center; demodulate; align the messages and look for what changes between buttons and between presses of the same button. Fields that change at every press of the same button are a counter or a rolling code ([remote controls note](remote-controls-and-keyboards/remote-controls-and-keyboards_v1_2026-12-07.md)); fields that never change are an ID. Write the result down as a frame format before writing a decoder.

Each protocol note has its own sniffing section: promiscuous ESB with a Crazyradio PA in the [nRF24 note](nrf24-esb/nrf24-esb_v1_2026-12-07.md#5-sniffing-esb-and-testing-the-link), the Zniffer in the [Z-Wave note](z-wave/z-wave_v1_2026-12-07.md#3-sniffing-with-a-zniffer), ESP3 gateways that hear everything in the [EnOcean note](enocean/enocean_v1_2026-12-07.md#3-sniffing-every-gateway-hears-everything), and ANT scanning in the [ANT note](ant/ant_v1_2026-12-07.md#3-scanning-and-privacy).

---

## 11. Designing your own link: packet, battery, production and regulation

### Before you start

Go back to the table at the end of section 3. A proprietary link is the right choice when you own both ends **and** a standard costs you something measurable (battery life, latency, unit cost, range), not because a module is cheap. Count the work: firmware on both sides, the security of section 8, provisioning, a gateway, updates, radio tests. A BLE or Thread module comes with most of that done.

### The packet

| Decision | Recommendation |
|---|---|
| Version and type | First byte, always: the only way to change the format later |
| Addressing | One radio address per network, a node ID in the payload (the nRF24's six pipes are too few for a fleet) |
| Byte order | Little-endian, stated in the format document, as in most radio specifications |
| Freshness and integrity | Counter and MIC (section 8); don't count on the radio's CRC for anything but noise |
| Size | Fit one packet: 32 bytes on an nRF24L01+. Fragmentation is a protocol of its own |
| Acknowledgment | Hardware ACK for the link; an application-level acknowledgment only where the application needs to know (commands) |
| Downlink | ACK payloads for battery nodes ([nRF24 note](nrf24-esb/nrf24-esb_v1_2026-12-07.md#1-enhanced-shockburst-and-the-nrf24l01)), so nodes never listen on their own |
| Timing | Jitter on every periodic transmission (section 6) |
| Diagnostics | A spare field or a periodic status packet: battery, retries of the previous packet, firmware version, reset reason |

Write the format in a document with a **golden frame** in hex (header, plaintext, key, expected ciphertext and MIC) that the firmware's and the gateway's tests both check, as the [sub-GHz note](../sub-ghz-metering/sub-ghz-wireless_v1_2026-11-28.md) recommends for its packet links.

### Battery budget

The greenhouse sensor, per report (illustrative, from the data sheet values in the [nRF24 note](nrf24-esb/nrf24-esb_v1_2026-12-07.md#1-enhanced-shockburst-and-the-nrf24l01) and rule-of-thumb MCU values):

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
- Retries cost about 5 µC each: a bad link ([nRF24 note](nrf24-esb/nrf24-esb_v1_2026-12-07.md#3-an-nrf24l01-gateway-in-user-space)) halves the radio budget, not the battery life.
- **Clone modules** often draw tens of microamps in power down, which then dominates everything.
- A **coin cell** (CR2032) can't deliver 13 mA peaks without a voltage drop that resets the radio near the end of its life: add a 100 µF low-leakage capacitor and measure the voltage during the ACK window at the cell's end-of-life voltage.
- The same arithmetic for a Z-Wave sleeping sensor: its **Wake Up interval** and its reporting thresholds are the battery knobs ([Z-Wave note](z-wave/z-wave_v1_2026-12-07.md)).

### Production

| Step | What it checks or does |
|---|---|
| Program firmware and a **unique node ID** | From the MCU's factory ID or a serial number database |
| Inject the **node key** (diversified from the master, section 8) and the initial counter | In the fixture, from a key server that logs which ID got which key version; never in the firmware image |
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

## 12. Troubleshooting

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

### Symptoms common to all these radios

| Symptom | Where to look first |
|---|---|
| A device misbehaves right after being plugged in | ModemManager probing it with AT commands: `ID_MM_DEVICE_IGNORE` (section 9) |
| The serial path changes between boots | `/dev/ttyACM0` and `/dev/ttyUSB0` follow enumeration order: use `/dev/serial/by-id/` or the udev names of section 9 |
| Two programs fight over a port | One program per serial port: stop the service before debugging by hand |
| Works from a bench supply, fails on the board | Supply droop at transmit or receive peaks: PA+LNA modules, missing capacitor (section 5) |
| Short range everywhere, at 2.4 GHz | Antenna detuned by the enclosure, another radio's antenna or a USB 3 port nearby (sections 5 and 6) |
| Losses at certain hours | Wi-Fi traffic peaks, a microwave oven, a neighbor's new access point (section 6) |
| Frames rejected by the application, radio fine | Keys, nonce, counters, format version (section 8) |

### Symptoms by protocol

| Radio | Troubleshooting section |
|---|---|
| nRF24L01+, nRF5 ESB, the greenhouse gateway | [nRF24 note, section 6](nrf24-esb/nrf24-esb_v1_2026-12-07.md#6-troubleshooting) |
| Z-Wave | [Z-Wave note, section 4](z-wave/z-wave_v1_2026-12-07.md#4-troubleshooting) |
| EnOcean | [EnOcean note, section 4](enocean/enocean_v1_2026-12-07.md#4-troubleshooting) |
| SiK, XBee | [SiK and XBee note, section 3](sik-xbee/sik-xbee_v1_2026-12-07.md#3-troubleshooting) |
| ANT, ANT+ | [ANT note, section 4](ant/ant_v1_2026-12-07.md#4-troubleshooting) |

### A useful bug report

Both ends' firmware versions and full register or parameter dumps, the golden frame result (section 11), the gateway's counters (frames, rejected by reason, offline events), an energy scan of the channel, and if possible a capture of the failure. Each protocol note lists what to add for its ecosystem.

---

## 13. Not covered here

Topics for other notes, beyond the protocol notes listed at the top:

- **Standard stacks:** [Wi-Fi](../wifi/wifi_v1_2026-11-01.md), [Bluetooth](../bluetooth/bluetooth_v1_2026-11-21.md), [Zigbee and 802.15.4](../802-15-4-zigbee-thread/zigbee_v1_2026-12-01.md), Thread and Matter (a later note), [LoRa and LoRaWAN](../lora/lora_v1_2026-11-22.md).
- **Sub-GHz packet radios and metering:** CC1101-class transceivers, OOK sensors, Wireless M-Bus and OMS, Wi-SUN ([Sub-GHz Wireless](../sub-ghz-metering/sub-ghz-wireless_v1_2026-11-28.md)).
- **DECT ULE**, in the 1.9 GHz DECT band, and other licence-exempt bands outside ISM.
- **Vendor proprietary stacks** on 802.15.4 radios: Silicon Labs Connect, TI 15.4-Stack, Microchip MiWi.
- **Hobby RC protocols** in depth, ExpressLRS and CRSF; drone telemetry beyond SiK.
- **Car keys**, passive keyless entry and relay attacks ([UWB note](../uwb/uwb_v1_2026-11-26.md) for distance bounding).
- **RF design**: matching networks, antenna design and radiated tests ([hardware/rf/](../../hardware/rf/)); SDR techniques in depth ([SDR note](../../hardware/sdr/sdr_v1.1_2026-12-08.md)).
- **A kernel driver** for a packet transceiver ([device drivers note](../../os-and-firmware/embedded-linux/linux-kernel-device-driver-development/device-drivers_v1_2026-11-19.md)).

---

## References

Each protocol note has its own references. For this overview:

| Topic | Document |
|---|---|
| CC2500 | Texas Instruments, *CC2500 Low-Cost Low-Power 2.4 GHz RF Transceiver* data sheet; SmartRF Studio |
| SX1280 | Semtech, *SX1280/SX1281 Long Range, Low Power, 2.4 GHz Transceiver* data sheet |
| nRF24L01+ values used in sections 5, 6 and 11 | Nordic Semiconductor, *nRF24L01+ Single Chip 2.4GHz Transceiver Product Specification v1.0* |

Linux and host software:

- spidev: <https://docs.kernel.org/spi/spidev.html>; libgpiod: <https://git.kernel.org/pub/scm/libs/libgpiod/libgpiod.git>
- python-cryptography (AESCCM, CMAC): <https://cryptography.io>; PSA Crypto API (Arm, Mbed TLS)
- Universal Radio Hacker: <https://github.com/jopohl/urh>; inspectrum: <https://github.com/miek/inspectrum>; rtl_433: <https://github.com/merbanan/rtl_433>; GNU Radio: <https://www.gnuradio.org>

Interference:

- Intel, *USB 3.0 Radio Frequency Interference Impact on 2.4 GHz Wireless Devices* (white paper, 2012)

Regulation (check for amendments before relying on values):

- EU: Radio Equipment Directive 2014/53/EU; Commission Implementing Decision (EU) 2025/105 (short range devices); ETSI EN 300 328, EN 300 440, EN 300 220; EN 301 489-1, -3, -17; EN 18031 series; Cyber Resilience Act (Regulation (EU) 2024/2847)
- US: 47 CFR §15.231, §15.247, §15.249
- Japan: ARIB STD-T66 (2.4 GHz), ARIB STD-T108 (920 MHz)

---

Version 1.1 · 2026-12-07
