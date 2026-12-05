# 🎚️ AUDIO_EQ – 3-Band Analog Equalizer with Class-D Amplifier

A compact analog **3-band (Bass / Mid / Treble) audio equalizer** built around the **NE5532** dual op-amp, with a **PAM8403** 3 W class-D amplifier stage to drive a speaker. The board takes audio from a 3.5 mm jack, splits it into three frequency bands, lets you adjust each band with a potentiometer, sums them back together, and amplifies the result.

> Designed in **EasyEDA** · Schematic v1.0 · Board: `Board1` · Created 2026-06-30

---

## ✨ Features

- 3.5 mm stereo jack input (L/R mixed to mono through 1 kΩ resistors)
- Unity-gain input buffer (NE5532)
- Three active filter bands: **Bass**, **Mid** (band-pass), **Treble**
- Individual level control per band (10 kΩ potentiometers)
- Inverting summing mixer with adjustable master gain
- PAM8403 class-D amplifier with speaker output
- Breakout headers for every key signal (`JACK_OUT`, `BASS_OUT`, `MID_OUT`, `TREBLE_OUT`, `EQ_OUT`) – handy for probing and debugging
- Dual-rail supply connector (`VCC`, `GND`, `-VEE`)

---

## 🧩 Block Diagram

```
                         ┌──► Low-pass  (U3.2) ──► BASS_OUT ───┐
                         │                                     │
Jack ─► Buffer ──────────┼──► LPF + HPF (U2.2/U2.1) ► MID_OUT ─┼─► Summing Mixer ─► EQ_OUT ─► PAM8403 ─► Speaker
        (U1.1)           │                                     │      (U3.1)
                         └──► High-pass (U1.2) ──► TREBLE_OUT ─┘
```

---

## 🔧 Circuit Description

### 1. Input stage
| Ref | Part | Function |
|-----|------|----------|
| U4 | PJ-320A-4P | 3.5 mm audio jack |
| R5, R6 | 1 kΩ | Mix left/right channels into one mono signal (`JACK_OUT`) |
| U1.1 | NE5532P | Unity-gain voltage follower → `BUFFER_OUT` |

### 2. Filter bands
All three filters are fed from `BUFFER_OUT`, and each is followed by an op-amp buffer.

| Band | Opamp | Components | Type | Approx. cutoff |
|------|-------|-----------|------|----------------|
| **Bass** | U3.2 | R8 = 5.1 kΩ, C5 = 100 nF | 1st-order low-pass | ≈ **312 Hz** |
| **Mid** | U2.2 + U2.1 | R3 = 3.9 kΩ, C3 = 10 nF (LPF) → C2 = 100 nF, R10 = 4.7 kΩ (HPF) | Band-pass | ≈ **339 Hz – 4.1 kHz** |
| **Treble** | U1.2 | C1 = 10 nF, R9 = 3.3 kΩ | 1st-order high-pass | ≈ **4.8 kHz** |

Cutoff frequency is calculated with `fc = 1 / (2π · R · C)`.

### 3. Mixer / EQ output
**U3.1 (NE5532P)** is configured as an **inverting summing amplifier**:

| Band | Input resistor | Level pot |
|------|---------------|-----------|
| Bass | R11 = 10 kΩ | R2 = 10 kΩ |
| Mid | R13 = 12 kΩ | R4 = 10 kΩ |
| Treble | R12 = 10 kΩ | R7 = 10 kΩ |

The feedback network is **R1 = 1 kΩ + R14 = 5 kΩ (pot)**, which sets the overall gain. The result is available at `EQ_OUT`.

> ⚠️ The summing stage is inverting, so `EQ_OUT` is 180° out of phase with the input. This is not audible for a single speaker.

### 4. Power amplifier
| Ref | Part | Function |
|-----|------|----------|
| U? | PAM8403 | 3 W + 3 W class-D stereo amplifier (only the right channel is used – mono) |
| U5 | XY126V-5.0-2P | Speaker terminal (`R+` / `R-`) |

The PAM8403 runs from **+5 V** (`VCC1`).

### 5. Connectors
| Ref | Part | Purpose |
|-----|------|---------|
| U10 | XY126V-5.0-3P | Power input: `VCC`, `GND`, `-VEE` |
| U5 | XY126V-5.0-2P | Speaker output |
| P1–P6 | 2.54 mm 1×2 headers | Test/breakout points: `JACK_OUT` (×2), `BASS_OUT`, `MID_OUT`, `TREBLE_OUT`, `EQ_OUT` |

---

## 📋 Bill of Materials (summary)

| Qty | Value | Reference(s) | Description |
|-----|-------|--------------|-------------|
| 3 | NE5532P | U1, U2, U3 | Dual low-noise audio op-amp (DIP-8) |
| 1 | PAM8403 | – | Class-D amplifier module |
| 1 | PJ-320A-4P | U4 | 3.5 mm jack |
| 2 | XY126V-5.0 (3P / 2P) | U10, U5 | Screw terminals |
| 3 | 10 kΩ pot | R2, R4, R7 | Band level controls |
| 1 | 5 kΩ pot | R14 | Master gain |
| 2 | 1 kΩ | R5, R6 | Input mixing |
| 1 | 1 kΩ | R1 | Feedback (series with R14) |
| 3 | 10 kΩ | R11, R12 + (pot series) | Mixer input |
| 1 | 12 kΩ | R13 | Mid mixer input |
| 1 | 5.1 kΩ | R8 | Bass filter |
| 1 | 3.9 kΩ | R3 | Mid LPF |
| 1 | 4.7 kΩ | R10 | Mid HPF |
| 1 | 3.3 kΩ | R9 | Treble filter |
| 3 | 100 nF | C2, C5 (+ decoupling) | Filter caps |
| 2 | 10 nF | C1, C3 | Filter caps |
| 6 | 2.54 mm 1×2 header | P1–P6 | Test points |

---

## ⚡ Power Requirements

- **Op-amp section:** dual supply (`VCC` / `GND` / `-VEE`). NE5532 supports roughly **±5 V to ±15 V**.
- **Amplifier section:** **+5 V** for the PAM8403.
- Add **100 nF decoupling capacitors** close to each NE5532 supply pins for best noise performance.

---

## 🚀 Getting Started

1. Open the project in [EasyEDA](https://easyeda.com/) and import the schematic.
2. Review/route the PCB and export Gerber files.
3. Order the PCB and assemble the components (see BOM above).
4. Connect power (`VCC`, `GND`, `-VEE`) and a speaker to the output terminal.
5. Plug in an audio source and adjust the **Bass / Mid / Treble** pots to taste.

---

## 🧪 Testing Tips

Use the breakout headers to check each stage:

1. `JACK_OUT` – raw mono input signal
2. `BASS_OUT`, `MID_OUT`, `TREBLE_OUT` – filtered bands
3. `EQ_OUT` – combined output before the power amplifier

A signal generator + oscilloscope sweep (20 Hz – 20 kHz) is a good way to verify the filter cutoffs.

---

## 📁 Repository Structure

```
3-band-audio-equalizer/
│
├── EasyEDA_Project/
│   └── Native project files
│
├── Gerber/
│   └── Gerber fabrication files
│
├── BOM/
│   └── Components.csv
│
├── Images/
│   ├── PCB_Top.png
│   ├── PCB_Bottom.png
│   ├── schematic.png
│   └── 3D_View.png
│
├── README.md
```

## 🖼️ Schematic

![Schematic](Images/schematic.png)

---

## 📌 Possible Improvements

- Add input coupling capacitor and volume control
- Use 2nd-order (Sallen-Key) filters for steeper band separation
- Add a second inverting stage to restore signal phase
- Add reverse-polarity protection and power filtering
- Make it stereo by duplicating the circuit and using both PAM8403 channels

---

## 📄 License

This project is released under the **MIT License** – see `LICENSE` for details.

## 🙌 Acknowledgements

- Designed with [EasyEDA](https://easyeda.com/)
- NE5532 and PAM8403 datasheets from their respective manufacturers
