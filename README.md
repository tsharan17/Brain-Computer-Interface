<div align="center">

<img src="docs/images/banner.svg" alt="EEG Brain-Computer Interface" width="100%">

# EEG Brain-Computer Interface

## ***"Blink, focus, relax: read live for under $25"***

**A low-cost, open-source brain-computer interface built from an ESP32, an EXG BioAmp Pill and Python.**<br>
Real-time EEG acquisition, eye-blink detection and alpha/beta brain-state classification.

[![license: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
![platform: ESP32](https://img.shields.io/badge/platform-ESP32-e7352c?logo=espressif&logoColor=white)
![python: 3.9+](https://img.shields.io/badge/python-3.9%2B-3776ab?logo=python&logoColor=white)
![parts: under $25](https://img.shields.io/badge/parts-under%20$25-2ea44f)
![sampling: ~200 Hz](https://img.shields.io/badge/sampling-~200%20Hz-1f6feb)
![status: alpha prototype](https://img.shields.io/badge/status-alpha%20prototype-orange)

**[How it works](#how-it-works)** · **[Wiring](PIN_CONNECTIONS.md)** · **[Run it yourself](#run-it-yourself)**

<table>
  <tr>
    <td align="center" width="25%"><h3>🧠 Acquire</h3><sub>One differential EEG channel, FP1 against FP2, about 200 samples a second</sub></td>
    <td align="center" width="25%"><h3>👁️ Blink</h3><sub>A blink lights the LED on the board itself</sub></td>
    <td align="center" width="25%"><h3>📊 Classify</h3><sub>Alpha and beta power decide <b>FOCUS</b> or <b>RELAX</b></sub></td>
    <td align="center" width="25%"><h3>🖥️ See it</h3><sub>A live six-panel Python dashboard</sub></td>
  </tr>
</table>

> **Why it matters:** a complete path from skin to screen (electrodes, amplifier, firmware, spectrum, decision) with no EEG
> dongle and no proprietary software, for under ₹2,000 in parts.

</div>

---

## Contents

[Safety first](#safety-first) · [The problem](#the-problem) · [How it works](#how-it-works) · [The dashboard](#the-dashboard) · [Hardware](#hardware) · [Run it yourself](#run-it-yourself) · [Repository map](#repository-map) · [What is and is not verified](#what-is-and-is-not-verified) · [Roadmap](#roadmap) · [Tech stack](#tech-stack) · [Licence](#licence)

## Safety first

> [!CAUTION]
> This design has **no medical-grade electrical isolation**. When electrodes touch skin, power everything from a
> **USB battery bank**, never from a mains-connected USB port. That includes a laptop on its charger.
> It is a lab prototype, not for medical, clinical or consumer use.

## The problem

EEG hardware is usually expensive and closed. This project shows the whole chain in the open: how a microvolt signal is
amplified, sampled, cleaned and turned into a decision you can read, tune and replace.

## How it works

```mermaid
flowchart LR
    E([Electrodes<br/>FP1 · FP2 · ear]) --> P[EXG BioAmp Pill<br/>gain ~1000x]
    P --> L[LM358<br/>unity-gain buffer]
    L --> F[RC filter<br/>10 kΩ + 100 nF]
    F --> A[ESP32 GPIO34<br/>12-bit ADC]
    A -->|diff above 300| LED([LED on GPIO2])
    A -->|eeg, baseline, diff<br/>115200 baud| PY[Python<br/>bci_v2.py]
    PY --> W[Welch PSD<br/>alpha and beta power]
    W --> S([FOCUS or RELAX])
```

| Stage | What happens |
|---|---|
| **Start-up** | 200 readings are averaged to seed the baseline |
| **Baseline** | Moving average with factor 0.01: `baseline = 0.99 × baseline + 0.01 × eeg` |
| **Blink** | `abs(eeg − baseline) > 300` turns the LED on |
| **Stream** | `eegValue baseline diff`, one line per sample |
| **Spectrum** | Welch PSD over the last 512 samples (Hann window, 128-sample segments, 64 overlap) |
| **Bands** | Alpha 8 to 12 Hz and beta 13 to 30 Hz, each divided by total power from 1 to 45 Hz |
| **Decision** | Score = beta − alpha, averaged over 40 updates |

### The state rule

| Score (β − α) | Result |
|---|---|
| Above **0.030** | **FOCUS** |
| Below **0.008** for 15 updates in a row | **RELAX** |
| In between | No change |

A state is held for at least 30 updates to stop flicker. The rule lives in `update_state()`, so an SVM, LDA or small neural
network can replace it without touching the rest.

## The dashboard

| Panel | What it shows |
|---|---|
| **Raw EEG + baseline** | ADC samples and the ESP32's adaptive baseline |
| **Diff signal** | Distance from the baseline, with the LED trigger zone above 300 shaded |
| **Welch PSD** | Log-scale spectrum, alpha and beta bands highlighted |
| **Band power bars** | Relative alpha and beta power |
| **Score history** | β − α over time: green leans to focus, orange to relax |
| **State indicator** | FOCUS or RELAX, with the live score |

## Hardware

| Part | Notes |
|---|---|
| **ESP32** | Any dev board with GPIO34 (ADC1_CH6) and GPIO2 |
| **EXG BioAmp Pill** | Gain ≈ 1000×, 0.5 to 40 Hz, run at 3.3 V |
| **Electrodes** | Ag/AgCl gel: FP1 (active), FP2 (reference), ear lobe (ground) |
| **LM358** | Op-amp A only (pins 1 to 3), as a voltage follower |
| **10 kΩ + 100 nF** | Low-pass filter at GPIO34 |
| **LED + 220 Ω** | On GPIO2 |
| **USB battery bank** | Required for skin contact |

<details open>
<summary><b>Wiring in brief</b></summary>

```
FP1 ──► EXG IN+          FP2 ──► EXG IN−          Ear lobe ──► EXG GND_E
EXG OUT ──► LM358 pin 3 (+)
LM358 pin 1 (OUT) ──► pin 2 (−)          unity-gain feedback
LM358 pin 1 ── 10 kΩ ── GPIO34 ── 100 nF ── GND
GPIO2 ── 220 Ω ── LED (+) ── LED (−) ── GND
EXG VCC / LM358 pin 8 ──► 3.3 V          EXG GND / LM358 pin 4 ──► GND
```

The full pin tables, schematic and LM358 pinout are in **[PIN_CONNECTIONS.md](PIN_CONNECTIONS.md)**.

</details>

## Run it yourself

**1. Flash the firmware.** Open `bci_esp_firmware/bci26esp.ino` in the Arduino IDE, choose **ESP32 Dev Module** and upload.
No extra libraries are needed. The Serial Monitor at 115200 should show lines like `2051 2048.34 2`. **Close it** before the next step.

**2. Attach the electrodes.** Wipe the skin with alcohol, then place FP1 (left forehead), FP2 (right forehead) and the ear-lobe
ground. Keep the leads short.

**3. Start the analyser.**

```bash
python -m venv .venv
source .venv/bin/activate            # Windows: .venv\Scripts\activate
pip install numpy matplotlib scipy pyserial
python bci_v2.py
```

Set `port` in the `Config` class first (`COM3` by default, `/dev/ttyUSB0` on Linux). Allow about 3 seconds for the buffer to fill.

**4. Stop** by closing the window or pressing Ctrl+C.

<details>
<summary><b>Configuration reference</b></summary>

| Setting | Default | Meaning |
|---|---|---|
| `port`, `baud_rate` | `COM3`, `115200` | Serial connection |
| `sample_rate` | `200` | Must match `delay(5)` in the firmware |
| `buffer_size` | `512` | Samples kept; more gives finer frequency detail and more delay |
| `welch_nperseg`, `welch_noverlap` | `128`, `64` | Welch segments |
| `alpha_low` to `alpha_high` | `8` to `12` Hz | Alpha band |
| `beta_low` to `beta_high` | `13` to `30` Hz | Beta band |
| `history_len` | `40` | Updates averaged for the score |
| `focus_threshold`, `relax_threshold` | `0.030`, `0.008` | State thresholds |
| `min_state_hold` | `30` | Shortest time in a state, in updates |
| `relax_streak_needed` | `15` | Low scores in a row before RELAX |
| `diff_spike_threshold` | `300` | Display only; mirrors the firmware |

</details>

<details>
<summary><b>Inside the Python program</b></summary>

`main()` opens the serial port, starts a background `serial_reader()` thread and builds the figure. The reader fills
fixed-length buffers in `SharedState`, guarded by a lock. The animation runs every 100 ms, takes a `snapshot()` and redraws.
Lines that do not have exactly three values are ignored.

</details>

<details>
<summary><b>Troubleshooting</b></summary>

| Symptom | Likely cause | Fix |
|---|---|---|
| `Cannot open COMx` | Wrong port, or in use | Close the Serial Monitor; check Device Manager or `ls /dev/tty*` |
| Window opens, no signal | Not flashed, or wrong baud rate | Flash again; both sides use 115200 |
| All values are zero | No contact, or the Pill has no power | Check 3.3 V at the Pill and the electrodes |
| LED always on | Movement, or threshold too low | Sit still; raise `300` to `400` in the firmware |
| Very noisy spectrum | Poor ground, or missing capacitor | Re-seat the ear electrode; check the 100 nF capacitor |
| Blank window | TkAgg missing | `pip install pyqt5` and use `matplotlib.use("Qt5Agg")` |
| Score stays at 0.000 | Buffer still filling | Wait about 3 seconds |
| Window lags | Slow computer | Reduce `buffer_size` or raise the animation `interval` |

</details>

## Repository map

| Path | What is in it |
|---|---|
| `bci_esp_firmware/bci26esp.ino` | ESP32 firmware: sampling, baseline, blink LED, serial stream |
| `bci_v2.py` | Analyser and live dashboard |
| `PIN_CONNECTIONS.md` | Complete wiring reference |

## What is and is not verified

| Piece | Status |
|---|---|
| Blink detection | About **88%** in the author's controlled trials with steady contact; the trial data is not in this repository |
| Blink to LED | Under **50 ms**, reported by the author |
| Sampling rate | Nominally ~200 Hz from `delay(5)`; the ADC and serial time make it slightly lower |
| Input filter | The RC cutoff is ≈ 159 Hz, but 200 Hz sampling can only represent up to 100 Hz. The Pill's 40 Hz limit does most of the anti-aliasing |
| FOCUS and RELAX labels | A simple rule, not validated against a reference |
| Artefact rejection | Not implemented: eye movement, jaw clenching and motion appear in the data |
| Channels | One. Multi-channel is planned |
| Platforms | Tested on Windows; Linux and macOS should work with the right port |
| ESP32 ADC | Non-linear at the low end, and varies between boards |

## Roadmap

- [ ] Multi-channel EEG with a spectrum per channel
- [ ] 50/60 Hz notch filter in Python
- [ ] Electrode contact check at start-up
- [ ] Bluetooth streaming to a phone
- [ ] Trained classifier (SVM, LDA or MLP)
- [ ] EDF/BDF export for MNE-Python and EEGLAB
- [ ] Over-the-air firmware updates
- [ ] Per-session threshold calibration

## Tech stack

ESP32 · Arduino C++ · EXG BioAmp Pill · LM358 · Python · NumPy · SciPy · Matplotlib · PySerial

## Licence

[MIT](LICENSE).
