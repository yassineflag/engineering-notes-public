# Satellite Communications and NTN for Embedded Linux Engineers

How a satellite link works (orbits, bands, link budgets, delay, Doppler, visibility, payloads and beams), how classical satellite systems carry data (DVB-S2 and DVB-RCS2, proprietary IoT and broadband systems, IP over long and moving links), how 3GPP adapted LTE and 5G NR to satellites (**non-terrestrial networks**, NTN: NR-NTN and IoT-NTN), how Linux takes part (GNSS and time, a satellite IoT modem on a UART, an NTN cellular module, a router behind a broadband terminal, pass prediction and link emulation), and what it takes to ship a device that talks to space and debug it when messages don't get through.

Satellite is the link of last resort and of the empty places: the sea, the mountains, the desert, the air, the farm two valleys away from the nearest cell. It is **slow or expensive or both** compared with terrestrial networks, it needs **sky**, and every design decision comes back to three numbers: the link budget, the delay and how long a satellite is in view. The LAN, the dev laptop and the board are the ones of [Wi-Fi for Embedded Linux Engineers](../wifi/wifi_v1_2026-11-01.md); LTE and NR themselves are in [Cellular Protocols: LTE, 5G NR and Cellular IoT](../cellular/cellular_v1_2026-11-02.md), IP networking in [Linux Networking Fundamentals for Embedded Engineers](../../os-and-firmware/networking/linux-networking-fundamentals/linux-networking-fundamentals_v1_2026-10-29.md). This note links to them instead of repeating them.

**Assumptions:**
- One example setup (section 2) is used throughout: the board of the Wi-Fi note with a GNSS receiver, an Iridium SBD modem and an NB-IoT NTN module, a remote site behind a LEO broadband terminal, and an application server on the internet.
- NTN means the 3GPP features of **Release 17** (frozen in 2022) and the additions of Releases 18 and 19 where they matter. The reader knows the LTE and NR basics of the cellular note: RRC states, registration, PSM and eDRX, timing advance, HARQ.
- Bands and regulation are given for the EU and the US. They change, and other regions differ.
- Linux 6.x, gpsd 3.2x, chrony 4.x, systemd 25x, Python 3.11 or later. Commands and configuration keys that differ between versions say so.
- Identifiers, addresses, coordinates, IMEIs and keys are placeholders.

**Conventions:**
- `$` is a shell on the dev laptop, `#` a root shell on the board or the site router, as stated next to each block.
- **Normative** values come from a 3GPP or ETSI specification (the document number is given), an ITU-R Recommendation or a regulation.
- **Rule of thumb** marks values that depend on the satellite, the terminal, the weather and the deployment.
- **Operator-dependent** marks what a satellite operator decides (plans, message sizes, coverage, delivery interfaces); **vendor-dependent** what a module or terminal maker decides (AT commands, power, GNSS handling).
- **Illustrative** marks a file, script or output that shows the shape of a solution and needs adapting.
- The satellite landscape changes quickly: constellations launch, operators merge, rename and close services. Operator and product names are examples as of November 2026, not recommendations.

**Verification status:** nothing in this note was run for it. No source was downloaded, nothing was built, no modem, terminal or antenna was used. Orbital and link budget numbers are computed from the formulas given, with the stated assumptions. Protocol values follow the 3GPP, ETSI and ITU-R documents cited and the public documentation of the modules, as known in November 2026. Commands, code and outputs are generic, untested examples, abridged.

**How to read it:**
- **To learn:** Part 1 (sections 1 to 9) in order, then Part 2 (sections 10 to 14) for 3GPP NTN.
- **To build something on Linux:** Part 3 (sections 15 to 21).
- **To ship a product or a deployment:** Part 4 (sections 22 and 23).
- **To debug:** section 24 first, then the section of the step that fails.

## Table of contents

**Part 1: How satellite links work**

- [1. The mental model: a long, moving radio link](#1-the-mental-model-a-long-moving-radio-link)
- [2. Example setup](#2-example-setup)
- [3. Orbits and constellations: GEO, MEO, LEO, HEO](#3-orbits-and-constellations-geo-meo-leo-heo)
- [4. Frequency bands, services and regulation](#4-frequency-bands-services-and-regulation)
- [5. The link budget: path loss, EIRP, G/T, C/N0 and rain](#5-the-link-budget-path-loss-eirp-gt-cn0-and-rain)
- [6. Delay, Doppler and visibility](#6-delay-doppler-and-visibility)
- [7. System architecture: payloads, beams, gateways and inter-satellite links](#7-system-architecture-payloads-beams-gateways-and-inter-satellite-links)
- [8. Air interfaces: DVB-S2, DVB-S2X, DVB-RCS2 and proprietary systems](#8-air-interfaces-dvb-s2-dvb-s2x-dvb-rcs2-and-proprietary-systems)
- [9. IP over satellite: TCP, PEPs, QUIC and addressing](#9-ip-over-satellite-tcp-peps-quic-and-addressing)

**Part 2: 3GPP non-terrestrial networks**

- [10. NTN in 3GPP: releases, NR-NTN and IoT-NTN, bands](#10-ntn-in-3gpp-releases-nr-ntn-and-iot-ntn-bands)
- [11. Radio adaptations: timing advance, Doppler, scheduling offsets and HARQ](#11-radio-adaptations-timing-advance-doppler-scheduling-offsets-and-harq)
- [12. Getting and keeping service: system information, access, mobility and discontinuous coverage](#12-getting-and-keeping-service-system-information-access-mobility-and-discontinuous-coverage)
- [13. The core network, UE location and regulation in NTN](#13-the-core-network-ue-location-and-regulation-in-ntn)
- [14. The landscape: satellite IoT, NTN operators, direct to device and broadband](#14-the-landscape-satellite-iot-ntn-operators-direct-to-device-and-broadband)

**Part 3: Satellite on Linux**

- [15. Satellite and Linux: four roles](#15-satellite-and-linux-four-roles)
- [16. GNSS and time on Linux: gpsd, PPS and chrony](#16-gnss-and-time-on-linux-gpsd-pps-and-chrony)
- [17. An Iridium SBD modem on a UART](#17-an-iridium-sbd-modem-on-a-uart)
- [18. An NB-IoT NTN module](#18-an-nb-iot-ntn-module)
- [19. A Linux router behind a broadband terminal](#19-a-linux-router-behind-a-broadband-terminal)
- [20. Pass prediction and emulating satellite links on the bench](#20-pass-prediction-and-emulating-satellite-links-on-the-bench)
- [21. Application design for slow, expensive, intermittent links](#21-application-design-for-slow-expensive-intermittent-links)

**Part 4: Products and deployments**

- [22. Antennas, sky view, coexistence and power](#22-antennas-sky-view-coexistence-and-power)
- [23. Production: regulation, certification, operators and fleets](#23-production-regulation-certification-operators-and-fleets)

**Debugging and reference**

- [24. Troubleshooting](#24-troubleshooting)
- [25. Not covered here](#25-not-covered-here)
- [References](#references)

---

## 1. The mental model: a long, moving radio link

A satellite link is an ordinary radio link with four things pushed to extremes:

- **Distance.** 500 to 2,000 km to a low earth orbit satellite, about 36,000 km to a geostationary one, against a few kilometers to a cell tower. Free-space loss grows with the square of the distance, so the link budget (section 5) is tight and everything else (antennas, power, bandwidth, data rate) is chosen to close it.
- **Delay.** Light needs about 120 ms to reach a geostationary satellite. A request and its answer through one cross that distance four times: about half a second before any processing. TCP, TLS, chatty protocols and protocol timers all feel it (sections 6 and 9).
- **Motion.** A low earth orbit satellite crosses the sky in a few minutes at about 7.5 km/s. The distance, and so the delay, changes all the time, the carrier is shifted by tens of kHz of Doppler, and the device is handed from satellite to satellite or waits for the next one (section 6).
- **Sky.** The signal arrives from above at low power. Walls, roofs, trees, a car body or a hand in the wrong place cost 5 to 20 dB or more. Most satellite links need an antenna with a clear view of the sky, and some need it pointed (section 22).

```
                     ┌──────────────┐   inter-satellite link (some systems)
                     │  Satellite   │ ─────────────────────────────▶ other satellites
                     │ transparent  │
                     │ or regenerat.│
                     └──────────────┘
         service link   ╱        ╲   feeder link
     (user link, short ╱          ╲ (big antennas, high bands)
      antennas, L/S/Ku)╱            ╲
     ┌──────────────┐                ┌───────────────┐     ┌─────────────────┐
     │  Terminal /  │                │ Gateway /     │────▶│ Core network,   │
     │  UE / modem  │                │ ground station│     │ internet, your  │
     └──────────────┘                └───────────────┘     │ server          │
                                                           └─────────────────┘
```

**Two families of systems** share the sky:

- **Satellite systems with their own air interface:** DVB-S2/RCS2 VSATs on geostationary satellites, Iridium, Inmarsat (now Viasat), Globalstar, ORBCOMM, Starlink and the other broadband constellations. Each has its own terminals, modems and protocols; the device sees either an IP link (broadband) or a message service (satellite IoT, section 14).
- **3GPP NTN:** LTE (NB-IoT, LTE-M) and NR adapted so that a satellite can carry a cell. A device uses a cellular modem that supports the satellite bands and the NTN features, with a SIM and a subscription, and the core network is a mobile operator's core (sections 10 to 13). A third case, **direct to device** with unmodified phones, puts the adaptation in the satellite instead of the device (section 13).

**What the device sees** decides most of the design:

| What it gets | Typical systems | Data | Delay | Device side |
|---|---|---|---|---|
| **Short messages** | Iridium SBD, Globalstar simplex, ORBCOMM, Myriota, Argos/Kinéis, Astrocast | Tens to hundreds of bytes per message | Seconds to hours (passes, store and forward) | A modem with AT commands or a vendor API (section 17) |
| **Narrowband cellular over satellite** | NB-IoT NTN, LTE-M NTN | Hundreds of b/s to tens of kb/s, small IP or non-IP packets | Seconds; minutes to hours with sparse LEO | A cellular module, a SIM, AT commands (section 18) |
| **Narrowband IP** | Iridium Certus, Inmarsat/Viasat BGAN | Tens to hundreds of kb/s | 0.5 to 2 s round trip | A terminal with Ethernet or a modem |
| **Broadband IP** | Starlink, Eutelsat OneWeb, Amazon Leo, GEO and MEO VSAT | Megabits to hundreds of Mb/s | 25 to 700 ms round trip | A terminal with Ethernet (section 19) |
| **Phones and handsets** | Direct to device (T-Mobile/Starlink, AST SpaceMobile), satellite SOS (Apple/Globalstar, Skylo) | Texts, low-rate data | Seconds | The phone's own modem |

**How it compares with the terrestrial options** (rule of thumb):

| | Satellite IoT (SBD, NB-IoT NTN) | LoRaWAN | LTE-M / NB-IoT | LEO broadband |
|---|---|---|---|---|
| Coverage | Global or near global, outdoors with sky view | Where you or a community put gateways | Where an operator built cells | Global minus regulatory exclusions, with sky view |
| Data per message | 50 to a few hundred bytes | 10 to 50 bytes | Hundreds of bytes to megabytes | Unlimited for IoT purposes |
| Latency | Seconds to hours | Seconds | Under a second to seconds | 25 to 60 ms |
| Cost | Module, subscription and per-byte or per-message billing, the highest per byte | Module, no subscription on a private network | Module, SIM, subscription | Terminal of a few hundred euros, tens of watts, monthly plan |
| Power | Joules per message plus GNSS | Millijoules per message | Tens to hundreds of mJ per message with PSM | Tens of watts continuously |

Choose satellite when there is no terrestrial network where the device is, and design the data to fit. Many products carry several radios and use the satellite only when cheaper links are unavailable (section 21).

**Vocabulary:**

| Term | Meaning |
|---|---|
| GEO, MEO, LEO, HEO | Geostationary, medium, low and highly elliptical earth orbits (section 3) |
| Service link, user link | The radio link between the terminal and the satellite |
| Feeder link | The radio link between the satellite and a gateway on the ground |
| Gateway, teleport, ground station | Large ground antennas linking satellites to terrestrial networks |
| Transparent, bent pipe | A payload that only filters, frequency-shifts and amplifies the signal |
| Regenerative | A payload that demodulates and decodes the signal, and may switch, route or run a base station on board |
| ISL | Inter-satellite link, radio or optical |
| Beam, spot beam | The footprint of one satellite antenna beam on the ground; a cell in NTN terms |
| EIRP | Effective isotropic radiated power: transmit power plus antenna gain, in dBW or dBm |
| G/T | Receive antenna gain divided by system noise temperature, in dB/K: the figure of merit of a receiver |
| C/N0, Es/N0, Eb/N0 | Carrier to noise density, energy per symbol and per bit to noise density (section 5) |
| MODCOD | A modulation and coding combination, as in DVB-S2 (section 8) |
| VSAT | Very small aperture terminal: a fixed dish terminal, usually 0.6 to 2.4 m |
| ESIM | Earth station in motion: a terminal on a vehicle, ship or aircraft |
| MSS, FSS, BSS | Mobile, fixed and broadcasting satellite services, the ITU allocations (section 4) |
| NTN | Non-terrestrial network: 3GPP access through satellites or high-altitude platforms |
| NR-NTN, IoT-NTN | NR over satellite; NB-IoT and LTE-M over satellite (section 10) |
| D2D, DTC | Direct to device, direct to cell: satellites serving ordinary phones |
| Ephemeris | Data describing a satellite's orbit, from which its position at any time is computed |
| TLE, OMM | Two-line element set and Orbit Mean-Elements Message: public orbit formats (section 20) |
| Pass | The interval during which a satellite is above a minimum elevation at a site |
| Elevation, azimuth | Angle above the horizon, and compass direction, of a satellite seen from the ground |

---

## 2. Example setup

The board of the [Wi-Fi note](../wifi/wifi_v1_2026-11-01.md#2-example-network) is on the bench at home. Its field twin is installed at a remote site in the mountains (a water reservoir with a pump, no cellular coverage) where it reports levels and alarms. The site also has a router behind a LEO broadband terminal for maintenance access. An application server on the internet collects everything:

```mermaid
flowchart LR
    subgraph SITE["Remote site, 45.000 N 6.000 E, 1500 m"]
        board["Board<br/>GNSS on /dev/ttymxc1 + PPS<br/>Iridium 9603 on /dev/ttymxc2<br/>NB-IoT NTN module on USB"]
        router["Site router<br/>eth0 192.168.30.1/24<br/>eth1 WAN"]
        term["LEO broadband terminal<br/>bypass mode"]
        board ---|Ethernet| router
        router --- term
    end
    sat1(["Iridium satellite<br/>LEO 780 km, L-band"])
    sat2(["NTN satellite<br/>GEO, L-band n255/B255"])
    sat3(["Broadband satellite<br/>LEO 550 km, Ku"])
    board -.- sat1
    board -.- sat2
    term -.- sat3
    subgraph CLOUD["Internet"]
        irgw["Iridium gateway<br/>SBD DirectIP"]
        core["Mobile operator core<br/>APN ntn.example"]
        pop["Broadband operator PoP<br/>CGNAT, IPv6"]
        server["Application server<br/>203.0.113.10<br/>DirectIP 10801, CoAP 5683,<br/>MQTT 8883, WireGuard 51820"]
    end
    sat1 -.- irgw --> server
    sat2 -.- core --> server
    sat3 -.- pop --> server
```

| Device | Hardware | Identifiers | Role in the examples |
|---|---|---|---|
| Board | The board of the Wi-Fi note: `192.168.10.21` on the bench, `192.168.30.21` at the site | | Runs gpsd and chrony (section 16), the Iridium sender (section 17), the NTN module (section 18) and the application's message queue (section 21) |
| GNSS receiver | Multi-constellation receiver on UART `/dev/ttymxc1` at 9600 baud, PPS on a GPIO, active antenna on the roof | | Position and time for the board, the pass predictions and the logs |
| Iridium modem | Iridium 9603-class SBD transceiver on UART `/dev/ttymxc2` at 19200 baud, power and network-available pins on GPIOs, L-band patch antenna | IMEI `<IMEI>` | Alarms when everything else is down: short burst data, 340-byte uplinks (section 17) |
| NTN module | Multimode NB-IoT module with terrestrial bands and the NTN L-band and S-band bands (B255, B256), integrated GNSS, on USB (`/dev/ttyUSB2` AT port) | IMEI `<IMEI>`, SIM with an NTN subscription, APN `ntn.example` | Periodic reports over a GEO NB-IoT NTN service (section 18) |
| Site router | Linux router (or OpenWrt, [OpenWrt note](../../os-and-firmware/networking/openwrt/openwrt_v1_2026-10-29.md)) | `eth0` `192.168.30.1/24`, `eth1` WAN: CGNAT `100.64.0.0/10` address and an IPv6 `/56` from `2001:db8:4c00::/40` | Maintenance access through WireGuard, TCP tuning, SQM (section 19) |
| Broadband terminal | LEO phased-array terminal, its router in bypass mode | | IP for the site router |
| Application server | A VM with a public address `203.0.113.10` | | Receives SBD messages over DirectIP (section 17), CoAP over UDP from the NTN module, MQTT from the site router, WireGuard endpoint |
| Dev laptop | `192.168.10.100` on the LAN of the Wi-Fi note | | Bench tests: link emulation with `tc netem` (section 20), pass predictions |

Placeholders: IPv4 addresses come from the documentation ranges (`203.0.113.0/24`, RFC 5737), the CGNAT range is the shared address space of RFC 6598, IPv6 prefixes from `2001:db8::/32` (RFC 3849). The site coordinates are round numbers in the Alps. IMEIs, SIM details and APNs are written `<IMEI>`, `ntn.example`; never put a real IMEI, SIM credential or key in a note or a repository.

---

## 3. Orbits and constellations: GEO, MEO, LEO, HEO

A satellite in a circular orbit at altitude *h* above an Earth of radius *R* ≈ 6,371 km moves at *v* = √(μ / (R + h)) and goes around in *T* = 2π √((R + h)³ / μ), with μ = 398,600 km³/s². Higher means slower, longer to go around, longer to reach, and a bigger footprint:

| Orbit | Altitude | Period | One-way delay ground to satellite, overhead to 10° elevation | Time in view at a site | Examples |
|---|---|---|---|---|---|
| **LEO** | 300 to 2,000 km | 90 to 127 min | 550 km: 1.8 to 6.1 ms; 1,200 km: 4.0 to 10.4 ms | A few minutes per pass (see below) | Starlink (shells around 340 to 570 km), Iridium (780 km), Eutelsat OneWeb (1,200 km), Globalstar (1,414 km), Amazon Leo, most IoT nanosatellites (500 to 600 km) |
| **MEO** | 2,000 to 35,786 km | 2 to 24 h | 8,062 km: 27 to 40 ms | Hours | SES O3b mPOWER (8,062 km, 4.8 h period); GNSS (GPS 20,200 km, Galileo 23,222 km, about 12 to 14 h) |
| **GEO** | 35,786 km over the equator | 23 h 56 min (one sidereal day) | 119 to 135 ms | Always, from a fixed direction | Inmarsat/Viasat, Thuraya, TV satellites, GEO VSAT and HTS, most NTN IoT services in 2026 |
| **HEO** | Elliptical: perigee a few hundred km, apogee tens of thousands | 12 h (Molniya), 24 h (Tundra) | Varies along the orbit | Hours around apogee | High-latitude coverage (Russia, polar regions), some broadband and satellite radio |

Values computed with the formulas above and the slant range of section 6. A delay through a **transparent** satellite adds the service link and the feeder link; a round trip doubles that again (section 6).

### GEO: fixed in the sky

A satellite at 35,786 km over the equator turns with the Earth and stays at a fixed azimuth and elevation, so a dish can be pointed once and left. Three satellites see almost all inhabited land; nobody sees them beyond about 81° latitude, and in practice above 70 to 75° the elevation is too low. From 45° N, a GEO at the same longitude is due south at about 38° elevation; from 60° N, at about 22°. Low elevations mean longer paths, more atmosphere, more obstacles.

What still moves: station keeping holds a satellite in a box of about ±0.05 to 0.1°, enough to matter for large dishes; old satellites run in **inclined orbit** to save fuel and wander north and south in a daily figure eight, which needs tracking antennas. Twice a year, around the equinoxes, the **sun passes behind the satellite** seen from a given site for a few minutes a day over several days, and the sun's noise drowns the signal (sun outage). The satellite also goes through **eclipses** around the equinoxes, on batteries.

### LEO: close, fast and many

A LEO satellite at 550 km goes around in about 95 minutes at 7.6 km/s. Seen from a site:

| Altitude | Footprint radius at 10° minimum elevation | Longest pass above 10° | Longest pass above 25° |
|---|---|---|---|
| 550 km | about 1,670 km | about 8 min | about 4.5 min |
| 780 km (Iridium) | about 2,080 km | about 10 min | |
| 1,200 km | about 2,670 km | about 15 min | |

Longest passes are directly overhead; most passes are lower and shorter. The Earth's rotation under the orbit is ignored (it changes the values by a few percent).

**Continuous coverage needs many satellites.** Iridium flies 66 active satellites in 6 polar planes; broadband constellations fly thousands, in several shells and inclinations. A constellation's **inclination** sets the latitudes it serves: polar orbits (Iridium 86.4°, OneWeb about 88°) cover the whole Earth and crowd over the poles; inclined shells (Starlink's 53° and 43° shells) concentrate capacity at mid-latitudes. A **sparse** constellation (a few to a few tens of IoT satellites) gives passes every few hours at a site: the device stores its messages and sends them during the next pass (**store and forward**, section 12).

LEO orbits decay through atmospheric drag: below about 600 km a dead satellite reenters within a few years, which is good for debris and means constellations are replaced continuously.

### MEO and HEO

MEO trades fewer satellites for more delay: O3b mPOWER serves maritime, cellular backhaul and enterprise links with round trips around 130 to 150 ms (rule of thumb), with tracking antennas. GNSS uses MEO because a few dozen satellites cover the Earth with several in view everywhere. HEO orbits (inclination 63.4° so that the ellipse doesn't rotate) hang for hours near apogee over high latitudes, where GEO is too low in the sky.

### Knowing where a satellite is

A satellite's orbit is described by an **ephemeris**: either a state vector (position and velocity at an epoch) or orbital elements (semi-major axis, eccentricity, inclination, right ascension of the ascending node, argument of perigee, mean anomaly at an epoch). Propagating it forward gives the position at any time.

- **Public orbits:** CelesTrak and Space-Track publish **TLEs** and **OMM** records for tracked objects, propagated with the SGP4 model. Accuracy is about a kilometer at epoch, degrading by kilometers per day: good for pass predictions and antenna pointing, not for timing advance (section 20).
- **Operator orbits:** operators know their satellites' positions to meters. In 3GPP NTN, the network broadcasts the serving satellite's ephemeris in system information for the device to compute delay and Doppler (section 12).
- **GNSS** gives the device its own position and accurate time. Both are needed to compute anything about the geometry; NTN devices need GNSS for this reason (sections 11 and 16).

---

## 4. Frequency bands, services and regulation

### Bands

Satellite bands use the old radar letters. Each band trades antenna size, rain sensitivity and available bandwidth:

| Band | Range (approximate) | Main satellite uses | Notes |
|---|---|---|---|
| VHF, UHF | 137 to 470 MHz | ORBCOMM (137 to 150 MHz), Argos/Kinéis (401 MHz), weather satellites (137 MHz), military UHF, amateur satellites | Simple antennas, little bandwidth, crowded |
| **L** | 1 to 2 GHz | GNSS (1,164 to 1,610 MHz), MSS: Inmarsat/Viasat (downlink 1,525 to 1,559, uplink 1,626.5 to 1,660.5 MHz), Iridium (1,616 to 1,626.5 MHz, both directions), Globalstar uplink (1,610 to 1,618.725 MHz), Thuraya, Ligado. NTN band n255 / B255 | Small omnidirectional or patch antennas work, little rain effect, narrow allocations: the band of handhelds and IoT |
| **S** | 2 to 4 GHz | MSS 2 GHz (uplink 1,980 to 2,010, downlink 2,170 to 2,200 MHz), Globalstar downlink (2,483.5 to 2,500 MHz), satellite radio (2.3 GHz). NTN band n256 / B256 | Similar to L-band, slightly more path loss for the same antenna gain |
| **C** | 4 to 8 GHz | FSS: downlink 3.4 to 4.2, uplink 5.85 to 6.725 GHz | Rain-robust, large dishes (1.8 to 3.7 m). Part of the downlink band was cleared for 5G (3.7 to 3.98 GHz in the US) |
| X | 8 to 12 GHz | Government and military satellite communications, Earth observation downlinks (8.025 to 8.4 GHz) | |
| **Ku** | 12 to 18 GHz | FSS and BSS: downlink 10.7 to 12.75, uplink 12.75 to 14.5 GHz. TV broadcasting, VSAT, user links of Starlink and OneWeb | Small dishes (45 to 120 cm) and flat panels, a few dB of rain fade |
| **Ka** | 26.5 to 40 GHz (satcom: downlink 17.3 to 21.2, uplink 27.5 to 31 GHz) | High-throughput satellites, gateways, ESIM, NR-NTN bands n510 to n512 | Wide bandwidth, small spot beams, strong rain fade |
| Q/V, W | 37 to 52 GHz, 75 to 110 GHz | Gateway feeder links of new constellations | Very strong rain and gas attenuation, site diversity |
| Optical | | Inter-satellite links, some feeder links | Clouds block ground links |

The **user link** of IoT and handheld systems lives in L and S because a small, unpointed antenna works there. **Broadband** lives in Ku and Ka because that is where hundreds of MHz are available, at the price of a pointed or electronically steered antenna. **Feeder links** move up to Ka, Q/V and optical, to free spectrum for users.

**Polarization:** L-band and S-band mobile systems use circular polarization, because the ionosphere rotates linear polarization (Faraday rotation) and a handheld has no fixed orientation. Ku-band broadcasting in Europe uses horizontal and vertical linear polarization, selected by the LNB (section 8). A linearly polarized device antenna receiving a circular signal loses 3 dB.

### Services

The ITU Radio Regulations allocate bands to **services**, and a system must operate in a band allocated to its service:

| Service | Meaning | Examples |
|---|---|---|
| FSS (fixed-satellite service) | Between earth stations at fixed points (and, by later decisions, ESIMs) | VSAT, broadband terminals, gateways |
| MSS (mobile-satellite service) | Mobile earth stations, handhelds, vehicles | Iridium, Inmarsat, Globalstar, Thuraya, 3GPP NTN in L and S bands |
| BSS (broadcasting-satellite service) | Direct reception by the public | Satellite TV and radio |
| RNSS | Radionavigation-satellite | GNSS |
| EESS, SRS | Earth exploration, space research | Earth observation, science |
| Amateur-satellite | Licensed amateurs, non-commercial | Amateur satellites and CubeSats in amateur bands |

### Regulation

Three layers of permission apply to a satellite link:

- **The satellite system.** An administration (the national regulator of the operator's country) files the system with the ITU, coordinates it with other systems and notifies it. Non-geostationary systems must keep their interference into GEO systems below the **EPFD** limits of the Radio Regulations. This is the operator's business, but it explains why a system can't simply change bands.
- **Market access.** An operator needs authorization ("landing rights") in each country where it provides service; coverage maps follow these authorizations as much as the orbits. Some countries restrict or forbid satellite terminals, or require their registration, and customs may hold them: check before shipping devices abroad.
- **The terminal.** A terminal transmits, so it needs a radio authorization. In the EU, CEPT ECC decisions exempt many MSS and FSS/ESIM terminals from individual licensing and allow their free circulation, and the device must comply with the Radio Equipment Directive (section 23). In the US, terminals operate under **FCC Part 25**, usually under a blanket license held by the operator. A device integrating a satellite modem inherits obligations from both the regulation and the operator's terms.

**Satellites in mobile operators' bands.** Direct-to-device services that reach ordinary phones use terrestrial mobile spectrum from space with the partner operator's agreement. The FCC adopted a framework for this, **Supplemental Coverage from Space** (SCS), in 2024; elsewhere it is authorized case by case, and the international rules for mobile-satellite use of terrestrial mobile bands are on the agenda of the World Radiocommunication Conference of 2027 (WRC-27).

**Radio astronomy and GNSS** are protected neighbors: the 1,610.6 to 1,613.8 MHz radio astronomy band sits inside the MSS L-band, and GNSS receivers listen just below the L-band MSS uplinks. A device that transmits in the L-band must not deafen its own GNSS receiver (section 22).

---

## 5. The link budget: path loss, EIRP, G/T, C/N0 and rain

### The equation

A satellite link budget is written per Hz of noise, because the noise is thermal and the bandwidth is a design choice:

```
C/N0 [dB-Hz] = EIRP [dBW] − FSPL [dB] − L_other [dB] + G/T [dB/K] − k [dBW/K/Hz]

    FSPL = 92.45 + 20·log10(d in km) + 20·log10(f in GHz)        free-space path loss
    k    = −228.6 dBW/K/Hz                                         Boltzmann's constant
    C/N  = C/N0 − 10·log10(bandwidth in Hz)
    Es/N0 = C/N0 − 10·log10(symbol rate),   Eb/N0 = C/N0 − 10·log10(bit rate)
```

- **EIRP** is what the transmitter puts out in the direction of the receiver: power in dBW (0 dBW = 1 W = 30 dBm) plus antenna gain, minus feed losses.
- **G/T** is the receiver's figure of merit: antenna gain minus 10·log10 of the system noise temperature. The noise temperature includes the sky the antenna sees (cold sky 10 to 50 K at Ku, the warm Earth 290 K seen by a satellite), losses before the first amplifier, and the amplifier's noise figure (T = 290·(10^(NF/10) − 1)).
- **L_other** collects everything else: atmospheric gases, rain, scintillation, polarization mismatch, pointing error, shadowing and body loss.
- **The margin** is what is left over the C/N0 (or Es/N0) that the modulation and coding need (section 8), and must cover what the budget didn't model.

**Antennas.** A dish of diameter *D* at wavelength λ has a gain G = η·(π·D/λ)² with efficiency η of 0.55 to 0.7, and a 3 dB beamwidth of about 70·λ/D degrees. A 1.2 m dish at 12 GHz: 41.7 dBi and a 1.5° beam. A pointing error of θ costs about 12·(θ / beamwidth)² dB: 0.3° on that dish costs 0.5 dB. The narrow beam is also what lets GEO satellites sit 2° apart without the terminal hearing (or jamming) the neighbors; small dishes and flat panels have wider beams and are limited in power to protect adjacent satellites. An L-band patch or helix has 0 to 5 dBi and needs no pointing.

### Three budgets

**A GEO Ku-band VSAT downlink** (rule of thumb):

| Item | Value | Notes |
|---|---|---|
| Satellite EIRP | 52 dBW | Spot beam, depends on the position in the beam |
| Slant range, frequency | 38,000 km, 12 GHz | Mid-latitude site |
| FSPL | 205.6 dB | |
| Gases, clouds (clear sky), pointing | 1.0 dB | |
| Terminal G/T | 20.9 dB/K | 1.2 m dish (41.7 dBi), system noise temperature 120 K |
| **C/N0 (downlink)** | **94.9 dB-Hz** | |
| Es/N0 at 30 Mbaud | 20.1 dB | 10·log10(30×10⁶) = 74.8 |
| With the uplink and interference (C/N up 20 dB, C/I 20 dB) | about 15.3 dB | 1/(C/N)total = 1/(C/N)up + 1/(C/N)down + 1/(C/I), in linear units |

15 dB carries 32APSK 4/5 (about 4 bit/s/Hz, section 8) in clear sky. Rain takes it down a few MODCODs; adaptive coding and modulation (ACM) follows the weather.

**A LEO S-band handheld uplink**, in the style of the calibration cases of 3GPP TR 38.821 (rule of thumb):

| Item | Value | Notes |
|---|---|---|
| UE EIRP | −7 dBW | 23 dBm (power class 3), 0 dBi antenna |
| Slant range, frequency | 1,075 km (600 km orbit, 30° elevation), 2 GHz | |
| FSPL | 159.1 dB | |
| Gases, scintillation, shadowing margin, polarization | 8.3 dB | 0.1 + 2.2 + 3 + 3 |
| Satellite G/T | 1.1 dB/K | A LEO satellite's receive antenna sees the warm Earth |
| **C/N0** | **55.3 dB-Hz** | |
| SNR in 360 kHz (2 resource blocks at 15 kHz) | −0.3 dB | |
| SNR in one 15 kHz subcarrier | 13.5 dB | |

The same power spread over less bandwidth gives more SNR: a handheld or IoT device can only close a satellite uplink at **low bandwidth**, so narrowband allocations, single-tone NB-IoT transmissions and repetitions are the tools (sections 10 and 11).

**A GEO L-band NB-IoT uplink** (rule of thumb):

| Item | Value | Notes |
|---|---|---|
| UE EIRP | −7 dBW | 23 dBm, 0 dBi patch |
| Slant range, frequency | 38,000 km, 1.64 GHz | |
| FSPL | 188.4 dB | 29 dB more than the LEO case |
| Scintillation, polarization, shadowing margin | 4.5 dB | Circularly polarized patch with a clear sky |
| Satellite G/T | +10 dB/K | Large deployable L-band reflector, many narrow beams |
| **C/N0** | **38.7 dB-Hz** | |
| SNR in a 3.75 kHz single tone | 3.0 dB | |
| SNR in a 15 kHz single tone | −3.1 dB | Needs repetitions |

At 38.7 dB-Hz, Shannon and good coding allow a few kb/s at most; with the overhead of NB-IoT and repetitions, expect **hundreds of b/s to about a kb/s** of useful uplink. A GEO IoT service works because the satellite's huge antenna makes up for the device's tiny one.

### Rain, gases and the ionosphere

| Effect | Bands it matters for | Size (rule of thumb) | ITU-R model |
|---|---|---|---|
| Rain attenuation | Ku and above | Ku: 1 to 4 dB, Ka: 3 to 10 dB and more, for 99.5 to 99.9 % availability in Western Europe; much more in the tropics | P.618, P.837 (rain rates) |
| Rain noise | Ku and above, downlinks | A rain fade of A dB also adds Tm·(1 − 10^(−A/10)) kelvin of noise (Tm ≈ 275 K): 3 dB of rain adds about 140 K | P.618 |
| Atmospheric gases | Above 10 GHz, strong near 22 GHz (water vapor) and 60 GHz (oxygen) | 0.1 to 1 dB at Ku/Ka at medium elevation | P.676 |
| Clouds | Ka and above | Up to a few dB | P.840 |
| Tropospheric scintillation | Ku/Ka at low elevation | Fast fluctuations of a dB or more | P.618 |
| Ionospheric scintillation | L and S bands, near the geomagnetic equator after sunset and at high latitudes | Fades of 10 dB or more during strong events, peaks with the solar cycle | P.531 |
| Shadowing and multipath | All, mostly L and S for mobile terminals | Trees 5 to 20 dB, buildings block | P.681 (land mobile satellite channel) |

The noise matters as much as the attenuation on a downlink: with the VSAT above (120 K), 3 dB of rain raises the noise to about 260 K, so the C/N0 drops by about 6.3 dB, not 3.

**Availability** is quoted as the percentage of an average year the link stays above threshold: 99.5 % allows 44 hours of outage a year, 99.9 % allows 8.8 hours, 99.99 % allows 53 minutes. Each extra nine at Ka-band costs many dB.

### Interference and the satellite's amplifier

A bent-pipe transponder amplifies everything in its band, including noise and other carriers. Its amplifier (a traveling-wave tube or solid state) is driven a few dB below saturation (**back-off**) when it carries many carriers, to limit intermodulation. Adjacent satellites, the other polarization and other beams reusing the same frequency add interference, counted as C/I. The overall link is limited by whichever of uplink C/N, downlink C/N and C/I is worst.

---

## 6. Delay, Doppler and visibility

### Geometry

The slant range from a site to a satellite at altitude *h*, seen at elevation *e*:

```
d = √((R + h)² − (R·cos e)²) − R·sin e          R ≈ 6,371 km
```

| Orbit | Overhead (90°) | 30° elevation | 10° elevation |
|---|---|---|---|
| LEO 550 km | 550 km, 1.8 ms | 993 km, 3.3 ms | 1,815 km, 6.1 ms |
| LEO 1,200 km | 1,200 km, 4.0 ms | 1,999 km, 6.7 ms | 3,131 km, 10.4 ms |
| GEO 35,786 km | 35,786 km, 119.4 ms | 38,609 km, 128.8 ms | 40,581 km, 135.4 ms |

### Delay

A message through a **transparent** satellite crosses the service link and the feeder link; through a **regenerative** satellite with the base station on board, only the service link counts for the radio protocol. The maximum round trips of 3GPP TR 38.821 (both links at 10° minimum elevation) set the design limits of NTN:

| Scenario | Max round trip, transparent | Max round trip, regenerative (UE to satellite) |
|---|---|---|
| GEO | 541.46 ms | 270.73 ms |
| LEO 1,200 km | 41.77 ms | 20.89 ms |
| LEO 600 km | 25.77 ms | 12.89 ms |

What an application measures adds scheduling, processing, ground routing to the operator's point of presence and the internet (rule of thumb):

| System | Typical application round trip |
|---|---|
| GEO VSAT, GEO NTN | 550 to 750 ms, seconds when the return link is congested or needs capacity requests |
| MEO (O3b mPOWER) | 130 to 150 ms |
| LEO broadband (Starlink-class) | 25 to 60 ms median, spikes at satellite changes |
| Iridium SBD | 10 to 30 s for a session: the time is the protocol and registration, not the propagation |
| Sparse LEO store and forward | Minutes to hours: the time until a satellite passes over the device, then over a ground station |

**The delay moves.** A LEO satellite's distance changes by up to about 7 km per second, so the one-way delay drifts by up to about 23 µs every second, and jumps when the device or the gateway changes satellite. A cellular uplink must arrive aligned to within a fraction of a symbol (a few µs at 15 kHz subcarrier spacing): NTN devices must recompute their timing advance continuously (section 11).

### Doppler

A carrier at *f* from a source approaching at radial velocity *v_r* is received at *f·(1 + v_r/c)*. For a LEO satellite at 600 km moving at 7.56 km/s, the radial velocity peaks at about ±6.8 km/s near the horizon, about ±23 ppm of the carrier:

| Carrier | Max Doppler, LEO 600 km | Max Doppler rate (overhead pass) |
|---|---|---|
| 1.6 GHz (L) | ±36 kHz | about 0.46 kHz/s |
| 2 GHz (S) | ±45 kHz | about 0.58 kHz/s |
| 12 GHz (Ku) | ±270 kHz | about 3.5 kHz/s |
| 20 GHz (Ka) | ±450 kHz | about 5.8 kHz/s |

Computed from the orbit; the Earth's rotation adds or subtracts a few percent. The rate peaks overhead, when the Doppler crosses zero: the radial acceleration there is v²·R / ((R + h)·h), about 87 m/s² at 600 km.

For comparison, an LTE subcarrier is 15 kHz wide and a terrestrial modem tracks about 1 kHz (a high-speed train). **±45 kHz is three subcarriers**: a LEO NTN device must pre-compensate its uplink frequency from the satellite's ephemeris and its own position, and track the downlink (section 11).

GEO satellites barely move: their Doppler is a few Hz to tens of Hz from station keeping and inclination. The **terminal's** motion dominates: an aircraft at 250 m/s shifts an L-band carrier by about 1.3 kHz, a car at 30 m/s by about 160 Hz.

### Visibility and handovers

```
 Elevation     ▲                     ┌──── overhead pass, LEO 550 km ────┐
      90°      │                    ╱╲
               │                  ╱    ╲
      25°  ────┼────────────────╱────────╲──────── service mask (example)
      10°  ────┼─────────────╱──────────────╲───── horizon mask
               └──────────────┬─────┬─────┬──────────▶ time
 Range           1,800 km    ...  550 km  ...  1,800 km
 Doppler (2 GHz) +45 kHz     ...   0 Hz   ...  −45 kHz
 One-way delay   6.1 ms      ...  1.8 ms  ...  6.1 ms
                  └────── about 8 min above 10° ──────┘
```

- **Masks.** Terrain, buildings and trees raise the practical horizon. A system that needs 25° of elevation in a valley gets much shorter passes than the table of section 3 promises. Measure or model the site's horizon.
- **Dense constellations** keep several satellites in view and hand the terminal from one to the next. Broadband terminals change satellites every few tens of seconds; measurement studies of Starlink report reallocations on a 15 s schedule with short latency spikes and losses at each change (rule of thumb, operator-dependent). Iridium hands a call between the 48 beams of a satellite about every minute and between satellites every several minutes.
- **NTN cells** may be fixed on the ground (the satellite steers its beams to the same area while it passes) or move with the satellite (the device changes cell every few seconds to minutes). Section 12 describes how 3GPP handles both.
- **Sparse constellations** leave gaps of minutes to hours between passes: the device waits, stores and sends at the next pass (section 12).
- **GEO** is always in view if it is in view at all; outages come from rain, obstacles, sun outages and the satellite's own events.

---

## 7. System architecture: payloads, beams, gateways and inter-satellite links

A satellite system has three segments: the **space segment** (satellites, their payloads and buses), the **ground segment** (gateways, the network operations center, satellite control with its telemetry, tracking and command links), and the **user segment** (terminals).

```mermaid
flowchart LR
    ue["Terminal / UE"] -.-|"service link<br/>L/S/Ku"| satA(["Satellite A"])
    satA ===|"inter-satellite link<br/>optical or Ka"| satB(["Satellite B"])
    satA -.-|"feeder link<br/>Ka, Q/V"| gw1["Gateway 1"]
    satB -.-|"feeder link"| gw2["Gateway 2"]
    gw1 --- noc["Network operations,<br/>core network,<br/>points of presence"]
    gw2 --- noc
    noc --- inet["Internet,<br/>your server"]
```

### Payloads: transparent or regenerative

| | Transparent (bent pipe) | Regenerative |
|---|---|---|
| What the satellite does | Filters, shifts the frequency, amplifies | Demodulates and decodes; switches, routes, or runs a base station (gNB) on board |
| Where the protocol ends | At the gateway: the satellite is part of the radio channel | On the satellite |
| Feeder link | Carries the user signals, so the satellite must see a gateway (or relay through ISLs) | Carries packets, can use a different air interface |
| Uplink and downlink noise | Add up (section 5) | Separate: each hop is decoded on its own |
| Flexibility | Any waveform, upgradeable on the ground | Fixed by the on-board processor, or software-defined |
| Examples | Most GEO TV and VSAT satellites, 3GPP Rel-17 NTN | Iridium, Starlink, many new constellations, 3GPP Rel-19 NTN with a gNB on board |

**Store and forward** is a regenerative mode for sparse constellations: the satellite receives messages while it passes over devices, stores them and delivers them when it passes over a ground station (section 12).

### Beams and frequency reuse

A satellite covers its footprint with one wide beam or many **spot beams**. Spot beams have more gain (so smaller terminals) and reuse the same spectrum in non-adjacent beams, usually with a four-color pattern (two frequency halves times two polarizations). **High-throughput satellites** (HTS) use tens to hundreds of Ka-band spot beams and reach hundreds of Gb/s; very high-throughput satellites reach about 1 Tb/s. **Beam hopping** moves capacity between beams in time to follow demand.

Beams can be formed by a reflector with many feeds or by a **phased array** that steers beams electronically. LEO satellites with phased arrays can keep a beam on a fixed area of the ground while they pass (**earth-fixed** beams), or let beams sweep the ground with the satellite (**earth-moving** beams).

### Gateways and inter-satellite links

A transparent LEO satellite must see a gateway and a user at the same time, which needs gateways every 1,000 to 2,000 km over land, and leaves the oceans uncovered. **Inter-satellite links** remove that constraint: Iridium links its satellites with Ka-band crosslinks; Starlink with lasers. Traffic then flies across the constellation to a gateway near its destination. ISLs also allow a system to land traffic in a chosen country, which matters for regulation and lawful interception.

### Terminals

| Terminal antenna | Gain | Pointing | Typical use |
|---|---|---|---|
| Patch, helix, quadrifilar helix | 0 to 5 dBi | None, needs sky view | L/S-band IoT, handhelds, NTN devices |
| Fixed dish (offset parabolic) with an LNB and a BUC | 30 to 45 dBi | Installed once (GEO) | VSAT, TV reception |
| Tracking dish | 30 to 45 dBi | Motorized: ships, inclined-orbit GEO, MEO | Maritime VSAT, MEO |
| Flat phased array | 30 to 35 dBi | Electronic, follows LEO satellites | LEO broadband (Starlink, OneWeb, Amazon Leo), ESIM |

A VSAT outdoor unit has an **LNB** (low-noise block downconverter: the receive amplifier and a downconversion to an intermediate frequency of about 950 to 2,150 MHz on the coax) and a **BUC** (block upconverter: the transmit side). The indoor unit is the modem.

---

## 8. Air interfaces: DVB-S2, DVB-S2X, DVB-RCS2 and proprietary systems

### DVB-S2 and DVB-S2X: the forward link

**DVB-S2** (ETSI EN 302 307-1) is the forward link (gateway to terminals) of almost every TV satellite and most VSAT networks. It sends a continuous carrier of **frames** each protected by LDPC and BCH codes (normal frames of 64,800 bits, short frames of 16,200), with QPSK, 8PSK, 16APSK or 32APSK modulation, roll-off 0.35, 0.25 or 0.20, and optional pilots for phase tracking. Each frame can use its own MODCOD:

- **CCM** (constant coding and modulation): one MODCOD for everyone, as in TV broadcasting.
- **VCM** (variable): a MODCOD per service.
- **ACM** (adaptive): a MODCOD per frame, chosen from the reports of each terminal, so terminals in clear sky get dense MODCODs while those in rain get robust ones.

Ideal thresholds from the standard's performance table (AWGN, normal frames, quasi error-free); real modems need 0.5 to 1 dB more:

| MODCOD | Spectral efficiency (bit/s/Hz) | Es/N0 needed |
|---|---|---|
| QPSK 1/4 | 0.49 | −2.4 dB |
| QPSK 1/2 | 0.99 | 1.0 dB |
| QPSK 3/4 | 1.49 | 4.0 dB |
| 8PSK 2/3 | 1.98 | 6.6 dB |
| 8PSK 3/4 | 2.23 | 7.9 dB |
| 16APSK 3/4 | 2.97 | 10.2 dB |
| 16APSK 5/6 | 3.30 | 11.6 dB |
| 32APSK 4/5 | 3.95 | 13.6 dB |

Throughput = symbol rate × spectral efficiency: 30 Mbaud of 32APSK 4/5 carries about 118 Mb/s.

**DVB-S2X** (EN 302 307-2) extends it: finer MODCOD steps up to 256APSK, roll-offs of 0.15, 0.10 and 0.05, **very low SNR** MODCODs down to about −10 dB Es/N0 for mobile and small terminals, channel bonding and a **superframe** structure that supports beam hopping.

IP over DVB-S2 travels either in MPEG transport streams (MPE or ULE encapsulation, inherited from TV) or, more efficiently, in **GSE** (Generic Stream Encapsulation, ETSI TS 102 606).

### DVB-RCS2: the return link

**DVB-RCS2** (ETSI EN 301 545) is the standard return link (terminals to gateway) of interactive VSAT networks: **MF-TDMA**, a set of carriers divided into time slots. A terminal logs on, is synchronized by the hub, and requests capacity: constant rate assignment (CRA) for steady traffic, rate-based (RBDC) and volume-based (VBDC) dynamic capacity for bursts, plus random access slots for small packets. Each request and grant costs a round trip, so the first packet of a burst on a GEO return link can wait a second or more: a reason for PEPs and for keeping a little CRA.

Many VSAT vendors use proprietary return links (and sometimes forward links) instead; the system works the same way.

### Proprietary systems

Most mobile, IoT and LEO broadband systems use their own air interfaces, documented only to partners:

| System | Air interface (public outline) |
|---|---|
| Iridium | L-band, TDMA/FDMA with time-division duplex in 1,616 to 1,626.5 MHz, 48 beams per satellite, Ka-band crosslinks. SBD for messages, Certus for IP up to about 700 kb/s |
| Inmarsat/Viasat L-band | GEO, BGAN shared-channel IP up to about 500 kb/s, IoT message services |
| Globalstar | CDMA, bent-pipe LEO; simplex devices only transmit (STX3-type modules) |
| Starlink | Ku-band OFDM user links with phased arrays, Ka gateways, laser ISLs; details unpublished |
| Argos/Kinéis | 401 MHz uplinks, simple low-power messages received by LEO satellites |

From a device's point of view these are black boxes behind a modem or a terminal; what matters is the service they expose (section 14).

### Receiving DVB-S2 on Linux

Linux has a DVB subsystem (`/dev/dvb/adapterN/{frontend0,demux0,dvr0,net0}`) driving PCIe and USB satellite tuners. It is used for TV, for receiving IP data broadcast over satellite, and for lab work. With a **universal LNB** (local oscillators at 9.75 and 10.6 GHz), the receiver selects the polarization by the LNB supply voltage (13 V vertical, 18 V horizontal) and the band with a 22 kHz tone, and switches between dishes or LNBs with DiSEqC commands on the coax (**Illustrative**, v4l-utils tools):

```
# dvb-fe-tool -a 0                                # frontend capabilities: delivery systems, symbol rates
# dvbv5-scan -l UNIVERSAL -o channels.conf initial-transponders.conf
# dvbv5-zap -l UNIVERSAL -c channels.conf -m "SOME CHANNEL"   # tune, show lock, signal and C/N
```

For IP data, `dvbnet` creates a `dvbN_0` network interface fed by MPE or ULE on a given PID. GSE needs user-space tools. Satellite TV reception isn't otherwise the subject of this note.

---

## 9. IP over satellite: TCP, PEPs, QUIC and addressing

### Delay and TCP

A sender can only have one window of unacknowledged data in flight per round trip, so a single TCP flow needs a window of at least the **bandwidth-delay product**:

| Link | Rate | Round trip | BDP |
|---|---|---|---|
| GEO VSAT | 50 Mb/s | 600 ms | 3.75 MB |
| GEO HTS | 200 Mb/s | 650 ms | 16 MB |
| LEO broadband | 200 Mb/s | 40 ms | 1 MB |
| NB-IoT NTN, GEO | 1 kb/s | 1 to 3 s | A few hundred bytes |

- **Windows.** Linux autotunes receive and send buffers up to `tcp_rmem` and `tcp_wmem` maximums (6 MB and 4 MB by default): enough for a LEO link, short of a fast GEO link (section 19).
- **Slow start** doubles the window every round trip from 10 segments. Reaching 3.75 MB takes about 8 round trips: 5 seconds on GEO. Short transfers never leave slow start.
- **Handshakes cost round trips:** TCP (1), TLS 1.3 (1 more), an HTTP request (1 more). Fetching one small resource over a fresh connection takes about 3 round trips, close to 2 seconds on GEO. TLS 1.2 adds another; DNS adds one per lookup.
- **Loss** is read as congestion by loss-based congestion control (CUBIC, the Linux default), which halves its window. LEO links lose packets in bursts at satellite changes; measurement studies find **BBR** keeps more throughput there (rule of thumb).

### Performance-enhancing proxies

GEO VSAT systems hide the delay with **PEPs** (RFC 3135): the terminal and the gateway terminate TCP locally, acknowledge immediately, and carry the data between them with a protocol tuned for the satellite. Web acceleration adds prefetching. PEPs only work on TCP they can see:

- **Encrypted tunnels** (IPsec, WireGuard, OpenVPN) hide TCP from the PEP: a site VPN over GEO runs at raw TCP speed unless the PEP runs inside the tunnel, or the VPN carries little traffic.
- **QUIC** (RFC 9000) is encrypted, so PEPs can't split it. QUIC saves the handshake round trips itself (one round trip, zero with resumption) but its congestion control still faces the BDP. Some VSAT networks rate-limit or block QUIC to push browsers back to TCP.

LEO broadband needs no PEP: the delay is terrestrial.

### MTU, NAT and addresses

- **MTU.** Some satellite terminals and tunnels have an MTU below 1500; path MTU discovery fails when ICMP is filtered (connections hang after the handshake). Clamp TCP MSS on the router and enable `tcp_mtu_probing` (section 19).
- **CGNAT.** Consumer satellite broadband usually gives a private IPv4 address behind carrier-grade NAT (Starlink residential: an address in `100.64.0.0/10`), so nothing can connect in over IPv4. Either use IPv6 (Starlink delegates a `/56` with DHCPv6 prefix delegation, at the time of writing), a static-IP business plan, or an outbound tunnel to a server you control (section 19).
- **NAT timeouts.** UDP mappings in CGNAT expire after tens of seconds to minutes; MQTT, WireGuard and CoAP observers need keepalives shorter than the timeout.
- **DNS.** Each lookup costs a round trip: run a caching resolver on the site router.
- **IoT over NTN** carries small IP packets (UDP, CoAP) or non-IP data; the IP and transport headers alone (28 bytes for IPv4 and UDP) can be larger than the payload (section 21).

---

## 10. NTN in 3GPP: releases, NR-NTN and IoT-NTN, bands

### From studies to features

3GPP studied satellites for several releases before specifying them:

| Release | Document or feature | Content |
|---|---|---|
| Rel-15 | TR 38.811 | Study: NTN scenarios, orbits, channel models (delay, Doppler, path loss, shadowing) |
| Rel-16 | TR 38.821 | Study: solutions for NR over NTN (timing advance, Doppler, HARQ, mobility) and the calibration cases used in section 5 |
| Rel-17 | TR 23.737, TR 36.763 | Studies: core network aspects of satellite access; NB-IoT and LTE-M over NTN |
| **Rel-17** (2022) | **NR-NTN** and **IoT-NTN** | First normative features: transparent payloads, GEO and LEO (MEO implicitly), FDD in the L and S bands, UEs with GNSS, earth-fixed tracking areas |
| Rel-18 (2024) | NR-NTN and IoT-NTN enhancements | NR: Ka-band bands for VSAT-like and moving terminals, coverage enhancements, network-verified UE location, NTN-terrestrial mobility, RACH-less handover and satellite switch with resynchronization. IoT: HARQ feedback disabling, improved GNSS operation during long connections, mobility enhancements, discontinuous coverage |
| Rel-19 (2025) | NTN evolution | Regenerative payloads with a gNB on board, RedCap devices over NTN, downlink coverage and uplink capacity enhancements, store and forward for IoT-NTN |
| Rel-20 | 5G-Advanced and the 6G study | NTN is part of the 6G design from the start |

**Two flavors.** **NR-NTN** adapts NR for smartphones, vehicles and VSAT-like terminals. **IoT-NTN** adapts NB-IoT and LTE-M (eMTC), connected to the EPC (and 5GC through the usual CIoT options): the first commercial NTN services, mostly over GEO L-band satellites, are IoT-NTN. Both keep the protocol stack of the [cellular note](../cellular/cellular_v1_2026-11-02.md#4-architecture-and-protocol-stacks-eps-5gs-nsa-and-sa); what changes is timing, frequency, timers, mobility, and how the network knows where the device is.

### Architecture

In Rel-17, the satellite is **transparent**: the gNB (or eNB) is on the ground behind a gateway, and the satellite with its gateway is a radio repeater called the **NTN payload**; the gateway, the feeder link, the satellite and the service link together form the **satellite access node** in RF specifications. The base station sees UEs at hundreds of milliseconds and serves cells that are satellite beams.

```
 UE ── service link ── satellite (transparent) ── feeder link ── NTN gateway ── gNB/eNB ── 5GC/EPC
       Doppler and delay                          Doppler and delay
       compensated by the UE                      compensated by the network
```

From Rel-19, the gNB can be on the satellite (**regenerative**): the radio protocol ends in space and the feeder link carries the N2/N3 or Xn interfaces.

### UE types

| UE type | Antenna and power | Bands | Notes |
|---|---|---|---|
| Handheld, IoT | 0 dBi omnidirectional, 23 dBm (power class 3) | L, S (FR1) | Smartphones, trackers, sensors. Closes the link only at low bandwidth (section 5) |
| VSAT, ESIM | Directional, pointed or phased array | Ka (Rel-18 FR2-NTN) | Fixed and moving platforms: buildings, vehicles, ships, aircraft |

### Bands

NTN bands are numbered from 256 downwards for FR1 (LTE band numbers for IoT-NTN mirror NR's) and from 510 upwards for Ka-band:

| Band | Uplink | Downlink | Release | Notes |
|---|---|---|---|---|
| n255 / B255 | 1,626.5 to 1,660.5 MHz | 1,525 to 1,559 MHz | Rel-17 | L-band MSS (Inmarsat/Viasat, Ligado) |
| n256 / B256 | 1,980 to 2,010 MHz | 2,170 to 2,200 MHz | Rel-17 | S-band 2 GHz MSS |
| n254 | 1,610 to 1,626.5 MHz | 2,483.5 to 2,500 MHz | Rel-18 | Big LEO L/S-band (Globalstar's allocation) |
| n510 to n512 | Around 27.5 to 30 GHz | Around 17.3 to 20.2 GHz | Rel-18 | Ka-band for VSAT and ESIM UEs, split by region (FR2-NTN, TS 38.101-5) |

All Rel-17 NTN bands are **FDD**. Terrestrial bands used from space by direct-to-device services are not NTN bands: they are terrestrial bands with the satellite pretending to be a tower (section 13).

### Where it is specified

| Topic | NR-NTN | IoT-NTN |
|---|---|---|
| Overall description | TS 38.300 (NTN clause) | TS 36.300 (NTN clause) |
| UE radio requirements | TS 38.101-5 | TS 36.102 |
| Satellite access node radio requirements | TS 38.108 | TS 36.108 |
| Physical layer timing and procedures | TS 38.211, 38.213, 38.214 | TS 36.211, 36.213 |
| MAC, RLC, PDCP | TS 38.321, 38.322, 38.323 | TS 36.321, 36.322, 36.323 |
| RRC, system information | TS 38.331 (SIB19) | TS 36.331 (SIB31, SIB32) |
| Idle mode | TS 38.304 | TS 36.304 |
| Architecture, NAS | TS 23.501, TS 24.501 | TS 23.401, TS 24.301 |
| Service requirements | TS 22.261 | TS 22.261, TS 22.368 |

---

## 11. Radio adaptations: timing advance, Doppler, scheduling offsets and HARQ

A cellular uplink is scheduled to the slot and must arrive aligned at the base station to within a fraction of the cyclic prefix. On a terrestrial cell the round trip is under a millisecond and the base station measures each UE's timing advance during random access. Through a satellite, the round trip is up to 541 ms and drifts by tens of µs per second: the UE must **know** most of its delay and Doppler before it transmits anything. NTN does it with **GNSS + ephemeris**.

### What the UE computes

```
                         ephemeris (SIB19 / SIB31) + epoch time
                                        │
 GNSS: UE position, time ──▶ satellite position and velocity at time t
                                        │
              ┌─────────────────────────┼─────────────────────────┐
              ▼                                                   ▼
 service link delay ──▶ UE-specific TA               radial velocity ──▶ service-link Doppler
              +                                                   │
 common TA (ta-Common, drift, drift variation)                    ▼
 broadcast by the network: the feeder link part      pre-compensate the uplink carrier,
              │                                      track the downlink
              ▼
 total timing advance applied to every uplink, updated continuously
```

**Timing advance.** In NR-NTN the UE applies (TS 38.211, TS 38.213):

```
T_TA = (N_TA + N_TA,offset + N_TA,adj^common + N_TA,adj^UE) × Tc
```

- `N_TA,adj^UE`: the **UE-specific** part, the round trip of the service link, computed from the UE's GNSS position and the satellite's position from the ephemeris.
- `N_TA,adj^common`: the **common** part, broadcast by the network as `ta-Common` with its first and second derivatives (`ta-CommonDrift`, `ta-CommonDriftVariation`). It covers the delay between the satellite and the **reference point** where the network aligns uplink timing (often the gNB, so the feeder link).
- `N_TA`: the usual closed-loop part, corrected by timing advance commands from the network.
- The UE updates the open-loop parts continuously as the satellite moves, without waiting for commands.

**Frequency.** The UE pre-compensates the **service-link** Doppler on its uplink and tracks the downlink; the network handles the feeder link. After pre-compensation the residual offset at the base station is within what a terrestrial receiver handles.

**Validity.** The broadcast ephemeris and common TA are valid for `ntn-UlSyncValidityDuration` (seconds to minutes) after their epoch. When the validity expires, the UE must reread the system information before transmitting again; in connected mode it considers uplink synchronization lost. IoT devices also hold a **GNSS position validity**: a device that has moved or whose fix is too old must take a new fix (section 12).

### Scheduling offsets: K_offset and K_mac

Terrestrial timing relations ("the PUSCH scheduled by a DCI in slot n is sent in slot n + k2", "HARQ feedback for a PDSCH in slot n is sent in slot n + k1") assume a short round trip. NTN adds a **cell-specific offset `K_offset`** (`cellSpecificKoffset`, up to over a thousand slots) to these relations, so that the UE's uplink, sent early by its large timing advance, still lands in the slot the base station expects. A UE-specific value can refine it in connected mode. **`K_mac`** delays when MAC CE commands take effect where the uplink and downlink frame timings aren't aligned at the base station.

### HARQ, random access and timers

| Mechanism | Terrestrial | NTN |
|---|---|---|
| HARQ processes | NR: up to 16 | NR-NTN: up to 32, to keep the pipe full over a long round trip |
| HARQ feedback | Always on | Can be **disabled** per HARQ process (NR-NTN Rel-17, IoT-NTN Rel-18): the base station retransmits blindly or relies on RLC ARQ, since waiting a GEO round trip per transport block wastes the channel |
| HARQ RTT timers (DRX) | A few ms | Extended by the UE-to-base-station round trip |
| Random access response window | Starts right after the preamble | Starts after the UE-to-base-station round trip |
| Contention resolution timer, SR prohibit | Short | Started later or extended by the round trip |
| RLC t-Reassembly, PDCP t-Reordering and discard timers | Tens of ms | Longer values allowed |
| Measurement timing (SMTC) | One per frequency | Several, since neighbor satellites are at different delays |

**Random access** keeps the terrestrial preamble formats: the UE pre-compensates timing and frequency, so the residual error fits the terrestrial preamble design.

**IoT-NTN specifics.** NB-IoT and LTE-M keep their small HARQ process counts (NB-IoT has one or two) and their repetitions, which can last seconds. A long repeated uplink is split into **segments** at whose boundaries the UE updates its timing and frequency pre-compensation, because the satellite has moved meanwhile. Low-cost IoT modems often can't run GNSS and the cellular radio at the same time: they take a fix, then connect, and Rel-18 lets the network give the UE a gap to refresh GNSS during a long connection.

---

## 12. Getting and keeping service: system information, access, mobility and discontinuous coverage

### System information

An NTN cell broadcasts what the UE needs to compute its delay and Doppler, in **SIB19** (NR, TS 38.331) or **SIB31** (IoT-NTN, TS 36.331):

| Field (NR names) | Content |
|---|---|
| `epochTime` | The time the ephemeris and common TA refer to |
| `ephemerisInfo` | The serving satellite's orbit: a position and velocity state vector, or orbital elements (semi-major axis, eccentricity, periapsis, longitude of the ascending node, inclination, mean anomaly) |
| `ta-Info` | Common TA and its drift and drift variation (section 11) |
| `cellSpecificKoffset`, `kmac` | Scheduling offsets (section 11) |
| `ntn-UlSyncValidityDuration` | How long the above may be used after the epoch |
| `t-Service` | When the cell stops serving the current area (quasi-earth-fixed cells) |
| `referenceLocation`, `distanceThresh` | The cell's reference point on the ground and a distance beyond which the UE should measure neighbors |
| `ntn-NeighCellConfigList` | Ephemeris and parameters of neighbor cells on other satellites |

IoT-NTN adds **SIB32** with the ephemeris and coverage information of **other satellites**, so a device can predict when the next one will serve it (discontinuous coverage below).

### Getting on a cell

```mermaid
sequenceDiagram
    participant G as GNSS
    participant U as UE (modem)
    participant N as NTN cell (via satellite)
    U->>G: get a fix (cold start: tens of seconds)
    G-->>U: position, time
    N-->>U: MIB, SIB1 (NTN band, PLMN, cell barred for non-NTN UEs)
    N-->>U: SIB19 / SIB31: ephemeris, common TA, K_offset, validity
    Note over U: compute TA and Doppler,<br/>pre-compensate
    U->>N: PRACH preamble (pre-compensated)
    N-->>U: random access response (window offset by the round trip)
    U->>N: RRC setup request ... registration / attach (as in the cellular note)
```

A terrestrial-only UE ignores NTN cells: they are in NTN bands, and the cell indicates that it is an NTN cell so that UEs without NTN support treat it as barred. After that, registration, attach, security, PDU sessions and PDN connections are the procedures of the [cellular note](../cellular/cellular_v1_2026-11-02.md#11-getting-service-network-selection-rrc-connection-attach-and-registration), with longer timers.

### Cells that move

| Cell type | What happens on the ground | Consequence for the UE |
|---|---|---|
| Earth-fixed | The satellite (or the constellation) steers beams to keep the same cell over the same area | Like a terrestrial cell, with a change of satellite behind it from time to time |
| Quasi-earth-fixed | A beam covers an area for a while, then switches to the next satellite | The UE knows from `t-Service` when its cell will stop and reselects or is handed over before that |
| Earth-moving | Beams sweep the ground with the satellite | Cell changes every few seconds to minutes; tracking areas need special handling (section 13) |

GEO cells are earth-fixed by nature. In a LEO cell the radio quality varies little between the center and the edge of a beam (all the ground is about the same distance from the satellite), so the terrestrial "measure and hand over when the neighbor is stronger" logic doesn't work well. Rel-17 adds **time** and **location** to mobility:

- **Idle mode:** time-based reselection (start measuring before `t-Service`) and location-based reselection (start measuring when the UE is farther than `distanceThresh` from the cell's reference location).
- **Connected mode:** conditional handover with conditions on **time** (event T1: within a time window) and **distance** (event D1: farther than a threshold from the serving cell's reference location and closer than another to the candidate's), plus a distance-based measurement report event.
- **Rel-18:** RACH-less handover (the UE computes its timing to the target satellite instead of doing a random access), satellite switch with resynchronization (same cell and PCI served by the next satellite, the UE only resynchronizes), and mobility between NTN and terrestrial networks.

### Discontinuous coverage and power saving

A device under a sparse LEO constellation sees a satellite for a few minutes, then nothing for an hour. Rel-17 and Rel-18 make that a normal state instead of an endless failure loop:

- The UE learns from **SIB32** (IoT-NTN) when satellites will cover it next and can switch off its radio until then, instead of scanning.
- The core network can be told the **coverage availability** pattern at the device's location and set **periodic registration**, **mobile reachable** and **PSM/eDRX** timers to match (TS 23.401 and TS 23.501, Rel-18), so that the device isn't detached as unreachable between passes.
- A UE can report an **unavailability period** before it goes out of coverage (Rel-18), and the network holds downlink data and doesn't page it meanwhile.
- **Store and forward** (Rel-19, IoT-NTN) lets a regenerative satellite accept data from devices while no ground station is in view and deliver it later.

On GEO the coverage is continuous and the IoT power saving tools are the terrestrial ones: **PSM** and **eDRX** ([cellular note](../cellular/cellular_v1_2026-11-02.md#15-power-saving-drx-edrx-and-psm)). What changes is the energy: a GNSS fix after each long sleep, a longer and more repeated transmission, and a radio that stays on through the long round trips of the procedures.

---

## 13. The core network, UE location and regulation in NTN

### Satellite RAT types

The core network distinguishes satellite access from terrestrial access with separate **RAT types**: NR(LEO), NR(MEO), NR(GEO) and NR(OTHERSAT) in the 5GC, and the equivalent satellite types for WB-E-UTRAN (LTE-M) and NB-IoT (TS 23.501, TS 23.401). The AMF or MME uses them to stretch **NAS timers** (a registration over GEO takes several round trips of over half a second), to set QoS and charging, and to allow or bar satellite access per subscription. The USIM's PLMN and access technology lists have entries for satellite access, so an operator can steer devices to terrestrial access first and satellite second.

Satellite also appears in the 5GC as **backhaul**: a terrestrial gNB connected to the core over a satellite link. The device sees a terrestrial cell; the core knows the backhaul is a satellite and adapts QoS and timers.

### Tracking areas

Tracking areas stay **fixed on the ground** even when cells move. An earth-moving cell broadcasts the tracking area code(s) of the area it currently covers and changes them as it moves; the network maps the UE's registration to the tracking areas under its position. Paging is sent to the cells currently covering the UE's tracking areas.

### Where is the UE?

One beam can cover several countries. Regulation follows the **user's** country, not the satellite's: which PLMN may serve the user, emergency call routing, lawful interception, data retention, charging. So the network must know which country the UE is in:

- The UE may report its location (from GNSS) to the network, which uses it to select the serving PLMN and to route emergency calls.
- Rel-18 adds **network-verified UE location** for NR-NTN: the network checks the reported position with its own measurements, because a reported position can be spoofed.
- A PLMN that may not serve the UE where it is rejects its registration with **cause #78, "PLMN not allowed to operate at the present UE location"** (5GMM and EMM, Rel-17). The UE stores the PLMN as not allowed **at that location** and tries again elsewhere or later.

### Direct to device with unmodified phones

Direct-to-device (D2D, direct to cell) services serve **ordinary** LTE phones in the partner operator's terrestrial spectrum. The satellite (regenerative, with a large phased array) does what an NTN UE would do: it shapes beams small enough to look like cells and compensates delay and Doppler per beam, so that the phone sees an LTE cell at a strange distance. The phone needs no NTN support; the satellite cell appears as a roaming or partner network.

| | 3GPP NTN | Direct to device in terrestrial bands |
|---|---|---|
| Phone or device | Must support NTN bands and features (Rel-17 or later) | Any recent LTE phone |
| Spectrum | MSS bands (n255, n256...) | The partner mobile operator's bands |
| Who compensates delay and Doppler | The UE | The satellite |
| Typical satellite | GEO or LEO, transparent or regenerative | LEO, regenerative, very large antenna |
| Services (2026) | IoT messaging, emergency and text messaging on phones, low-rate data | Texts first, then low-rate data and voice in some markets |

Proprietary emergency messaging on phones (Apple's with Globalstar since 2022) is a third model, using the satellite operator's own band and protocol with phone hardware built for it.

---

## 14. The landscape: satellite IoT, NTN operators, direct to device and broadband

Names and status as of November 2026. Operators merge, rename and close services; check current coverage maps, module lists and terms before choosing.

### Satellite IoT with proprietary systems

| Service | Orbit | Band | What a device gets | Notes |
|---|---|---|---|---|
| Iridium SBD | LEO, 66 satellites, polar, ISLs | L | Uplinks up to 340 bytes, downlinks up to 270 bytes (9603-class modules), session in tens of seconds, global including poles | The reference for global messaging; Iridium Messaging Transport (IMT) carries larger messages on newer modules (section 17) |
| Iridium Certus | Same | L | IP, about 22 kb/s (Certus 100) to about 700 kb/s | Small terminals and modules |
| Viasat (former Inmarsat) IoT and BGAN | GEO | L | Messages; IP up to about 500 kb/s on BGAN | No coverage near the poles |
| Globalstar | LEO, bent pipe | L/S | Simplex: uplink-only short messages from low-cost transmitters; duplex services | Coverage limited to areas near its gateways |
| ORBCOMM | LEO and GEO partner services | VHF, L | Short messages | |
| Argos / Kinéis | LEO | UHF 401 MHz | Very low power messages, positioning by Doppler | Wildlife, buoys, science |
| Myriota, Astrocast and other nanosatellite operators | LEO, sparse | VHF, L | Small uplinks with store and forward, latency of minutes to hours | Low power, low cost per message |

### 3GPP NTN operators

IoT-NTN services launched first, mostly on GEO L-band and S-band capacity, with roaming agreements to terrestrial mobile operators so that a SIM uses terrestrial NB-IoT or LTE-M when available and NTN elsewhere. Examples: **Skylo** (on partners' GEO L-band and S-band satellites, also behind emergency satellite messaging on some Android phones), **Sateliot** and **OQ Technology** (LEO NB-IoT constellations), and Iridium's announced **NTN Direct** NB-IoT service on its LEO constellation. Modules with NB-IoT NTN support come from the usual cellular module makers (Quectel, u-blox, Nordic Semiconductor, Sequans, Murata with Sony Altair, Telit Cinterion and others), often as variants of terrestrial modules: check the exact part number, firmware version and the operator's certification list.

### Direct to device

**Starlink Direct to Cell** with partner operators (T-Mobile's T-Satellite in the US, and others), **AST SpaceMobile** with AT&T, Verizon, Vodafone and others, **Lynk**, and the NTN smartphone messaging of the phone makers. For devices, D2D promises IoT on unmodified terrestrial modules wherever the partner operator has rights; check whether a given service accepts IoT traffic and modules.

### Broadband

| System | Orbit | User band | Terminal |
|---|---|---|---|
| Starlink | LEO, about 340 to 570 km, laser ISLs | Ku (Ka for gateways) | Phased array, tens of watts |
| Eutelsat OneWeb | LEO, 1,200 km | Ku | Phased array or tracking dishes, through service partners |
| Amazon Leo (Project Kuiper until 2025) | LEO, about 590 to 630 km | Ka | Phased array, service starting |
| SES O3b mPOWER | MEO, 8,062 km | Ka | Tracking dishes, enterprise and maritime |
| GEO HTS (Viasat, Hughes, Eutelsat, SES and others) | GEO | Ka, Ku | Fixed dish, PEPs |
| Iridium Certus, Viasat BGAN | LEO, GEO | L | Small terminals, hundreds of kb/s |

Planned systems include the EU's **IRIS²** and Chinese constellations (Guowang, Qianfan). For an embedded product, a broadband terminal is a box with Ethernet and a power supply: what matters is the IP service behind it (sections 9 and 19), the terminal's power and the plan's terms.

---

## 15. Satellite and Linux: four roles

Linux has no satellite subsystem. A satellite link reaches a Linux system in one of four ways, and each uses ordinary kernel interfaces:

| Role | What Linux sees | Kernel interfaces | Sections |
|---|---|---|---|
| **A satellite IoT modem** (Iridium SBD, other message modems) | A UART speaking AT commands; messages, not IP | `serial`/`tty`, GPIOs for power and status | 17 |
| **An NTN cellular module** | A cellular modem: AT ports, maybe a network interface for IP | USB serial (`option`, `cdc_acm`), `cdc_ether`, `qmi_wwan`, `cdc_mbim`, or a UART; ModemManager | 18 |
| **A broadband terminal** | An Ethernet link with an IP service behind it | Ethernet, routing, firewall, traffic control | 19 |
| **A receiver or ground station** | IQ samples or demodulated data from an SDR or a DVB tuner | USB, DVB subsystem, user-space tools | 8, 20 and the [SDR note](../../hardware/sdr/sdr_v1.1_2026-12-08.md) |

All four need **GNSS** for position and time: NTN modules for timing advance, applications for timestamps and pass predictions, terminals for pointing and regulation (section 16).

**Several bearers on one board.** The example board has Wi-Fi, an NTN module and an Iridium modem, and the site has a broadband terminal. The application decides which bearer carries what, from the cheapest available to the most expensive, and keeps a queue for what can't be sent yet (section 21). IP routing (route metrics, policy routing) handles the IP bearers; message modems are driven by the application itself.

---

## 16. GNSS and time on Linux: gpsd, PPS and chrony

### Hardware and device tree

A GNSS receiver module talks NMEA (and often a binary protocol) on a UART and outputs a **PPS** (pulse per second) whose rising edge marks the start of each UTC second to within tens of nanoseconds. Wire the PPS to a GPIO and describe it in the device tree (**Illustrative**, pins depend on the board):

```dts
/ {
    pps {
        compatible = "pps-gpio";
        pinctrl-names = "default";
        pinctrl-0 = <&pinctrl_gnss_pps>;
        gpios = <&gpio1 18 GPIO_ACTIVE_HIGH>;
    };
};

&uart2 {                       /* /dev/ttymxc1 */
    pinctrl-names = "default";
    pinctrl-0 = <&pinctrl_uart2>;
    status = "okay";
};
```

Kernel options: `CONFIG_PPS`, `CONFIG_PPS_CLIENT_GPIO`. Check the pulses (from `pps-tools`):

```
# ppstest /dev/pps0
source 0 - assert 1795948800.000000312, sequence: 2041 - clear 0.000000000, sequence: 0
```

Keep the receiver's **backup supply** (`V_BCKP` on many modules) powered from a small battery or supercapacitor: with the almanac, ephemeris, last position and time kept, the next start is a hot start.

### gpsd

`gpsd` reads the receiver and serves the fixes to clients over a socket (and to chrony through shared memory):

```
# /etc/default/gpsd   (Debian; other distributions use a systemd drop-in)
DEVICES="/dev/ttymxc1 /dev/pps0"
GPSD_OPTIONS="-n"          # poll the receiver even without clients, so time stays fresh
USBAUTO="false"
```

```
# systemctl enable --now gpsd
# cgps -s                                       # interactive view: fix, satellites, DOP
# gpspipe -w -n 10 | grep TPV                   # JSON position-time-velocity reports
{"class":"TPV","device":"/dev/ttymxc1","mode":3,"time":"2026-11-24T10:15:00.000Z","lat":45.000012,"lon":6.000034,"altHAE":1512.3,"eph":4.1,...}
```

`mode` 3 is a 3D fix, 2 a 2D fix, 1 no fix. `eph` is the estimated horizontal error in meters.

### chrony

With gpsd feeding NMEA time into shared memory segment 0, chrony uses it only to number the seconds and takes the precise edge from the PPS:

```
# /etc/chrony/conf.d/gnss.conf
refclock SHM 0 refid NMEA offset 0.2 delay 0.2 noselect
refclock PPS /dev/pps0 lock NMEA refid PPS prefer
```

```
# chronyc sources -v
MS Name/IP address         Stratum Poll Reach LastRx Last sample
===============================================================================
#? NMEA                          0   4   377    12   +151ms[ +151ms] +/-  100ms
#* PPS                           0   4   377    13   -210ns[ -340ns] +/-  150ns
```

The NMEA `offset` compensates the delay of the sentences after the second starts (tens to hundreds of ms, receiver-dependent); measure it against PPS and adjust. A board without network time at a remote site gets its time from GNSS this way: TLS certificates, logs and pass predictions all depend on it.

### Time to first fix and energy

| Start | Receiver knows | Time to first fix (open sky, rule of thumb) |
|---|---|---|
| Cold | Nothing | 25 to 40 s; minutes with weak signals |
| Warm | Almanac, approximate time and position | 25 to 35 s (must still download ephemeris) |
| Hot | Valid ephemeris (broadcast ephemeris is valid for about 2 to 4 hours) | 1 to 5 s |
| Assisted | Ephemeris from the network (A-GNSS) or predicted ephemeris | A few seconds |

An NTN IoT device that sleeps for hours wakes up with stale ephemeris and no network to assist it: each report costs a warm-start fix of tens of seconds of receiver current, often more energy than the transmission. Use predicted-ephemeris features of the receiver where available, skip the fix when the device is known not to have moved (an accelerometer helps), and budget it (section 22).

**Jamming and spoofing.** GNSS interference is common near conflict zones and some borders, and cheap jammers exist. A spoofed position gives an NTN modem a wrong timing advance and Doppler (no access) and the network a wrong country (section 13). Log the fix quality, compare with the last known position, and alarm on jumps.

---

## 17. An Iridium SBD modem on a UART

### Short Burst Data

**SBD** sends a message from the modem's mobile-originated (MO) buffer to the Iridium gateway and, in the same session, picks up a queued mobile-terminated (MT) message. With a 9603-class transceiver: MO up to **340 bytes**, MT up to **270 bytes**, a session of typically 10 to 30 seconds with sky view. The gateway delivers MO messages to your server by e-mail or by **DirectIP** (a TCP connection to your server), and accepts MT messages the same ways. Resellers often add their own web APIs and webhooks. Billing is per message or per block of bytes (often 50-byte units), operator- and plan-dependent.

**Iridium Messaging Transport** (IMT) on newer modules and Certus carries larger messages (up to tens of kB) with a topic-based API; the principles below still apply.

### Wiring

TX, RX, and preferably RTS/CTS, at 3.3 V logic; an **on/off** (enable) pin on a GPIO; the **network available** output to a GPIO (high when a satellite is visible); optionally **ring indicator** for MT alerts. The supply must deliver short transmit bursts of the order of an ampere: many designs use a supercapacitor charged at a limited current. Read the module's developer guide for levels and timing. No kernel driver is needed beyond the UART (`/dev/ttymxc2`).

### A session by hand

Default 19200 baud, commands end in CR (**Illustrative**, from the ISU AT command reference):

```
# picocom -b 19200 --omap crlf --echo /dev/ttymxc2
AT
OK
ATE0                         echo off (scripts)
AT&K0                        no RTS/CTS flow control (three-wire UART only; AT&K3 with RTS/CTS)
AT+CGSN                      IMEI
<IMEI>
AT+CSQ                       signal quality 0 to 5 (takes seconds; AT+CSQF returns the last value)
+CSQ:4
AT+SBDWT=pump ok lvl 73      write a text message to the MO buffer
OK
AT+SBDIX                     start a session: send MO, check for MT
+SBDIX: 0, 17, 0, 0, 0, 0
AT+SBDD0                     clear the MO buffer
0
```

`+SBDIX: <MO status>, <MOMSN>, <MT status>, <MTMSN>, <MT length>, <MT queued>`:

| Field | Meaning |
|---|---|
| MO status | 0 to 4: success (1: an MT message was too big to deliver, 2: location update rejected). 5 and above: failure (table in section 24) |
| MOMSN | MO message sequence number, incremented by every session that sends: use it to deduplicate on the server |
| MT status | 0: no MT message, 1: an MT message was received (read it with `AT+SBDRB`), 2: error checking the mailbox |
| MTMSN, MT length | Sequence number and length of the received MT message |
| MT queued | How many more MT messages wait at the gateway: start another session to get them |

Binary messages use `AT+SBDWB=<length>`: the modem answers `READY`, then expects the bytes followed by a **2-byte checksum** (the least significant 16 bits of the sum of the bytes, most significant byte first), and answers `0` (ok), `1` (timeout), `2` (wrong checksum) or `3` (wrong size). `AT+SBDRB` returns a 2-byte length, the MT message and its checksum.

### From a program

A sender that writes one binary message, runs a session and retries with backoff (**Illustrative**):

```python
#!/usr/bin/env python3
"""Send one binary message through an Iridium 9603-class SBD modem (illustrative)."""
import re
import sys
import time

import serial

PORT = "/dev/ttymxc2"
SBDIX = re.compile(rb"\+SBDIX:\s*(\d+),\s*(\d+),\s*(\d+),\s*(\d+),\s*(\d+),\s*(\d+)")


def read_until(ser, tokens, timeout):
    buf, end = b"", time.monotonic() + timeout
    while time.monotonic() < end:
        buf += ser.read(ser.in_waiting or 1)
        if any(t in buf for t in tokens):
            return buf
    raise TimeoutError(buf)


def at(ser, cmd, tokens=(b"OK\r\n", b"ERROR"), timeout=5):
    ser.reset_input_buffer()
    ser.write(cmd.encode() + b"\r")
    return read_until(ser, tokens, timeout)


def write_mo(ser, data):
    if len(data) > 340:
        raise ValueError("SBD MO messages are limited to 340 bytes")
    if b"READY" not in at(ser, f"AT+SBDWB={len(data)}", (b"READY", b"ERROR")):
        raise RuntimeError("modem not ready for binary data")
    checksum = (sum(data) & 0xFFFF).to_bytes(2, "big")
    ser.write(data + checksum)
    reply = read_until(ser, (b"OK\r\n", b"ERROR"), 5)
    if not reply.strip().startswith(b"0"):
        raise RuntimeError(f"SBDWB failed: {reply!r}")


def session(ser):
    reply = at(ser, "AT+SBDIX", (b"OK\r\n", b"ERROR"), timeout=90)
    m = SBDIX.search(reply)
    if not m:
        raise RuntimeError(f"no +SBDIX in {reply!r}")
    return tuple(int(x) for x in m.groups())


def main():
    payload = bytes.fromhex(sys.argv[1])
    with serial.Serial(PORT, 19200, timeout=0.2) as ser:
        at(ser, "ATE0")
        at(ser, "AT&K0")
        write_mo(ser, payload)
        delay = 20
        for attempt in range(6):
            mo, momsn, mt, mtmsn, mtlen, queued = session(ser)
            if mo <= 4:
                print(f"sent, MOMSN {momsn}, MT status {mt}, {queued} queued")
                at(ser, "AT+SBDD0")
                return
            print(f"attempt {attempt}: MO status {mo}, retry in {delay} s")
            time.sleep(delay)
            delay = min(delay * 2, 300)
        sys.exit("giving up, message kept in the MO buffer")


if __name__ == "__main__":
    main()
```

In a real service: keep the modem **off** between sessions to save power and switch it on a few seconds before sending; start a session only when the network-available pin is high (or `AT+CIER` reports service); keep the message in the application queue until a success status; read any MT message (`AT+SBDRB`) and start more sessions while `MT queued` is non-zero; and flush the modem's settings before power-off as its manual says.

### Receiving on the server: DirectIP

The Iridium gateway opens a TCP connection to your server and sends one MO message as a sequence of information elements: a 3-byte header (protocol revision 1, total length), then elements of `id (1 byte), length (2 bytes), value`. Element `0x01` is the MO header (CDR reference, IMEI, session status, MOMSN, MTMSN, session time), `0x02` the payload, `0x03` the device's approximate location. A minimal receiver (**Illustrative**; check the DirectIP guide of your provider):

```python
#!/usr/bin/env python3
"""Minimal Iridium SBD DirectIP MO receiver (illustrative)."""
import asyncio
import datetime
import struct


def parse(body):
    msg, i = {}, 0
    while i < len(body):
        iei, length = struct.unpack_from(">BH", body, i)
        value = body[i + 3:i + 3 + length]
        i += 3 + length
        if iei == 0x01:
            cdr, imei, status, momsn, mtmsn, t = struct.unpack(">I15sBHHI", value)
            msg.update(imei=imei.decode(), status=status, momsn=momsn,
                       time=datetime.datetime.fromtimestamp(t, datetime.timezone.utc))
        elif iei == 0x02:
            msg["payload"] = value
    return msg


async def handle(reader, writer):
    try:
        rev, length = struct.unpack(">BH", await reader.readexactly(3))
        msg = parse(await reader.readexactly(length))
        print(msg)                      # store it, deduplicate on (imei, momsn)
    finally:
        writer.close()


async def main():
    server = await asyncio.start_server(handle, "0.0.0.0", 10801)
    async with server:
        await server.serve_forever()


asyncio.run(main())
```

Allow port 10801 only from the provider's published gateway addresses, and acknowledge nothing you haven't stored: the gateway retries failed deliveries.

---

## 18. An NB-IoT NTN module

### What changes compared with a terrestrial module

An NB-IoT NTN module is a cellular module (the [cellular note](../cellular/cellular_v1_2026-11-02.md) applies) with the NTN bands, the Rel-17 NTN features, and an integrated or attached GNSS receiver. On Linux it appears like any other module: USB serial AT ports through the `option` driver (`/dev/ttyUSB*`) or a UART, sometimes a network interface. Differences that matter for the host software:

- **Configuration:** selecting terrestrial, NTN or both, the NTN bands, and the GNSS behavior are **vendor AT commands**. Standard 27.007 commands cover the rest.
- **GNSS first:** the module needs a valid fix before it can access an NTN cell. Many modules can't run GNSS and the cellular radio together: the host (or the module firmware) sequences "fix, then connect".
- **Slow everything:** registration over GEO takes tens of seconds, a small uplink seconds. Host timeouts tuned for terrestrial modems fire too early.
- **Tiny data:** hundreds of bytes per report, a few reports per day on most plans. Use UDP/CoAP or non-IP data, not TCP and TLS (section 21).

### ModemManager or not

ModemManager drives many NB-IoT modules for IP data and reports registration and signal; it doesn't know the vendor NTN settings, and its probing and periodic queries cost energy and airtime on a module that should sleep. Two common choices: let ModemManager manage the module and send vendor commands through `mmcli --command` (ModemManager started with `--debug`), or tell it to ignore the module (udev property `ID_MM_DEVICE_IGNORE=1`) and drive the AT port from the application. For a battery or solar device sending a few messages a day, the second is simpler.

### A session by hand

Standard TS 27.007 commands, with the vendor steps marked (**Illustrative**):

```
# picocom -b 115200 --omap crlf --echo /dev/ttyUSB2
ATI                                  model
AT+CGMR                              firmware: NTN support depends on both
AT+CFUN=0                            radio off while configuring
AT+<vendor NTN RAT and band setting> select NTN (or terrestrial + NTN) and bands B255/B256
AT+<vendor GNSS setting>             how and when the module gets its fix
AT+CGDCONT=1,"Non-IP","ntn.example"  PDN type: "IP" for UDP/CoAP, "Non-IP" for NIDD
AT+CEREG=5                           registration reports with reject causes and PSM timers
AT+CPSMS=1,,,"00100110","00000101"   request PSM: periodic TAU 6 h, active time 10 s
AT+CFUN=1
OK
+CEREG: 2                            searching (GNSS fix, then cell search, then attach)
+CEREG: 5,"1A2B","0123ABCD",<AcT>,,,"00000101","00100110"
AT+CSODCP=1,6,"0102A1B2C3D4",1       send 6 bytes of non-IP data, RAI 1: nothing more expected
OK
                                     the connection is released at once, then PSM after the active time
```

- `+CEREG` `<stat>`: 1 registered home, 5 registered roaming (NTN service is often a partner network), 2 searching, 3 denied (see the cause), 0 not searching. `<AcT>` reports the access technology: Rel-17 adds satellite values to TS 27.007, and some modules report vendor values; check the AT manual.
- `AT+CPSMS` timers use the 3GPP timer encodings: for T3412 extended, the 3 high bits are the unit (`001` = 1 hour) and the 5 low bits the value (`00110` = 6); for T3324, `000` = 2 seconds and `00101` = 5, so 10 s. The network decides the values it grants: read them from `+CEREG`.
- **Non-IP data** over the control plane (`AT+CSODCP` to send, `+CRTDCP` reports for received data) needs the operator to support NIDD or SCEF/NEF delivery to your server. With a PDN type `IP`, use the module's socket commands (vendor-specific) or a PPP or network interface.
- **Release assistance** (RAI) tells the network that no more data follows, so the radio connection ends at once instead of waiting for an inactivity timer: it saves seconds of receiver current per message.

### The host's state machine

```mermaid
stateDiagram-v2
    [*] --> Sleep
    Sleep --> Wake: report due or alarm
    Wake --> Fix: position stale or moved
    Wake --> Attach: position still valid
    Fix --> Attach: 3D fix
    Fix --> Backoff: no fix within budget
    Attach --> Send: CEREG 1 or 5
    Attach --> Backoff: denied or timeout
    Send --> Sleep: sent, PSM
    Send --> Backoff: error
    Backoff --> Sleep: keep messages queued
```

Keep counters for each transition (fix time, attach time, failures by cause) and send them in the reports: they are the only view of the field link (section 24).

---

## 19. A Linux router behind a broadband terminal

### The terminal

A LEO broadband terminal is a phased array with its own power supply and, usually, its own Wi-Fi router. For a Linux router, put the terminal's router in **bypass mode** (or use an Ethernet adapter on the terminal) so that `eth1` of the site router gets the WAN address directly. Budget **tens of watts** continuously, more when heating snow off the antenna: on solar sites the terminal dominates the power budget (section 22). Mount it with the sky view the operator's app asks for; obstructions show up as periodic outages of seconds.

### Addresses and inbound access

The WAN typically gets a CGNAT IPv4 address and, with IPv6, a delegated prefix (section 9). With systemd-networkd (systemd 250 or later) (**Illustrative**):

```
# /etc/systemd/network/10-wan.network
[Match]
Name=eth1

[Network]
DHCP=yes
IPv6AcceptRA=yes

[DHCPv6]
PrefixDelegationHint=::/56
```

```
# /etc/systemd/network/20-lan.network
[Match]
Name=eth0

[Network]
Address=192.168.30.1/24
DHCPPrefixDelegation=yes
IPv6SendRA=yes
```

For maintenance access, don't depend on inbound connections: the site router keeps a **WireGuard** tunnel up to the application server, and you reach the site through the server.

```
# /etc/wireguard/wg0.conf on the site router (Illustrative)
[Interface]
PrivateKey = <site private key>
Address = 10.99.0.2/24

[Peer]
PublicKey = <server public key>
Endpoint = 203.0.113.10:51820
AllowedIPs = 10.99.0.0/24
PersistentKeepalive = 25          # keeps the CGNAT mapping alive
```

WireGuard hides TCP from any PEP; on LEO that costs nothing, on GEO it does (section 9). The tunnel adds 60 bytes (IPv4) or 80 bytes (IPv6) of overhead: set its MTU accordingly (1420 or lower, 1280 for safety on unknown paths).

### TCP and MTU

Defaults are fine for LEO. For GEO, or for transfers between a server and the site over a long path, raise the buffer maximums and use BBR (**Illustrative**):

```
# /etc/sysctl.d/90-satellite.conf
net.core.default_qdisc = fq
net.ipv4.tcp_congestion_control = bbr
net.core.rmem_max = 33554432
net.core.wmem_max = 33554432
net.ipv4.tcp_rmem = 4096 131072 33554432
net.ipv4.tcp_wmem = 4096 65536 33554432
net.ipv4.tcp_slow_start_after_idle = 0     # don't restart slow start after a pause
net.ipv4.tcp_mtu_probing = 1               # recover from PMTUD black holes
```

These apply to connections the router itself terminates (and to the board if set there); forwarded connections follow the endpoints' settings. Clamp the MSS of forwarded TCP to the path MTU (nftables):

```
table inet mangle {
    chain forward {
        type filter hook forward priority mangle; policy accept;
        oifname { "eth1", "wg0" } tcp flags syn tcp option maxseg size set rt mtu
    }
}
```

### Queues and bufferbloat

Satellite terminals often buffer deeply: under load, latency climbs from 40 ms to hundreds. Shape slightly below the link rate with CAKE so the queue builds on the router, where it is managed:

```
# tc qdisc replace dev eth1 root cake bandwidth 15mbit           # upload
# ip link add ifb0 type ifb && ip link set ifb0 up               # download through an IFB
# tc qdisc add dev eth1 handle ffff: ingress
# tc filter add dev eth1 parent ffff: matchall action mirred egress redirect dev ifb0
# tc qdisc replace dev ifb0 root cake bandwidth 120mbit ingress
```

LEO capacity varies with the satellite, the cell load and the weather, so a fixed rate is either too low or too high part of the time. Community scripts adjust CAKE's rate from measured latency (cake-autorate); otherwise, choose a rate that the link sustains most of the time.

### Failover

A site with cellular and satellite uses both as default routes with different metrics, and a health check that moves traffic when a link fails (the [gateway note](../../os-and-firmware/networking/gateway/gateway_v1_2026-10-26.md) shows multi-WAN setups). Check the satellite link with probes to a server you control, not to the terminal: the terminal answers while its satellite link is down.

### Monitoring

`ping` and `mtr` to the application server show latency and loss over time; log them every minute. Some terminals expose status (obstructions, outages, pointing, firmware) on their local network; for Starlink, the unofficial community tool `starlink-grpc-tools` reads it from the dish's local gRPC API (unofficial: it can break with firmware updates).

---

## 20. Pass prediction and emulating satellite links on the bench

### Predicting passes

For LEO systems without continuous coverage, or to understand why a site gets better service at some hours, compute passes from public orbits. With Python and Skyfield, using TLEs from CelesTrak (**Illustrative**):

```python
#!/usr/bin/env python3
"""List the next passes of a constellation over a site (illustrative)."""
from skyfield.api import load, wgs84

URL = "https://celestrak.org/NORAD/elements/gp.php?GROUP=iridium-NEXT&FORMAT=tle"
SITE = wgs84.latlon(45.000, 6.000, elevation_m=1500)
MIN_ELEVATION = 20.0
C = 299_792.458          # km/s
F = 1.6e9                # carrier, Hz

ts = load.timescale()
sats = load.tle_file(URL, filename="iridium.tle", reload=False)   # refresh daily
t0 = ts.now()
t1 = t0 + 2 / 24         # next two hours

for sat in sats:
    times, events = sat.find_events(SITE, t0, t1, altitude_degrees=MIN_ELEVATION)
    for t, event in zip(times, events):
        topo = (sat - SITE).at(t)
        alt, az, dist = topo.altaz()
        *_, range_rate = topo.frame_latlon_and_rates(SITE)
        doppler = -range_rate.km_per_s / C * F
        name = ("rise", "culminate", "set")[event]
        print(f"{t.utc_strftime('%H:%M:%S')} {sat.name:16} {name:9} "
              f"el {alt.degrees:5.1f} az {az.degrees:5.1f} "
              f"range {dist.km:7.0f} km doppler {doppler / 1e3:+6.1f} kHz")
```

- TLE accuracy is fine for predicting passes and pointing; refresh the file daily, since errors grow by kilometers a day.
- Download TLEs politely: CelesTrak asks clients not to fetch the same data more often than it changes (a few times a day at most).
- Use the site's real **horizon** (terrain, buildings) instead of a single minimum elevation where it matters.

**Pointing at a GEO satellite.** For a site at latitude φ and a satellite at Δλ = satellite longitude − site longitude (east positive), elevation and azimuth follow from the geometry (r = R/(R + h) ≈ 0.151 for GEO):

```
cos γ   = cos φ · cos Δλ                         γ: central angle between site and sub-satellite point
el      = atan((cos γ − r) / sin γ)
az      = 180° − atan(tan Δλ / sin φ)            northern hemisphere: satellite east of the site → az < 180°
```

At 45° N with Δλ = 0, γ = 45° and el ≈ 38°, due south. Installers use apps and signal meters; the formula tells you whether a mountain is in the way before you go.

### Emulating a link with netem

Test the application against the delay, loss and rate of the target link before deploying. The dev laptop or a small router between the board and the server applies `netem` in both directions (**Illustrative**; `eth0` faces the board):

```
# GEO-like: 280 ms each way, some jitter, 2 Mb/s up, 10 Mb/s down, 0.5 % loss down
# modprobe ifb && ip link add ifb0 type ifb && ip link set ifb0 up
# tc qdisc add dev eth0 handle ffff: ingress
# tc filter add dev eth0 parent ffff: matchall action mirred egress redirect dev ifb0
# tc qdisc add dev ifb0 root netem delay 280ms 10ms rate 2mbit              # board → server
# tc qdisc add dev eth0 root netem delay 280ms 10ms rate 10mbit loss 0.5%   # server → board
```

A LEO-like link with a short disruption every 15 seconds, and a coverage gap scenario:

```bash
#!/bin/sh
# LEO-like emulation (illustrative): 20 ms towards the board, a 100 ms outage every 15 s
# (apply the same to ifb0 for the other direction)
tc qdisc replace dev eth0 root netem delay 20ms 5ms
while true; do
    sleep 15
    tc qdisc change dev eth0 root netem delay 20ms 5ms loss 100%
    sleep 0.1
    tc qdisc change dev eth0 root netem delay 20ms 5ms
done
```

```
# tc qdisc change dev eth0 root netem loss 100%    # no satellite for the next pass gap
# tc qdisc change dev eth0 root netem delay 280ms  # satellite back
# tc qdisc del dev eth0 root; tc qdisc del dev eth0 ingress   # clean up
```

An NB-IoT NTN link can't be emulated by delay alone: what dominates is registration time, GNSS fix time and the per-message cost. For those, use the module itself on a terrestrial NB-IoT network for the protocol logic, and a test plan on the real NTN service for timing and energy.

---

## 21. Application design for slow, expensive, intermittent links

### Count bytes and round trips

| Path | Per-message overhead (rule of thumb) |
|---|---|
| Iridium SBD | None inside the 340 bytes; billing granularity (often 50 bytes) and per-message fees |
| NB-IoT NTN, non-IP data | A few bytes of NAS and radio overhead per message |
| NB-IoT NTN, UDP over IPv4 | 28 bytes of headers per datagram (header compression is optional and operator-dependent) |
| CoAP over UDP | 4-byte header plus options: 10 to 20 bytes |
| DTLS 1.2 handshake | Several kB and two round trips: once per session, so keep sessions long and resume them |
| TCP + TLS 1.3 + MQTT connection | 5 to 10 kB and several round trips before the first byte of data |

**Prefer** compact binary payloads, UDP or non-IP data, one message per report, and long-lived security contexts. Avoid TCP, TLS handshakes per message, JSON, and protocols that poll.

### A compact, protected report

The operator delivers payloads through its own systems (e-mail, web APIs, its core network): treat that path as untrusted and protect payloads **end to end**. A report of the reservoir in 22 bytes (9 bytes of data, 13 bytes of header and tag), with AES-CCM and an 8-byte tag (**Illustrative**, Python `cryptography`):

```python
import struct
from cryptography.hazmat.primitives.ciphers.aead import AESCCM

DEVICE_ID = bytes.fromhex("0000a001")          # placeholder, also known by the server


def report(key: bytes, seq: int, t: int, level_mm: int, temp_c10: int, flags: int) -> bytes:
    """version(1) seq(4) | encrypted: time(4) level(2) temp(2) flags(1) | tag(8)"""
    header = struct.pack(">BI", 1, seq)
    plain = struct.pack(">IHhB", t, level_mm, temp_c10, flags)
    nonce = DEVICE_ID + seq.to_bytes(4, "big") + bytes(5)      # 13 bytes, never reused
    return header + AESCCM(key, tag_length=8).encrypt(nonce, plain, header)
```

- The **sequence number** is the nonce's unique part: persist it before every send and never reuse it with the same key. The server rejects old or repeated numbers (replay protection) and uses them to detect losses.
- The **time** is the measurement time, not the reception time: a message may arrive hours later.
- Standard alternatives with the same properties: COSE (RFC 9052) objects, OSCORE (RFC 8613) for CoAP, DTLS 1.2 with connection IDs (RFC 9146) so that sessions survive address changes.

### Queue, deduplicate, prioritize

- Keep an on-device **persistent queue** (a small SQLite database survives power loss) and delete a message only when the link confirms delivery: an SBDIX success, a CoAP ACK, an MQTT PUBACK.
- **Retries create duplicates** (an SBD session that succeeds but whose answer is lost, a CoAP ACK lost on the way back): deduplicate on the server by device and sequence number.
- **Prioritize**: alarms first, then the latest state, then history. When the queue holds a day of history, send a summary instead of every sample.
- **Downlinks** wait for the device: an SBD MT message waits until the next session, an NB-IoT downlink until the device leaves PSM. Design configuration changes as idempotent "desired state" messages with a version number, and let the device report the version it applies.

### Choosing the bearer

A policy on the example board (**Illustrative**):

| Condition | Bearer |
|---|---|
| Wi-Fi or site router reachable | Everything over IP (MQTT over TLS on a long-lived connection) |
| No IP, NTN registered | Periodic reports and alarms over NB-IoT NTN (CoAP or non-IP) |
| No IP, no NTN, alarm pending | Iridium SBD, alarms and the latest state only |
| Nothing available | Queue, retry on the next pass, keep the newest and the alarms if the queue fills |

Log which bearer carried each message, with its cost, so that monthly bills can be explained.

---

## 22. Antennas, sky view, coexistence and power

### Sky view

- **L/S-band devices** (Iridium, NB-IoT NTN, GNSS) need a clear view of most of the sky for LEO, or of the satellite's direction for GEO (south and up at mid-northern latitudes). Indoors they rarely work; near a window they work some of the time. Put the antenna on the roof, above the enclosure, away from walls and metal, horizontal and facing up.
- **Trees** cost 5 to 20 dB at L-band and more when wet: a device under a canopy may only get through on some passes.
- **Vehicles and boats:** the roof is the ground plane of a patch; masts and superstructures shadow parts of the sky.
- **Broadband terminals** need an unobstructed cone of sky (the operator's app maps obstructions); a GEO dish needs one clear line to its satellite.

Survey the site: record the horizon (a photo with a compass and inclinometer, or the operator's app), and run the device for a day on site while logging signal, sessions and passes before committing to an installation.

### Device antennas

| Antenna | Pattern | Use |
|---|---|---|
| Ceramic patch, right-hand circular | Upward hemisphere, weaker near the horizon | GNSS, Iridium and NTN L-band on a ground plane |
| Quadrifilar helix | Hemispherical, good to low elevations, no ground plane needed | Iridium, Argos, demanding mobile use |
| Combined GNSS and L-band antennas | Two elements or one wideband element with filters | Saves space; check the isolation |

Most satellite systems use **right-hand circular polarization**; a linear antenna loses 3 dB, a left-hand one much more. Cable loss at 1.6 GHz is significant (several dB in a few meters of thin coax): keep cables short or use low-loss cable, and remember that the uplink loses it too.

### Coexistence with GNSS

GNSS signals arrive at about −130 dBm around 1,559 to 1,610 MHz; an L-band satellite transmitter next to the receiver sends watts at 1,610 to 1,660 MHz, a few tens of MHz away:

- The transmitter **desensitizes** or saturates the GNSS front end while it transmits, and can damage it if isolation is poor.
- Its **noise** falls into the GNSS band unless filtered.
- Mitigations: antenna separation and isolation (20 to 30 dB or more), a GNSS front-end filter with steep rejection above 1,610 MHz, a transmit filter, and **time sharing**: many NTN modules do it internally (fix, then transmit), and Iridium modules provide a signal to blank the GNSS receiver during bursts.

The same applies to terrestrial cellular modems on the same board (LTE band 13 and 14 harmonics fall near GNSS L1) and to Wi-Fi and Bluetooth near the antennas: test with everything transmitting.

### Power

Energy per message dominates battery life. An example budget for the reservoir (**Illustrative**: assumed values, measure your own modules):

| Activity | Assumed power and duration | Energy |
|---|---|---|
| GNSS warm fix | 0.1 W for 30 s | 3 J |
| NB-IoT NTN wake, attach or resume, send 22 bytes, release (GEO) | 0.5 W average for 20 s, with 23 dBm bursts | 10 J |
| Iridium SBD session | 1 W average for 20 s | 20 J |
| PSM and board sleep | 1 mW for the rest of the day | 86 J per day |

Four NTN reports a day and one Iridium alarm a week come to about 140 J a day, about 14 Wh a year: a few lithium D cells last years, if the sleep current really is 1 mW. Retries in bad conditions multiply the per-message energy: budget for the worst month, not for the average.

A **broadband terminal** is another scale: tens of watts continuously, so 1 kWh a day or more. On a solar site in winter at 45° N with one to two peak sun hours, that means a kilowatt of panels and a large battery; or power the terminal on a schedule (a maintenance window a day) and keep telemetry on the IoT bearers.

Supply design: satellite transmitters draw bursts of an ampere or more (section 17); a supply or battery with high internal resistance at low temperature browns out the board during bursts. Hold up the rail with capacitors or supercapacitors, and test at the coldest temperature the site sees.

---

## 23. Production: regulation, certification, operators and fleets

### Radio regulation

- **EU:** a device with a satellite transmitter is radio equipment under the **Radio Equipment Directive** (2014/53/EU): it needs a conformity assessment against harmonised standards for each radio (for example ETSI EN 301 441 and EN 301 444 for mobile earth stations in the MSS bands, EN 303 413 for GNSS receivers, the EN 301 489 series for EMC, EN 62368-1 for safety, EN 62311 or similar for exposure), the CE marking, a declaration of conformity and technical documentation. A pre-certified module helps but doesn't certify the product: antennas, enclosure and coexistence change the results.
- **US:** satellite earth stations fall under **FCC Part 25**, with equipment authorization of the device or of a module used within its grant conditions, and Part 15 for unintentional emissions.
- **Elsewhere:** national type approval, import permits, and in some countries restrictions or bans on satellite terminals. Check each country of deployment and of transit.
- **Export controls:** some satellite equipment and cryptography fall under dual-use export rules (EU Regulation 2021/821, US EAR). Check classifications before shipping abroad.

### Operator and industry certification

- **Proprietary systems:** satellite operators certify devices that integrate their modules (Iridium's partner programs, for example) and may require tests of the antenna installation and the software's behavior (retry rates, power-on sequences).
- **3GPP NTN:** cellular certification (GCF, PTCRB) and operator acceptance programs extend to NTN as test cases are added; NTN operators publish their own lists of approved modules and firmware versions.
- **Retry behavior** is part of every certification: a fleet that retries in lockstep after an outage looks like an attack. Use randomized exponential backoff and caps.

### Subscriptions and identities

- **Iridium:** each modem is activated by IMEI through a service provider, with a plan and a delivery destination (e-mail, DirectIP address). Plan the activation and deactivation process for production and returns.
- **NTN:** a SIM or eSIM profile with NTN access in its subscription, often from an IoT connectivity provider combining terrestrial and NTN roaming. Check the PLMN lists, the APN, NIDD or IP delivery, and the per-country availability.
- **Broadband:** a terminal account per site, sometimes with restrictions on use in motion or across borders.
- Keep identities (IMEIs, ICCIDs, terminal IDs) and the keys of section 21 in the factory database, never in source code.

### Fleet operations

- **Telemetry about the link** in every report (section 18): fix times, attach times, signal, failures by cause, bearer used, retries, battery voltage during bursts.
- **Costs:** alarms on unexpected message rates per device: a firmware bug that retries in a loop over satellite costs real money in hours.
- **Firmware updates** don't fit through satellite IoT bearers (a 1 MB image over 270-byte SBD downlinks is about 3,700 billed sessions). Update over local links, Wi-Fi, terrestrial cellular or the broadband terminal, and keep only configuration changes on the satellite IoT downlink.
- **Time and position** from GNSS in every log line; logs only make sense with a correct clock.

---

## 24. Troubleshooting

### Method

Work along the path of a message and don't go further until a step passes:

```mermaid
flowchart TD
    A{"Power and antenna OK?<br/>supply holds during bursts,<br/>antenna connected, sky view"} -->|no| PWR["Supply, brownouts, cable,<br/>connector, obstruction"]
    A -->|yes| B{"GNSS fix?<br/>3D, recent, plausible"}
    B -->|no| GNSS["Antenna, sky view, coexistence,<br/>backup supply, jamming"]
    B -->|yes| C{"Satellite or cell seen?<br/>CSQ, network available,<br/>CEREG searching vs registered"}
    C -->|no| SAT["Coverage at this time, horizon,<br/>bands and RAT configured,<br/>module firmware"]
    C -->|yes| D{"Session or registration<br/>accepted?"}
    D -->|no| SUB["Subscription, activation,<br/>reject cause, location (cause 78),<br/>PLMN and APN"]
    D -->|yes| E{"Data reaches<br/>the server?"}
    E -->|no| DEL["Delivery config (DirectIP,<br/>APN, NIDD), firewall, server logs,<br/>payload decoding"]
    E -->|yes| F{"Reliable, cheap,<br/>battery as expected?"}
    F -->|no| Q["Retries, passes and timing,<br/>message sizes, PSM, GNSS time,<br/>current profile"]
```

| Fault domain | Evidence | Tools |
|---|---|---|
| Power and RF hardware | Resets during sessions, sessions failing at the transmit step | Oscilloscope on the rail, current probe, antenna and cable checks |
| GNSS | No fix, long fixes, position jumps | `cgps`, `gpspipe -w`, `chronyc sources`, the receiver's own status messages |
| Satellite visibility | Weak signal, sessions working only at some hours | `AT+CSQ`, network-available pin, pass predictions (section 20), the site's horizon |
| Network access | Registration denied, sessions rejected | `+CEREG` with causes, `+SBDIX` statuses, the operator's portal |
| Delivery | Sent according to the device, missing on the server | Operator portal and delivery logs, server logs, firewall counters |
| IP over broadband | Slow, stalls, hangs after connect | `ping`, `mtr`, `ss -ti` (RTT, cwnd, retransmissions), `tcpdump`, MTU tests (`ping -M do -s 1372`) |

**Look at both ends:** the device's log with GNSS time, the operator's view (portal, CDRs, delivery logs) and the server's log for the same minutes.

### Symptoms

| Symptom | Where to look first |
|---|---|
| Works on the bench by the window, fails in the enclosure | Antenna inside or under metal, cable loss, polarization, enclosure detuning the antenna; move the antenna outside |
| Iridium sessions fail with status 32 or 18 at some hours | Obstructed horizon in the direction of the passes; retry later and record success by time of day |
| Iridium session succeeds but the server gets nothing | Delivery destination not configured for the IMEI, DirectIP firewall, server closed the connection early; check the provider's delivery log |
| NTN module stays at `+CEREG: 2` | No GNSS fix (or GNSS not enabled for NTN), NTN RAT or bands not selected, no NTN coverage at this location, firmware without NTN, antenna for the wrong band |
| NTN registration denied | The reject cause: subscription without NTN, PLMN not allowed at this location (cause 78), roaming not allowed, wrong APN |
| NTN works, then fails after hours of sleep | Stale GNSS position or ephemeris, PSM timers granted shorter than expected, periodic TAU missed in a coverage gap |
| Each report takes minutes and drains the battery | Cold GNSS starts (backup supply missing), full attach instead of resume, no release assistance, retries |
| Duplicates on the server | Lost acknowledgments followed by retries: deduplicate by sequence number (section 21) |
| Broadband site: web pages slow, ping fine | Bufferbloat (latency under load), DNS without a local cache, PMTUD black hole |
| Connections through the tunnel hang after the handshake | MTU too large for the path: lower the WireGuard MTU, clamp MSS |
| Inbound connections to the site never work | CGNAT: use IPv6 with firewall rules or the outbound tunnel (section 19) |
| Periodic outages of a few seconds on LEO broadband | Obstructions (check the terminal's obstruction map), satellite changes, or the terminal rebooting for updates |
| GNSS position wrong by kilometers | Jamming or spoofing, multipath at a bad antenna location; compare with the known position |

### Messages and what they mean

| Message | Meaning |
|---|---|
| `+SBDIX:` MO status 0 to 4 | Session succeeded (1: MT message too big, 2: location update rejected) |
| MO status 10, 13 | The gateway reported the session did not complete in time or was incomplete: weak link, retry |
| MO status 15 | Access denied: the IMEI is not activated or the account is suspended |
| MO status 17, 18, 19 | Gateway not responding, RF connection lost, link failure: mostly sky view and signal |
| MO status 32 | No network service: no satellite in view at the moment |
| MO status 33, 34 | Antenna fault, radio disabled |
| MO status 35, 36, 38 | Modem busy, or try later (registration and traffic management back-off) |
| `+CEREG: 0` | Not registered, not searching: radio off, RAT or bands not enabled, or given up |
| `+CEREG: 2` | Searching: no suitable cell yet (GNSS, coverage, bands) |
| `+CEREG: 3` with cause 11, 12, 13, 15 | PLMN not allowed, tracking area not allowed, roaming not allowed in this tracking area, no suitable cells in tracking area: subscription and roaming agreements |
| Cause 78 | PLMN not allowed to operate at the present UE location (NTN, section 13) |
| `+CEREG: 1` or `5` | Registered (home or roaming): look further along the path |

### A useful bug report

The system and service (Iridium SBD, NTN operator and plan, broadband operator), module or terminal model and firmware version, the site's position and horizon, the antenna and cable, the device's log for the period with GNSS time (fix times, signal, CEREG and SBDIX lines, retries), the operator's view of the same period (portal, delivery logs), the server's log, and the current profile of a failing attempt if power is suspected.

---

## 25. Not covered here

Topics for separate notes:

- **Driving cellular modems from Linux in depth:** USB composition, QMI and MBIM, ModemManager and NetworkManager, firmware updates of modules, eSIM management.
- **GNSS in depth:** constellations and signals, RTK and precise positioning, timing receivers, holdover, interference detection.
- **Receiving satellites with an SDR:** weather satellites, Iridium and Inmarsat signals, amateur satellites, SatNOGS ground stations ([SDR note](../../hardware/sdr/sdr_v1.1_2026-12-08.md)).
- **Spacecraft and CubeSat engineering:** CCSDS protocols, TT&C, on-board computers and Linux in space.
- **RF and antenna design:** patches, helices and phased arrays, filters and coexistence ([hardware/rf/](../../hardware/rf/)); modulation and coding ([hardware/baseband/](../../hardware/baseband/)).
- **Satellite TV** and DVB reception beyond the basics of section 8.
- **High-altitude platforms** (HAPS) and drones as base stations, part of NTN in 3GPP but not of this note.
- **LoRa from space** ([LoRa and LoRaWAN for Embedded Linux Engineers](../lora/lora_v1_2026-11-22.md#satellites)), **cellular** in general ([Cellular Protocols](../cellular/cellular_v1_2026-11-02.md)), **Wi-Fi** ([Wi-Fi note](../wifi/wifi_v1_2026-11-01.md)) and **Bluetooth** ([Bluetooth note](../bluetooth/bluetooth_v1_2026-11-21.md)).

---

## References

3GPP specifications and reports (<https://www.3gpp.org/specifications>):

| Topic | Document |
|---|---|
| NTN scenarios and channel models | TR 38.811 |
| Solutions for NR over NTN, calibration link budgets, round trips | TR 38.821 |
| NB-IoT and LTE-M over NTN | TR 36.763 |
| Architecture aspects of satellite access | TR 23.737 |
| Overall descriptions, NTN clauses | TS 38.300, TS 36.300 |
| UE and satellite access node radio requirements | TS 38.101-5, TS 38.108, TS 36.102, TS 36.108 |
| Physical layer timing (TA, K_offset) | TS 38.211, TS 38.213, TS 38.214, TS 36.211, TS 36.213 |
| MAC and RRC (SIB19, SIB31, SIB32) | TS 38.321, TS 38.331, TS 36.321, TS 36.331 |
| Idle mode procedures | TS 38.304, TS 36.304 |
| Satellite RAT types, discontinuous coverage | TS 23.501, TS 23.401 |
| NAS, reject causes | TS 24.501, TS 24.301 |
| AT commands | TS 27.007 |
| Overview article | Xingqin Lin and coauthors, *5G from Space: An Overview of 3GPP Non-Terrestrial Networks*, IEEE Communications Standards Magazine, 2021 |

ETSI (<https://www.etsi.org>) and DVB (<https://dvb.org>):

- DVB-S2: EN 302 307-1; DVB-S2X: EN 302 307-2; DVB-RCS2: EN 301 545; GSE: TS 102 606
- Mobile earth station harmonised standards: EN 301 441, EN 301 444; GNSS receivers: EN 303 413

ITU (<https://www.itu.int>):

- Radio Regulations (allocations, EPFD limits, coordination)
- ITU-R P.618 (earth-space propagation, rain), P.676 (gases), P.840 (clouds), P.531 (ionosphere), P.681 (land mobile satellite channel), P.837 (rain rates)

IETF:

- RFC 3135 (performance-enhancing proxies), RFC 2488 (TCP over satellite channels), RFC 9000 (QUIC)
- RFC 7252 (CoAP), RFC 9146 (DTLS connection IDs), RFC 8613 (OSCORE), RFC 9052 (COSE)
- Documentation and special addresses: RFC 5737, RFC 3849, RFC 6598 (shared address space for CGNAT)

Iridium:

- ISU AT Command Reference, the 9603 developer's guide, the SBD DirectIP guide: from Iridium and its service providers (some providers, such as RockBLOCK's maker, publish developer documentation openly)

Software:

- gpsd: <https://gpsd.io>; chrony: <https://chrony-project.org>; pps-tools
- Skyfield: <https://rhodesmill.org/skyfield/>; CelesTrak: <https://celestrak.org> (GP data and its usage guidance)
- LinuxTV DVB API and v4l-utils (`dvbv5-*` tools): <https://www.linuxtv.org>
- CAKE and `tc-cake(8)`; netem and `tc-netem(8)`; WireGuard: <https://www.wireguard.com>
- Python `cryptography` (AES-CCM): <https://cryptography.io>; pyserial

Books:

- Gérard Maral, Michel Bousquet, Zhili Sun, *Satellite Communications Systems*, Wiley (6th edition, 2020)
- Timothy Pratt, Jeremy Allnutt, *Satellite Communications*, Wiley (3rd edition, 2019)

Research:

- François Michel, Martino Trevisan, Danilo Giordano, Olivier Bonaventure, *A First Look at Starlink Performance* (IMC 2022)
- Mohamed M. Kassem and coauthors, *A Browser-side View of Starlink Connectivity* (IMC 2022)

---

Version 1 · 2026-11-24
