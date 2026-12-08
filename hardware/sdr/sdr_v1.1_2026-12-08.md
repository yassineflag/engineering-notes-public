# Software-Defined Radio: Theory, Hardware and GNU Radio

A software-defined radio (SDR) turns a slice of the radio spectrum into a stream of numbers, IQ samples, and leaves the rest of the radio to software: filtering, demodulation, decoding, and the reverse path for transmission. This note covers what happens between the antenna and those samples, what the samples mean, and the signal processing that turns them back into audio and bits. It compares SDR hardware from 30 € RTL-SDR dongles to USRPs, then builds receivers and transmitters with command-line tools and GNU Radio. The example device is a HackRF One on a Debian host; the RTL-SDR (receive only, cheap) and the ADALM-Pluto (full duplex) are the points of comparison.

The protocol notes ([Wi-Fi](../../wireless-protocols-and-connectivity/wifi/wifi_v1_2026-11-01.md), [cellular](../../wireless-protocols-and-connectivity/cellular/cellular_v1_2026-11-02.md)) describe what a radio sends; this note is about the tools that let you see it and generate it. Part 1 gives the theory the rest relies on: sampling, complex baseband, filters, the FFT, noise and sensitivity, modulation and synchronization, each with a short example in NumPy or GNU Radio.

**Assumptions:**
- The SDR is a HackRF One (hardware revision r9 or older), with firmware and host tools from release v2026.01.3. It is driven over USB from an x86_64 laptop running Debian 13 (trixie), with GNU Radio 3.10 from the Debian packages.
- The receive-only comparison is an RTL-SDR Blog V4; the full-duplex comparison is an ADALM-Pluto with firmware v0.39.
- Frequencies of local transmitters (an FM station, a 433 MHz sensor, LTE cells) are placeholders: use the ones around you.
- Regulations are given for the EU and the US. They change, and other regions differ.

**Conventions:**
- `$` is a shell on the host.
- Serial numbers, levels and rates in sample outputs are placeholders: yours differ.
- Hardware figures (TX power, frequency accuracy, practical USB rates, prices) are orders of magnitude from vendor documentation; they vary between units and revisions.

**Versions** current in November 2026: HackRF release v2026.01.3 (also packaged by Debian), GNU Radio 3.10.12.0 in Debian, GNU Radio 4.0 at its third release candidate (October 2026), Pluto firmware v0.39.

**How to read it:**
- **To learn:** Parts 1 to 4 in order. They go from "what is an IQ sample" to a working FM receiver and a decoder for a 433 MHz sensor.
- **For the theory only:** Part 1.
- **To choose hardware and antennas:** Part 2.
- **For a first signal in ten minutes:** sections 14 and 15, or the RTL-SDR commands of section 10.
- **To build with GNU Radio:** Part 4.
- **To drive an SDR from your own program:** Part 5.
- **To find a command:** section 28.
- **When it doesn't work:** section 29.

## Table of contents

**Part 1: Theory**

- [1. The mental model: from the antenna to IQ samples](#1-the-mental-model-from-the-antenna-to-iq-samples)
- [2. Sampling: Nyquist, aliasing and quantization](#2-sampling-nyquist-aliasing-and-quantization)
- [3. Complex baseband: what an IQ sample means](#3-complex-baseband-what-an-iq-sample-means)
- [4. Filters, decimation and resampling](#4-filters-decimation-and-resampling)
- [5. The spectrum: FFT, windows and resolution](#5-the-spectrum-fft-windows-and-resolution)
- [6. Power, noise and sensitivity](#6-power-noise-and-sensitivity)
- [7. Modulation: what the receiver has to undo](#7-modulation-what-the-receiver-has-to-undo)
- [8. Synchronization: frequency, timing and frames](#8-synchronization-frequency-timing-and-frames)

**Part 2: Hardware**

- [9. SDR hardware compared: from cheap dongles to lab transceivers](#9-sdr-hardware-compared-from-cheap-dongles-to-lab-transceivers)
- [10. The RTL-SDR: the cheap receiver to start with](#10-the-rtl-sdr-the-cheap-receiver-to-start-with)
- [11. Inside the HackRF One](#11-inside-the-hackrf-one)
- [12. Antennas, filters and amplifiers](#12-antennas-filters-and-amplifiers)

**Part 3: First steps**

- [13. The example setup: hardware, software, signals and rules](#13-the-example-setup-hardware-software-signals-and-rules)
- [14. Installing the host software and updating the firmware](#14-installing-the-host-software-and-updating-the-firmware)
- [15. First reception with the command-line tools](#15-first-reception-with-the-command-line-tools)
- [16. Gain, overload and calibration](#16-gain-overload-and-calibration)

**Part 4: GNU Radio**

- [17. GNU Radio concepts: flowgraphs, blocks, streams, tags and messages](#17-gnu-radio-concepts-flowgraphs-blocks-streams-tags-and-messages)
- [18. A first flowgraph: an FM broadcast receiver](#18-a-first-flowgraph-an-fm-broadcast-receiver)
- [19. More receivers: AM airband and narrowband FM](#19-more-receivers-am-airband-and-narrowband-fm)
- [20. Recordings: file formats, SigMF and offline processing](#20-recordings-file-formats-sigmf-and-offline-processing)
- [21. Digital signals: decoding a 433 MHz sensor](#21-digital-signals-decoding-a-433-mhz-sensor)
- [22. Digital receivers: QPSK in simulation, FSK on the air](#22-digital-receivers-qpsk-in-simulation-fsk-on-the-air)
- [23. Writing your own blocks](#23-writing-your-own-blocks)
- [24. Transmitting safely and legally](#24-transmitting-safely-and-legally)

**Part 5: SDR in a system**

- [25. Drivers and APIs: libhackrf, SoapySDR, UHD and libiio](#25-drivers-and-apis-libhackrf-soapysdr-uhd-and-libiio)
- [26. Throughput, timing and synchronization](#26-throughput-timing-and-synchronization)
- [27. Applications: aircraft, sensors, satellites, GNSS and cellular](#27-applications-aircraft-sensors-satellites-gnss-and-cellular)

**Part 6: Reference**

- [28. Command cookbook](#28-command-cookbook)
- [29. Troubleshooting by symptom](#29-troubleshooting-by-symptom)
- [30. Not covered here](#30-not-covered-here)
- [References](#references)

## 1. The mental model: from the antenna to IQ samples

A conventional radio (a Wi-Fi chip, an FM receiver, a cellular modem) does its filtering, demodulation and decoding in dedicated hardware built for one standard. A **software-defined radio** keeps only the part that software can't do in analog hardware: filter, amplify, shift the frequency, and convert between analog and digital. Everything after the analog-to-digital converter (ADC) is code, so the same device can receive FM broadcast, aircraft transponders or an LTE cell, depending on the program that reads the samples.

**The receive chain:**

```
            analog, at RF                         analog, at baseband      digital
 antenna ─> RF filter ─> LNA ─> mixer ─────────> baseband filter ─> ADC ─> FPGA / MCU ─> USB ─> host
                                  ▲               (removes what       (I and Q)  (packing,           driver ─> application
                                  │                would alias)                   decimation)                  (GNU Radio)
                         local oscillator (LO) at fc,
                         locked to a reference clock
```

- The **LNA** (low-noise amplifier) raises weak signals above the noise of the stages after it.
- The **mixer** multiplies the signal by the **local oscillator** at the center frequency `fc`. The band around `fc` moves down to 0 Hz, which is called **baseband**.
- The **baseband filter** removes everything outside the band the ADC can represent (section 2).
- The **ADC** samples two signals, I and Q (below), at the **sample rate** `fs`.
- The device's FPGA or microcontroller packs the samples and sends them to the host over USB or Ethernet.

**The transmit chain** is the same in reverse: the host sends IQ samples, a DAC converts them to analog, the mixer moves them up to `fc`, and a power amplifier (PA) and a filter drive the antenna.

**Three receiver architectures:**

| Architecture | How | Usual artifacts | Examples |
|---|---|---|---|
| **Zero-IF** (direct conversion) | One mixer moves the band straight to 0 Hz | A spike at the center (DC offset, LO leakage); a mirror image from I/Q imbalance (section 16) | AD936x (Pluto, USRP B2xx, bladeRF 2.0), LMS7002M (LimeSDR), the MAX2837/MAX2839 stage of the HackRF |
| **Superheterodyne / low IF** | One or more mixers move the band to an intermediate frequency (IF), then a final step (often digital) brings it to 0 Hz | Images and spurs at frequencies set by the IF; usually a clean center | RTL-SDR (R820T/R828D tuner, low IF, digital downconversion in the RTL2832U), the HackRF's first mixer stage |
| **Direct sampling** | The ADC samples the RF signal itself; the downconversion is all digital | Aliases of strong signals from other Nyquist zones | RFSoC boards, many HF receivers, the RTL-SDR's HF direct-sampling mode |

**What the host receives.** A continuous stream of complex numbers, `fs` of them per second, describing the band from `fc - fs/2` to `fc + fs/2`. With the HackRF tuned to 100 MHz at 10 Msps (mega-samples per second), the stream covers 95 to 105 MHz. A transmitter at 101 MHz shows up as a component rotating at +1 MHz, and one at 99 MHz as a component rotating at -1 MHz.

**Why the samples are complex.** After a single mixer, 101 MHz and 99 MHz both land at 1 MHz: a real signal can't tell above `fc` from below `fc`. An SDR uses two mixers whose oscillators are 90° apart (cosine and sine) and samples both outputs: **I** (in phase) and **Q** (quadrature). The pair `I + jQ` is one complex sample, holding an amplitude and a phase, and the sign of the rotation tells the two sides of `fc` apart. Section 3 has the math.

**What the software does** with those samples, in order: shift the wanted signal to 0 Hz (multiply by a complex exponential), low-pass filter it, **decimate** (keep one sample in M to lower the rate), then demodulate and decode. Section 18 does exactly this for FM.

**Hardware limits are final.** Software can't recover what the front end never captured:

| Decided by the hardware | Decided by the software |
|---|---|
| Frequency range, tuning step, LO phase noise | Modulation, demodulation, decoding |
| Instantaneous bandwidth (the sample rate) | Channel selection inside that bandwidth |
| Noise figure (sensitivity) | Filtering, synchronization, equalization |
| Dynamic range: ADC bits, gain stages, filters (section 16) | Protocol logic, timing above the sample level |
| Clock accuracy and stability | Frequency correction (once the error is measured) |
| Half or full duplex, number of channels, TX power | What is transmitted |

## 2. Sampling: Nyquist, aliasing and quantization

**Real sampling.** An ADC that takes `fs` real samples per second represents frequencies from 0 to `fs/2`, the **Nyquist frequency**. A component above it doesn't disappear: it **folds** to `|f - k·fs|` for the integer `k` that brings it into `0` to `fs/2`. Sampled at 100 Msps, a signal at 70 MHz shows up at 30 MHz, indistinguishable from a real 30 MHz signal.

**Complex sampling.** An SDR samples I and Q, two real signals, at `fs` each. Together they represent every frequency from `-fs/2` to `+fs/2`, so the **instantaneous bandwidth** is `fs`: an SDR at 10 Msps shows 10 MHz of spectrum, centered on `fc`. Negative frequencies are real here: they are the part of the band below `fc` (section 3).

**Aliasing.** Anything that reaches the ADC from outside `±fs/2` folds back into the band: in complex sampling, a signal at `fs/2 + d` appears at `-fs/2 + d`, on top of whatever is really there. The analog **anti-aliasing filter** (the baseband filter of section 1) has to remove it before the ADC, and no analog filter is a wall: it attenuates gradually. The **edges** of the captured band, the outer 10 to 20%, are never trustworthy; count on about 80% of `fs`. The HackRF tools set the filter to about 75% of the sample rate (section 11).

**Nyquist zones and direct sampling.** A real ADC at `fs` sees the band `0` to `fs/2` (zone 1), but also `fs/2` to `fs` (zone 2, mirrored), `fs` to `3fs/2` (zone 3), and so on. A band-pass filter in front of it selects one zone, and the folding does the downconversion for free: this is **undersampling**. The RTL-SDR's direct-sampling mode feeds HF straight into its 28.8 MHz ADC and receives 0 to 14.4 MHz, zone 1 (section 10).

**Choosing a sample rate.** Take the bandwidth of the widest signal you need at once, add room for the filter edges and for offset tuning (section 16), and respect the device's minimum:

| Signal | Occupied bandwidth | A sample rate that works |
|---|---|---|
| A 433 MHz OOK sensor | Tens of kHz, plus the transmitter's frequency error | 250 ksps on an RTL-SDR; 8 Msps on a HackRF (its minimum), decimated in software |
| One FM broadcast station | About 200 kHz | 1 to 2.4 Msps; 8 Msps on a HackRF |
| The whole FM band | 20.5 MHz | 20 Msps (HackRF), or a sweep |
| ADS-B | About 2 MHz (1 Mb/s pulses) | 2 to 2.4 Msps |
| LTE cell search | 1.08 MHz around the carrier | 1.92 Msps |
| An NR SSB at 30 kHz spacing | 7.2 MHz | 7.68 Msps or more |
| A 20 MHz Wi-Fi channel | 20 MHz | 20 Msps and very little margin |

**Quantization.** The ADC rounds each sample to one of `2^N` levels. The rounding error behaves like noise, and an ideal N-bit ADC driven to full scale by a sine has an SNR of `6.02·N + 1.76` dB across its whole band:

| ADC | Ideal SNR | Devices |
|---|---|---|
| 8 bits | 50 dB | RTL-SDR, HackRF One |
| 12 bits | 74 dB | Pluto, LimeSDR, bladeRF, USRP B2xx, Airspy |
| 14 bits | 86 dB | SDRplay RSP, many high-end receivers |

Real ADCs reach less: their **ENOB** (effective number of bits) is one or two bits below N. **Decimation recovers some of it**: the quantization noise is spread over all of `fs`, and a narrow channel keeps only its share. An 8-bit receiver at 8 Msps that keeps a 25 kHz channel removes `10·log10(8e6 / 25e3)` = 25 dB of that noise, so the channel can reach around 75 dB of SNR. This only works while the noise in front of the ADC is large enough to make the rounding error random (it usually is, with the gain set as in section 16).

**Dynamic range** is the span between the strongest signal the receiver tolerates and the weakest it still sees at the same time. The gain must be low enough that the strongest signal in the band doesn't clip the ADC, and a weak signal then has to rise above the quantization noise. In a city full of strong transmitters, an 8-bit receiver loses weak signals that a 12- or 14-bit one keeps. Filtering out strong signals before the ADC, and decimating to a narrow band, both help (section 16).

**Clipping.** A sample that exceeds full scale is flattened to the largest value. In the spectrum, clipping spreads energy everywhere: the noise floor rises and spurs appear at frequencies where nothing transmits. It's never subtle once you know to look at the time domain (section 16).

## 3. Complex baseband: what an IQ sample means

**A complex sample** `x[n] = I[n] + jQ[n]` is a point in the plane: amplitude `A = sqrt(I² + Q²)`, phase `φ = atan2(Q, I)`. A transmitter at an offset `f` from the center frequency (positive above `fc`, negative below) produces samples that rotate at `f` turns per second:

```
x[n] = A · e^(j·2π·f·n / fs)        f > 0: counter-clockwise   f < 0: clockwise
```

**Where I and Q come from.** Any radio signal at `fc` can be written as a slowly varying amplitude and phase riding on the carrier:

```
s(t) = A(t) · cos(2π·fc·t + φ(t))
     = I(t) · cos(2π·fc·t) - Q(t) · sin(2π·fc·t)          I = A·cos φ,  Q = A·sin φ
     = Re{ z(t) · e^(j·2π·fc·t) }                         z = I + jQ, the complex envelope
```

The receiver's two mixers multiply `s(t)` by `cos` and `-sin` of the LO and low-pass filter the products; what remains is `I(t)` and `Q(t)`, the **complex envelope** `z(t)`, with the carrier removed. Everything a transmitter does is a path that `z` traces in the plane:

| Modulation | What `z(t)` does | Section |
|---|---|---|
| AM, OOK | Its length changes, its angle doesn't matter | 7, 21 |
| FM, FSK | It rotates at a speed that follows the message | 7, 18 |
| PSK | It jumps between points on a circle | 7, 22 |
| QAM | It jumps between points of a grid | 7 |
| An unmodulated carrier at offset `f` | A point circling at `f` turns per second | This section |

**Frequency shifting** is a multiplication: `x[n] · e^(-j·2π·f0·n / fs)` moves the whole spectrum down by `f0`, so a signal at `+f0` lands at 0 Hz. That's how software picks a channel inside the captured band, and how offset tuning works (section 16).

**The receiver's imperfections in IQ terms.** Each artifact of section 16 has a simple form in the plane, which is why it looks the way it does in the spectrum:

| Imperfection | What it does to `z` | In the spectrum |
|---|---|---|
| DC offset, LO leakage | Adds a constant `c`: `z + c` | A spike at exactly 0 Hz (the center) |
| IQ gain or phase imbalance | `α·z + β·z*`, with `β` small | A mirror image at `-f` of every signal at `+f`; image rejection is `20·log10(|α| / |β|)` dB |
| Frequency error | Multiplies by `e^(j·2π·Δf·t)` | Every signal shifted by `Δf`; a constellation that spins |
| Phase noise of the LO | Multiplies by `e^(jθ(t))`, with `θ` wandering | Skirts around strong signals; constellation points smeared along the circle |
| Clipping | `|I|` or `|Q|` limited to full scale | Raised floor and spurs everywhere |

**Seeing it in NumPy.** A tone at +1 MHz, a small IQ imbalance, and the image it creates at -1 MHz:

```python
import numpy as np

fs, n = 8e6, 8192
t = np.arange(n)
z = np.exp(2j * np.pi * 1e6 / fs * t)                       # +1 MHz
bad = 1.05 * z.real + 1j * np.imag(z * np.exp(1j * 0.05))   # 5% gain error, ~3° phase error
for name, x in (("clean", z), ("imbalanced", bad)):
    s = np.abs(np.fft.fftshift(np.fft.fft(x * np.hanning(n)))) ** 2
    f = np.fft.fftshift(np.fft.fftfreq(n, 1 / fs))
    k_pos, k_neg = np.argmin(abs(f - 1e6)), np.argmin(abs(f + 1e6))
    print(f"{name:10s} image {10 * np.log10(s[k_neg] / s[k_pos]):7.1f} dB")
```

The clean tone has no image, down to the numerical noise; the imbalanced one shows it about 30 dB below the tone, the order of magnitude a real zero-IF front end shows before correction.

## 4. Filters, decimation and resampling

Every receiver does the same three things to the samples before demodulating:

| Operation | How | Effect |
|---|---|---|
| Frequency shift by `-f0` | Multiply by `e^(-j·2π·f0·n / fs)` | The signal at `+f0` moves to 0 Hz |
| Low-pass filter | FIR filter (a weighted sum over the last N samples) | Removes everything outside the wanted channel |
| Decimate by M | Keep one sample in M, after the filter | New rate `fs/M`, M times less work for everything after it |

GNU Radio's *Frequency Xlating FIR Filter* does all three in one block (section 18).

**FIR filters.** A finite impulse response filter computes each output as a weighted sum of the last N inputs, `y[n] = Σ h[k] · x[n-k]`; the N weights `h` are the **taps**. A low-pass filter is designed by taking the ideal response (a sinc), truncating it to N taps, and multiplying it by a **window** that smooths the truncation:

```
h[k] = (2·fc/fs) · sinc(2·fc/fs · (k - (N-1)/2)) · w[k]        k = 0 ... N-1
```

FIR filters have a linear phase: every frequency is delayed by the same `(N-1)/2` samples, so pulse shapes and symbol timing survive. That's why SDR software uses them almost everywhere.

**How many taps.** The sharper the filter, the longer it is. A good estimate (fred harris's rule):

```
N ≈ (fs / Δf) · (A / 22)        Δf: transition width, A: stopband attenuation in dB
```

At 8 Msps, a 50 kHz transition and 60 dB of attenuation need about `160 × 2.7` ≈ 440 taps. The same filter at 500 ksps needs 16 times fewer. **Taps follow the rate, not the bandwidth**: that is the whole argument for decimating early.

**What it costs.** A filter computes N multiplications per output sample. A decimating FIR computes only the outputs it keeps, so its cost is `N × fs / M` multiplications per second.

**Decimate in stages.** Getting from 8 Msps to a 25 kHz channel (pass up to 12.5 kHz, stop from 17.5 kHz) at 50 ksps:

| Plan | Stage | Taps | Cost (multiplications/s) |
|---|---|---|---|
| One stage | 8 Msps → 50 ksps (÷160), 5 kHz transition | ≈ 4400 | 4400 × 50 k ≈ 220 M |
| Two stages | 8 Msps → 500 ksps (÷16): only what would fold onto the final channel must go, so the transition runs from 17.5 to 482.5 kHz | ≈ 46 | 46 × 500 k ≈ 23 M |
| | 500 ksps → 50 ksps (÷10), 5 kHz transition | ≈ 270 | 270 × 50 k ≈ 14 M |

Two stages cost about 37 M multiplications per second instead of 220 M. The first stage is cheap because it only has to protect the final channel from aliasing, not shape it.

**IIR filters** feed their output back (`y[n]` depends on earlier `y`). They need far fewer coefficients than an FIR filter for the same sharpness but have a non-linear phase. SDR chains use them where phase doesn't matter or a simple response is enough: FM de-emphasis (a single pole), DC blockers, AGC smoothing.

**The moving average** (N taps all equal to `1/N`) is the cheapest low-pass filter: one addition and one subtraction per sample, with a first null at `fs/N`. It's a poor channel filter (high sidelobes) but a good envelope smoother for OOK (section 21).

**Changing the rate by a fraction.** To go from rate `fs` to `fs·L/M`: insert `L-1` zeros between samples (interpolation), low-pass filter, keep one sample in `M`. A **polyphase** implementation skips the multiplications by zero and the outputs it would discard, so the cost is that of a short filter at the output rate. GNU Radio's *Rational Resampler* does this for integer `L` and `M` (50 kHz to 48 kHz is 24/25, section 18); the *PFB Arbitrary Resampler* handles ratios that aren't fractions of small integers, such as following a measured clock error.

**Processing gain.** The filter is what improves the **signal-to-noise ratio** (SNR) of a narrow signal: it removes the noise outside the wanted channel. Narrowing the band by a factor M lowers the noise power by `10·log10(M)` dB (13 dB for M = 20). Decimation then only lowers the rate, which the narrower band allows without aliasing.

**Trying it in GNU Radio's Python:**

```python
from gnuradio.filter import firdes
from gnuradio.fft import window

taps = firdes.low_pass(1.0, 8e6, 100e3, 50e3, window.WIN_HAMMING)
print(len(taps))                                   # a few hundred
sharp = firdes.low_pass_2(1.0, 8e6, 100e3, 50e3, 80)  # 80 dB stopband: more taps
print(len(sharp))
```

`firdes.low_pass` picks the attenuation from the window (about 53 dB for Hamming); `low_pass_2` takes it as a parameter. The *Filter Design Tool* (`gr_filter_design`) plots the response of a design before you use it.

## 5. The spectrum: FFT, windows and resolution

**The FFT** turns N samples into N frequency **bins**, each `fs/N` wide: 8 Msps and a 4096-point FFT give 1953 Hz per bin. A spectrum display shows those bins from `fc - fs/2` to `fc + fs/2`; a **waterfall** stacks successive spectra over time, with power as color.

**Time against frequency.** One FFT of N samples covers `N / fs` seconds: 4096 samples at 8 Msps are 0.5 ms. Finer frequency resolution means a longer slice of time, so a short burst is averaged into noise by a long FFT. For bursts, a short FFT (or a waterfall with fast updates) shows them; for weak continuous signals, a long one does.

**Bin width and the noise floor.** With a bigger FFT, the bins narrow and the **noise floor drops** by 3 dB per doubling of N, because each bin holds less noise, while a pure tone stays at the same level. A displayed noise floor therefore means nothing without the bin width, and a signal "10 dB above the noise" on one display can be 20 dB above it on another.

**Windows.** The FFT assumes the N samples repeat forever. A tone that doesn't fit a whole number of cycles in them leaks energy into every bin. Multiplying the samples by a **window** that tapers to zero at both ends reduces the leakage at the cost of a wider peak:

| Window | Highest sidelobe | Noise bandwidth (bins) | Use |
|---|---|---|---|
| Rectangular (none) | -13 dB | 1.0 | Signals that fit the FFT exactly; transients |
| Hann | -31 dB | 1.5 | The usual default for spectrum displays |
| Hamming | -43 dB | 1.36 | Similar to Hann; GNU Radio's default for filter design |
| Blackman-Harris (4 terms) | -92 dB | 2.0 | A weak signal next to a strong one |

**Averaging** many spectra reduces the variance of the noise, not its level: the floor gets smoother, so a weak steady tone becomes visible, but the floor itself doesn't drop. **Max hold** keeps the highest value per bin and catches intermittent transmitters (the sweep script of section 15 does this). **Peak and average** differ for bursty signals: a 433 MHz sensor is invisible in a long average and obvious in max hold.

**In GNU Radio**, the *QT GUI Frequency Sink* takes the FFT size, the window and an averaging factor; the *QT GUI Waterfall Sink* the same. Section 20 computes an averaged spectrum from a recording in NumPy.

## 6. Power, noise and sensitivity

**Decibels:**

| Unit | Meaning | Values to remember |
|---|---|---|
| dB | A power ratio: `10·log10(P1/P2)` | +3 dB = ×2, +10 dB = ×10, +20 dB = ×100 |
| dBm | Power relative to 1 mW | 0 dBm = 1 mW, +30 dBm = 1 W, -30 dBm = 1 µW; 0 dBm into 50 Ω is 0.224 V rms |
| dBFS | Relative to the ADC's full scale | 0 dBFS is the largest value the ADC can output |
| dBi | Antenna gain relative to an isotropic antenna | A dipole is 2.15 dBi |

An SDR reports **dBFS**, not dBm. The level in dBm depends on every gain stage, the frequency and the temperature; turning one into the other needs a calibration against a signal generator of known level at that frequency and gain setting.

**Thermal noise.** A 50 Ω input at room temperature receives **-174 dBm/Hz** of noise. In a bandwidth B, that's `-174 + 10·log10(B)` dBm: -104 dBm in 10 MHz, -134 dBm in 10 kHz. The receiver adds its own noise, given by its **noise figure** (NF): a few dB for a good LNA, 5 to 15 dB for wideband SDRs, depending on the frequency and the gain settings.

**Sensitivity.** The weakest signal a receiver can use is:

```
S_min (dBm) = -174 + NF + 10·log10(B) + SNR_required
```

| Signal | B | NF | SNR needed | S_min |
|---|---|---|---|---|
| A 433 MHz OOK sensor | 50 kHz (47 dB) | 10 dB | 12 dB | -105 dBm |
| FM broadcast, mono | 200 kHz (53 dB) | 10 dB | 15 dB | -96 dBm |
| ADS-B with an LNA and filter | 2 MHz (63 dB) | 5 dB | 10 dB | -96 dBm |
| GNSS L1 C/A | 2 MHz (63 dB) | 3 dB | -20 dB before correlation (section 27) | -128 dBm |

Narrow signals and lower noise figures win; correlation (GNSS) lets a signal be used below the noise.

**Noise figure of a chain.** The first stage dominates (Friis' formula, with noise factors `F = 10^(NF/10)` and linear gains `G`):

```
F_total = F1 + (F2 - 1) / G1 + (F3 - 1) / (G1 · G2) + ...
```

A 6 dB cable loss in front of an SDR with a 10 dB noise figure gives 16 dB in total: the loss counts in full. The same cable after a 20 dB LNA with a 1 dB noise figure at the antenna gives about 2 dB. **An LNA belongs at the antenna**, not at the SDR, and a lossy cable before the first amplifier is lost sensitivity you can't recover in software.

**Free-space path loss** between isotropic antennas:

```
FSPL (dB) = 20·log10(d in km) + 20·log10(f in MHz) + 32.44
received (dBm) = transmitted (dBm) + gains (dBi) - FSPL - other losses
```

A 433.92 MHz sensor at 100 m loses 65 dB in free space; at 10 dBm it arrives near -55 dBm before walls, well above the -105 dBm of the table. Walls, bodies and the ground take 10 to 30 dB more, and the margin covers it.

**Intermodulation.** Two strong signals at `f1` and `f2` in a non-linear stage create **third-order products** at `2·f1 - f2` and `2·f2 - f1`, close to the originals. Their level rises by 3 dB for every 1 dB of input, which is why lowering the gain by 10 dB makes them drop by 30 dB (the 10 dB test of section 16). A stage's **IP3** (third-order intercept point) rates how strong two signals can be before the products matter; wideband SDRs with the gain turned up have a low one.

## 7. Modulation: what the receiver has to undo

| Modulation | What carries the information | Occupied bandwidth | Demodulation in GNU Radio | Examples |
|---|---|---|---|---|
| **AM** | The amplitude `|z|` | Twice the audio bandwidth (about 6 to 10 kHz for voice) | *AM Demod*, or *Complex to Mag* then a *DC Blocker* | Airband 118 to 137 MHz, broadcast LW/MW/SW |
| **SSB** | One sideband of AM, no carrier | The audio bandwidth (about 2.7 kHz) | Shift the suppressed carrier to 0 Hz, keep one side, take the real part | Amateur HF, marine and aviation HF |
| **FM** | The frequency, `dφ/dt` | Carson's rule: `2 × (deviation + highest audio frequency)`; about 180 kHz for broadcast mono, 11 kHz for narrowband voice | *WBFM Receive*, *NBFM Receive*, *Quadrature Demod* | Broadcast, amateur and PMR voice, NOAA weather radio |
| **OOK / ASK** | The carrier on or off | About twice the bit rate, plus transmitter drift | *Complex to Mag*, threshold | 433/868 MHz sensors and remotes |
| **FSK / GFSK** | One of two (or 2^k) frequencies | About `2 × deviation + symbol rate` | *Quadrature Demod*, *Symbol Sync*, *Binary Slicer* | Sensors, POCSAG pagers, Bluetooth LE, many sub-GHz radios |
| **PSK** (BPSK, QPSK) | The phase, 2 or 4 points | `symbol rate × (1 + α)` with root-raised-cosine shaping | *Symbol Sync*, *Costas Loop*, *Constellation Decoder* | GNSS, satellites (Meteor-M LRPT is QPSK or OQPSK), DVB-S |
| **QAM** (16 to 1024 points) | Phase and amplitude | Same as PSK; more bits per symbol | As PSK, plus an equalizer and a gain loop | Wi-Fi, LTE and NR, DVB-C |
| **OFDM** | Many narrow QAM subcarriers side by side | The sum of the subcarriers | An FFT per symbol, channel estimation per subcarrier | Wi-Fi, LTE and NR, DAB, DVB-T |
| **Spread spectrum** | A known fast code (DSSS) or chirp | Far wider than the data rate | Correlation with the code or chirp | GPS and Galileo (DSSS), LoRa (chirps) |

**FM in numbers.** The **deviation** is how far the frequency swings: ±75 kHz for broadcast, ±2.5 or ±5 kHz for narrowband voice. The **quadrature demodulator** computes the phase step between consecutive samples, `arg(x[n] · conj(x[n-1]))`, which is proportional to the instantaneous frequency; its gain `fs / (2π · deviation)` scales full deviation to ±1. Broadcast FM boosts high audio frequencies before transmission (**pre-emphasis**) and the receiver undoes it (**de-emphasis**, 50 µs in Europe, 75 µs in the Americas).

**Symbols, bits and bandwidth.** A digital modulation sends `Rs` **symbols** per second, each carrying `log2(M)` bits for M possible symbols: QPSK at 1 Msym/s carries 2 Mb/s. The transmitter shapes each symbol with a **root-raised-cosine** (RRC) pulse to limit the bandwidth to `Rs × (1 + α)`, where the **roll-off** `α` is usually 0.2 to 0.5; the receiver applies the same RRC filter (the **matched filter**), and the pair causes no interference between neighboring symbols at the right sampling instant.

**Energy per bit.** Digital performance is stated as `Eb/N0`, the energy of one bit over the noise density. It relates to the SNR in the signal's bandwidth by `SNR = Eb/N0 + 10·log10(Rb / B)`. For a bit error rate of 10⁻⁵ without error correction:

| Modulation | Eb/N0 needed |
|---|---|
| BPSK, QPSK (coherent) | 9.6 dB |
| 2-FSK (non-coherent, the cheap receiver) | 13.4 dB |
| 16-QAM | 13.4 dB |
| 64-QAM | about 17.8 dB |

Error-correcting codes lower these by several dB, which is why modern standards get close to the theoretical limit. More points per symbol means more bits per hertz and more SNR needed: the trade every link makes.

**The constellation diagram** plots each received symbol as a point in the IQ plane. It's the most useful picture of a digital receiver: tight clusters at the right places mean a good link; Section 8 lists what each kind of smear means.

## 8. Synchronization: frequency, timing and frames

A receiver knows the modulation but not four things about the signal it receives. It has to estimate each, usually in this order:

| Unknown | Where it comes from | What it does to the constellation | How it's estimated | GNU Radio block |
|---|---|---|---|---|
| **Carrier frequency offset** | Crystal errors at both ends (20 ppm at 433 MHz is 8.7 kHz), Doppler | The points spin | A frequency-locked loop on the signal's band edges, or the FFT peak of a preamble | *FLL Band-Edge* |
| **Symbol timing** | The transmitter's symbol clock, unknown phase and slightly different rate | Points smeared between positions, worse over time | A timing error detector (Gardner, Mueller-Müller, maximum likelihood) in a loop | *Symbol Sync* |
| **Carrier phase** | Residual offset, phase noise | The constellation rotated, or slowly turning | A phase-locked loop on the decided symbols (Costas loop for BPSK and QPSK) | *Costas Loop* |
| **Frame start** | Packets start anywhere | (bits are right but unaligned) | Correlation with a known preamble or sync word | *Correlate Access Code - Tag Stream*, *Correlation Estimator* |

Non-coherent receivers skip some of these: OOK and FSK with a quadrature demodulator need no carrier phase, which is why cheap sensors use them.

**Loops and their bandwidth.** The frequency, timing and phase estimators are feedback loops: they measure an error, filter it, and correct. Their **loop bandwidth** sets the trade-off: a wide loop locks quickly and follows fast changes but lets noise through as jitter; a narrow one is clean but slow and can lose lock on a fast change. GNU Radio's examples start around `2π/100` (0.0628 rad per sample) and tune from there.

**Pull-in range.** A loop only locks on an error it can see: a Costas loop pulls in a fraction of the symbol rate, a timing loop a small clock difference. Large crystal offsets need a coarse correction first (an FLL, or the offset measured from a preamble); that's why the frequency error of section 16 matters even for software that "corrects it".

**Multipath** adds delayed copies of the signal, which smear symbols into each other. An **equalizer** (*Linear Equalizer* with the CMA algorithm for PSK, decision-directed LMS once locked) learns a filter that undoes the channel. OFDM avoids most of the problem by making symbols long and adding a guard interval.

**What a smeared constellation means:**

| Shape | Likely cause |
|---|---|
| A ring | Frequency offset not corrected; carrier loop not locked |
| Points stretched along the circle | Phase noise, carrier loop too narrow |
| A cloud around each point | Noise: SNR too low |
| Points pulled toward each other or between positions | Timing error, wrong samples per symbol |
| The grid squeezed at the corners | Clipping or amplifier compression |
| Extra points, a doubled constellation | Multipath without an equalizer |

Section 22 builds a complete QPSK receiver and shows each of these by changing one parameter.

## 9. SDR hardware compared: from cheap dongles to lab transceivers

| Device | Frequency range | Max bandwidth | ADC bits | TX | Channels, duplex | Interface | Host driver | Price class |
|---|---|---|---|---|---|---|---|---|
| Generic RTL2832U + R820T2 dongle | About 24 MHz to 1.7 GHz | 2.4 Msps stable, 3.2 Msps max | 8 | No | 1 RX | USB 2.0 | librtlsdr | 20 to 30 € |
| RTL-SDR Blog V4 | 0.5 MHz to 1.766 GHz (HF through a built-in upconverter) | 2.4 Msps stable, 3.2 Msps max | 8 | No | 1 RX | USB 2.0 | librtlsdr with V4 support | 30 to 50 € |
| KrakenSDR | 24 MHz to 1.766 GHz | 2.4 Msps per channel | 8 | No | 5 coherent RX | USB 2.0 | Its own software (librtlsdr based) | Several hundred € |
| Airspy Mini / R2 | 24 MHz to 1.8 GHz | 6 MHz (Mini), 10 MHz (R2) | 12 | No | 1 RX | USB 2.0 | libairspy | 100 to 200 € |
| Airspy HF+ Discovery | HF up to about 31 MHz, and 60 to 260 MHz | Under 1 MHz | Not comparable: a front end built for HF dynamic range | No | 1 RX | USB 2.0 | libairspyhf | 150 to 200 € |
| SDRplay RSP1B, RSPdx-R2, RSPduo | 1 kHz to 2 GHz | 10 MHz (2 MHz per tuner in dual mode) | 14 | No | 1 RX; 2 tuners on the RSPduo | USB 2.0 | SDRplay API (closed source) | 100 to 300 € |
| **HackRF One** | 1 MHz to 6 GHz | 20 Msps | 8 | Yes, up to about 15 dBm | 1, half duplex | USB 2.0 | libhackrf | 300 € class |
| ADALM-Pluto | 325 MHz to 3.8 GHz (70 MHz to 6 GHz with an unsupported setting, section 25) | 20 MHz (AD9363); about 4 Msps sustained over USB | 12 | Yes, a few dBm | 1 TX + 1 RX, full duplex (2 + 2 on revisions C and D) | USB 2.0 | libiio | 200 € class |
| LimeSDR Mini 2.0 / LimeSDR | About 10 MHz to 3.5 GHz | 30.72 to 61.44 Msps depending on the model | 12 | Yes | 1×1 or 2×2, full duplex | USB 3.0 | LimeSuite, SoapySDR | 300 to 600 € |
| bladeRF 2.0 micro | 47 MHz to 6 GHz | 56 MHz | 12 | Yes | 2×2, full duplex | USB 3.0 | libbladeRF | 500 to 900 € |
| USRP B200 / B210 | 70 MHz to 6 GHz | 56 MHz | 12 | Yes | 1×1 / 2×2, full duplex | USB 3.0 | UHD | 1500 to 2500 € |
| USRP N3xx, X410, RFSoC boards | Up to 6 GHz and beyond | 100 to 400 MHz and more | 12 to 14 | Yes | 2 to 8 and more | 10/100 GbE, PCIe | UHD, vendor tools | Thousands of euros |

Ranges and prices change with revisions and vendors; check the vendor's page before buying. Great Scott Gadgets' newer **HackRF Pro**, supported by the same host tools since release v2026.01.1, isn't covered here.

**Beyond the headline numbers.** Two devices with the same range and bandwidth can behave very differently. What the first table doesn't show:

| Device | Frequency reference | Bias tee (antenna power) | Worth knowing |
|---|---|---|---|
| Generic RTL-SDR dongle | Plain crystal, tens of ppm, drifts as it warms up | Rarely | Fine for FM and ADS-B; drift spoils narrow signals |
| RTL-SDR Blog V4 | 1 ppm TCXO | Yes, 4.5 V, switched in software | Metal case, SMA input, HF without a separate converter (section 10) |
| KrakenSDR | One shared clock for the five receivers | Yes | A built-in noise source calibrates the phase between channels: direction finding and passive radar |
| Airspy Mini / R2 | 0.5 ppm TCXO; the R2 accepts an external 10 MHz clock | Yes | Oversampling and decimation in software give more effective bits than the ADC's 12 |
| SDRplay RSP family | TCXO | Yes on most models | Switched band-pass filters before the tuner: good in crowded bands; the closed API limits the software that supports it |
| HackRF One | Crystal, ±10 to 20 ppm; 10 MHz CLKIN and CLKOUT | Yes, 3.3 V up to 50 mA | No output filter; 8 Msps minimum (section 11) |
| ADALM-Pluto | Crystal, tens of ppm | No | Runs its own processor and FPGA; USB throughput, not the chip, limits it |
| bladeRF 2.0 micro | VCTCXO, external reference input | Yes, on RX and TX | Larger FPGA options for on-device processing |
| USRP B200 / B210 | TCXO, 10 MHz and PPS inputs, optional on-board GPSDO | No | Timestamped samples: the reference for cellular stacks (section 26) |

**What "bandwidth" means on a spec sheet.** Three numbers hide behind it: the highest sample rate the chip supports, the bandwidth of the analog filter (usually less), and the rate the USB link sustains without losing samples (often less again). The Pluto's AD9363 samples at up to 61.44 Msps, filters 20 MHz, and delivers about 4 Msps sustained over USB 2.0. Plan with the smallest of the three.

**By budget**, what each class buys:

| Budget | Buy | It does | It doesn't |
|---|---|---|---|
| Under 50 € | An RTL-SDR (RTL-SDR Blog V4 or a branded dongle with a TCXO) | FM and airband listening, ADS-B, AIS, 433/868 MHz sensors, 137 MHz weather satellites, learning DSP on real signals | Transmit, more than 2.4 MHz at once, above 1.7 GHz, weak signals next to strong ones |
| 100 to 300 €, receive | Airspy, SDRplay | The same applications with more dynamic range; HF; crowded city bands | Transmit |
| 100 to 300 €, transmit | HackRF One, ADALM-Pluto | Transmission into a cable (section 24); 6 GHz range and 20 MHz (HackRF); full duplex and 12 bits (Pluto) | Precise timing; the HackRF can't be full duplex, the Pluto is limited by USB 2.0 |
| 300 to 1000 € | LimeSDR, bladeRF 2.0 | Full duplex 2×2 at tens of MHz over USB 3.0: two-way protocols, small cellular test networks | |
| Over 1000 € | USRP | Timestamps, external references, a large software ecosystem: research and cellular stacks | |

**How to choose**, by question:

| Question | If yes |
|---|---|
| Only receiving, below 1.7 GHz, signals narrower than 2 MHz? | RTL-SDR (section 10). Start here even if you'll buy something else later |
| Receiving weak signals next to strong ones (HF, VHF in a city)? | More ADC bits and better filtering: SDRplay, Airspy |
| Transmitting, or a wide frequency range, on a budget? | HackRF One. Half duplex and 8 bits are its limits |
| Full duplex (a two-way protocol, a cellular base station or UE stack)? | Pluto for learning; bladeRF 2.0, USRP B210 or LimeSDR for real work |
| Running code close to the radio, on its FPGA or CPU? | Pluto (a Zynq: ARM cores and an FPGA), USRP E-series, RFSoC boards |
| Accurate frequency and time (GNSS, LTE, TDD timing)? | A device with a TCXO and a 10 MHz / PPS input; a GPS-disciplined reference |
| Will the software you need support it? | Check the drivers: srsRAN and OpenAirInterface favor UHD; most hobby tools support SoapySDR (section 25) |

This note uses the HackRF One because it covers both directions and the widest frequency range at a low price, and because its tools and firmware are entirely open source. Where its limits matter (8 bits, half duplex, no output filter, USB 2.0), the note says so and names the alternative.

## 10. The RTL-SDR: the cheap receiver to start with

The RTL-SDR began as a DVB-T TV stick. In 2012, developers found that its demodulator chip, the Realtek **RTL2832U**, has a test mode that sends raw IQ samples over USB. Since then, a 30 € dongle has been the usual first SDR, and dedicated versions (RTL-SDR Blog, Nooelec) fixed the TV stick's weak points.

**Inside:**

```
 antenna ─> tuner (R820T2 / R828D) ─> low IF, a few MHz ─> RTL2832U: 8-bit ADC at 28.8 MHz,
            LNA, mixer, filters,                            digital downconversion, resampling
            gain stages                                     ─> USB 2.0 ─> host (librtlsdr)
```

| Part | What it does | Consequence |
|---|---|---|
| Tuner: R820T, R820T2, R828D (V4) | Amplifies, filters and mixes to a low IF | Covers about 24 MHz to 1.7 GHz; no DC spike at the center, because the IF isn't zero |
| Older tuners: E4000, FC0012/FC0013 | Same role | E4000: zero IF, about 52 MHz to 2.2 GHz with a gap; found on old sticks |
| RTL2832U | Samples the IF at 28.8 MHz, shifts it to baseband, decimates | Sample rates of 225 to 300 kHz and 0.9 to 3.2 MHz; above 2.4 Msps, samples get lost on many hosts |
| Crystal (28.8 MHz) | Clocks everything | Generic sticks drift by tens of ppm; branded ones use a 0.5 to 1 ppm TCXO |

**Gain.** The R820T2 offers 29 gain steps from 0 to 49.6 dB (`rtl_test` lists them), plus two automatic modes: the tuner's AGC and the RTL2832U's digital AGC. Use manual gain for anything you measure; start around 30 dB and apply the method of section 16.

**Frequency error.** A generic dongle can be 50 ppm off and drift by several ppm as it warms up: 50 ppm at 433 MHz is 22 kHz, more than a narrowband channel. Give it 10 minutes, measure (`rtl_test -p` compares the sample rate with the host's clock, which is good when the host runs NTP), and pass the correction with `-p` to `rtl_sdr`, `rtl_fm` and `rtl_433`. A TCXO dongle mostly avoids the problem.

**HF.** Below 24 MHz, the tuner doesn't work. Two solutions:

- **Direct sampling**, on the RTL-SDR Blog V3 and similar: the antenna goes straight to one of the RTL2832U's ADC inputs, which samples at 28.8 MHz and receives 0 to 14.4 MHz (Nyquist zone 1, section 2). Sensitive to strong out-of-band signals; a low-pass filter helps.
- **An upconverter**, built into the V4: HF is mixed up into the tuner's range and you tune to the HF frequency as usual.

**The bias tee** on the Blog V3 and V4 supplies 4.5 V to an active antenna or LNA through the coax. It's off by default; the Blog drivers switch it with `rtl_biast -b 1`. Never enable it with a passive antenna that shorts DC (many loops and some dipoles do).

**The driver.** Linux binds its DVB-T TV driver to the stick, after which librtlsdr can't open it (`usb_claim_interface error -6`). Debian's `rtl-sdr` package blacklists the module; otherwise:

```sh
$ echo 'blacklist dvb_usb_rtl28xxu' | sudo tee /etc/modprobe.d/blacklist-rtlsdr.conf
$ sudo modprobe -r dvb_usb_rtl28xxu
```

The RTL-SDR Blog V4 uses an R828D tuner and the upconverter, which older librtlsdr releases don't drive correctly: use a librtlsdr with V4 support (the RTL-SDR Blog fork, or an upstream release that includes it).

**The tools that come with librtlsdr** (`$REC` is the recordings directory of section 13):

```sh
$ rtl_test                                          # finds the stick, lists gains, tests for lost samples
$ rtl_test -p                                       # frequency error against the host clock, after minutes
$ rtl_sdr -f 98e6 -s 2.4e6 -g 30 -n 24000000 $REC/fm_98M_2M4.cu8         # 10 s of raw cu8
$ rtl_fm -f 98e6 -M wbfm -s 200000 -r 48000 - | aplay -r 48000 -f S16_LE  # FM broadcast
$ rtl_fm -f 118.1e6 -M am -s 12k -g 40 - | aplay -r 12000 -f S16_LE      # airband AM
$ rtl_fm -f 145.5e6 -M fm -s 12k -l 70 - | aplay -r 12000 -f S16_LE      # NBFM, -l: squelch level
$ rtl_power -f 88M:108M:10k -g 30 -i 10 -e 10m $REC/fm-band.csv          # 10 min sweep, 10 s steps
$ rtl_tcp -a 0.0.0.0                                # serve the stick on the network (port 1234)
$ rtl_eeprom -s 00000002                            # writes a serial number, to tell several sticks apart
```

`rtl_power` writes the same CSV format as `hackrf_sweep`, so the plot script of section 15 reads both. `rtl_tcp` has no authentication: keep it on a trusted network.

**Strengths and limits:**

| Good at | Limited by |
|---|---|
| Price: a spare is always worth having, even next to a better SDR | 8 bits and a wide-open front end: overload near strong transmitters |
| Software support: almost every SDR program supports it first | 2.4 MHz of bandwidth |
| Being a second receiver on the bench (section 24) | A 1.7 GHz ceiling: GPS L1 at 1575 MHz is just inside, 2.4 GHz is out |
| Low IF: no center spike | Receive only |
| rtl_433, ADS-B, AIS and weather satellite software written for it | Frequency drift on dongles without a TCXO |

## 11. Inside the HackRF One

The HackRF One is a two-stage design: a wideband mixer brings any frequency from 1 MHz to 6 GHz to an intermediate frequency (IF) around 2.5 GHz, and a zero-IF transceiver chip converts that IF to baseband I and Q.

```
 ANTENNA (SMA) ─ RF switches ─┬─ RX amplifier (on/off) ─┐
                              └─ TX amplifier (on/off) ─┤
                                                        │  frequency plan (approximate):
                       ┌─ low-pass path, below ~2.15 GHz: RFFC5072 mixer, up to the IF
         RF filters ───┼─ bypass, ~2.15 to 2.75 GHz:      straight to the transceiver
                       └─ high-pass path, above ~2.75 GHz: RFFC5072 mixer, down to the IF
                                                        │
       MAX2839 (r9) or MAX2837 transceiver, 2.3 to 2.7 GHz:
         RX: LNA ─ quadrature mixer ─ baseband filter ─ VGA ─┐
         TX: VGA ─ baseband filter ─ quadrature mixer ───────┤
                                                             │
       MAX5864 ADC / DAC (8 bits, I and Q) ─ CPLD ─ LPC4320 microcontroller ─ USB 2.0 high speed ─ host

       Si5351C clock generator: on-board crystal, or a 10 MHz reference on CLKIN
         ─> sample clock, mixer and transceiver references, CLKOUT
```

**Gain stages.** Each tool names them differently; this table maps the names:

| Stage | Direction | Range | `hackrf_transfer` | SoapySDR | gr-osmosdr |
|---|---|---|---|---|---|
| RF amplifier | RX and TX | Off, or on (about 11 to 14 dB) | `-a 0` / `-a 1` | `AMP` | RF gain (0 or 14) |
| LNA (in the transceiver, at IF) | RX | 0 to 40 dB in 8 dB steps | `-l` | `LNA` | IF gain |
| Baseband VGA | RX | 0 to 62 dB in 2 dB steps | `-g` | `VGA` | BB gain |
| TX VGA | TX | 0 to 47 dB in 1 dB steps | `-x` | `VGA` | IF gain |

**Sample rate and filter.** The sample rate goes from 2 to 20 Msps. The HackRF documentation recommends **8 Msps or more**: the ADC is specified from 8 Msps up, and the baseband filter's narrowest setting (1.75 MHz) can't prevent aliasing at lower rates. To work on a narrow signal, sample at 8 Msps or more and decimate in software (section 18). The **baseband filter** is programmable from 1.75 to 28 MHz. The tools set it to about three quarters of the sample rate unless you set it yourself (`-b`).

**Limits to respect:**

| Limit | Value | Consequence |
|---|---|---|
| Maximum input power | **-5 dBm** | Above it, the front end can be permanently damaged. Never connect a transmitter, including another HackRF, without attenuators (section 24) |
| TX output power | Up to about 10 to 15 dBm below 2.7 GHz, falling to about 0 dBm at 4 GHz and below 0 dBm near 6 GHz | Varies with frequency and unit; measure it if it matters |
| Duplex | Half: one antenna port, receive or transmit, not both | No two-way real-time protocols (cellular stacks need full duplex) |
| Resolution | 8 bits | At most 50 dB of dynamic range in the full band, less in practice (section 2) |
| Frequency accuracy | An on-board crystal, usually within ±10 to 20 ppm | Tens of kHz of error at GHz frequencies until calibrated (section 16) |
| Antenna port power | 3.3 V, up to 50 mA, when enabled (`-p 1`) | Powers active antennas and LNAs; can damage equipment that shorts DC. Off by default |

**Clocks.** CLKIN accepts a 10 MHz reference (check the hardware documentation for the level), and the HackRF switches to it when it detects one. CLKOUT outputs 10 MHz to drive another device. A header on the board carries a trigger signal to start several HackRFs together (section 26).

**Firmware.** The LPC4320 runs firmware stored in SPI flash. It configures the chips, moves samples between the CPLD and USB, and implements the sweep mode. The CPLD bitstream is part of the firmware image and is loaded at boot by current releases, so one file updates both. The host library (libhackrf) and the firmware talk through a versioned USB API: use the **same release on both sides** (section 14).

**USB identities:** `1d50:6089` in normal operation, `1fc9:000c` (the NXP boot ROM) in DFU recovery mode.

**Add-ons not covered here:** the Opera Cake antenna switch, and the PortaPack screen with its community firmware (Mayhem), which turn the HackRF into a stand-alone device.

## 12. Antennas, filters and amplifiers

The antenna and what sits between it and the SDR decide more of the result than the SDR itself. A 30 € dongle on a good antenna outside beats a 2000 € receiver on a whip behind a window.

**Length.** A resonant antenna is sized to the wavelength `λ = 300 / f` (meters, with f in MHz):

| Frequency | Use | Quarter wave (`75 / f` m) | Half-wave dipole (`150 / f` m) |
|---|---|---|---|
| 100 MHz | FM broadcast | 75 cm | 1.5 m |
| 137 MHz | Weather satellites | 55 cm | 1.1 m |
| 162 MHz | AIS | 46 cm | 93 cm |
| 433.92 MHz | ISM sensors | 17.3 cm | 35 cm |
| 868 MHz | ISM sensors | 8.6 cm | 17 cm |
| 1090 MHz | ADS-B | 6.9 cm | 14 cm |

Real elements are a few percent shorter than these free-space values. Off resonance, an antenna still receives, with some loss; for receiving, the location usually matters more than a perfect match.

**Types:**

| Antenna | Band | Pattern and polarization | Good for |
|---|---|---|---|
| Telescopic whip or dipole (the ANT500, the dipole kits sold with dongles) | Adjustable, roughly 70 MHz to 1 GHz | Vertical or horizontal as you mount it | Getting started; set the length for the band |
| Quarter-wave ground plane | One band | Vertical, all around | ADS-B, 433 MHz, AIS: easy to build from a connector and wire |
| Discone | Wide (for example 25 MHz to 1.3 GHz) | Vertical, all around, modest gain | A scanner antenna for surveys |
| V-dipole, QFH (quadrifilar helix) | 137 MHz | V-dipole: simple; QFH: circular, upward | Weather satellites |
| Active patch | GNSS L1 | Circular (RHCP), upward | GNSS; needs a bias tee (3 to 5 V) |
| Long wire, magnetic loop | HF | Loop: directional, quiet | HF reception; a loop rejects local noise |
| Yagi, log-periodic | One band or a range | Directional, with gain | Distant stations, finding a transmitter |

**Polarization.** Terrestrial mobile services are mostly vertical, FM broadcast often horizontal or mixed, satellites circular. A linear antenna receiving a circular signal loses 3 dB; a vertical antenna receiving a horizontal signal loses far more in theory, less in practice because reflections mix polarizations.

**Cables and connectors.** Loss grows with frequency and with thinner coax: a few tenths of a dB per meter at 1 GHz for RG-58, more for the thin RG-174 of cheap kits. Before an amplifier, every dB of loss adds to the noise figure (section 6). SDRs use SMA (HackRF, Pluto, RTL-SDR Blog V4) or MCX and F on older dongles; each adapter adds a little loss and a little doubt, so use as few as possible.

**Filters:**

| Filter | Removes | When |
|---|---|---|
| FM broadcast band-stop (88 to 108 MHz) | The strongest signals in most places | Wideband receivers near FM transmitters (section 16) |
| Band-pass, often SAW, for one service (1090 MHz, 137 MHz, GNSS) | Everything else | A fixed application |
| Low-pass (for example 30 MHz) | VHF and above | HF direct sampling (section 10) |
| Band-pass or low-pass at the transmit frequency | Harmonics and mixer products | Any over-the-air transmission (section 24) |

**Amplifiers.** An LNA improves sensitivity only when it sits at the antenna, before the cable loss (Friis, section 6), and only when the SDR's own noise dominates. Near strong signals, an LNA makes overload worse: put a filter before it, or buy an LNA with a filter built in (common for ADS-B and GNSS). Bias tees on the HackRF, the RTL-SDR Blog dongles and the Airspy power such LNAs through the coax.

**Protection.** Attenuators tame strong signals and are required between a transmitter and a receiver (section 24); a DC block protects an input from voltage on an antenna feed; a limiter protects the HackRF's -5 dBm input near transmitters. Lightning and static on outdoor antennas need grounding and a surge arrester; disconnect the SDR in a storm.

## 13. The example setup: hardware, software, signals and rules

| Element | Value |
|---|---|
| SDR | HackRF One, hardware revision r9 (older revisions behave the same for this note), firmware v2026.01.3 |
| Antenna | The telescopic ANT500 (75 MHz to 1 GHz) sold with it; any 50 Ω antenna with an SMA plug for the band you use |
| Host | x86_64 laptop, Debian 13 (trixie), a USB 2.0 or 3.x port directly on the machine |
| Host software | `hackrf` v2026.01.3 tools and libhackrf, GNU Radio 3.10 (3.10.12.0 in Debian), gr-osmosdr, SoapySDR with its HackRF module, GQRX, inspectrum, rtl_433, Universal Radio Hacker (section 14) |
| Receive-only comparison | RTL-SDR Blog V4 (RTL2832U and R828D) |
| Full-duplex comparison | ADALM-Pluto (AD9363 and Zynq-7010), firmware v0.39 |

**Lab accessories** worth having before section 16 and required for section 24 (antennas and filters: section 12):

| Item | Why |
|---|---|
| SMA attenuators: 10, 20 and 30 dB, rated for 1 W or more | Connect a transmitter to a receiver by cable without damaging the receiver; tame strong signals |
| SMA cables and adapters | Cable tests instead of over-the-air ones |
| 50 Ω SMA terminator (dummy load) | Transmit into nothing |
| FM broadcast band-stop filter (88 to 108 MHz) | Strong FM stations overload wideband receivers (section 16) |
| A band-pass or low-pass filter for each transmit band you use | The HackRF has no output filtering for harmonics (section 24) |
| DC block | Protects the input from DC on an antenna feed |
| Optional: a 10 MHz reference (GPS-disciplined oscillator) | Accurate frequency for GNSS and cellular work (sections 16 and 26) |

**The example signals:**

| Signal | Frequency | Used for |
|---|---|---|
| An FM broadcast station | 87.5 to 108 MHz; `98.0 MHz` here, a placeholder | The first recordings (section 15) and the first flowgraph (section 18): strong, continuous, audible |
| A 433 MHz sensor you own (weather station, doorbell) | 433.92 MHz, in the EU SRD band 433.05 to 434.79 MHz | A simple digital signal (section 21) |
| ADS-B transponders | 1090 MHz | Short digital packets (section 27) |
| An LTE cell | Depends on the band; see the [cellular note](../../wireless-protocols-and-connectivity/cellular/cellular_v1_2026-11-02.md#5-spectrum-bands-duplexing-and-channel-numbers) | Frequency calibration (section 16), cell scanning (section 27) |
| GPS L1 C/A | 1575.42 MHz | A signal below the noise floor (section 27) |
| Your own test transmissions | 433.92 MHz, into a cable | Section 24 |

The commands use these variables:

```sh
$ export SDR=~/sdr                 # working directory: flowgraphs and scripts
$ export REC=$SDR/rec              # recordings
$ export FM_HZ=98000000            # a local FM station (placeholder)
$ export ISM_HZ=433920000          # the 433 MHz sensor
$ mkdir -p $REC
```

**Rules followed in this note.** Radio law differs by country; these are the common ground, not legal advice:

- **Receiving** broadcast, amateur radio, aircraft and ship position reports, weather satellites and your own devices is legal in most countries. **Intercepting, using or disclosing** communications not meant for you is not: EU member states' interception laws, the US Electronic Communications Privacy Act (18 U.S.C. 2511), and similar laws elsewhere. Some countries restrict even listening to certain bands. Cellular user data is encrypted anyway; this note only decodes broadcast cell information.
- **Transmitting** needs an authorization: an amateur radio licence (its bands, power and modes), a licence-exempt band used within its rules (in the EU, ERC Recommendation 70-03; for 433.05 to 434.79 MHz that's 10 mW e.r.p. with a duty-cycle limit), or a cable. In the US, FCC Part 15 licence-exempt operation assumes certified equipment, which an SDR running your own waveform isn't.
- So every transmission in this note goes **into a cable with attenuators or into a dummy load** (section 24). Over-the-air transmission is mentioned only with a licence. Transmitting on GNSS, aviation, cellular or emergency frequencies, or jamming anything, is illegal everywhere and can endanger people.

## 14. Installing the host software and updating the firmware

**Packages:**

```sh
$ sudo apt install hackrf libhackrf-dev \
      gnuradio gnuradio-dev gr-osmosdr \
      soapysdr-tools soapysdr-module-hackrf \
      gqrx-sdr inspectrum rtl-433 rtl-sdr python3-numpy python3-scipy python3-matplotlib
$ apt policy hackrf gnuradio
```

| Package | What it brings |
|---|---|
| `hackrf`, `libhackrf-dev` | `hackrf_info`, `hackrf_transfer`, `hackrf_sweep`, `hackrf_spiflash`, `hackrf_clock`, `hackrf_debug`; the library and its header |
| `gnuradio`, `gnuradio-dev` | GNU Radio 3.10, GNU Radio Companion (`gnuradio-companion`), `gr_modtool` and the development headers (section 23) |
| `gr-osmosdr` | The *osmocom Source/Sink* blocks: one block for HackRF, RTL-SDR, bladeRF, USRP and others |
| `soapysdr-tools`, `soapysdr-module-hackrf` | `SoapySDRUtil` and the HackRF module for SoapySDR, used by GNU Radio's own *Soapy* blocks and by many applications (section 25) |
| `gqrx-sdr`, `inspectrum`, `rtl-433` | A GUI receiver, a recording viewer, a decoder for ISM-band devices |

**Versions.** `apt policy` shows what Debian provides. The host tools and the firmware should come from the same HackRF release. If the packaged tools are older than the firmware you want, either flash the firmware of the packaged release, or build the host tools from the release tarball:

```sh
$ cd $SDR
$ wget https://github.com/greatscottgadgets/hackrf/releases/download/v2026.01.3/hackrf-2026.01.3.tar.xz
$ tar xf hackrf-2026.01.3.tar.xz
$ cd hackrf-2026.01.3/host
$ cmake -B build -DCMAKE_INSTALL_PREFIX=/usr/local
$ cmake --build build -j$(nproc)
$ sudo cmake --install build && sudo ldconfig
```

Remove the Debian `hackrf` package first, or check with `which hackrf_info` and `ldd $(which hackrf_info)` which copy runs: two libhackrf versions on one system cause API mismatches.

**USB permissions.** The package installs a udev rule that gives the `plugdev` group access to the device. Add yourself to the group, then log out and in again:

```sh
$ sudo usermod -aG plugdev $USER
$ lsusb | grep -i hackrf
```

The output:

```
Bus 001 Device 007: ID 1d50:6089 OpenMoko, Inc. Great Scott Gadgets HackRF One SDR
```

**hackrf_info:**

```sh
$ hackrf_info
```

The output looks like this:

```
hackrf_info version: 2026.01.3
libhackrf version: 2026.01.3 (0.9)
Found HackRF
Index: 0
Serial number: 0000000000000000xxxxxxxxxxxxxxxx
Board ID Number: 2 (HackRF One)
Firmware Version: 2026.01.3 (API:1.09)
Part ID Number: 0xa000cb3c 0x00xxxxxx
Hardware Revision: r9
Hardware appears to have been manufactured by Great Scott Gadgets.
Hardware supported by installed firmware:
    HackRF One
```

Check that the firmware version matches the `libhackrf` version, and that the hardware revision is listed as supported.

**Updating the firmware** of a working HackRF, from the release tarball above:

```sh
$ hackrf_spiflash -w $SDR/hackrf-2026.01.3/firmware-bin/hackrf_one_usb.bin
```

Then press **RESET** on the board (or unplug it) and run `hackrf_info` again. Use `hackrf_one_usb.bin` for a HackRF One; other boards (HackRF Pro, Jawbreaker, rad1o) have their own files.

**DFU recovery**, when a bad flash leaves the board without working firmware:

1. Hold the **DFU** button and press **RESET** (or plug it in while holding DFU), then release DFU. `lsusb` shows `1fc9:000c`.
2. Load the firmware into RAM and run it, then write it to flash from there:

```sh
$ sudo apt install dfu-util
$ dfu-util --device 1fc9:000c --alt 0 --download $SDR/hackrf-2026.01.3/firmware-bin/hackrf_one_usb.dfu
$ hackrf_spiflash -w $SDR/hackrf-2026.01.3/firmware-bin/hackrf_one_usb.bin
```

The `.dfu` file runs from RAM only; the second command makes the update permanent.

**SoapySDR** sees the HackRF through its module:

```sh
$ SoapySDRUtil --info                    # lists the installed modules; look for hackrf
$ SoapySDRUtil --find="driver=hackrf"
$ SoapySDRUtil --probe="driver=hackrf"   # sample rates, gains and their ranges, antennas
```

The output of `--find`:

```
Found device 0
  device = HackRF One
  driver = hackrf
  label = HackRF One #0 xxxxxxxx
  part_id = a000cb3c00xxxxxx
  serial = 0000000000000000xxxxxxxxxxxxxxxx
  version = 2026.01.3
```

**Device strings** select a device in each framework:

| Framework | String | With several devices |
|---|---|---|
| SoapySDR | `driver=hackrf` | `driver=hackrf,serial=<serial>` |
| gr-osmosdr (GQRX, osmocom blocks) | `hackrf=0` | `hackrf=<serial>` |
| hackrf tools | (first device) | `-d <serial>` |

**A GUI receiver** is the quickest way to check that everything works. In **GQRX**, choose the HackRF device (string `hackrf=0`), an input rate of 8 Msps, and the WFM (stereo) mode, then tune to `$FM_HZ`. **SDR++** (binaries on its GitHub release page) has its own HackRF source module. Only one program can open the HackRF at a time: close GQRX before running `hackrf_transfer` or a flowgraph.

## 15. First reception with the command-line tools

**Recording to a file.** Tune 1 MHz below the FM station, so that it lands at +1 MHz and not on the spike at the center (section 16), and record 10 seconds at 8 Msps:

```sh
$ CF=$((FM_HZ - 1000000))
$ hackrf_transfer -r $REC/fm_${CF}_8M.cs8 -f $CF -s 8000000 -n 80000000 -a 0 -l 16 -g 20
```

| Option | Meaning |
|---|---|
| `-r FILE` | Receive to a file (`-` for standard output) |
| `-f HZ` | Center frequency |
| `-s HZ` | Sample rate |
| `-n N` | Number of samples, then stop (10 s at 8 Msps here); without it, Ctrl-C stops |
| `-a 0`, `-l 16`, `-g 20` | RF amplifier off, LNA 16 dB, VGA 20 dB (section 16) |
| `-b HZ` | Baseband filter bandwidth, when the default isn't wanted |
| `-p 1` | Antenna port power on (active antennas only) |

The output (the line format differs between releases):

```
call hackrf_set_sample_rate(8000000 Hz/8.000 MHz)
call hackrf_set_hw_sync_mode(0)
call hackrf_set_freq(97000000 Hz/97.000 MHz)
Stop with Ctrl-C
16.0 MiB / 1.000 sec = 16.0 MiB/second, average power -21.4 dBfs
16.0 MiB / 1.000 sec = 16.0 MiB/second, average power -21.5 dBfs
...
Exiting...
Total time: 10.00012 s
```

Two numbers to watch. The **rate** must match `2 × fs` bytes per second: 8 Msps × 2 bytes = 16 MB/s, printed as `16.0` because the tool divides by 10⁶ even though it writes "MiB". Less means samples are being lost (section 26). Recent releases may append buffer and overrun counters to each line; a non-zero overrun count also means lost samples. The **average power** should stay well below 0 dBfs; a value near 0 means clipping (section 16).

**The file** has no header: it is a raw sequence of bytes `I0 Q0 I1 Q1 ...`, each a signed 8-bit integer (-128 to 127). That format is called **cs8** (complex signed 8-bit), `ci8` in SigMF. The center frequency and sample rate exist only in the file name, which is why this note puts them there, or in a SigMF metadata file (section 20). Ten seconds at 8 Msps is 160 MB; at 20 Msps, 400 MB.

**Viewing it** in inspectrum, which reads the format from the extension (`.cs8`, `.cu8`, `.cs16`, `.cf32`):

```sh
$ inspectrum $REC/fm_${CF}_8M.cs8
```

Set the sample rate to 8000000 in the side panel. Time runs down, frequency across; the FM station is a wide band 1 MHz right of the center. inspectrum is most useful for bursts (section 21): its cursors measure durations and symbol rates.

**Sweeping a wide range.** `hackrf_sweep` retunes quickly across a range and outputs power per frequency bin, faster than any GUI receiver:

```sh
$ hackrf_sweep -f 80:120 -w 100000 -a 0 -l 16 -g 20 -1 -r $REC/sweep_80-120.csv
```

| Option | Meaning |
|---|---|
| `-f MIN:MAX` | Range in MHz |
| `-w HZ` | Bin width |
| `-1` | One sweep, then exit (without it, sweeps repeat until Ctrl-C) |
| `-r FILE` | Output file (standard output by default) |

Each output line covers a slice of a few MHz: date, time, low and high frequencies in Hz, bin width, number of samples, then one power value per bin, in dB, for example (truncated):

```
2026-11-12, 21:04:31.512048, 80000000, 85000000, 100000.00, 20, -71.32, -70.85, -69.97, -72.10, ...
```

A short script turns sweeps into a max-hold plot, which shows every transmitter in the range:

```python
#!/usr/bin/env python3
# sweep-plot.py FILE: max-hold plot of hackrf_sweep CSV output
import sys
import numpy as np
import matplotlib.pyplot as plt

peak = {}
for line in open(sys.argv[1]):
    f = line.split(",")
    lo, step = float(f[2]), float(f[4])
    for i, db in enumerate(f[6:]):
        hz = lo + (i + 0.5) * step
        peak[hz] = max(peak.get(hz, -200.0), float(db))
hz = np.array(sorted(peak))
plt.plot(hz / 1e6, [peak[h] for h in hz])
plt.xlabel("MHz"); plt.ylabel("dB (uncalibrated)"); plt.grid(True)
plt.show()
```

```sh
$ python3 $SDR/sweep-plot.py $REC/sweep_80-120.csv
```

The power values are relative (section 6): they compare frequencies within one sweep, not with other devices.

## 16. Gain, overload and calibration

**Gain staging.** Too little gain buries weak signals under the receiver's own noise; too much clips the ADC or overloads the front end, and creates signals that don't exist. A starting procedure for the HackRF:

1. Start with the RF amplifier off, LNA 16 dB, VGA 20 dB.
2. Raise the LNA in 8 dB steps while watching the noise floor on a spectrum display. Stop when it rises by a few dB: from then on, the noise you see comes from the antenna, and more gain only reduces dynamic range.
3. Use the VGA to set the digital level: peaks well below full scale, average power in the -30 to -15 dBfs range.
4. Turn the RF amplifier on only for weak signals with no strong transmitter nearby, usually above 1 GHz.

**Clipping** shows in the time domain: in a *QT GUI Time Sink*, I or Q flat at ±1.0 (±127 in the raw file). In the spectrum it shows as a raised floor and spurs everywhere.

**Front-end overload** is subtler: a strong signal outside the band you look at (FM broadcast, a nearby cell tower, a pager transmitter) saturates the amplifiers or the mixer before any filter can remove it. The result is **intermodulation**: signals at combinations of the strong ones (`2·f1 - f2`, `f1 + f2`). **The 10 dB test** tells real signals from products: lower the gain by 10 dB (or insert a 10 dB attenuator). A real signal drops by 10 dB; a third-order product drops by about 30 dB and often disappears.

| Fix | When |
|---|---|
| Lower the front-end gain first (amplifier, then LNA) | Always the first step |
| A band-stop filter for the offending band (FM broadcast is the usual one) | A known strong band outside the one you want |
| A band-pass filter for the band you want | A fixed application (ADS-B at 1090 MHz, GNSS) |
| Move the antenna away from the transmitter, or indoors | A tower or a pager transmitter next door |
| A receiver with more bits and better front-end filtering | Constant strong-signal environments (section 9) |

**The DC spike.** In a zero-IF stage, DC offsets and LO leakage appear as a spike at exactly the center frequency. Two fixes:

- **Offset tuning**: tune the hardware a few hundred kHz to 1 MHz away from the signal, and shift it to 0 Hz in software (section 18). The spike stays where nothing is.
- A **DC Blocker** block (a narrow high-pass filter). It also removes the signal's own content near 0 Hz, so it's fine for a wide signal but not for one centered on the spike.

**IQ imbalance and images.** If the I and Q paths differ slightly in gain or phase, every signal gets a weak **mirror image** at the opposite offset: a signal at `fc + 1 MHz` creates a ghost at `fc - 1 MHz`, usually 25 to 40 dB lower. To tell an image from a real signal, change `fc` by 100 kHz: a real signal stays at the same absolute frequency, and an image moves by 200 kHz. Offset tuning puts the image where it does no harm. GQRX has an IQ balance setting; AD936x-based devices (Pluto, USRP B2xx, bladeRF 2.0) correct it on chip.

**Spurs** from the device's own clocks, mixers and USB activity show as narrow fixed lines. A spur stays at the same offset from the center when you retune, or jumps around; a real signal stays put in absolute frequency. Note the spurs of your device at the frequencies you use.

**Frequency error.** The crystal's error is a fraction of its frequency, given in **parts per million** (ppm), and every frequency derived from it carries the same fraction:

```
error (Hz) = ppm × f / 1e6        20 ppm at 100 MHz: 2 kHz    at 1 GHz: 20 kHz    at 2.4 GHz: 48 kHz
```

That's harmless for FM broadcast (200 kHz channels), annoying for narrow FM (12.5 kHz channels), and blocking for LTE cell search and GNSS acquisition, which only search a limited frequency range. The sample rate carries the same error, which matters for long recordings and timing measurements.

**Measuring the error:** receive a signal whose frequency is known to be accurate, and compare. Measure after 10 to 15 minutes of warm-up; the crystal drifts by a few ppm as the board heats.

| Reference | Accuracy | How |
|---|---|---|
| An LTE or NR cell | Base stations hold ±0.05 ppm (3GPP TS 36.104, TS 38.104) | A cell scanner reports the offset (section 27) |
| A GSM cell, where they still exist | Same requirement | `kal` (kalibrate) for the device |
| A GPS-disciplined signal generator or reference | Better than 0.01 ppm | Measure the peak of its tone on a fine FFT |
| FM broadcast carriers | Allowed ±2 kHz: too loose | Not a reference |

If the measured frequency of a known signal is `f_meas` and its true frequency `f_true`, the error is `ppm = (f_meas - f_true) / f_true × 1e6`. A fast crystal makes signals appear **low**. To correct, tune to `f × (1 + ppm/1e6)` with the ppm value as measured (negative when signals appear low), or use the framework's correction parameter (gr-osmosdr: *Freq. Corr. (ppm)*). Recalibrate when the temperature changes a lot.

**An external reference** removes the problem instead: a 10 MHz signal from a GPS-disciplined oscillator (GPSDO) on CLKIN brings the HackRF to the reference's accuracy, parts per billion. Check that it is in use:

```sh
$ hackrf_clock -i
```

The output reports whether a clock signal is detected on CLKIN.

## 17. GNU Radio concepts: flowgraphs, blocks, streams, tags and messages

GNU Radio is a framework of signal processing **blocks** written in C++ with Python bindings, a runtime that moves samples between them, and a graphical editor, **GNU Radio Companion** (GRC). A program is a **flowgraph**: blocks connected output to input, from **sources** (an SDR, a file, a signal generator) to **sinks** (audio, a file, a display, a network socket).

```
 Soapy HackRF Source ──> Frequency Xlating FIR Filter ──> WBFM Receive ──> Rational Resampler ──> Audio Sink
   complex, 8 Msps          complex, 500 ksps                float, 50 ksps     float, 48 ksps
         │
         └──> QT GUI Frequency Sink
```

**Streams and items.** Each connection carries a stream of **items** of one type. GRC colors ports by type, and connecting two different types is an error:

| Type | C++ type | Size | GRC port color | Common use |
|---|---|---|---|---|
| complex | `gr_complex` (two float32) | 8 bytes | Blue | IQ samples |
| float | `float` | 4 bytes | Orange | Audio, demodulated signals, magnitudes |
| int, short | `int32_t`, `int16_t` | 4, 2 bytes | Green, yellow | Raw device samples, counters |
| byte | `uint8_t` / `int8_t` | 1 byte | Purple | Bits (one bit per byte), raw cs8/cu8 samples, packet bytes |
| message | PMT | | Grey, dashed connection | Asynchronous messages (below) |

A port can also carry **vectors** of N items (an FFT frame of 1024 complex values is one item of a vector stream).

**The sample rate isn't in the stream.** A block only sees numbers; the rate is a parameter you give to the blocks that need it (filters, demodulators, displays). If two blocks disagree, nothing fails: the audio plays at the wrong pitch or a filter cuts the wrong band. Keep the rates in GRC variables (`samp_rate`, `quad_rate`) and derive every block's parameters from them.

**What sets the pace.** A hardware source produces samples at its rate and an audio sink consumes them at its rate; the flowgraph runs as fast as they allow. A flowgraph with only a file source and a GUI sink has no clock and runs as fast as the CPU can: the **Throttle** block limits it to a given rate. Use a Throttle only in flowgraphs with no hardware or audio clock (section 20); two clocks in one flowgraph drift apart.

**Kinds of blocks:**

| Kind | Items in : out | Examples |
|---|---|---|
| Sync | 1 : 1 | Multiply, Complex to Mag, Quadrature Demod |
| Decimator | N : 1 | FIR filters with decimation, Keep 1 in N |
| Interpolator | 1 : N | Repeat, interpolating FIR filters |
| General | Any ratio, decided at run time | Rational Resampler, Symbol Sync, packet decoders |
| Hierarchical | A group of blocks presented as one | WBFM Receive (a demodulator, a de-emphasis filter, a decimating low-pass filter) |

**The scheduler.** The default scheduler runs **each block in its own thread**. Between two blocks is a circular buffer. A block's `work()` function is called with as many input items as are available and as much output space as is free, and returns how many it produced. When a buffer fills, the block upstream waits. That back-pressure is fine between software blocks; a hardware source can't wait, so when the flowgraph is too slow, its driver drops samples and reports an **overflow** (section 26).

**Tags** attach metadata to one item of a stream: a key and a value at an absolute item index, traveling with the samples through the blocks. Examples: UHD sources tag the first sample with `rx_time` and `rx_freq`; packet blocks mark packet starts with a length tag (`packet_len`); a burst transmitter uses `tx_sob` and `tx_eob` (start and end of burst). The *Tag Debug* block prints the tags it sees.

**Messages** are asynchronous: a block posts a message on a message port, not tied to any sample. Examples: a GUI sends a `freq` command to the Soapy source to retune it; a decoder outputs each decoded packet as a **PDU** (protocol data unit: a dictionary of metadata plus a vector of bytes or samples); *Message Debug* prints them. Values in tags and messages are **PMTs** (polymorphic types: numbers, strings, dictionaries, vectors).

**GNU Radio Companion.** GRC saves a flowgraph as a `.grc` file (YAML) and **generates** a Python program from it, then runs that program. The *Options* block chooses the output: a Qt GUI application, a no-GUI program, or a hierarchical block for reuse in other flowgraphs. The generated Python can be read, run without GRC, and copied as the starting point of a hand-written program (section 18). Use GRC variables for values and *QT GUI Range* blocks for sliders: changing them at run time calls the matching setters in the running blocks.

```sh
$ gnuradio-companion $SDR/fm_rx.grc
```

**GNU Radio 3.10 and 4.0.** This note uses **3.10**, the stable line packaged by distributions (3.10.12.0 in Debian 13). **GNU Radio 4.0** is a rewrite (a C++23 block API, a new scheduler, compile-time graph checks), in release candidates since March 2026 and not yet tagged final in November 2026. Flowgraphs and out-of-tree modules for 3.10 don't carry over to 4.0 as they are; check the project's news before starting a long-lived project on either.

## 18. A first flowgraph: an FM broadcast receiver

FM broadcast is a good first signal: strong, continuous, and the result is audible. A station occupies about 200 kHz around its frequency. The receiver must take the 8 Msps stream from the HackRF, select that 200 kHz, demodulate it, and deliver audio at the sound card's 48 kHz.

**The rate plan** comes first. Every rate must divide cleanly into the next one:

```
HackRF, fc = station - 1 MHz        8 Msps complex      station at +1 MHz (offset tuning, section 16)
  │ Frequency Xlating FIR Filter: shift by -1 MHz, low-pass 100 kHz, decimate by 16
  ▼                                  500 ksps complex
  │ WBFM Receive: FM demodulation, de-emphasis, decimate by 10
  ▼                                  50 ksps float (mono audio)
  │ Rational Resampler: × 24 / 25
  ▼                                  48 ksps float  ──> Audio Sink
```

**The blocks in GRC:**

| Block | Parameter | Value |
|---|---|---|
| Options | Generate Options | QT GUI |
| Variable `samp_rate` | | `8e6` |
| Variable `offset` | | `1e6` |
| QT GUI Range `station` | Default, start, stop, step | `98e6`, `87.5e6`, `108e6`, `100e3` |
| QT GUI Range `vga` | Default, start, stop, step | `20`, `0`, `62`, `2` |
| Soapy HackRF Source | Sample rate | `samp_rate` |
| | Center frequency | `station - offset` |
| | Bandwidth | `0` (the driver picks the filter) |
| | Amplifier, IF (LNA) gain, VGA gain | off, `16`, `vga` |
| Frequency Xlating FIR Filter | Decimation | `16` |
| | Taps | `firdes.low_pass(1, samp_rate, 100e3, 50e3)` |
| | Center frequency | `offset` |
| | Sample rate | `samp_rate` |
| WBFM Receive | Quadrature rate | `samp_rate / 16` |
| | Audio decimation | `10` |
| Rational Resampler (float) | Interpolation, decimation | `24`, `25` |
| Multiply Const (float) | Constant | `0.5` (volume) |
| Audio Sink | Sample rate | `48000` |
| QT GUI Frequency Sink | Center frequency, bandwidth | `station - offset`, `samp_rate`; input from the source |
| QT GUI Waterfall Sink | Same | Same |

Parameter labels vary slightly between 3.10 releases. Where the WBFM Receive block offers a de-emphasis time constant, use 50 µs in Europe and 75 µs in the Americas.

**What each choice does:**

- **Offset tuning**: the station sits 1 MHz away from the DC spike and from the IQ image of the center (section 16).
- **The filter**: a 100 kHz cutoff with a 50 kHz transition keeps the station and rejects its neighbors. A narrower transition means more taps and more CPU; `len(taps)` in a Python shell shows how many (a few hundred here). The *Frequency Xlating FIR Filter* computes only the outputs it keeps after decimation, so its cost is taps × output rate.
- **Decimating early**: everything after the filter runs at 500 ksps instead of 8 Msps.
- **The resampler**: 50 kHz to 48 kHz is the ratio 24/25. Audio cards accept 44.1 or 48 kHz; feeding them another rate gives the wrong pitch or underruns.

**Console messages:**

| Message | Meaning | Fix |
|---|---|---|
| `aU` | Audio underrun: the sound card wanted samples that weren't there | Check the rate plan ends at the sink's rate; check the CPU load; check that no Throttle also paces the flowgraph |
| `O`, or an overflow message from the driver | The hardware delivered samples nobody read in time; samples were lost | Lower the sample rate, decimate earlier, close GUI sinks (section 26) |
| Occasional `aU` after hours | The SDR clock and the sound card clock differ by a few ppm | Normal for a long-running receiver; an adaptive resampler removes it |

**The same receiver as a headless Python program.** Without Qt, it runs over SSH or in the background:

```python
#!/usr/bin/env python3
# fm_rx.py STATION_HZ: headless wideband FM receiver, HackRF, GNU Radio 3.10
import argparse
import signal
import sys

from gnuradio import analog, audio, filter, gr, soapy
from gnuradio.fft import window
from gnuradio.filter import firdes


class FmRx(gr.top_block):
    def __init__(self, station, lna, vga, tau, samp_rate=8e6, offset=1e6):
        gr.top_block.__init__(self, "fm_rx")
        self.offset = offset
        decim = 16
        quad_rate = samp_rate / decim                       # 500 ksps

        self.src = soapy.source("driver=hackrf", "fc32", 1, "", "", [""], [""])
        self.src.set_sample_rate(0, samp_rate)
        self.src.set_bandwidth(0, 0)
        self.src.set_gain(0, "AMP", False)
        self.src.set_gain(0, "LNA", lna)
        self.src.set_gain(0, "VGA", vga)
        self.set_station(station)

        taps = firdes.low_pass(1.0, samp_rate, 100e3, 50e3, window.WIN_HAMMING)
        self.xlate = filter.freq_xlating_fir_filter_ccf(decim, taps, offset, samp_rate)
        self.demod = analog.wfm_rcv(quad_rate=quad_rate, audio_decimation=10, deemph_tau=tau)
        self.resamp = filter.rational_resampler_fff(interpolation=24, decimation=25)
        self.sink = audio.sink(48000, "", True)

        self.connect(self.src, self.xlate, self.demod, self.resamp, self.sink)

    def set_station(self, station):
        self.src.set_frequency(0, station - self.offset)


def main():
    p = argparse.ArgumentParser(description="Wideband FM receiver for a HackRF")
    p.add_argument("station", type=float, help="station frequency in Hz")
    p.add_argument("--lna", type=float, default=16, help="LNA gain, 0 to 40 dB in 8 dB steps")
    p.add_argument("--vga", type=float, default=20, help="VGA gain, 0 to 62 dB in 2 dB steps")
    p.add_argument("--tau", type=float, default=50e-6,
                   help="de-emphasis time constant: 50e-6 in Europe, 75e-6 in the Americas")
    a = p.parse_args()

    tb = FmRx(a.station, a.lna, a.vga, a.tau)

    def stop(sig=None, frame=None):
        tb.stop()
        tb.wait()
        sys.exit(0)

    signal.signal(signal.SIGINT, stop)
    signal.signal(signal.SIGTERM, stop)
    tb.start()
    tb.wait()


if __name__ == "__main__":
    main()
```

```sh
$ python3 $SDR/fm_rx.py $FM_HZ --lna 16 --vga 20
```

The calls are the ones GRC generates for the same blocks. `--tau` sets the de-emphasis; without it the block's default is 75 µs, which sounds dull and noisy in Europe. `tb.start()` starts one thread per block and returns; `tb.wait()` blocks until the flowgraph ends, which for a hardware source is never, so the signal handler stops it.

## 19. More receivers: AM airband and narrowband FM

Two narrowband receivers that reuse the FM receiver's structure and apply the multistage decimation of section 4. Both start from the HackRF at 8 Msps, tuned 1 MHz below the channel, and end at 48 kHz audio.

**The rate plan**, shared by both:

```
HackRF, fc = channel - 1 MHz           8 Msps complex
  │ Frequency Xlating FIR Filter: shift by -1 MHz, low-pass 40 kHz (transition 80 kHz), decimate by 50
  ▼                                    160 ksps complex
  │ Low Pass Filter: the channel filter, decimate by 5
  ▼                                    32 ksps complex
  │ Pwr Squelch: mutes the audio between transmissions
  ▼
  │ demodulator (AM or NBFM)
  ▼                                    32 or 16 ksps float
  │ Rational Resampler to 48 ksps ──> Multiply Const (volume) ──> Audio Sink 48000
```

The first filter only protects the final channel from aliasing (section 4): its wide transition keeps it short. The second one, at 160 ksps, shapes the channel.

**AM airband.** Aircraft voice is AM between 118 and 137 MHz, in 25 kHz or (in Europe) 8.33 kHz channels. Listening is legal in many countries but restricted in some (the UK among them): check before you do.

| Block | Parameter | Value |
|---|---|---|
| Variable `samp_rate`, `offset` | | `8e6`, `1e6` |
| QT GUI Range `channel` | Default, start, stop, step | `118.1e6`, `118e6`, `137e6`, `8.33e3` |
| Soapy HackRF Source | Center frequency | `channel - offset`; LNA 24 to 32, VGA 20 to 30 (antenna-dependent) |
| Frequency Xlating FIR Filter | Decimation, taps, center | `50`, `firdes.low_pass(1, samp_rate, 40e3, 80e3)`, `offset` |
| Low Pass Filter (complex) | Decimation, sample rate, cutoff, transition | `5`, `160e3`, `5e3`, `2e3` (8.33 kHz channels: `3.5e3`, `1.5e3`) |
| Pwr Squelch | Threshold (dB), alpha | A few dB above the noise on the frequency sink, `1e-3` |
| Complex to Mag | | (the AM envelope) |
| DC Blocker (float) | Length | `64` (removes the carrier's constant level) |
| AGC (float) | Rate, reference | `1e-4`, `0.3` (levels distant and close aircraft) |
| Rational Resampler (float) | Interpolation, decimation | `3`, `2` (32 to 48 ksps) |
| Audio Sink | Sample rate | `48000` |

The same chain in Python, to put in the structure of the FM receiver's `__init__` (section 18):

```python
self.xlate = filter.freq_xlating_fir_filter_ccf(
    50, firdes.low_pass(1.0, samp_rate, 40e3, 80e3), offset, samp_rate)
self.chan = filter.fir_filter_ccf(5, firdes.low_pass(1.0, 160e3, 5e3, 2e3))
self.squelch = analog.pwr_squelch_cc(-50, 1e-3, 0, True)    # threshold in dB: set from the display
self.mag = blocks.complex_to_mag()
self.dc = filter.dc_blocker_ff(64, True)
self.agc = analog.agc_ff(1e-4, 0.3, 1.0)
self.resamp = filter.rational_resampler_fff(interpolation=3, decimation=2)
self.connect(self.src, self.xlate, self.chan, self.squelch, self.mag,
             self.dc, self.agc, self.resamp, self.sink)
```

(Add `blocks` to the imports.) The squelch threshold is in dB relative to full scale, like the levels of section 6: read the noise level in a *QT GUI Frequency Sink* and set the threshold a few dB above it.

**Narrowband FM.** Voice FM on the amateur bands (the 2 m calling frequency is 145.500 MHz in Europe), PMR446 and business radio uses ±2.5 kHz of deviation in 12.5 kHz channels, or ±5 kHz in 25 kHz channels. Listening to amateur radio is legal almost everywhere; other services fall under the rules of section 13.

| Block | Parameter | Value |
|---|---|---|
| Front end | | As for AM, with `channel` around `145.5e6` and a 12.5 kHz step |
| Low Pass Filter (complex) | Cutoff, transition | `6e3`, `2e3` (25 kHz channels: `8e3`, `3e3`) |
| Pwr Squelch | | As for AM |
| NBFM Receive | Audio rate, quadrature rate, max deviation | `16000`, `32000`, `5e3` |
| Rational Resampler (float) | Interpolation, decimation | `3`, `1` (16 to 48 ksps) |

In Python, the demodulator part becomes `analog.nbfm_rx(audio_rate=16000, quad_rate=32000, tau=75e-6, max_dev=5e3)` followed by `filter.rational_resampler_fff(3, 1)`; the quadrature rate must be a whole multiple of the audio rate.

**Checking a receiver.** Put a *QT GUI Frequency Sink* after each stage: the channel should be centered at 0 Hz after the first filter, alone after the second, and the audio spectrum after the demodulator should stop around 3 kHz for voice. A signal off center after the first filter means the offset or the frequency correction is wrong (section 16).

## 20. Recordings: file formats, SigMF and offline processing

Recording once and processing many times is the normal way to develop a receiver: the same samples, every time, without the device.

**Sample formats:**

| Name | SigMF `core:datatype` | Bytes per complex sample | Values | Written by |
|---|---|---|---|---|
| cs8 | `ci8` | 2 | -128 to 127 | `hackrf_transfer` |
| cu8 | `cu8` | 2 | 0 to 255, zero at 127.5 | `rtl_sdr` (RTL-SDR) |
| cs16 | `ci16_le` | 4 | 16-bit integers; often 12-bit values in 16 bits | Pluto (libiio), USRP (`sc16`), bladeRF (`SC16_Q11`) |
| cf32 | `cf32_le` | 8 | float32, about ±1.0 | GNU Radio *File Sink* of type complex, GQRX raw I/Q recordings |
| IQ WAV | | 4 (2 channels × 16 bits) | | SDR++ and Windows SDR programs; I and Q as left and right |

**Converting** a HackRF recording to cf32 in NumPy:

```python
import numpy as np

raw = np.fromfile("fm.cs8", dtype=np.int8).astype(np.float32) / 128.0
iq = (raw[0::2] + 1j * raw[1::2]).astype(np.complex64)
iq.tofile("fm.cf32")

# other formats:
# cu8  (RTL-SDR): r = (np.fromfile(f, np.uint8).astype(np.float32) - 127.5) / 127.5
# cs16 (12-bit):  r = np.fromfile(f, np.int16).astype(np.float32) / 2048.0
# cf32:           iq = np.fromfile(f, np.complex64)
```

Memory grows eightfold from cs8 to complex64: 10 seconds at 8 Msps is 160 MB on disk and 640 MB as complex64. For long recordings, open the file with `np.memmap` and process it in blocks.

**A spectrum from a recording**, averaged over many FFTs:

```python
import numpy as np
import matplotlib.pyplot as plt

fs, fc, n = 8e6, 97e6, 4096
iq = np.fromfile("fm.cf32", np.complex64)
frames = iq[: (len(iq) // n) * n].reshape(-1, n)[:2000]           # 2000 FFTs of 4096 samples
spec = np.fft.fftshift(np.fft.fft(frames * np.hanning(n), axis=1), axes=1)
psd = 10 * np.log10(np.mean(np.abs(spec) ** 2, axis=0))
freq = fc + np.fft.fftshift(np.fft.fftfreq(n, 1 / fs))
plt.plot(freq / 1e6, psd); plt.xlabel("MHz"); plt.ylabel("dB (relative)"); plt.grid(True)
plt.show()
```

**Replaying a recording through a flowgraph.** Replace the SDR source with a *File Source* (type complex, repeat on) reading the cf32 file, and keep the rest of the flowgraph. Whether a *Throttle* is needed depends on the sinks:

| Sinks in the flowgraph | Throttle |
|---|---|
| An Audio Sink | No: the sound card paces the flowgraph |
| Only GUI sinks | Yes, at the recording's sample rate, right after the File Source |
| Only file sinks or decoders, batch processing | No: let it run as fast as the CPU can |

For a raw cs8 file, *File Source* (type byte) followed by *IChar To Complex* with a scale factor of `1/128` does the conversion inside the flowgraph. Most GNU Radio examples expect cf32, so converting once is simpler.

**Head** passes N items and then ends the flowgraph: `File Source → Head (N = 8e6) → ...` processes the first second of a recording and stops, which suits tests and batch jobs.

**Recording from a flowgraph:** a *File Sink* of type complex writes cf32. Record after the first decimating filter when you only need one channel: 500 ksps instead of 8 Msps is 16 times less disk.

**SigMF metadata.** A raw file loses its frequency, rate and format as soon as it's renamed. SigMF (the Signal Metadata Format) keeps them in a JSON file next to the data: `NAME.sigmf-data` (the raw samples, unchanged) and `NAME.sigmf-meta`:

```json
{
  "global": {
    "core:datatype": "ci8",
    "core:sample_rate": 8000000,
    "core:version": "1.2.0",
    "core:hw": "HackRF One r9, ANT500, amp off, LNA 16 dB, VGA 20 dB",
    "core:recorder": "hackrf_transfer 2026.01.3",
    "core:description": "FM broadcast band, station at +1 MHz"
  },
  "captures": [
    { "core:sample_start": 0, "core:frequency": 97000000, "core:datetime": "2026-11-12T20:04:31Z" }
  ],
  "annotations": [
    { "core:sample_start": 0, "core:sample_count": 80000000,
      "core:freq_lower_edge": 97900000, "core:freq_upper_edge": 98100000,
      "core:label": "FM station" }
  ]
}
```

`captures` records each retune (a new entry at the sample where the frequency changed); `annotations` marks signals in time and frequency. The `sigmf` Python package reads and validates these files, and viewers such as IQEngine display them with their annotations. Record the gains and the antenna in `core:hw`: without them, a recording's levels can't be compared with another's.

## 21. Digital signals: decoding a 433 MHz sensor

Cheap wireless devices in the 433 MHz band (weather sensors, doorbells, remote sockets) mostly use **OOK** (on-off keying: the carrier is on or off), sometimes 2-FSK (two frequencies). Their frames are short bursts, repeated a few times. This section decodes one of your own devices; the method is the same for any unknown signal.

**1. Find it.** In GQRX or SDR++, tune to 433.92 MHz with a few Msps of bandwidth and watch the waterfall: weather sensors send every 30 to 60 seconds, doorbells and remotes when pressed. Cheap transmitters can be 100 to 200 kHz off their nominal frequency, so note where the bursts really are.

**2. Record a burst.** Tune 1 MHz below and record 3 seconds while you press the button (or around the sensor's next transmission):

```sh
$ CF=$((ISM_HZ - 1000000))
$ hackrf_transfer -r $REC/ism_${CF}_8M.cs8 -f $CF -s 8000000 -n 24000000 -a 0 -l 24 -g 20
```

**3. Look at it** in inspectrum (sample rate 8000000). Zoom into a burst. Right-click it and add an **amplitude plot** derived from the selection: the pulses appear as a square wave. Enable the cursors and set them over a few pulses to read their duration and the symbol rate.

**4. Measure the pulses.** A short script shifts the burst to 0 Hz, takes the envelope, and prints the width of each pulse and gap. The offset argument is where the burst sits relative to the center (about +920 kHz for a sensor exactly on 433.92 MHz):

```python
#!/usr/bin/env python3
# ook-pulses.py FILE.cs8 FS OFFSET_HZ: pulse and gap widths of the OOK bursts in a recording
import sys
import numpy as np

path, fs, off = sys.argv[1], float(sys.argv[2]), float(sys.argv[3])
raw = np.fromfile(path, np.int8).astype(np.float32) / 128.0
iq = (raw[0::2] + 1j * raw[1::2]).astype(np.complex64)
iq *= np.exp(-2j * np.pi * off / fs * np.arange(len(iq))).astype(np.complex64)  # burst to 0 Hz
width = int(fs / 200e3)                                     # moving average: ~200 kHz low-pass
env = np.abs(np.convolve(iq, np.ones(width, np.float32) / width, mode="same"))
threshold = (env.max() + np.median(env)) / 2                 # halfway between noise and pulses
on = env > threshold
edges = np.flatnonzero(np.diff(on.astype(np.int8))) + 1
if len(edges) < 2:
    sys.exit("no burst found: check the offset, the gain and the recording")
state = on[edges[0]]
for w in np.diff(edges)[:300] / fs * 1e6:
    print(f"{'pulse' if state else 'gap  '} {w:9.1f} us")
    state = not state
```

```sh
$ python3 $SDR/ook-pulses.py $REC/ism_${CF}_8M.cs8 8e6 920e3
```

The output has this shape (the widths depend on the device):

```
pulse     500.4 us
gap      1001.2 us
pulse     499.9 us
gap      2003.0 us
pulse     500.1 us
gap      1000.8 us
...
gap      9001.5 us
```

Two or three distinct widths, then a long gap between repetitions of the frame.

**5. Find the line code:**

| Code | What carries the bit | Looks like |
|---|---|---|
| PWM (pulse width) | Short pulse = one value, long pulse = the other; constant period | Two pulse widths, gaps that complement them |
| PPM (pulse position, gap width) | Constant pulse; short or long gap | One pulse width, two gap widths (the output above) |
| Manchester | The direction of the transition in the middle of each bit | Pulses and gaps of one or two half-bit widths |
| NRZ | The level during each bit period | Widths that are multiples of one bit period |

**6. Turn bits into fields.** Write the bits of several frames one above the other and compare them with what changed between transmissions (the temperature, the button pressed): the constant part is a preamble or an identifier, a changing byte or two is the value, and the last bits are often a checksum or a CRC.

**The same steps in GNU Radio**, live or on a recording:

```
Source ─> Frequency Xlating FIR Filter ─> Complex to Mag ─> Moving Average ─> QT GUI Time Sink (triggered)
          center = offset, decimation 32,                    length 10,         ─> Threshold ─> Float To Char ─> File Sink
          low-pass 100 kHz: 250 ksps                         scale 1/10            (hysteresis)    (0 and 1 bytes)
```

Set the time sink's trigger to *Normal* on a level between noise and pulses: it then shows each burst, still on screen. The *Threshold* block's two levels (low and high) give hysteresis, so noise on the edges doesn't create extra pulses.

**Reference tools:**

- **rtl_433** decodes several hundred device types and has a generic pulse analyzer. It is built around sample rates of 250 kHz to about 2 Msps, below the 8 Msps the HackRF needs (section 11). Two clean ways to use it:

  - **Live, with an RTL-SDR**, the device it was written for: low IF, so no spike at the center, and 250 kHz is plenty for these sensors.
  - **On a HackRF recording**, after bringing the burst to 0 Hz and decimating it to 1 Msps. This script does both:

```python
#!/usr/bin/env python3
# iq-decimate.py IN.cs8 FS OFFSET_HZ FACTOR OUT.cf32: shift OFFSET_HZ to 0 Hz, filter, decimate
import sys
import numpy as np
from scipy.signal import resample_poly

src, fs, off, m, dst = sys.argv[1], float(sys.argv[2]), float(sys.argv[3]), int(sys.argv[4]), sys.argv[5]
raw = np.fromfile(src, np.int8).astype(np.float32) / 128.0
iq = raw[0::2] + 1j * raw[1::2]
iq = iq * np.exp(-2j * np.pi * off / fs * np.arange(len(iq)))   # wanted signal to 0 Hz
out = resample_poly(iq, 1, m)                                    # anti-alias low-pass, keep 1 in m
out.astype(np.complex64).tofile(dst)
print(f"{len(out)} samples at {fs / m:.0f} sps written to {dst}")
```

```sh
$ python3 $SDR/iq-decimate.py $REC/ism_${CF}_8M.cs8 8e6 920e3 8 $REC/ism_433.92M_1M.cf32
$ rtl_433 -r $REC/ism_433.92M_1M.cf32 -s 1M -A      # -A: pulse analysis and a guess at the coding
$ rtl_433 -f 433.92M                                # live on an RTL-SDR, all known decoders
```

  Its analyzer output proposes a flexible decoder (`-X 'n=name,m=OOK_PPM,s=...,l=...,r=...'`) with the measured widths, which decodes the device from then on.

- **Universal Radio Hacker** (URH, `pipx install urh`) records from a HackRF, detects the modulation and bit length, shows the bits of each frame side by side, and applies decodings (Manchester, inversion). Its generator tab builds frames for transmission (section 24).

**FSK and PSK** need the synchronization loops of section 8; section 22 builds both receivers.

## 22. Digital receivers: QPSK in simulation, FSK on the air

The OOK decoder of section 21 only needs an envelope and a threshold. FSK and PSK receivers need the synchronization loops of section 8. This section builds them in GNU Radio: first a QPSK link entirely in software, where every impairment can be switched on one at a time, then a 2-FSK receiver for a real signal.

**The chains**, block by block. Each block corrects one impairment of a real signal:

| Impairment | FSK chain | PSK chain |
|---|---|---|
| Wrong channel, too much bandwidth | Frequency Xlating FIR Filter | Same |
| Unknown amplitude | (FM demodulation ignores it) | AGC |
| Modulation to symbols | Quadrature Demod (gain `fs / (2π · deviation)`) | (stays complex) |
| Symbol timing | Symbol Sync (Gardner or Mueller-Müller detector, samples per symbol = `fs / baud`) | Symbol Sync with a root-raised-cosine matched filter |
| Frequency and phase offset | (small offsets only shift the demodulated level) | Costas Loop (order 2 for BPSK, 4 for QPSK) |
| Multipath | | Linear Equalizer |
| Symbols to bits | Binary Slicer | Constellation Decoder, then Differential Decoder if differentially coded |
| Start of the packet | Correlate Access Code - Tag Stream (the sync word) | Same |

**A QPSK link in simulation.** No hardware and no transmission: a flowgraph generates QPSK, passes it through a model of the channel, and receives it. It's the best place to learn what each loop does.

```
Random Source ─> Constellation Modulator ─> Channel Model ─> Throttle ─> Symbol Sync ─> Linear Equalizer ─> Costas Loop ─> Constellation Decoder
 (bytes 0-255)    QPSK, 4 samples/symbol      noise, frequency              │               │                │                 │
                  RRC, α = 0.35               offset, timing offset         └── QT GUI Constellation Sinks after each stage ──┘
```

| Block | Parameter | Value |
|---|---|---|
| Variable `qpsk` | | `digital.constellation_qpsk().base()` |
| Variables `sps`, `excess_bw`, `nfilts` | | `4`, `0.35`, `32` |
| Random Source | Type, minimum, maximum | byte, `0`, `256` |
| Constellation Modulator | Constellation, differential, samples per symbol, excess BW | `qpsk`, yes, `sps`, `excess_bw` |
| Channel Model | Noise voltage, frequency offset, epsilon, taps | `0.0`, `0.0`, `1.0`, `[1.0]` to start |
| Throttle | Sample rate | `32000` (any value: it only slows the simulation) |
| Symbol Sync | Timing error detector, samples per symbol, loop bandwidth, damping, max deviation, output samples per symbol | Signal times slope ML, `sps`, `0.045`, `1.0`, `1.5`, `1` |
| | Interpolating resampler, filters, taps | Polyphase filterbank (MMSE), `nfilts`, `firdes.root_raised_cosine(nfilts, nfilts * sps, 1.0, excess_bw, 11 * sps * nfilts)` |
| Linear Equalizer | Taps, samples per symbol, algorithm | `15`, `1`, `digital.adaptive_algorithm_cma(qpsk, 0.0001, 4).base()` |
| Costas Loop | Loop bandwidth, order | `0.0628`, `4` |
| Constellation Decoder | Constellation | `qpsk` (outputs symbol values 0 to 3) |

The Symbol Sync's RRC taps are the matched filter of section 7: the modulator shaped each symbol with an RRC pulse, and the receiver applies the same pulse. The **Channel Model**'s frequency offset is a fraction of the sample rate (`0.002` at 32 ksps is 64 Hz); epsilon is the ratio of the two symbol clocks (`1.0002` is a 200 ppm difference).

**Experiments.** Change one parameter at a time and watch the constellation after each stage; together they show every row of the table at the end of section 8:

| Change | Constellation after Symbol Sync | After the Costas loop |
|---|---|---|
| Noise voltage `0.2` | Clouds around four points | Same clouds: no loop removes noise |
| Frequency offset `0.002` | A ring | Four points again: the loop tracks the offset |
| Frequency offset `0.02`, Costas bandwidth `0.0628` | A ring | Still a ring or unstable: beyond the loop's pull-in range |
| Epsilon `1.0002` | Four points: Symbol Sync follows the clock | Four points |
| Symbol Sync replaced by Keep 1 in 4 | Points smeared, then drifting | Smeared: timing isn't the Costas loop's job |
| Taps `[1.0, 0.25j, 0.1]` (multipath) | Each point split into several | Clean only after the equalizer |
| Costas order `2` on QPSK | | Wrong: the loop locks to the wrong constellation |

**Bits and ambiguity.** QPSK has four positions that look identical after a rotation of 90°, so a Costas loop may lock at any of them. The modulator's *differential* option encodes each symbol as a change from the previous one, and a *Differential Decoder* (modulus 4) after the Constellation Decoder removes the ambiguity. A real protocol then finds its frames with a known sync word (*Correlate Access Code - Tag Stream*).

**A 2-FSK receiver on the air.** For your own transmitter (a sub-GHz radio module, a sensor), measure three things first in inspectrum or on a waterfall: the center frequency, the two tones (their distance is twice the deviation) and the symbol rate. With an example of 9600 Bd and ±4.8 kHz:

| Step | Block | Value |
|---|---|---|
| Channel | Frequency Xlating FIR Filter, from 8 Msps | Decimation `50`, cutoff `12e3`, transition `8e3`: 160 ksps |
| Narrower rate | Low Pass Filter, decimation `2` | 80 ksps, cutoff `12e3`, transition `6e3` |
| Demodulation | Quadrature Demod | Gain `80e3 / (2 * pi * 4.8e3)` ≈ 2.65: the two tones become about +1 and -1 |
| Timing | Symbol Sync (float) | Gardner detector, samples per symbol `80e3 / 9600` ≈ 8.33, loop bandwidth `0.045` |
| Bits | Binary Slicer | (above 0: 1, below: 0) |
| Frames | Correlate Access Code - Tag Stream | The device's sync word, 1 or 2 bit errors allowed |

The channel cutoff follows Carson's rule (section 7): `2 × 4.8 + 9.6` ≈ 19 kHz wide, so 12 kHz on each side leaves room for the transmitter's frequency error. A *QT GUI Time Sink* after the Quadrature Demod should show a two-level signal; if both levels sit above or below zero, the frequency offset is too large, and the *Frequency Xlating FIR Filter*'s center needs correcting.

## 23. Writing your own blocks

**An Embedded Python Block** lives inside the `.grc` file: add the block in GRC, open its code editor, and replace the template. This one passes samples through and tags the start and end of each burst above a threshold, which makes bursts visible to every block downstream:

```python
import numpy as np
import pmt
from gnuradio import gr


class blk(gr.sync_block):
    """Burst tagger: tags the first and last sample of each burst above a threshold"""

    def __init__(self, threshold=0.1):
        gr.sync_block.__init__(self, name="Burst tagger",
                               in_sig=[np.complex64], out_sig=[np.complex64])
        self.threshold = threshold
        self.active = False

    def work(self, input_items, output_items):
        x = input_items[0]
        output_items[0][:] = x
        above = np.abs(x) > self.threshold
        before = np.concatenate(([self.active], above[:-1]))
        for i in np.flatnonzero(above != before):
            self.active = bool(above[i])
            key = "burst_start" if self.active else "burst_end"
            self.add_item_tag(0, self.nitems_written(0) + i, pmt.intern(key), pmt.PMT_T)
        return len(x)
```

The constructor arguments become the block's parameters in GRC. `work()` receives NumPy arrays and must return the number of items it produced. Vectorized NumPy code keeps up with a few Msps; a Python loop over every sample is about a thousand times slower, which is why the loop above runs only over the transitions.

**An out-of-tree (OOT) module** is the way to package blocks in C++ or Python, reuse them across flowgraphs and install them:

```sh
$ cd $SDR
$ gr_modtool newmod lab                    # creates gr-lab/
$ cd gr-lab
$ gr_modtool add -t sync -l cpp burst_tagger --argument-list "float threshold" --add-python-qa
```

| Path | What to edit |
|---|---|
| `include/gnuradio/lab/burst_tagger.h` | The public interface: `make()` and setters |
| `lib/burst_tagger_impl.h`, `lib/burst_tagger_impl.cc` | The implementation: the constructor (input and output signatures) and `work()` |
| `python/lab/qa_burst_tagger.py` | The unit test |
| `grc/lab_burst_tagger.block.yml` | The GRC description: parameters, ports, the generated Python call |
| `python/lab/bindings/` | pybind11 bindings, regenerated by `gr_modtool bind` |

The C++ `work()` of the same block:

```cpp
int burst_tagger_impl::work(int noutput_items,
                            gr_vector_const_void_star& input_items,
                            gr_vector_void_star& output_items)
{
    auto in = static_cast<const gr_complex*>(input_items[0]);
    auto out = static_cast<gr_complex*>(output_items[0]);

    for (int i = 0; i < noutput_items; i++) {
        out[i] = in[i];
        const bool above = std::norm(in[i]) > d_threshold * d_threshold;  // |x|^2 > t^2
        if (above != d_active) {
            d_active = above;
            add_item_tag(0, nitems_written(0) + i,
                         pmt::intern(above ? "burst_start" : "burst_end"), pmt::PMT_T);
        }
    }
    return noutput_items;
}
```

`d_threshold` and `d_active` are members declared in `burst_tagger_impl.h`. A sync block only has `work()`; a general block also implements `forecast()` (how many inputs it needs for a given output) and calls `consume_each()`.

The QA test runs a tiny flowgraph from a vector source to a vector sink and checks the tags:

```python
def test_tags(self):
    src = blocks.vector_source_c([0, 0, 1, 1, 0], False)
    dut = lab.burst_tagger(0.5)
    dst = blocks.vector_sink_c()
    self.tb.connect(src, dut, dst)
    self.tb.run()
    tags = [(t.offset, pmt.symbol_to_string(t.key)) for t in dst.tags()]
    self.assertEqual(tags, [(2, "burst_start"), (4, "burst_end")])
```

**Building, testing and installing.** `gr_modtool bind` parses the header with CastXML, which isn't pulled in by `gnuradio-dev`:

```sh
$ sudo apt install castxml python3-pygccxml
$ gr_modtool bind burst_tagger           # after every change to the public header
$ cmake -B build -DCMAKE_INSTALL_PREFIX=/usr/local
$ cmake --build build -j$(nproc)
$ (cd build && ctest --output-on-failure)
$ sudo cmake --install build && sudo ldconfig
```

Installed under `/usr/local`, the module needs two things to be found:

- **Python**: `python3 -c "from gnuradio import lab"` must work. If it fails with `ModuleNotFoundError`, add the directory the install step printed for `lab/__init__.py` to `PYTHONPATH`.
- **GRC**: the block files go to `/usr/local/share/gnuradio/grc/blocks`, which GRC doesn't search by default. Add it in `~/.gnuradio/config.conf`:

```ini
[grc]
local_blocks_path=/usr/local/share/gnuradio/grc/blocks
```

**VOLK** (Vector-Optimized Library of Kernels) holds SIMD versions (SSE, AVX, NEON) of common vector operations, and GNU Radio's own blocks use it. In your blocks, `volk_32fc_magnitude_squared_32f()` and similar calls replace loops over samples. VOLK picks the fastest implementation from a profile of the machine, written once by:

```sh
$ volk_profile                 # writes ~/.volk/volk_config; minutes, run once per machine
```

**Logging**: in C++, `d_logger->info("burst at {}", nitems_written(0) + i);` (GNU Radio 3.10 uses spdlog-style format strings); in Python blocks, `self.logger.info(...)` where available, or `print`. The log level is set in `~/.gnuradio/config.conf` under `[LOG]`.

## 24. Transmitting safely and legally

**The rules** of section 13 apply in full here: everything in this section goes **into a cable** with attenuators, or into a dummy load. Over the air only with an amateur licence and within its rules, or within the exact rules of a licence-exempt band, with a filter (below).

**The test bench.** The HackRF can't receive while it transmits, so a second receiver watches the output:

```
 HackRF One (TX) ──> 30 dB attenuator ──> 20 dB attenuator ──> RTL-SDR or second SDR (RX)
                     (rated 1 W or more)
```

The arithmetic: at most +15 dBm out, minus 50 dB, gives -35 dBm at the receiver, well under the HackRF's -5 dBm input limit and in the linear range of an RTL-SDR. Keep the receiver input below -30 dBm, and start every test with the TX VGA at 0 dB and the amplifier off. Never connect two SDRs directly, and never point a transmitting antenna at a receiver at close range without attenuation.

**A carrier** for a first check. `-c` sends a constant value to the DAC, which comes out as an unmodulated carrier at the center frequency:

```sh
$ hackrf_transfer -c 64 -f $ISM_HZ -s 8000000 -x 0 -a 0
```

On the receiver, a single line at 433.92 MHz, plus your HackRF's frequency error (section 16).

**Transmitting a file.** `hackrf_transfer -t` sends a cs8 file. This script writes one second of a tone 200 kHz above the center at half amplitude. A whole number of cycles in the file keeps the phase continuous when the file repeats:

```python
#!/usr/bin/env python3
# make-tone.py OUT.cs8: 1 s of a tone at +200 kHz, half amplitude, 8 Msps
import sys
import numpy as np

fs, f, amp = 8e6, 200e3, 0.5
x = amp * np.exp(2j * np.pi * f / fs * np.arange(int(fs)))
out = np.empty(2 * len(x), np.int8)
out[0::2] = np.round(x.real * 127)
out[1::2] = np.round(x.imag * 127)
out.tofile(sys.argv[1])
```

```sh
$ python3 $SDR/make-tone.py $SDR/tone.cs8
$ hackrf_transfer -t $SDR/tone.cs8 -f $((ISM_HZ - 200000)) -s 8000000 -x 10 -a 0 -R
```

`-x` sets the TX VGA (0 to 47 dB), `-a 1` would add the RF amplifier, and `-R` repeats the file until Ctrl-C. The tone lands at 433.92 MHz while the LO, and its leakage, stays 200 kHz away: offset tuning works for transmission too.

**A transmitter in GNU Radio:**

```
Signal Source (complex, cosine, 200 kHz, amplitude 0.5) ──> Soapy HackRF Sink
                                                            sample rate samp_rate, center ISM_HZ - 200e3,
                                                            amplifier off, VGA 0 to start
```

Keep the digital amplitude below about 0.7: values beyond ±1.0 clip in the conversion to 8 bits and spread energy over neighboring frequencies. The decoder of section 21 can be tested the same way: generate the pulses of a known frame (URH's generator tab, or a *Vector Source* of 0 and 1 values repeated to the right pulse widths, multiplied by a carrier), transmit them into the cable, and check that rtl_433 or your own flowgraph decodes the bits you sent.

**Spectral purity.** The HackRF has **no output filtering** for its harmonics and mixer products: a 433 MHz carrier also comes out at 866 MHz, 1.3 GHz and beyond, and other products appear around the wanted signal. Their level varies with frequency and settings (often only a few tens of dB below the carrier). In a cable, that's harmless. Over the air, it would transmit outside the band you're allowed to use: an over-the-air transmitter needs a band-pass or low-pass filter for its band, and a check of the output on a spectrum analyzer (another SDR shows its own harmonics as well, which makes it a poor judge).

**Half duplex.** The HackRF either receives or transmits. Switching means stopping one stream and starting the other, which takes milliseconds and isn't timed precisely. That rules out protocols with a tight receive-to-transmit turnaround: a cellular UE or base station, Wi-Fi acknowledgements, most two-way packet radios. For those, a full-duplex device (Pluto, bladeRF, USRP B210, LimeSDR; section 9).

## 25. Drivers and APIs: libhackrf, SoapySDR, UHD and libiio

**The layers**, from the application down:

```
 application        GNU Radio, GQRX, SDR++, rtl_433, srsRAN, your program
      │
 abstraction        SoapySDR  │  gr-osmosdr  │  (or the vendor API directly)
      │
 vendor library     libhackrf │ librtlsdr │ libiio + libad9361 │ UHD │ libbladeRF │ LimeSuite
      │
 transport          libusb (user space)  │  network  │  libiio's USB or network backend
      │
 kernel             USB host controller and usbfs; no SDR-specific driver for most USB SDRs
```

Most USB SDRs have **no kernel driver**: the vendor library talks to the device through libusb and the kernel's generic usbfs. That's why access is a matter of udev rules and groups (section 14), and why a kernel driver that grabs the device first gets in the way (the RTL-SDR's DVB driver, section 10). The Pluto is the exception: its own Linux kernel drives the radio chip, and the host talks to that kernel's IIO subsystem (below).

**libhackrf directly.** For a small program, the vendor library alone is enough. The callback receives each USB transfer of raw cs8 samples:

```c
/* hackrf-power.c: average power of each USB transfer for 5 s.
 * Build: gcc -O2 -o hackrf-power hackrf-power.c -lhackrf -lm */
#include <libhackrf/hackrf.h>
#include <math.h>
#include <stdio.h>
#include <unistd.h>

static int rx_cb(hackrf_transfer *t)
{
    const int8_t *b = (const int8_t *)t->buffer;
    double p = 0;

    for (int i = 0; i < t->valid_length; i++)
        p += (double)b[i] * b[i];
    p /= t->valid_length / 2;                         /* I² + Q² per complex sample */
    printf("%6.1f dBFS\n", 10 * log10(p / (128.0 * 128.0)));
    return 0;                                         /* non-zero stops the stream */
}

int main(void)
{
    hackrf_device *dev = NULL;

    if (hackrf_init() != HACKRF_SUCCESS || hackrf_open(&dev) != HACKRF_SUCCESS) {
        fprintf(stderr, "no HackRF\n");
        return 1;
    }
    hackrf_set_sample_rate(dev, 8e6);
    hackrf_set_freq(dev, 98000000);
    hackrf_set_amp_enable(dev, 0);
    hackrf_set_lna_gain(dev, 16);
    hackrf_set_vga_gain(dev, 20);

    hackrf_start_rx(dev, rx_cb, NULL);
    sleep(5);
    hackrf_stop_rx(dev);
    hackrf_close(dev);
    hackrf_exit();
    return 0;
}
```

The callback runs in libhackrf's USB thread: it must return quickly, or transfers back up and samples are lost. A real program copies the buffer into a queue and processes it in another thread.

**SoapySDR** is one API (C++, C and Python) for many devices, with one plugin module per device type. GNU Radio's *Soapy* blocks, SDR++, rtl_433, SatDump and many others use it, so a device with a Soapy module works in all of them. In Python (`python3-soapysdr`):

```python
import numpy as np
import SoapySDR
from SoapySDR import SOAPY_SDR_RX, SOAPY_SDR_CF32

sdr = SoapySDR.Device(dict(driver="hackrf"))
sdr.setSampleRate(SOAPY_SDR_RX, 0, 8e6)
sdr.setFrequency(SOAPY_SDR_RX, 0, 98e6)
sdr.setGain(SOAPY_SDR_RX, 0, "LNA", 16)
sdr.setGain(SOAPY_SDR_RX, 0, "VGA", 20)

rx = sdr.setupStream(SOAPY_SDR_RX, SOAPY_SDR_CF32)
sdr.activateStream(rx)
buf = np.empty(65536, np.complex64)
for _ in range(100):
    sr = sdr.readStream(rx, [buf], len(buf))
    if sr.ret < 0:                    # negative: an error code, -4 is SOAPY_SDR_OVERFLOW
        print("error", sr.ret)
        continue
    print(sr.ret, "samples, mean power", np.mean(np.abs(buf[: sr.ret]) ** 2))
sdr.deactivateStream(rx)
sdr.closeStream(rx)
```

Changing the dictionary to `driver=rtlsdr` or `driver=plutosdr` (with the module installed) runs the same code on another device; only the gain names and the sample rate limits change (`SoapySDRUtil --probe` lists them). **SoapyRemote** serves a device over the network: `SoapySDRServer --bind` on the machine with the SDR, `driver=remote,remote=<host>` on the client.

**UHD** is Ettus Research's driver for the USRPs. The FPGA images must match the UHD version, and `uhd_images_downloader` fetches them:

```sh
$ sudo apt install uhd-host
$ sudo uhd_images_downloader
$ uhd_find_devices
$ uhd_usrp_probe                            # daughterboards, ranges, clock and time sources
$ /usr/lib/uhd/examples/rx_samples_to_file --freq 98e6 --rate 8e6 --duration 10 --type short $REC/fm.cs16
```

UHD has what the HackRF lacks: device timestamps on every buffer (`rx_time` tags in GNU Radio), commands timed to a sample, external 10 MHz and PPS inputs, and full duplex. Cellular stacks (srsRAN, OpenAirInterface) are developed mainly against it (section 27). The examples' directory can differ between distributions.

**libiio and the Pluto.** The Pluto's AD9363 is driven by an IIO (Industrial I/O) driver in the Pluto's own Linux kernel. Its settings are IIO attributes (frequency, gain, sample rate) and its samples flow through IIO buffers. The `iiod` daemon on the Pluto serves them over USB or the network, and **libiio** on the host is the client: the same API works locally on the device (`local:`), over USB (`usb:`) and over the network (`ip:`):

```sh
$ sudo apt install libiio-utils python3-pip
$ iio_info -s                                          # find contexts: usb:... and ip:192.168.2.1
$ iio_attr -u ip:192.168.2.1 -c ad9361-phy altvoltage0 frequency 433920000    # RX LO
$ iio_attr -u ip:192.168.2.1 -i -c ad9361-phy voltage0 gain_control_mode manual
$ iio_attr -u ip:192.168.2.1 -i -c ad9361-phy voltage0 hardwaregain 40
```

In `ad9361-phy`, `altvoltage0` is the RX LO and `altvoltage1` the TX LO; `voltage0` is the first RX (input) or TX (output) channel. The sample buffers are on the `cf-ad9361-lpc` device (RX) and `cf-ad9361-dds-core-lpc` (TX). The syntax above is that of libiio 0.2x; libiio 1.0 changes the API and some tool options, so check which version your distribution ships. In Python, **pyadi-iio** wraps the same attributes:

```python
import adi

sdr = adi.Pluto("ip:192.168.2.1")
sdr.sample_rate = int(4e6)
sdr.rx_lo = int(433.92e6)
sdr.rx_rf_bandwidth = int(2e6)
sdr.gain_control_mode_chan0 = "manual"
sdr.rx_hardwaregain_chan0 = 40
sdr.rx_buffer_size = 2 ** 16
x = sdr.rx()               # NumPy complex array; 12-bit sample values
```

In GNU Radio 3.10, the *PlutoSDR Source* and *Sink* blocks (gr-iio, part of GNU Radio) take the same URI.

**The Pluto on the host.** Plugged in over USB, the Pluto shows up as several devices at once:

| USB function | What it gives |
|---|---|
| Mass storage | `config.txt` (network and USB settings), `info.html`, and firmware updates: copy `pluto.frm` to it and eject |
| Network (RNDIS / ECM) | The Pluto at `192.168.2.1`: libiio (`ip:192.168.2.1`) and SSH (`root`, default password `analog`; change it on a shared network) |
| Serial (ACM) | A console, `/dev/ttyACM0` on the host |
| libiio over USB | The `usb:` context |

**Extending its range.** The AD9363 is specified for 325 MHz to 3.8 GHz and 20 MHz of bandwidth. Declaring it as an AD9364 opens 70 MHz to 6 GHz and 56 MHz, outside the chip's specification; it works on most units. Over SSH: `fw_setenv attr_name compatible`, `fw_setenv attr_val ad9364`, then restart the Pluto. The ADI wiki documents it. Throughput over USB 2.0 stays the limit (section 26).

**librtlsdr**, the RTL-SDR's library and command-line tools, and the DVB driver that gets in its way are in section 10.

**Streaming over a network.** `rtl_tcp`, SoapyRemote, or GNU Radio's *ZMQ PUB Sink* / *ZMQ SUB Source* and UDP blocks move samples between machines. Count the bandwidth first: 8 Msps as cf32 is 64 MB/s, half of a gigabit link and far beyond Wi-Fi. Send integers instead of floats, or decimate before sending.

**Choosing an API for a product:**

| Need | Choice |
|---|---|
| One device type, full control, smallest footprint | Its vendor library (libhackrf, librtlsdr, libiio, UHD) |
| Several device types, or freedom to change device later | SoapySDR |
| Rapid development, a GUI, an existing block library | GNU Radio; move hot spots to C++ blocks (section 23) |
| Timestamped samples, timed transmission | UHD, or libiio and Soapy drivers that support time; not the HackRF (section 26) |

## 26. Throughput, timing and synchronization

**Bytes per second:**

| Stream | Rate | Over |
|---|---|---|
| HackRF, 20 Msps, cs8 | 40 MB/s | USB 2.0 high speed carries about 35 to 45 MB/s of bulk data in practice: at the limit |
| HackRF, 8 Msps, cs8 | 16 MB/s | Comfortable on a dedicated port |
| RTL-SDR, 2.4 Msps, cu8 | 4.8 MB/s | Easy |
| Pluto, 4 Msps, cs16, one channel | 16 MB/s | Around the Pluto's practical USB limit |
| USRP B210, 56 Msps, sc16, one channel | 224 MB/s | USB 3.0 |
| Any stream at 8 Msps as cf32 inside GNU Radio | 64 MB/s per connection | Memory bandwidth, per buffer |

**Where samples get lost**, and the first thing to check for each:

| Cause | Check |
|---|---|
| The USB link: a shared controller, a hub, a USB-C dock, a virtual machine's USB passthrough, a long or poor cable | `hackrf_transfer -r /dev/null -s 20000000 -n 200000000`: the rate line must match the sample rate × 2 |
| The CPU: the flowgraph is slower than the stream | `top` per thread (`H`): one block's thread at 100% is the bottleneck |
| The disk: writes stall | Write to `/dev/null`, then to a tmpfs, then to the disk |
| Power saving: CPU frequency scaling, USB autosuspend | `performance` governor; `cat /sys/bus/usb/devices/*/power/control` |

Test the layers in that order: USB alone (`/dev/null`), then the disk, then the processing. `hackrf_transfer` prints `Couldn't transfer any bytes for one second.` when the stream stops altogether, which is usually a USB or power problem.

**Buffers and latency.** Each stage holds samples: USB transfers (libhackrf uses transfers of a few hundred kB, so tens of ms each at 8 Msps), GNU Radio's buffers between blocks, the audio card's buffer. Larger buffers absorb jitter and reduce overflows; smaller ones reduce latency. A host-based SDR has a latency of milliseconds to hundreds of milliseconds from antenna to application. Protocols that must answer within microseconds (Wi-Fi ACKs, cellular HARQ timing) need the response generated in the FPGA or a dedicated chip. In GNU Radio, a block's maximum output buffer (in its *Advanced* tab) trades one against the other.

**Timestamps.** HackRF samples carry no time: the time of a sample is its index divided by the sample rate, counted from a start that the host knows only within the USB latency (milliseconds). UHD devices timestamp every buffer with the device's own clock (`rx_time`), which a **PPS** (pulse per second) input sets to absolute time; libiio and some Soapy drivers support time as well. Anything that compares the timing of signals across devices (time difference of arrival, TDD frame alignment) needs that.

**Frequency synchronization.** Devices that share a reference run at the same frequency: chain the HackRFs from CLKOUT to CLKIN, or distribute one 10 MHz signal (from a GPSDO) to all of them. **Start synchronization**: the HackRF's hardware trigger (the trigger pins on its expansion header, with `hackrf_transfer -H` to wait for the trigger) starts several devices on the same edge.

**Phase coherence** is a third, harder requirement: the HackRF's synthesizers and mixers settle at an arbitrary phase after each tune, so two HackRFs on the same reference still have an unknown, changing phase difference. Direction finding and beamforming need receivers designed for it: channels sharing one LO (the two channels of a USRP B210 or bladeRF 2.0), or multi-channel receivers built for coherence (KrakenSDR), with a calibration step.

## 27. Applications: aircraft, sensors, satellites, GNSS and cellular

| Application | Frequency | Tool | What it needs |
|---|---|---|---|
| FM and AM broadcast, airband voice | 87.5 to 108 MHz, 118 to 137 MHz (AM) | GQRX, SDR++ | Any SDR; section 18 |
| ISM sensors and remotes | 433.92, 868, 915 MHz | rtl_433, URH | Any SDR; section 21 |
| ADS-B from aircraft | 1090 MHz | dump1090-fa, readsb, then tar1090 for a map | 2 Msps; a 1090 MHz filter and a good antenna; RTL-SDR is the usual choice, HackRF works with builds that support it |
| AIS from ships | 161.975 and 162.025 MHz | AIS-catcher | Most SDRs, including the HackRF through SoapySDR |
| Weather satellites | 137 MHz (Meteor-M LRPT); 1.7 GHz (HRPT, GOES HRIT, with a dish) | SatDump | A V-dipole or QFH antenna for 137 MHz. The NOAA APT satellites were retired in 2025 |
| Spectrum surveys | 1 MHz to 6 GHz | `hackrf_sweep`, QSpectrumAnalyzer | The HackRF's sweep mode (section 15) |
| GNSS (GPS, Galileo) | 1575.42 MHz (L1/E1) | gnss-sdr | An active antenna powered by the bias tee (`-p 1`, or `bias=1` in an osmosdr device string); a stable clock helps acquisition (section 16); 2 to 4 Msps on most SDRs, 8 Msps on a HackRF (section 11) |
| LTE and NR cell information | The operator bands ([cellular note](../../wireless-protocols-and-connectivity/cellular/cellular_v1_2026-11-02.md#7-physical-channels-cell-search-system-information-and-random-access)) | srsRAN 4G's `cell_search`, LTE cell scanners | Receive only; the broadcast part (MIB, SIBs) is unencrypted |
| Running an LTE or 5G network | Test bands | srsRAN 4G, srsRAN Project, OpenAirInterface | Full duplex, timestamps and a good clock: USRP B210 or similar, not a HackRF |

**GNSS signals are below the noise floor**: about -130 dBm, spread over 2 MHz, where the thermal noise is about -111 dBm (section 6). The receiver finds them by correlating with the known spreading code: one millisecond of correlation narrows 2 MHz to about 1 kHz, about 33 dB of processing gain, and longer integration adds more. That's also why 8 bits are enough. Acquisition searches frequency in steps; a ±20 ppm crystal adds ±31 kHz of uncertainty at 1575 MHz, which widens the search and slows the first fix. Never transmit on GNSS frequencies, even into a cable in a building: leakage is enough to disturb receivers nearby, and it is illegal everywhere.

**Cellular, receive side.** The LTE cell search signals (PSS, SSS) and the PBCH occupy the central 1.08 MHz of the carrier, and an NR SSB occupies 240 subcarriers: 3.6 MHz at 15 kHz spacing, 7.2 MHz at 30 kHz. Both fit in the HackRF's bandwidth, so the cell identity, the MIB and the frequency error can be measured with it; the [cellular note](../../wireless-protocols-and-connectivity/cellular/cellular_v1_2026-11-02.md#7-physical-channels-cell-search-system-information-and-random-access) describes what the cell search finds. srsRAN 4G's tools reach devices through its RF layer (UHD, bladeRF, SoapySDR). A cell's reported frequency offset is also the most accurate calibration a HackRF owner usually has (section 16).

**Cellular, network side.** An open-source eNB or gNB with a programmable SIM is the way to study attach, registration and the core from the inside, with the test PLMN 001-01 of the cellular note. It needs a full-duplex SDR with timestamps (a USRP B210 is the reference), a host with enough CPU, and either a shielded enclosure with cables and attenuators, or a test licence for the band. Transmitting on an operator's band without one interferes with real users and emergency calls.

**Wi-Fi and Bluetooth.** A 20 MHz Wi-Fi channel needs 20 Msps of clean bandwidth, the HackRF's limit; GNU Radio's gr-ieee802-11 decodes it with a better device. Bluetooth hops over 79 MHz faster than any USB SDR can follow; dedicated hardware (Ubertooth) or a wideband SDR is needed.

## 28. Command cookbook

The commands of this note, grouped by task. `$FM_HZ`, `$ISM_HZ`, `$REC` and `$SDR` are the variables of section 13.

**Find and identify the device:**

| Task | Command |
|---|---|
| Is it on USB? | `lsusb` (HackRF `1d50:6089`, HackRF in DFU `1fc9:000c`, RTL-SDR `0bda:2838`) |
| HackRF details and firmware | `hackrf_info` |
| RTL-SDR, its gains, lost samples | `rtl_test` |
| Every device SoapySDR sees | `SoapySDRUtil --find`; one device's ranges and gains: `SoapySDRUtil --probe="driver=hackrf"` |
| Pluto and other IIO devices | `iio_info -s` |
| USRP | `uhd_find_devices`, `uhd_usrp_probe` |

**Look at the spectrum:**

| Task | Command |
|---|---|
| A GUI receiver | `gqrx`, or SDR++ |
| Sweep a range with a HackRF | `hackrf_sweep -f 80:120 -w 100000 -l 16 -g 20 -1 -r $REC/sweep.csv` |
| Sweep with an RTL-SDR over time | `rtl_power -f 88M:108M:10k -g 30 -i 10 -e 10m $REC/fm-band.csv` |
| Plot a sweep (either format) | `python3 $SDR/sweep-plot.py $REC/sweep.csv` (section 15) |

**Record:**

| Task | Command |
|---|---|
| HackRF, 10 s at 8 Msps | `hackrf_transfer -r $REC/x_${CF}_8M.cs8 -f $CF -s 8000000 -n 80000000 -a 0 -l 16 -g 20` |
| RTL-SDR, 10 s at 2.4 Msps | `rtl_sdr -f 98e6 -s 2.4e6 -g 30 -n 24000000 $REC/x_98M_2M4.cu8` |
| Pluto, 1 M samples | `iio_readdev -u ip:192.168.2.1 -b 65536 -s 1000000 cf-ad9361-lpc > $REC/x.cs16` (libiio 0.2x syntax) |
| USRP | `/usr/lib/uhd/examples/rx_samples_to_file --freq 98e6 --rate 8e6 --duration 10 --type short $REC/x.cs16` |
| View a recording | `inspectrum $REC/x_${CF}_8M.cs8` |
| Shift, filter and decimate a HackRF recording | `python3 $SDR/iq-decimate.py IN.cs8 8e6 OFFSET 8 OUT.cf32` (section 21) |

**Listen:**

| Task | Command |
|---|---|
| FM broadcast, HackRF | `python3 $SDR/fm_rx.py $FM_HZ --lna 16 --vga 20` (section 18) |
| FM broadcast, RTL-SDR | `rtl_fm -f 98e6 -M wbfm -s 200000 -r 48000 - \| aplay -r 48000 -f S16_LE` |
| Airband AM, RTL-SDR | `rtl_fm -f 118.1e6 -M am -s 12k -g 40 - \| aplay -r 12000 -f S16_LE` |
| Narrowband FM with squelch, RTL-SDR | `rtl_fm -f 145.5e6 -M fm -s 12k -l 70 - \| aplay -r 12000 -f S16_LE` |

**Decode:**

| Task | Command |
|---|---|
| 433 MHz sensors, live | `rtl_433 -f 433.92M` (RTL-SDR) |
| 868 MHz sensors, live | `rtl_433 -f 868.3M -s 1024k` |
| Analyze an unknown OOK device | `rtl_433 -r $REC/x_1M.cf32 -s 1M -A` (section 21) |
| ADS-B frames | `rtl_adsb`; a map with dump1090-fa or readsb and tar1090 (section 27) |
| Inspect bits interactively | `urh` |

**Calibrate and check:**

| Task | Command |
|---|---|
| RTL-SDR clock error | `rtl_test -p` (minutes, host on NTP) |
| HackRF external clock detected | `hackrf_clock -i` |
| USB throughput, HackRF | `hackrf_transfer -r /dev/null -s 20000000 -n 200000000` (section 26) |
| VOLK kernels for this CPU | `volk_profile` |

**Transmit, into a cable with attenuators only (section 24):**

| Task | Command |
|---|---|
| A carrier | `hackrf_transfer -c 64 -f $ISM_HZ -s 8000000 -x 0 -a 0` |
| A file, repeated | `hackrf_transfer -t $SDR/tone.cs8 -f $((ISM_HZ - 200000)) -s 8000000 -x 10 -a 0 -R` |

**Firmware and network:**

| Task | Command |
|---|---|
| Update the HackRF | `hackrf_spiflash -w hackrf_one_usb.bin`, then RESET (section 14) |
| Recover a HackRF | `dfu-util --device 1fc9:000c --alt 0 --download hackrf_one_usb.dfu` (section 14) |
| Update the Pluto | Copy `pluto.frm` to its mass storage, eject (section 25) |
| Serve an RTL-SDR on the network | `rtl_tcp -a 0.0.0.0` (no authentication) |
| Serve any Soapy device | `SoapySDRServer --bind`; clients use `driver=remote,remote=HOST` |

## 29. Troubleshooting by symptom

**The device and USB:**

| Symptom | Likely cause | Check, then see |
|---|---|---|
| `hackrf_info`: `No HackRF boards found.` | Not enumerated: a charge-only cable, a bad port, no firmware | `lsusb`: `1d50:6089` normal, `1fc9:000c` DFU mode, nothing at all: the cable (section 14) |
| `hackrf_open() failed: Access denied (insufficient permissions)` | No udev rule, or the user isn't in `plugdev` yet | `id` shows `plugdev`; log out and in after `usermod` (section 14) |
| `hackrf_open() failed: Resource busy` | Another program has the device open | Close GQRX, SDR++, other flowgraphs; `lsof | grep -i usb` |
| Firmware and library versions differ in `hackrf_info`, or odd errors after an update | Host tools and firmware from different releases; two libhackrf copies installed | Flash the matching firmware; `which hackrf_info`, `ldd` (section 14) |
| No device after `hackrf_spiflash` | Interrupted or wrong firmware file | DFU recovery (section 14) |
| `Couldn't transfer any bytes for one second.` | USB stalled: power, cable, controller, hub | Another port directly on the machine; a powered hub or a supply with more margin (section 26) |
| The rate in `hackrf_transfer` is below `2 × fs` bytes/s | Samples lost on USB or disk | `-r /dev/null` first, then the disk (section 26) |
| `SoapySDR::Device::make() no match` | The Soapy module for the device isn't installed or doesn't load | `SoapySDRUtil --info` lists modules and load errors (section 14) |

**The signal:**

| Symptom | Likely cause | Check, then see |
|---|---|---|
| Nothing but noise | Wrong antenna for the band, gain too low, bias tee needed for an active antenna | A strong known signal first (FM broadcast); LNA up in 8 dB steps (section 16) |
| A spike at the exact center | DC offset and LO leakage (zero-IF) | Offset tuning (section 16) |
| A weaker copy of a signal on the other side of the center | IQ imbalance image | Retune by 100 kHz: an image moves twice as far (section 16) |
| Signals everywhere, FM stations at odd frequencies, a raised floor | Front-end overload or ADC clipping | The 10 dB test; lower gain; a band-stop filter (section 16) |
| Narrow lines that move with the center frequency | Spurs from the device itself | Note them; offset tuning around them (section 16) |
| Signals a few kHz to tens of kHz off their known frequency | Crystal error | Measure ppm against a reliable signal (section 16) |
| A narrow signal is noisy or distorted at low sample rates | Aliasing below 8 Msps | 8 Msps or more, decimate in software (section 11) |
| Bursts missing from a long recording | Lost samples | Rate line, overflows (section 26) |
| A recording looks like noise in a viewer or NumPy | Wrong format: cs8 read as cu8, cs16 as cf32, wrong sample rate | Format table (section 20); SigMF from then on |

**GNU Radio:**

| Symptom | Likely cause | Check, then see |
|---|---|---|
| `aU` on the console, choppy audio | The rate plan doesn't end at the audio sink's rate, the CPU can't keep up, or a Throttle also paces the graph | Recompute the rate plan; `top -H` (section 18) |
| `O` or overflow messages | The flowgraph is slower than the source | Decimate earlier, remove GUI sinks, lower the rate (sections 18, 26) |
| Audio at the wrong pitch, filters cutting the wrong band | Blocks disagree about the sample rate | Every rate derived from GRC variables (section 17) |
| A file-only flowgraph uses 100% CPU and the GUI races | No clock in the flowgraph | Add a Throttle (section 20) |
| `ModuleNotFoundError: No module named 'osmosdr'` (or `soapy`, `iio`) | The package isn't installed for this Python | `apt install gr-osmosdr`; same Python as GNU Radio |
| An OOT block is missing in GRC, or `AttributeError` on import | GRC doesn't search `/usr/local`; bindings not regenerated; `ldconfig` not run | `local_blocks_path`, `gr_modtool bind`, `PYTHONPATH` (section 23) |
| The constellation is a ring or a cloud | No carrier or timing lock: wrong samples per symbol, too much frequency offset | Symbol Sync parameters, Costas loop order (section 21) |

**Transmission:**

| Symptom | Likely cause | Check, then see |
|---|---|---|
| Nothing on the receiver | TX VGA at 0 and too much attenuation, wrong frequency, the receiver is the same HackRF | Raise `-x` in steps; a second receiver (section 24) |
| A wide, splattered signal | Digital amplitude above 1.0 clips | Keep the amplitude below about 0.7 (section 24) |
| A line at the TX center frequency | LO leakage | Offset the signal from the center (section 24) |
| Signals at 2× and 3× the frequency | Harmonics: the HackRF has no output filter | A filter before any antenna (section 24) |
| The receiving SDR stops working after a test | Too much power at its input | Attenuation: below -30 dBm at the receiver, never above -5 dBm for a HackRF (sections 11, 24) |

**Other devices:**

| Symptom | Likely cause | Check, then see |
|---|---|---|
| RTL-SDR: `usb_claim_interface error -6` | The DVB-T driver holds the stick | Blacklist `dvb_usb_rtl28xxu` (section 10) |
| RTL-SDR Blog V4: wrong frequencies, no HF | librtlsdr without V4 support | A librtlsdr with V4 support (section 10) |
| RTL-SDR: `lost at least ... bytes` in `rtl_test`, gaps in recordings | Sample rate above 2.4 Msps, or a busy USB controller | 2.4 Msps or less; another port (section 10) |
| RTL-SDR: signals slide in frequency for the first minutes | A plain crystal warming up | Wait 10 minutes, then measure the ppm; a TCXO dongle (section 10) |
| Active antenna or LNA dead | Bias tee off, or not supported by the SDR | `rtl_biast -b 1`, `hackrf_transfer -p 1`, `bias=1` in an osmosdr string (sections 10, 12) |
| Pluto not at 192.168.2.1 | The USB network interface isn't up on the host, or `config.txt` changed the address | `ip addr` for a new `usb0` or `enx...` interface; read `config.txt` on the mass storage (section 25) |
| Pluto: overflows above a few Msps | USB 2.0 throughput | 4 Msps or less (section 26) |
| `iio_attr` options rejected | libiio 1.0 tools against 0.2x syntax, or the reverse | `iio_info -V`; the tool's `--help` (section 25) |
| USRP: `FPGA image not found` or version mismatch | Images don't match the UHD version | `uhd_images_downloader` (section 25) |
| GNSS: no fix | No antenna power, no sky view, large frequency error | Bias tee, antenna outdoors, an external reference (section 27) |

## 30. Not covered here

- **Signal processing in depth**, beyond Part 1: filter design methods, polyphase filter banks, spectral estimation: the [signal processing](../signal-processing/) folder.
- **Modulation and coding theory** beyond sections 7 and 8: loop design, OFDM receivers, channel coding: the [baseband](../baseband/) folder.
- **RF design**: designing antennas, matching networks, LNAs and filters: the [RF](../rf/) folder.
- **The protocols**: what Wi-Fi and cellular transmit and why: the [Wi-Fi](../../wireless-protocols-and-connectivity/wifi/wifi_v1_2026-11-01.md) and [cellular](../../wireless-protocols-and-connectivity/cellular/cellular_v1_2026-11-02.md) notes.
- **FPGA development for SDR**: moving downconversion, filtering and demodulators into the device's FPGA (RFNoC on USRPs, the ADI HDL reference designs on the Pluto and Zynq boards, RFSoC).
- **GNU Radio 4.0**: its block API and scheduler, once released.
- **The PortaPack and its firmware**, the Opera Cake, and the HackRF Pro.
- **Security research on radio devices** (replay, rolling codes, jamming detection): only on your own devices, within the law (section 13).

## References

HackRF (https://greatscottgadgets.com/hackrf/):

- Documentation: https://hackrf.readthedocs.io: hardware components, the frequency plan, gain stages, sample rates, firmware updates and DFU recovery, CLKIN/CLKOUT and hardware triggering, `hackrf_sweep`.
- Source and releases: https://github.com/greatscottgadgets/hackrf
- `hackrf_transfer -h`, `hackrf_sweep -h`: every option.

GNU Radio (https://www.gnuradio.org):

- Wiki and tutorials: https://wiki.gnuradio.org: the beginner tutorials, *Your First Flowgraph*, *Creating Python OOT with gr-modtool*, *Creating C++ OOT with gr-modtool*, *Stream Tags*, *Message Passing*, *Embedded Python Block*, *QPSK Mod and Demod*.
- Block documentation: https://wiki.gnuradio.org/index.php/Category:Block_Docs
- VOLK: https://www.libvolk.org
- News, including the GNU Radio 4.0 release candidates: https://www.gnuradio.org/news/

Drivers and APIs:

- SoapySDR: https://github.com/pothosware/SoapySDR/wiki
- UHD and the USRP manual: https://files.ettus.com/manual/
- libiio: https://analogdevicesinc.github.io/libiio/ and pyadi-iio: https://analogdevicesinc.github.io/pyadi-iio/
- ADALM-Pluto: https://wiki.analog.com/university/tools/pluto and the firmware: https://github.com/analogdevicesinc/plutosdr-fw
- RTL-SDR: https://osmocom.org/projects/rtl-sdr/wiki and the RTL-SDR Blog V4 guide: https://www.rtl-sdr.com/V4/
- Airspy: https://airspy.com; SDRplay: https://www.sdrplay.com; KrakenSDR: https://www.krakenrf.com
- Linux IIO: https://docs.kernel.org/driver-api/iio/

Tools:

- inspectrum: https://github.com/miek/inspectrum
- Universal Radio Hacker: https://github.com/jopohl/urh
- rtl_433: https://github.com/merbanan/rtl_433 (and its `docs/ANALYZE.md` for unknown devices)
- GQRX: https://gqrx.dk; SDR++: https://github.com/AlexandreRouma/SDRPlusPlus
- SigMF specification: https://github.com/sigmf/SigMF
- SatDump: https://github.com/SatDump/SatDump; AIS-catcher: https://github.com/jvde-github/AIS-catcher
- gnss-sdr: https://gnss-sdr.org
- srsRAN: https://www.srsran.com; OpenAirInterface: https://openairinterface.org

Regulation:

- ERC Recommendation 70-03 (short range devices in CEPT countries): https://docdb.cept.org
- FCC Part 15: 47 CFR Part 15, https://www.ecfr.gov
- Your national regulator, for licences and the exact rules of each band.

Books and courses:

- Marc Lichtman, *PySDR: A Guide to SDR and DSP using Python* (free): https://pysdr.org: IQ sampling, filters, synchronization, with the Pluto and other devices.
- Michael Ossmann, *Software Defined Radio with HackRF* (free video course): https://greatscottgadgets.com/sdr/
- Travis F. Collins, Robin Getz, Di Pu, Alexander M. Wyglinski, *Software-Defined Radio for Engineers* (Artech House, 2018; free PDF from Analog Devices), built around the Pluto.
- Richard G. Lyons, *Understanding Digital Signal Processing*: the DSP behind every block.
- fred harris, *Multirate Signal Processing for Communication Systems*: filters, decimation and polyphase resampling.
- Michael Rice, *Digital Communications: A Discrete-Time Approach*: modulation, matched filters and synchronization loops.

---

Version 1.1 · 2026-12-08
