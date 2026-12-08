# Remote Controls, Rolling Codes and Wireless Keyboards

This note covers three device classes that show what happens when a proprietary radio link carries something that matters, and that a Linux engineer meets in a security review or with an SDR on the desk:

- **Fixed-code remotes:** EV1527 and PT2262 encoders at 433.92 MHz, and why a recording is the key.
- **Rolling codes:** KeeLoq, its counter windows, RollJam, resynchronization attacks and the cryptanalysis of the cipher and its manufacturer keys.
- **Wireless keyboards and mice:** from unencrypted keystrokes to MouseJack and the Unifying findings, and what to do from Linux with fwupd and Solaar.
- **Lessons** for anybody designing their own link.

It is one of the protocol notes of [Proprietary ISM Radios for Embedded Linux Engineers](../proprietary-ism-radios_v1.1_2026-12-07.md), whose section 8 designs a link that avoids these mistakes. The radios behind the keyboards are in the [nRF24L01+ and ESB note](../nrf24-esb/nrf24-esb_v1_2026-12-07.md); receiving OOK remotes with an SDR is in the [SDR note](../../../hardware/sdr/sdr_v1.1_2026-12-08.md).

**Conventions:** as in the overview. `$` is a shell on the dev laptop, `#` a root shell on the board. Bytes are written in hexadecimal without a prefix in frames and with `0x` in prose. **Normative** values come from a regulation, a standard or a vendor's specification or data sheet; **Rule of thumb** marks empirical values; **Vendor-dependent** or **firmware-dependent** marks behavior that varies between chips and firmware; **Illustrative** marks a file, script or output that shows the shape of a solution and needs adapting.

**Verification status:** nothing in this note was run for it. No source was downloaded, nothing was built, no remote, receiver, keyboard or SDR was used, nothing was transmitted. Values follow the encoder data sheets and the published security research cited in the references, as known in December 2026. Commands, code and outputs are generic, untested examples, abridged.

**The rule about other people's devices.** Recording and replaying remotes, sniffing keyboards and injecting keystrokes are described so you can assess **your own** equipment; doing it to devices you don't own or administer is illegal in most countries, and jamming is illegal everywhere.

## Table of contents

- [1. Fixed-code remotes](#1-fixed-code-remotes)
- [2. Rolling codes: KeeLoq and what followed](#2-rolling-codes-keeloq-and-what-followed)
- [3. Wireless keyboards and mice](#3-wireless-keyboards-and-mice)
- [4. Lessons for your own designs](#4-lessons-for-your-own-designs)
- [References](#references)

---

## 1. Fixed-code remotes

The cheapest 433.92 MHz remotes (sockets, gates, doorbells, alarm sensors) use encoder chips such as the **EV1527** or the older **PT2262** with OOK:

- **EV1527:** a 20-bit ID programmed at the factory plus 4 data bits (the buttons), preceded by a sync pulse. Each bit is a pulse and a gap in a 1:3 or 3:1 ratio (a `0` is short high and long low, a `1` long high and short low), with a basic period of a few hundred microseconds set by a resistor. The word repeats for as long as the button is held.
- **PT2262:** address pins wired to high, low or floating (three states), so 8 address pins give 3⁸ = 6561 codes; often set with DIP switches or solder pads, often left at the factory default.

The code never changes. **A recording is the key**: any SDR replays it, and with 6561 or even 2²⁰ codes, trying them all over the air is a matter of minutes to hours. `rtl_433` decodes most of these (see the [SDR note](../../../hardware/sdr/sdr_v1.1_2026-12-08.md) and the [sub-GHz note](../../sub-ghz-metering/sub-ghz-wireless_v1_2026-11-28.md#sdr-on-the-bench)). Use them for doorbells and sockets, not for doors.

---

## 2. Rolling codes: KeeLoq and what followed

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

Modern rolling-code chips use AES and longer counters, and car keys moved to two-way challenge-response, then to UWB distance bounding against relay attacks (see the [UWB note](../../uwb/uwb_v1_2026-11-26.md)).

---

## 3. Wireless keyboards and mice

Many 2.4 GHz keyboards and mice of the 2000s and 2010s were built on nRF24L01+-class radios and the nRF24LU1+ USB receiver (an nRF24 with an 8051 and USB), running ESB-derived protocols; Logitech **Unifying** (up to 6 devices on one receiver) is the best known. Their history is a list of what goes wrong:

| Year | Finding | Cause |
|---|---|---|
| 2009 to 2010 | Keystrokes of 27 MHz keyboards, then of 2.4 GHz Microsoft keyboards decoded (KeyKeriki, Dreamlab) | No encryption, or XOR with the device address |
| 2011 | Promiscuous sniffing of the nRF24L01+ (Travis Goodspeed) | Not a vulnerability: a trick that lets a cheap radio see unknown ESB addresses ([nRF24 note, section 5](../nrf24-esb/nrf24-esb_v1_2026-12-07.md#5-sniffing-esb-and-testing-the-link)) |
| 2015 | KeySweeper: a phone charger that logs Microsoft keyboard keystrokes (Samy Kamkar) | Same as above |
| 2016 | **MouseJack** (Bastille): keystroke injection into receivers of many brands, from about 100 m with a USB dongle; forced pairing of a new device | Mice sent unencrypted packets, and receivers accepted unencrypted keyboard packets on a mouse's address |
| 2016 | **KeySniffer** (Bastille): cheap keyboards sending keystrokes in clear | No encryption at all |
| 2019 | Unifying key extraction from a recorded pairing, and injection on encrypted devices (Marcus Mengs and others) | Pairing that exposes the key material on the air; weak handling of encrypted reports |

Fixes and what to do from Linux:
- Unifying receivers with Nordic chips can be updated. **fwupd** knows them: `fwupdmgr get-devices` lists the receiver and its firmware, `fwupdmgr update` installs fixes from LVFS. Receivers built on other chips couldn't be updated: replace them.
- The kernel's `hid-logitech-dj` and `hid-logitech-hidpp` drivers expose the receiver and its paired devices; **Solaar** shows them, pairs and unpairs, and warns about receivers with old firmware. Unpair devices that are no longer used.
- Logitech's newer **Bolt** receivers use Bluetooth LE with security; Bluetooth keyboards with LE Secure Connections pairing ([Bluetooth note](../../bluetooth/bluetooth_v1_2026-11-21.md)) or a cable are the choice for an administrator's desk.
- In an audit, a 2.4 GHz HID receiver is a USB keyboard that anybody within range may be able to type on: treat unknown receivers on servers and kiosks as findings.

---

## 4. Lessons for your own designs

The same mistakes recur in every device class of this note, and the [overview's section 8](../proprietary-ism-radios_v1.1_2026-12-07.md#8-securing-a-proprietary-link) turns them into a design:

| Mistake | Seen in | Instead |
|---|---|---|
| The code or the address is the credential | Fixed-code remotes, unencrypted mice and keyboards | A MIC computed with a key nobody can record |
| A counter without a time limit | Rolling codes and RollJam | Challenge-response, or codes that expire within seconds |
| Generous resynchronization | RollBack | Resynchronize only after an authenticated exchange |
| One secret for a whole product line | KeeLoq manufacturer keys | Keys diversified per device |
| Keys sent over the air at pairing | Unifying pairing, Z-Wave S0 | Keys provisioned by wire or proximity, or an authenticated key exchange |
| A receiver that accepts what the device type shouldn't send | MouseJack | Check the device class of every packet |
| Firmware that can't be updated | Receivers on non-updatable chips | An update path designed in from the start |

**Regulation:** remote controls in the US transmit under 47 CFR §15.231 (periodic operation); European 433.92 MHz remotes under the SRD rules. Both are summarized in the [overview's section 4](../proprietary-ism-radios_v1.1_2026-12-07.md#4-bands-and-rules-24-ghz-sub-ghz-and-remote-controls).

---

## References

- Microchip HCS301 data sheet (KeeLoq)
- Samy Kamkar, *Drive It Like You Hacked It* (DEF CON 23, 2015: RollJam), and KeySweeper (2015)
- Thomas Eisenbarth, Timo Kasper, Amir Moradi, Christof Paar, Mahmoud Salmasizadeh, Mohammad T. Manzuri Shalmani, *On the Power of Power Analysis in the Real World: A Complete Break of the KeeLoq Code Hopping Scheme* (CRYPTO 2008)
- Sebastiaan Indesteege, Nathan Keller, Orr Dunkelman, Eli Biham, Bart Preneel, *A Practical Attack on KeeLoq* (EUROCRYPT 2008)
- Travis Goodspeed, *Promiscuity is the nRF24L01+'s Duty* (blog post, 2011)
- Bastille Networks, *MouseJack* and *KeySniffer* advisories and white papers (2016)
- Marcus Mengs, Logitech Unifying vulnerabilities (2019, the "MouseJack follow-ups")
- Solaar: <https://pwr-solaar.github.io/Solaar/>; fwupd and LVFS: <https://fwupd.org>; rtl_433: <https://github.com/merbanan/rtl_433>

---

Version 1 · 2026-12-07
