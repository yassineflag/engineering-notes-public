# Sub-GHz Wireless for Embedded Linux Engineers

A water meter in a basement sends a few bytes every few minutes. Upstairs, a Linux gateway has to answer three questions. Did the radio receive the whole frame? Does it belong to the meter installed downstairs? What volume and time should the database record? This note follows one reading from antenna to database and shows where to put a test at each step.

The radio sections also apply to battery sensors and proprietary packet links. They cover OOK and FSK, channel bandwidth, crystal error, antennas, airtime and shared-channel capacity. The metering sections use European Wireless M-Bus (wM-Bus) and the Open Metering System (OMS) as a worked example. LoRa has its own [LoRa and LoRaWAN note](../lora/lora_v1_2026-11-22.md). Z-Wave, EnOcean, telemetry modules and 2.4 GHz packet radios are in the [proprietary ISM radios notes](../proprietary-ism-radios/proprietary-ism-radios_v1.1_2026-12-07.md).

**Assumptions**

- A Debian/Ubuntu-like Linux board with USB, a development laptop and a meter or meter simulator you manage. The offline examples need no radio.
- The field example is a fixed collector in France. Frequency tables refer to named regional rules. The radio calculations use explicitly stated assumptions.
- The bench meter identifier and readings are invented. The decoder supplies its own reception timestamp. Use the model, radio mode, telegram profile and key supplied for the unit you commission.

**Verification.** The synthetic FSK calculation, the meter fixture with wmbusmeters 3.0.0 and the SQLite retry example ran on Linux. The link budget uses illustrative values. RF performance, current draw and interoperability require measurements on the selected hardware.

## Table of contents

**Radio fundamentals**

- [1. Choosing the radio and the protocol](#1-choosing-the-radio-and-the-protocol)
- [2. Example setup](#2-example-setup)
- [3. Bands and regional rules](#3-bands-and-regional-rules)
- [4. From RF energy to packet bytes](#4-from-rf-energy-to-packet-bytes)
- [5. Link budget and antennas](#5-link-budget-and-antennas)
- [6. Airtime, capacity and battery current](#6-airtime-capacity-and-battery-current)

**Wireless M-Bus and OMS**

- [7. Wireless M-Bus modes and OMS](#7-wireless-m-bus-modes-and-oms)
- [8. Decode a water register by hand](#8-decode-a-water-register-by-hand)
- [9. Security profiles and meter identity](#9-security-profiles-and-meter-identity)

**Linux, deployment and debugging**

- [10. Bring up the receiver on Linux](#10-bring-up-the-receiver-on-linux)
- [11. Run the meter decoder without a radio](#11-run-the-meter-decoder-without-a-radio)
- [12. Store readings and handle retries](#12-store-readings-and-handle-retries)
- [13. Commissioning and field measurements](#13-commissioning-and-field-measurements)
- [14. Troubleshooting by symptom](#14-troubleshooting-by-symptom)
- [References](#references)

## 1. Choosing the radio and the protocol

Sub-GHz means a carrier frequency below 1 GHz. Two devices marked “868 MHz” can occupy the same channel while being unable to exchange a single byte. To pick a receiver, first identify the regional band, the physical layer (modulation, chip rate and coding), the link protocol (framing and access to the channel), and the application profile (what the bytes mean). A programmable transceiver may support the first two and leave the rest to firmware.

| Link | What crosses the air | What Linux receives | Good starting point |
|---|---|---|---|
| OOK weather sensor | Bursts whose pulse timing encodes the sensor word | In-phase and quadrature (I/Q) samples from a software-defined radio (SDR), or decoded sensor events | Look up the exact model and decoder. Products with the same enclosure can have different radios. |
| Proprietary 2-FSK or GFSK | Packets with a vendor-defined sync word, length and payload | FIFO bytes from a transceiver or framed messages from a module | Get the packet specification or a known-good development board at each end. |
| Wireless M-Bus | Meter telegrams using a specified mode and frame format | Telegram bytes plus receiver metadata | Match the meter's mode, application format and security profile to the collector. |
| LoRaWAN | Uplinks and scheduled downlinks using a regional channel plan | Packets with radio metadata at a gateway, application data at a server | Use the regional parameters, concentrator and network server described in the [LoRa note](../lora/lora_v1_2026-11-22.md). |
| Wi-SUN FAN | IPv6 traffic over an IEEE 802.15.4-based field area network | Routed IP traffic via a border router | Check the regional PHY, FAN profile and credentials with the utility. [Wi-SUN Alliance](https://wi-sun.org/technical-papers/technical-papers/) |
| Sub-GHz cellular IoT | Operator-scheduled LTE-M or NB-IoT traffic in a supported licensed band | A modem interface, often with IP service | Start with the modem bands, SIM and operator coverage. [Cellular note](../cellular/cellular_v1_2026-11-02.md) |

**What decides the architecture?** A cumulative water register tolerates occasional missed telegrams. The next total still includes the intervening consumption. A leak alarm with a 30-second delivery target has a different requirement even in the same enclosure. It needs a measured bound on the time to a usable report, a way to detect silence and a power budget for the required transmissions. Device count, placement, reporting interval and the need for a return path matter more here than the maximum bit rate on the radio box.

Three topologies recur. In a **star**, each meter reaches a collector directly. A second collector can hear the same transmission, which helps coverage and requires duplicate handling. In a **walk-by** system, the collector is only in range for a short time, so the reporting interval determines the chance of a read during that visit. In a **mesh**, a node may forward other nodes' traffic. That changes its receive duty, energy use and commissioning procedure. The worked example uses a star with a mains-powered listener.

## 2. Example setup

```text
Battery meter                 Linux board                         Dev laptop
register in litres            USB wM-Bus receiver                  offline decoder
       |                       |                                   |
       +--- C1 or T1 uplink -->+--- telegram bytes + metadata ---->+--- volume in m³
                               |                                        |
                               +--- reception time and receiver ID      +--- storage
```

Start with the meter label and its commissioning sheet. Record the model and revision, medium, printed ID including leading zeroes, configured mode, reporting interval, time basis of the register and how to obtain its key. A vendor may offer the same meter with a pulse output, wired M-Bus, Wireless M-Bus or LoRaWAN. A pair of M-Bus screw terminals and a sub-GHz antenna lead to different host interfaces.

| Item | Bench choice | Observable result |
|---|---|---|
| Meter | Owner-provisioned water meter with a cumulative register | Photograph the displayed value and unit at a recorded time. Account for the display resolution and update interval. |
| Collector | USB Wireless M-Bus receiver supporting the selected uplink mode | A valid link frame for the installed meter, with time and receiver identity. Record the received signal strength indicator (RSSI) when available. |
| Gateway | Linux board with persistent storage and a synchronized clock | A decoded total, its unit, the time the gateway heard it, and any device-supplied measurement time. |
| Reference input | A single known plaintext telegram in hex | The same meter ID and volume on every offline run, including on a machine with nothing plugged into USB. |

Keep an example at more than one boundary. An I/Q recording exercises tuning, demodulation and framing. A telegram whose cyclic redundancy check (CRC) passed exercises the meter decoder. A decoded JSON line exercises the storage service. During a gateway upgrade, these fixtures localize a regression in minutes. Stripping off receiver headers or link CRCs changes what a fixture can test, so write down the format at the time you save it.

## 3. Bands and regional rules

Three numbers turn up on radio modules sold in Europe and North America. Treat each as a hint about the RF front end. Read the band edges, equipment category and access conditions for the intended deployment before choosing a transmit profile.

| Marking | Where it turns up | What to check |
|---|---|---|
| 433 MHz | European SRDs, weather sensors and telemetry | Verify the local sub-band, application, power and channel occupation conditions. A narrow receive filter can miss a nearby channel even when the antenna covers the whole band. |
| 868 MHz | European SRDs including metering | Adjacent slices have different conditions. The meter-to-collector channel and any return channel can fall in different rows. |
| 915 MHz | North American 902–928 MHz equipment | Identify the rule under which the device operates. A European 868 MHz approval or antenna matching network does not carry over just by changing the synthesizer setting. |

For a European example, row 48 of the annex to Decision (EU) 2025/105 lists **868.0–868.6 MHz**, a limit of **25 mW ERP**, and spectrum access and interference mitigation requirements with a **1% duty-cycle alternative** for non-specific SRDs. Row 50 lists **868.7–869.2 MHz**, also **25 mW ERP**, with a **0.1% alternative**. A typical 868.95 MHz meter uplink is in the latter interval. Check the applicable category, occupied bandwidth and national implementation. In France, Arcep publishes the decisions and conditions by band. [EU band table](https://eur-lex.europa.eu/eli/dec_impl/2025/105/oj/eng) · [Arcep frequency portal](https://www.arcep.fr/la-regulation/grands-dossiers-reseaux-mobiles/le-guichet-start-up-et-innovation/le-portail-bandes-libres.html)

In the US, 47 CFR §15.247 covers qualifying hopping and digitally modulated systems in 902–928 MHz. The digital-modulation route has a minimum 6 dB bandwidth of 500 kHz. A single narrow FSK channel needs its own applicable basis. Section 15.249 is a separate route with field-strength limits. Identify which rule and antenna configuration the equipment authorization covers. [47 CFR §15.247](https://www.ecfr.gov/current/title-47/chapter-I/subchapter-A/part-15/subpart-C/section-15.247) · [47 CFR §15.249](https://www.ecfr.gov/current/title-47/chapter-I/subchapter-A/part-15/subpart-C/section-15.249)

**Power units.** The chip setting is conducted output power in dBm. Subtract cable and connector losses and add antenna gain in dBi to get equivalent isotropically radiated power (EIRP). ERP references a half-wave dipole. For the same installation, EIRP in dBm is about 2.15 dB above ERP in dBm. A 25 mW ERP limit is about 14 dBm ERP or 16.15 dBm EIRP. Keep the reference on every power figure, especially when replacing a short antenna with a roof antenna.

## 4. From RF energy to packet bytes

**On-off keying (OOK)** switches the carrier amplitude between two levels. A weather sensor might represent a bit with a short or long pulse or a particular gap. An envelope detector recovers amplitude. A slicer decides where the pulses start and stop. A moving noise floor, automatic gain control that rises during gaps, or a clipped front end can change the measured pulse widths. On a plot, examine both the high time and the gap before deciding what one bit looks like.

**Binary frequency-shift keying (2-FSK)** sends one of two instantaneous frequencies. With centre frequency `fc` and deviation `Δf`, the tones are nominally at `fc − Δf` and `fc + Δf`. A deviation of 25 kHz separates the tones by 50 kHz. Gaussian filtering in GFSK smooths transitions and changes the occupied spectrum. Receivers need compatible deviation, filter bandwidth, symbol timing and bit polarity. A line code such as Manchester or 3-out-of-6 adds transmitted chips for clock recovery or code constraints. The chip rate is the clock on the air. The application receives fewer data bits per second.

| Receiver stage | What it attempts | Symptom when it fails |
|---|---|---|
| Front end, mixer and channel filter | Select the band, translate the signal and suppress nearby channels | Input overload, no burst, or the wanted burst near the edge of the passband |
| Gain control and demodulator | Recover the amplitude or frequency transitions | Bursts visible, pulse widths or deviation inconsistent |
| Timing and sync detector | Recover chip boundaries and find the start of a frame | Good signal level, zero sync detections |
| Framer and integrity check | Decode line coding, length and block CRCs | Sync counter moves, accepted frame count stays flat |
| Application decoder | Select the meter, security profile, records and units | Frames arrive, register absent or implausible |

A narrower filter reduces integrated thermal noise. Halving its noise bandwidth is worth about 3 dB before implementation losses. It also leaves less room for signal bandwidth and frequency error. At 868.95 MHz, two independent oscillators each specified at ±20 ppm can be about **34.8 kHz apart** at opposite extremes. That is a centre-frequency error before allowing for modulation. In a narrow channel, measure drift across the temperature range and check the receiver's acquisition range. Automatic frequency correction needs to acquire the burst first. The best sensitivity on a data sheet belongs to a particular modem setup, packet length and packet error criterion. [TI CC1101 data sheet, sections 4.2 and 14](https://www.ti.com/lit/ds/symlink/cc1101.pdf)

### Seeing FSK in baseband

For complex samples at rate `Fs`, the angle of `x[n] × conjugate(x[n−1])` gives the phase change in one sample. Multiplying by `Fs / (2π)` converts radians per sample to hertz. This Python 3 example generates four ideal bits and measures their tone frequencies. It is an offline check of sign and units before looking at a real recording.

```python
import cmath
import math

fs = 200_000
samples_per_bit = 20
deviation = 25_000
offset = 4_000
bits = [1, 0, 0, 1]

iq = [1 + 0j]
for bit in bits:
    tone = offset + (deviation if bit else -deviation)
    step = cmath.exp(2j * math.pi * tone / fs)
    for _ in range(samples_per_bit):
        iq.append(iq[-1] * step)

hz = [cmath.phase(b * a.conjugate()) * fs / (2 * math.pi)
      for a, b in zip(iq, iq[1:])]
for start in range(0, len(hz), samples_per_bit):
    window = hz[start:start + samples_per_bit]
    print(round(sum(window) / len(window)))
```

The output in Hz is `29000, -21000, -21000, 29000`. Their midpoint is the 4 kHz offset. Half the tone spacing recovers the 25 kHz deviation. Here we know the symbol boundaries and the sample rate exceeds twice the largest absolute baseband frequency. A real burst needs filtering, carrier and clock estimation, sync detection and a CRC check. In a noisy gap even a tiny complex sample has a phase, so only estimate tone frequencies where the burst has usable amplitude. For recording formats and plotting I/Q, see the [SDR note](../../hardware/sdr/sdr_v1.1_2026-12-08.md).

## 5. Link budget and antennas

Write the budget at the receiver connector. This illustrative 868.95 MHz installation uses 10 dBm conducted TX, −3 dBi realized meter-antenna gain in its enclosure, 1 dB of TX feed loss, 0 dBi collector-antenna gain and 2 dB of RX feed loss. Suppose a site survey yields 95 dB of path loss and the receiver needs −103 dBm at the chosen PHY and error rate.

```text
+10 dBm - 1 dB - 3 dB             =  +6 dBm EIRP from the meter
 +6 dBm - 95 dB + 0 dB - 2 dB    = -91 dBm at the receiver
-91 dBm - (-103 dBm)              =  12 dB margin
```

At 868.95 MHz and 100 m, free-space path loss is about 71.2 dB from `32.44 + 20 log10(distance_km) + 20 log10(frequency_MHz)`. The assumed survey loss above has room for another 24 dB. Water, metal cabinets, reinforced floors and vehicles over a meter pit can consume that difference. Count each loss once. If a survey measured end-to-end RSSI with the production antennas, it already includes their effects. Free-space loss grows 6 dB per doubling of distance. Inside a building a number of metres inferred from that formula is a poor coverage specification.

A free-space quarter wavelength is about 17.3 cm at 433 MHz and 8.6 cm at 869 MHz. These dimensions explain the size difference between antennas. Their final electrical length depends on loading, ground plane, radome and the material around them. Put the battery, wiring and cover in place before measuring. At a fixed test location rotate the unit and move the collector away from metal. Compare **valid frames per expected transmission**, alongside RSSI. RSSI alone omits the frames the receiver lost and can rise when a nearby interferer turns on.

A conducted test separates RF electronics from antenna problems. Use a known-good signal source or packet transmitter, calibrated attenuation and a 50 Ω input path. Size the attenuation from the source's maximum output and the receiver's permitted input level before connecting them. Step down the wanted signal, count accepted packets out of a known transmitted total and repeat near sensitivity. Then run the same firmware in the enclosure over the air. A unit that passes conducted tests and fails only after the lid goes on points the next test toward antenna matching, orientation or noise from the assembled board.

## 6. Airtime, capacity and battery current

Start from the bits that actually leave the antenna. Consider a proprietary uncoded binary FSK example at 38.4 kbit/s. It sends a 4-byte preamble, 2-byte sync, 1-byte length, 3-byte header, 12-byte payload and 2-byte CRC. All 24 bytes use eight channel bits each. One burst takes **192 / 38,400 = 5 ms**. If only the body after sync were Manchester coded, the same packet would take **(48 + 2 × 144) / 38,400 = 8.75 ms** at the same chip rate. For a real profile, include each coded field, mandated ramp or tail as applicable, repetitions and retries.

A single 5 ms report each minute occupies 300 ms per hour, about 0.0083% of that transmitter's time. A hundred independent devices with the same pattern offer roughly 30 seconds of traffic per hour on one channel. Per-device duty cycle and aggregate load answer different questions. A power cut that restarts all nodes at once can synchronize a hundred otherwise quiet senders. For a protocol you control, randomize the initial phase and apply bounded jitter where the specification permits. For an installed meter with a fixed transmit schedule, measure interarrival times and overlap at the collector.

**Battery worksheet.** Suppose a test node spends 5 ms transmitting at 30 mA, 20 ms listening at 12 mA, and the remaining 59.975 s asleep at 8 µA in each minute. Its cycle-average current is

```text
(30 mA × 0.005 s + 12 mA × 0.020 s + 0.008 mA × 59.975 s) / 60 s
= 0.0145 mA, or about 14.5 µA
```

The short receive window costs more charge than the transmission. Doubling TX power to fix missed reports can be the wrong knob if the meter spends most of its charge listening after each attempt. Integrate current at the battery terminals over several complete cycles, including sensor warm-up, flash writes and failed transactions. Measure the minimum voltage during TX with a cold, partly depleted cell. A cell can still have usable charge when its internal resistance makes a radio burst brown out the MCU.

## 7. Wireless M-Bus modes and OMS

EN 13757-4 specifies the wireless link. EN 13757-3 describes application records, and EN 13757-7 deals with transport and security services. OMS selects combinations that meters and collectors can implement together. A purchase order that says only “EN 13757” leaves open the band, mode, payload format and security profile. Ask for the meter's declaration and one example of each telegram the installation needs. [OMS specifications and message examples](https://oms-group.org/en/specification/)

These are representative **meter-to-collector** choices. Chip rates are nominal. Check the specific mode, direction and region for a two-way product. [TI Wireless M-Bus radio measurements and mode tables](https://www.ti.com/lit/an/swra423/swra423.pdf)

| Mode | Example uplink | Effect on the collector |
|---|---|---|
| S (stationary) | 868.3 MHz, 32.768 kchip/s, Manchester | Two chips represent one data bit. The S submode determines preamble and timing assumptions. |
| T (frequent transmit) | 868.95 MHz, 100 kchip/s, 3-out-of-6 | Each four data bits expand to six chips, giving roughly 66.7 kbit/s before frame overhead. |
| C (compact) | 868.95 MHz, 100 kchip/s, NRZ | At the same chip rate, an NRZ data field occupies two thirds of the airtime of the same field with T-mode line coding. Check support for frame formats A and B. |
| N (narrowband) | Submodes around 169 MHz | Requires a different front end and antenna. Submode, channel and rate belong in the deployment inventory. |

For S, T and C, suffix **1** denotes a one-way mode and **2** a bidirectional mode. The running example receives periodic transmissions without querying the meter. A T1 receiver preset can see energy from a C1 meter at 868.95 MHz and still deliver zero telegrams. A combined C1/T1 receiver can use their common uplink frequency with separate frame detection and decoding. Verify that the particular firmware can receive both concurrently.

A two-way installation adds another budget. The handheld or fixed collector must transmit in the correct return channel and within the meter's receive window. Being able to hear a meter from the street says little about the downlink if the two directions use different antennas, power levels or interference environments. Put timing-sensitive turnaround in the radio or module firmware. The Linux host can queue a job, then record whether the module completed it inside the requested window.

### What travels in a telegram

A format A frame places a link CRC after the first ten bytes and after each following block of up to sixteen data bytes. The L field excludes itself and those CRCs. Format B uses a different CRC layout and length accounting. A receiver that handles both must identify the format before applying either length rule. Hardware may discard bad blocks and strip all CRC bytes before forwarding a valid telegram. Save the module's framing description with the byte dump. [TI format A block layout](https://www.ti.com/lit/an/swra234a/swra234a.pdf) · [TI format B overview](https://www.ti.com/lit/an/swra423/swra423.pdf)

The link address contains a manufacturer code, identification number, version and device type. Store all four for commissioning. Preserve the printed ID as text so `00123456` survives a trip through a CSV export. A replaceable radio head can have its own serial number on top of a mechanical meter. Confirm which one appears over the air, especially after a head swap.

The first control information (CI) byte after the address tells the decoder how to interpret the next part. An extended link layer, transport header, security fields or application data can follow. Once the link CRC passes, several independent outcomes remain possible. The collector can see an uncommissioned device, have no key for a commissioned device, or decode a valid telegram that contains historical records only. Keep separate counters for those outcomes.

## 8. Decode a water register by hand

Here is a **synthetic** format A telegram as delivered to a host after the receiver has removed the link CRCs. Spaces show field boundaries. It has one record, a short transport header and an invented ID. The manufacturer, version and type are chosen so the public `iperl` driver can interpret the fixture. It represents plaintext for an offline test.

```text
14 44 AE4C 56341200 68 07  7A 2A 00 0000  04 13 40E20100
```

| Offset (decimal) | Bytes | Interpretation |
|---:|---|---|
| 0 | `14` | L = 20 bytes following the length byte in this CRC-stripped format A telegram. There are 21 bytes in the fixture. |
| 1 | `44` | Link control, unacknowledged send from the meter (SND-NR). |
| 2–3 | `AE 4C` | Manufacturer word 0x4CAE. Its three five-bit letter codes are 19, 5, 14, spelling SEN. |
| 4–7 | `56 34 12 00` | Identification number in packed BCD, least significant byte first. Read the byte pairs in reverse order to get `00123456`. |
| 8–9 | `68 07` | Device version 0x68, device type 0x07 (water). |
| 10 | `7A` | Selects the short transport header. |
| 11–14 | `2A 00 00 00` | Access number 42, status zero, configuration word zero. The record in this example is in the clear. |
| 15–16 | `04 13` | Data Information Field (DIF) for a four-byte integer, current value, storage 0. Value Information Field (VIF) gives a volume in units of 0.001 m³. |
| 17–20 | `40 E2 01 00` | Little-endian integer 0x0001E240 = 123456. Multiply by 0.001 m³ for **123.456 m³**, or **123456 L**. |

Three conventions coexist in those bytes. The printed ID is decimal digits in BCD. The register is a binary integer. The manufacturer identifier is a packed sequence of letters. Reversing the whole telegram or passing every field through the same integer conversion silently corrupts at least one of them. For the current register, a ten-litre increase would change the integer from 123456 to 123466 even if the display rounds it to 123.47 m³.

DIF extension bytes can add storage number, tariff and subunit information. VIF extensions qualify a unit or describe another measurement. A meter can send both today's volume and last month's closing volume in one telegram. Match the quantity, scale, storage and function before choosing the field for a dashboard. Compact telegrams can omit record descriptions and rely on a known template. Keep an example long telegram or the manufacturer's documented template for that firmware revision. [M-Bus data records](https://m-bus.com/documentation-wired/06-application-layer) · [Upstream iPERL field definitions](https://github.com/wmbusmeters/wmbusmeters/blob/3.0.0/drivers/src/iperl.xmq)

## 9. Security profiles and meter identity

The receiver's CRC catches transmission errors. A good CRC says the received bits satisfy a public check. Ask two further questions before trusting a protected reading. Which commissioned identity does the message claim, and which cryptographic checks does the selected profile provide? The word “AES” on a data sheet gives too little information to answer either.

| OMS profile | What to expect on the gateway |
|---|---|
| A (legacy) | Mode 5 uses AES-128-CBC for payload confidentiality and has no message authentication code at this layer. A decrypted value alone gives limited assurance of origin. |
| B | Mode 7 uses derived keys with AES-CBC and a truncated CMAC. The receiver needs the provisioned key, the authenticated fields and the profile's counter handling. |
| D | Mode 10 uses AES-CCM. The receiver must verify the authentication tag before accepting protected data. |
| C | Mode 13 uses TLS in a bidirectional context. Check the meter and collector declarations when the deployment requires it. |

Record the profile and key version in the meter inventory. Provision keys from the meter operator into the decoder's restricted configuration, with an explicit mapping from the full meter identity. On a verification failure, retain a diagnostic reason and suppress the reading. A key rotation, a changed radio head and a wrong model profile can all first show up as “stopped reporting”, even while the link layer continues accepting frames. [OMS Volume 2, sections 9.1–9.3](https://oms-group.org/wp-content/uploads/2024/10/OMS-Spec_Vol2_Primary_v501_01.pdf)

The one-byte transport access number in section 8 wraps after 256 different values. The same number can also recur in repeated transmissions. Use the dedicated security counters and validation rules required by the profile. For storage retries use a stable observation identifier assigned by the gateway. Those counters and identifiers solve different problems. Limit access to raw or decrypted captures as well as keys, since meter identifiers, timestamps and consumption histories can identify an installation.

## 10. Bring up the receiver on Linux

Choose the interface by the evidence you need. A USB meter adapter with its own modem is convenient for unattended collection. An SDR can show the spectrum and lets you revisit an I/Q file after the bench is gone. A bare transceiver gives control over the receiver settings and puts FIFO service deadlines on the board. These are three different host interfaces even when all three tune to the same frequency.

### USB meter adapter

Below, the example adapter is an IMST iU891A with suitable firmware. On the board, identify its serial symlink and check which account can open it. The commands in this section are hardware examples.

```bash
lsusb
ls -l /dev/serial/by-id/
journalctl -k -b --no-pager | tail -n 40
```

Unplug and reconnect just the test adapter and compare the two listings. Select its stable path in `/dev/serial/by-id/` and substitute it below. If identical adapters lack individual serial numbers, use a documented USB port path and label the port. In production, give the service account access to the selected device through the distribution's serial group or a scoped udev rule. Check that only one process has the port open. An interactive decoder competing with the service can split the byte stream between readers.

```bash
# On a board where the service is stopped and this adapter is yours to test
meter_port=/dev/serial/by-id/REPLACE_WITH_YOUR_RECEIVER
udevadm info --query=property --name="$meter_port"
wmbusmeters --listdrivers=iperl
wmbusmeters --format=json "${meter_port}:iu891a:c1,t1" bench iperl 00123456 NOKEY
```

The ID and `NOKEY` select the **plaintext test unit**. Substitute the commissioned identity and use a protected meter configuration for a keyed unit. The running process waits for an uplink, so allow several device reporting intervals. A quiet terminal after filtering by meter ID is ambiguous. Compare the adapter's frame count, selected mode and configured ID before moving the antenna. [wmbusmeters 3.0.0 device syntax](https://github.com/wmbusmeters/wmbusmeters/blob/3.0.0/README.md)

For a service installation, the same choices can be placed in the following files. This example assumes the service package has created the output directory and given its service user write access. Set the actual adapter path before starting it.

```ini
# /etc/wmbusmeters.conf
device=/dev/serial/by-id/REPLACE_WITH_YOUR_RECEIVER:iu891a:c1,t1
format=json
logtelegrams=false
meterfiles=/var/lib/wmbusmeters/meter_readings
meterfilesaction=overwrite
meterfilesnaming=name
```

```ini
# /etc/wmbusmeters.d/bench
name=bench
driver=iperl
id=00123456
key=NOKEY
```

With `meterfilesaction=overwrite`, the named file gives the last decoded reading. It is useful for checking whether the service and interactive session agree. A historical collector needs an append-only stream or a durable queue. Give keyed meter files read access only to the provisioning account and decoder service. A service with a different serial group or different permissions on the output directory can work from your login and fail at boot.

### SDR on the bench

For a sensor with a documented `rtl_433` decoder, test the demodulator against a short recording of your own sensor. An I/Q file has no inherent tuning, sample-rate or format metadata. The commands below assume an RTL-SDR, a 433.92 MHz bench sensor, interleaved unsigned 8-bit I and Q, and 250,000 complex samples/s. They save about 10 seconds (5 MB). Pick a capture window that includes an expected transmission or a manual measurement on your sensor.

```bash
rtl_sdr -f 433920000 -s 250000 -n 2500000 bench_433.92M_250k.cu8
rtl_433 -r bench_433.92M_250k.cu8 -f 433920000 -s 250000 -F json
```

The first command tunes the physical receiver. The second reads saved samples. Changing its frequency label cannot recover a signal outside the bandwidth originally recorded. If the output is empty, check for a burst in the file, then check your model and decoder enablement in the installed `rtl_433 -R help` output. Select that protocol number with `-R` when isolating the test. USB sample loss, gain set too high, an unsupported sensor revision and a temperature sensor that only transmits once a minute can all look like “no decoder output”. [rtl_433 options and file formats](https://github.com/merbanan/rtl_433) · [Osmocom RTL-SDR](https://osmocom.org/projects/rtl-sdr/wiki)

For Wireless M-Bus the decoder also needs the correct mode, symbol coding and frame format. A dedicated adapter provides telegrams directly. A supported SDR backend, such as `rtlwmbus` in wmbusmeters, adds an I/Q capture and demodulation process. Record which process supplies RSSI and its units. An uncalibrated SDR level in dBFS and a receiver-reported level in dBm cannot share a dBm dashboard axis.

### Bare SPI packet radio

On a board with a CC1101-class transceiver, start with power, reset sequencing, oscillator frequency, chip-select timing and a repeatable register read. Verify the SPI mode and bus voltage against that particular module. The kernel's SPI device inventory helps distinguish a missing device-tree entry from a radio that is present but misconfigured. On a board exposing spidev, a single `SPI_IOC_MESSAGE` can keep CS asserted across the command and response. Separate `write()` and `read()` calls normally release CS between operations. SPI has no device-level acknowledgement, so a successful syscall can still return all ones from an undriven MISO line. [Linux spidev userspace API](https://docs.kernel.org/spi/spidev.html)

```bash
ls /sys/bus/spi/devices/
ls -l /dev/spidev*
```

Next read back the effective modem settings, including the actual crystal assumption, frequency word, channel bandwidth, rate, sync detector, CRC handling and packet-length mode. Map a radio event output to the board's interrupt pin and count FIFO overflows. If the service threshold leaves 32 bytes free at a FIFO input rate of 100 kbit/s, the remaining space fills in about **2.56 ms**. Verify the actual FIFO byte rate after any hardware line decoding. A Python process that works while the desktop is idle can miss that deadline during flash I/O. A radio MCU or kernel driver can drain the FIFO and pass whole frames with status to user space. [TI CC1101 packet handling and FIFO](https://www.ti.com/lit/ds/symlink/cc1101.pdf)

## 11. Run the meter decoder without a radio

Run this on the laptop first. It tests the host-side bytes, driver selection, ID filtering and unit conversion. The only radio-specific artifact it consumes is the invented hex fixture from section 8. Use the `wmbusmeters` binary from release 3.0.0 to reproduce the output. With a package installation, run `wmbusmeters --version` to record what you used. These build commands assume a fresh directory on a Debian/Ubuntu-like machine with Git installed.

```bash
sudo apt-get install build-essential pkg-config libxml2-dev librtlsdr-dev libusb-1.0-0-dev
git clone --depth 1 --branch 3.0.0 https://github.com/wmbusmeters/wmbusmeters.git
cd wmbusmeters
./configure
make -j2
export PATH="$PWD/build:$PATH"
```

The binary can run from the build tree. Use a scratch directory for the following examples. First ask the analyzer for field boundaries and then use the normal meter-reading path to create one JSON observation.

```bash
telegram=1444AE4C5634120068077A2A000000041340E20100
wmbusmeters --analyze=iperl "$telegram"
wmbusmeters --format=json "$telegram" bench iperl 00123456 NOKEY > reading.json
python3 -m json.tool reading.json
```

Look for `id` equal to `"00123456"`, `meter` equal to `"iperl"` and `total_m3` equal to `123.456`. The analyzer should place the DIF at byte 15, VIF at byte 16 and four data bytes beginning at byte 17. The JSON `timestamp` changes each run because the host processed the fixture at a different time. This telegram contains no measurement timestamp.

Use assertions on the fields that the fixture actually fixes. This makes a convenient check after changing CPU architecture, upgrading the decoder or switching how the module frames bytes over USB.

```bash
python3 - <<'PY'
import json
from decimal import Decimal
from pathlib import Path

reading = json.loads(Path("reading.json").read_text(), parse_float=Decimal)
assert reading["id"] == "00123456"
assert reading["meter"] == "iperl"
assert reading["total_m3"] == Decimal("123.456")
print("00123456: 123456 L")
PY
```

Now try the ID filter with `00123457` in the normal decode command. You should get zero readings for that fixture. If the correct ID gives a reading offline while the live service stays quiet, the database and host decoder already have a good reference. Compare the bytes coming from the real adapter with the input contract. An I/Q file, a vendor USB envelope, an on-air frame containing block CRCs, and the CRC-stripped hex used here each begin at a different stage. [Tagged decoder source and usage](https://github.com/wmbusmeters/wmbusmeters/tree/3.0.0)

## 12. Store readings and handle retries

A water register is a cumulative total. Adding every received total produces a convincing but meaningless graph. Store the value with its unit, meter identity, source and time. Compute interval consumption by differencing compatible totals from the same meter installation. A missed transmission can still leave you with the correct daily change and less information about when the water was used.

There are two distinct kinds of duplication. The same gateway can retry delivery of one saved observation after a network outage. Two gateways can also hear the same RF burst and produce two real observations. Give a queued observation an ID at capture time and reuse that ID every time the queue forwards it. Keep the receiver metadata from both gateways for RF diagnostics. At the application layer, prefer a meter-provided reading time and register identity when available. Neither a repeated volume nor a one-byte access number can uniquely identify a physical reading over the life of a meter.

### A local SQLite example

Save the following as `store_reading.py` next to `reading.json`. It models a queue consumer for the one water meter on the bench. The first argument identifies the receiver. The second is the observation ID the queue assigned **once**. The third is the saved JSON from section 11. The bench database stores whole litres, which matches the resolution of this register. A meter reporting finer resolution needs a corresponding integer unit or a decimal representation.

```python
import json
import sqlite3
import sys
from datetime import datetime
from decimal import Decimal
from pathlib import Path

receiver, observation, filename = sys.argv[1:]
reading = json.loads(Path(filename).read_text(), parse_float=Decimal)
if (reading["meter"], reading["id"]) != ("iperl", "00123456"):
    raise ValueError("unexpected meter on the bench input")

litres = Decimal(reading["total_m3"]) * 1000
if not litres.is_finite() or litres < 0 or litres != litres.to_integral_value():
    raise ValueError("expected a nonnegative whole-litre register")
received_at = reading["timestamp"]
# The decoder emits UTC to the second for this input.
datetime.strptime(received_at, "%Y-%m-%dT%H:%M:%SZ")

row = (receiver, observation, reading["id"], received_at, int(litres))
with sqlite3.connect("meter.sqlite") as db:
    db.execute("""
        CREATE TABLE IF NOT EXISTS observations (
            receiver TEXT NOT NULL,
            observation TEXT NOT NULL,
            meter_id TEXT NOT NULL,
            received_at TEXT NOT NULL,
            litres INTEGER NOT NULL,
            PRIMARY KEY (receiver, observation)
        )
    """)
    db.execute("""
        INSERT INTO observations VALUES (?, ?, ?, ?, ?)
        ON CONFLICT (receiver, observation) DO NOTHING
    """, row)
    saved = db.execute("""
        SELECT meter_id, received_at, litres FROM observations
        WHERE receiver = ? AND observation = ?
    """, row[:2]).fetchone()
    if saved != row[2:]:
        raise ValueError("observation ID reused for a different reading")
```

Start with an empty bench database. The two invocations deliver the same saved observation.

```bash
python3 store_reading.py gateway-a bench-0001 reading.json
python3 store_reading.py gateway-a bench-0001 reading.json
python3 - <<'PY'
import sqlite3

with sqlite3.connect("meter.sqlite") as db:
    print(db.execute("SELECT meter_id, litres, count(*) FROM observations "
                     "GROUP BY meter_id, litres").fetchall())
PY
```

The query should return `[('00123456', 123456, 1)]`. Generate a fresh JSON file with a new reception time and it is a different observation. The conflict check also catches a gateway that restarts its queue counter and assigns an old ID to unrelated data. For a fleet, use a durable observation identifier, include the full commissioned meter identity and installation history, and store the decoder version alongside the reading.

### From two totals to one interval

Suppose a consistent register reads 123456 L at 09:00 and 123481 L at 09:15. The interval used 25 L, giving a **mean** flow of 100 L/h over those 15 minutes. That calculation cannot tell whether a tap ran for one minute or fifteen. If only gateway times exist, repeated transmissions and buffering can move the apparent interval boundaries. Label the timestamps you use. Keep a missing interval distinguishable from a measured zero.

A later reading of 8 L from a newly installed meter is a change of series. Retain the old installation's final total and start a fresh baseline. Within one installation, a decreasing counter may indicate a reset, rollover, reordered reports or a register with a different tariff or storage period. Apply a rollover correction only when the modulus and device behavior are documented. Late arrivals can be kept as observations while derived aggregates for their time interval are recomputed.

## 13. Commissioning and field measurements

### Give the bench a denominator

Start with a known transmitting peer. Send or schedule a known number of distinct reports from that peer and count matching valid frames at the receiver. During a conducted test, count the transmitter's successful **radio transmissions**, including their sequence numbers. A host's attempts to enqueue messages can exceed what the radio actually sent. For a closed commercial meter, you may only know the nominal reporting interval. Label the resulting estimate accordingly.

Suppose 1000 distinct reports went out, the adapter accepted 970 distinct messages from that meter, the application decoded 968 of those, and the store committed 965. Link delivery was **97.0%**. Conditional decoder yield was **968/970 = 99.79%**. End-to-end delivery was **96.5%**. Track all three, otherwise a storage outage can send you to the roof to replace an antenna. Count duplicates separately and compare over the same time window, allowing delayed deliveries to drain.

For repeated transmissions, the chance of at least one success in `n` independent attempts with single-attempt delivery probability `p` is `1 − (1 − p)^n`. For three attempts with `p = 0.8` it is 99.2%. All three copies can disappear together behind a closed steel door or under sustained interference. Report the measured distribution of **time to the next usable reading**, especially its worst gaps, alongside packet delivery. That is the quantity a customer waiting for a daily read experiences.

### Site survey

1. Pick one known-good meter and one reference receiver. At the bench, record firmware, selected mode, antenna, enclosure state, power supply and a decoded reference value. Establish how often the meter updates its register and how often it broadcasts it.
2. Move the meter to its intended position with its cover and cabinet fitted. At the collector, record expected opportunities, valid frames, longest gap and RSSI distribution for successful frames. Make a second run covering an ordinary period of building activity.
3. Change one variable at a time. Raise or rotate the receive antenna, move the USB cable away from a switching supply, or temporarily operate the receiver on a quiet supply. Log the change time so results can be paired. A/B tests are more informative than two peak RSSI values taken on different days.
4. Put the installation back in its operating state. Close the meter pit lid, enable the gateway's normal CPU and network workloads and run with the enclosure closed. Record delivery and freshness for the trial period along with weather or site changes relevant to that location.
5. Disconnect backhaul for one reporting cycle, then restore it. Check the local queue count, the oldest buffered event, and whether draining the queue preserves original reception time and observation ID. Reboot the collector and repeat with the service account.

For each site, keep the meter ID and location in the deployment inventory and use an installation alias in shared test reports. Include the conditions someone will need to repeat the measurement.

| Site field | Example entry |
|---|---|
| Installed equipment | Basement bench meter, C1 uplink, antenna inside closed cabinet, collector on landing |
| Test conditions | 09:00–12:00 UTC, installed power supply, ordinary network load |
| Observation window | Number of reports scheduled, how that number was obtained, number heard and decoded |
| RF and service quality | Median/lower-tail RSSI of valid frames, longest gap, age of last decoded total |
| Host state | Decoder and radio firmware versions, USB reconnects, clock sync, queue high-water mark |

### Production checks

Save the radio configuration and version used for the reference hardware. An end-of-line test can compare synthesizer offset and packet acceptance at two specified receive levels, one comfortably strong and one close to the product's required sensitivity. Also measure supply current in sleep, TX and any scheduled RX window. A board with the wrong matching components may still exchange packets across a workbench at full power.

For a new transmitter, plan separate measurements for output power, occupied bandwidth, unwanted emissions, access timing and behavior over supply and temperature. Include the production antenna and cable, host emissions and worst-case software traffic. The applicable product standard depends on region and equipment category. In Europe, EN 300 220-2 gives methods and requirements for non-specific SRD equipment within its scope. Check the applicable standard and current Official Journal citation for the product under assessment. [ETSI EN 300 220-2 V3.3.1](https://www.etsi.org/deliver/etsi_en/300200_300299/30022002/03.03.01_60/en_30022002v030301p.pdf)

## 14. Troubleshooting by symptom

| What you see | First check | What the result tells you |
|---|---|---|
| Adapter absent after boot | Compare `lsusb`, kernel messages and the serial symlink before and after a reconnect. | No USB enumeration points to power, cable or USB host. USB present with no expected port points to the device type, driver or firmware. |
| Interactive command works, service stays quiet | Check the exact configured path, service user, device access, configured meter ID and last decoder error. | A stable path and a successful read as the service user narrow it to service configuration or output permissions. |
| SDR waterfall has a strong burst, packet count stays zero | Verify centre frequency, offset, symbol rate, line code, sync and decoder mode. Reduce gain if clipping is visible. | RF energy alone cannot identify the protocol. Start with the transmitting peer's known settings. |
| Proprietary FSK radios agree on frequency but never deliver payloads | Compare sync word length, on-air bit order, inversion, whitening, fixed/variable length and CRC parameters. | A sync interrupt with CRC failures puts the next measurement after demodulation. A sync interrupt with FIFO overflow points to host service latency. |
| Meter telegrams arrive, `total_m3` is missing | Run the offline fixture, then inspect the installed meter's CI, protection mode, selected driver and record storage number. | A different telegram type may contain alarms, historical data or a compact format. Treat a missing field as missing data. |
| Totals differ by exactly 1000× | Inspect VIF, output field suffix and the database unit. Trace one register from bytes to litres. | Applying a litres-to-m³ conversion twice gives a stable but wrong number. |
| Fixed gateway misses bursts a handheld sees | Compare both collectors at the same location and orientation over the same time window, then swap antennas where compatible. | A problem that follows the antenna points to placement, loss or matching. A problem that follows the board suggests sensitivity, interference or receiver configuration. |
| Packet delivery falls when another radio or USB device starts | Repeat with fixed wanted-signal level and normal traffic on each interface separately. Log overflow counts and RSSI. | Host overruns, supply noise and RF front-end blocking require different fixes. |
| Register is flat for a day | Compare last reception, last successful decode, last observation saved and last value change. | Repeated equal values can be genuine. A stale last-seen timestamp indicates a different failure from steady consumption of zero. |
| Daily consumption jumps after an outage | Read the original observation times, units, queue IDs and meter replacement history. | Duplicated deliveries, reordered totals or differencing across a new meter can each create a jump. |

For a proprietary packet-link fault, a **golden packet** helps both teams reproduce it. For one application payload, record its bytes, the corresponding radio FIFO contents and the bit sequence the test receiver expects after sync. Include one payload containing both `00` and `FF` and a second with a varying pattern. A receiver that accepts a symmetric test word such as `A5` can still have its on-air bit order reversed. A word such as `96` becomes `69` under bit reversal and makes the error visible. Record which fields the radio inserts or discards, in particular the length byte, CRC bytes and appended RSSI/status. A logic analyzer on SPI shows what the host supplied. Only a reference receiver or demodulated recording can show what crossed the air.

For a failing installation, save the board and adapter versions, selected profile, a reference fixture result and counts at each boundary. A field report can say “The adapter accepted 94 of 100 scheduled reports from the bench peer, the decoder produced 94 readings, and the database has 93 distinct observations after the queue drained.”

## References

| When you need to know… | Start here |
|---|---|
| Which radio-mode parameters to compare and what a measured packet error rate refers to | [TI AN121, Wireless M-Bus on CC112x/CC120x](https://www.ti.com/lit/an/swra423/swra423.pdf) |
| Which bytes the radio handles, how its FIFO works and how to qualify sensitivity figures | [TI CC1101 data sheet](https://www.ti.com/lit/ds/symlink/cc1101.pdf) and [TI AN067, format A blocks](https://www.ti.com/lit/an/swra234a/swra234a.pdf) |
| How OMS profiles fit together and where example messages are published | [OMS specifications, Volume 2 and Annex N](https://oms-group.org/en/specification/) |
| How to read variable-length application records | [M-Bus application-layer documentation](https://m-bus.com/documentation-wired/06-application-layer) |
| What a Linux decoder accepts at its input | [wmbusmeters 3.0.0](https://github.com/wmbusmeters/wmbusmeters/tree/3.0.0) and [rtl_433](https://github.com/merbanan/rtl_433) |
| How to check a particular spectrum rule | [EU SRD decision](https://eur-lex.europa.eu/eli/dec_impl/2025/105/oj/eng), [Arcep frequency portal](https://www.arcep.fr/la-regulation/grands-dossiers-reseaux-mobiles/le-guichet-start-up-et-innovation/le-portail-bandes-libres.html), and US [§15.247](https://www.ecfr.gov/current/title-47/chapter-I/subchapter-A/part-15/subpart-C/section-15.247) and [§15.249](https://www.ecfr.gov/current/title-47/chapter-I/subchapter-A/part-15/subpart-C/section-15.249) |

---

Version 1 · 2026-11-28
