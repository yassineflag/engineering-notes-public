# Sub-GHz Wireless for Embedded Linux Engineers

A water meter in a basement sends a few bytes every few minutes. Upstairs, a Linux gateway has to answer three questions. Did the radio receive the whole frame? Does it belong to the meter installed downstairs? What volume and time should the database record? A green LED on the receiver answers none of them. This note follows one reading from antenna to database and shows where to put a test at each step.

The radio sections also apply to battery sensors and proprietary packet links. They cover OOK and FSK, channel bandwidth, crystal error, antennas, airtime and shared-channel capacity. The metering sections use European Wireless M-Bus (wM-Bus) and the Open Metering System (OMS) as a worked example. LoRa has its own [LoRa and LoRaWAN note](../lora/lora_v1_2026-11-22.md).

**Assumptions**

- A Debian/Ubuntu-like Linux board with USB, a development laptop and a meter or meter simulator you manage. The offline examples need no radio.
- The field example is a fixed collector in France. Frequency tables refer to named regional rules. The radio calculations use explicitly stated assumptions.
- The example meter identifier, readings and timestamps are invented. Use the model, radio mode, telegram profile and key supplied for the unit you commission.

## 1. Choosing the radio and the protocol

Sub-GHz means a carrier frequency below 1 GHz. Two devices marked “868 MHz” can occupy the same channel while being unable to exchange a single byte. To pick a receiver, first identify the regional band, the physical layer (modulation, chip rate and coding), the link protocol (framing and access to the channel), and the application profile (what the bytes mean). A programmable transceiver may support the first two and leave the rest to firmware.

| Link | What crosses the air | What Linux receives | Good starting point |
|---|---|---|---|
| OOK weather sensor | Bursts whose pulse timing encodes the sensor word | I/Q samples from an SDR, or decoded events from a receiver | Look up the exact model and decoder. Products with the same enclosure can have different radios. |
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
| Collector | USB Wireless M-Bus receiver supporting the selected uplink mode | A valid link frame for the installed meter, with time and receiver identity. RSSI is useful when the adapter provides it. |
| Gateway | Linux board with persistent storage and a synchronized clock | A decoded total, its unit, the time the gateway heard it, and any device-supplied measurement time. |
| Reference input | A single known plaintext telegram in hex | The same meter ID and volume on every offline run, including on a machine with nothing plugged into USB. |

Keep an example at more than one boundary. An I/Q recording exercises tuning, demodulation and framing. A CRC-checked telegram exercises the meter decoder. A decoded JSON line exercises the storage service. During a gateway upgrade, these fixtures localize a regression in minutes. Stripping off receiver headers or link CRCs changes what a fixture can test, so write down the format at the time you save it.
