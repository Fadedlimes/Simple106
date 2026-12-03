# SIMPLE 106
### 6-Voice Programmable Analog-Modeling Synthesizer

![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20macOS%20%7C%20Windows-blue)
![Formats](https://img.shields.io/badge/Formats-VST3%20%7C%20AU%20%7C%20Standalone-orange)
![Version](https://img.shields.io/badge/Version-v1.1.2-green)
![License](https://img.shields.io/badge/License-GPLv3-lightgrey)

**Simple106** is a 6-voice polyphonic analog-modeling synthesizer available as a VST3, AU, and standalone application. It combines dual digitally controlled oscillators (DCOs), diode wavefolding, cross-modulation, filters, BBD chorus, per-voice variation, and a 64-step sequencer with an arpeggiator and chord mode.

<img width="1080" height="841" alt="image" src="https://github.com/user-attachments/assets/38d5a825-e028-43a2-9209-9277e1f0ef0d" />

---

## Background

**Simple106** completes the "Simple" instrument series alongside **[Simple303](https://github.com/Fadedlimes/Simple303)** (monophonic acid bass synth) and **[Simple606](https://github.com/Fadedlimes/Simple606)** (analog drum machine).

Unlike the 303 and 606, which were modeled directly after existing hardware, Simple106 is an original concept imagining a compact 1990s silver-box polyphonic synthesizer.

---

## Features

### Sound Engine
* **Polyphony:** 6 voices with legato glide (portamento) and a 6-voice Unison mode with detune spread.
* **Anti-Aliasing:** Real-time PolyBLEP anti-aliased oscillators.
* **DCO 1 (Master / Core):**
  * Continuous waveform morphing: `Triangle` → `Sawtooth` → `Square` → `Variable Pulse`.
  * Pulse width modulation (PWM): `5%` to `95%`.
  * Footage switch: `32'`, `16'`, `8'`, `4'`.
  * Diode wavefolder (`Fold`) using rational non-linear saturation.
  * Independent level control (`0.0` to `1.0`).
* **DCO 2 (Slave / Modulator):**
  * Continuous waveform morphing: `Triangle` → `Sawtooth` → `Square` → `Variable Pulse`.
  * Pulse width modulation (PWM): `5%` to `95%`.
  * Coarse tuning: ±24 semitones (±2 octaves).
  * Fine detune: ±50 cents.
  * Independent level control (`0.0` to `1.0`).

### Oscillator Sync & Cross-Modulation
* **Hard Sync (`SYNC`):** DCO 1 phase wraps trigger fractional sub-sample resets of DCO 2 with PolyBLEP correction.
* **Cross-Modulation (`X-MOD`):** Variable modulation depth (`0%` to `100%`) switchable between:
  * **`FM`:** Audio-rate frequency modulation of DCO 2 by DCO 1.
  * **`RING`:** Four-quadrant analog ring modulation (`DCO 1 × DCO 2`) blended into DCO 2.

### Sub-Oscillator & Noise
* **Sub-Oscillator (`SUB`):** PolyBLEP square wave locked to DCO 1, switchable between `-1 Octave` and `-2 Octaves`, with dedicated level control.
* **Noise (`NOISE`):** 32-bit lock-free pseudo-random LCG white noise source.

### Filters & Envelopes
* **High-Pass Filter (HPF):** 1-pole filter sweepable from 10 Hz to 1000 Hz.
* **Low-Pass Filter (VCF):** 2x oversampled 24dB/octave 4-pole cascaded OTA filter model with rational saturation and self-oscillation.
* **Envelopes:** Dual exponential ADSR envelopes for the Filter (with bipolar modulation depth) and Amplifier stages.

### Voice Variation Matrix
* **Per-Voice Controls:** 6 dedicated knobs for voices 1 through 6.
* **Panning Mode:** Individual stereo pan position per voice.
* **Tuning Mode:** Per-voice micro-pitch offsets (±50 cents).
* **Voice Cycling (`CYCLE`):** Rotates incoming notes sequentially through voices `1 → 2 → 3 → 4 → 5 → 6`.
* **Voice Status LEDs:** Real-time indicators showing voice triggering and allocation.

### Modulation
* **LFO 1 (Master LFO):** 6 selectable waveforms (*Sine, Triangle, Saw Up, Saw Down, Square, S&H*) hardwired to Filter Cutoff and Oscillator Pitch.
* **LFO 2 & LFO 3 (Assignable):** Independent speed, shape (*Sine, Triangle, S&H*), and depth assignable to 25 targets:
  * *LPF Cutoff, LPF Resonance, HPF Cutoff, Filter Env Mod*
  * *Filter Attack, Filter Decay, Filter Sustain, Filter Release*
  * *Amp Attack, Amp Decay, Amp Sustain, Amp Release*
  * *DCO 1 Morph, DCO 1 PWM, DCO 1 Fold*
  * *DCO 2 Morph, DCO 2 PWM, DCO 2 Semi, DCO 2 Detune*
  * *X-Mod Amount, Sub Level, Noise Level, Glide Time, Master Volume*

### Effects
* **Stereo Chorus:** Modeled analog BBD chorus (*Off, Chorus I, Chorus II, Chorus I+II*).
* **Ping-Pong Delay:** 16 tempo-synced divisions (`1/32` to `1/1`, including triplets and dotted notes) plus Free ms mode, damping, feedback, and stereo ping-pong routing.
* **Algorithmic Reverb:** Room size, high-frequency damping, and wet/dry mix.

### Sequencer, Arpeggiator & Performance
* **64-Step Sequencer:** 4 pages × 16 steps with step recording from the keyboard, rests, and custom sequence lengths.
* **1-Finger Chord Mode:** 9 chord types (*Major, Minor, Maj7, Min7, Dom7, Sus4, Diminished, Octave, Power 5th*).
* **Arpeggiator:** *Up, Down, Up/Down, Random,* and *As-Played* modes synced to host tempo. Works simultaneously with Chord Mode.
* **Host DAW Sync:** Synchronizes sequencer clock and delay divisions to host transport and BPM.
* **On-Screen Keyboard:** Two-octave button keyboard with octave transpose (`OCT -` / `OCT +`) and QWERTY keyboard input with focus lock.

### Themes & Presets
* **Chassis Themes:** *Classic Silver, Midnight Blue, Vintage Wood,* and *Stealth Dark*.
* **LED Palettes:** *Vintage Red, Neon Cyan, Acid Green, Amber Gold, Solar Yellow, Ultraviolet,* and *Ghost White*.
* **Theme Persistence:** Visual theme settings remain independent across preset and patch loading.
* **Factory Bank & Patch Format:** Includes factory presets (*Init Poly, Juno Warm Pad, Poly Drift Keys, Supersaw Hoover, Acid 106 Lead, 80s Arp Dream, MonoPoly 6-Voice Drift, Space Pluck*) and supports `.s106` XML patches storing both sound parameters and 64-step sequencer patterns.

---

## AI Development Disclosure

The concept, feature architecture, UI design, testing, and creative direction were led by Fadedlimes. The C++ DSP code and JUCE framework implementation were developed in collaboration with conversational AI assistance.

---

## Installation & Formats

Pre-compiled binaries are available on the **[Releases](../../releases)** page.

| Platform | Formats | Default Installation Directory |
| :--- | :--- | :--- |
| **Linux (x86_64)** | VST3, Standalone | `~/.vst3/` |
| **macOS (Universal - Apple Silicon & Intel)** | VST3, AU (Component), Standalone | `/Library/Audio/Plug-Ins/VST3/`<br>`/Library/Audio/Plug-Ins/Components/` |
| **Windows (x64)** | VST3, Standalone (.exe) | `C:\Program Files\Common Files\VST3\` |

---

## Building from Source

### Prerequisites
* **CMake** 3.20 or newer
* **C++17** compliant compiler (GCC 11+, Clang 12+, or MSVC 2019+)
* **Git**

### Linux

#### Fedora / RHEL:
```bash
# Install development dependencies
sudo dnf install -y gcc-c++ cmake alsa-lib-devel libX11-devel libXrandr-devel libXinerama-devel libXcursor-devel freetype-devel

# Clone and build
git clone https://github.com/Fadedlimes/Simple106.git
cd Simple106
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release -j$(nproc)

# Run Standalone
./build/Simple106_artefacts/Release/Standalone/Simple106
```

#### Ubuntu / Debian / Pop!_OS:
```bash
# Install development dependencies
sudo apt update
sudo apt install -y build-essential cmake libasound2-dev libjack-jackd2-dev libgl1-mesa-dev libx11-dev libxrandr-dev libxinerama-dev libxcursor-dev libfreetype6-dev

# Clone and build
git clone https://github.com/Fadedlimes/Simple106.git
cd Simple106
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release -j$(nproc)

# Run Standalone
./build/Simple106_artefacts/Release/Standalone/Simple106
```

### macOS
```bash
git clone https://github.com/Fadedlimes/Simple106.git
cd Simple106
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release -j$(sysctl -n hw.ncpu)
```

### Windows (Visual Studio Developer Command Prompt)
```cmd
git clone https://github.com/Fadedlimes/Simple106.git
cd Simple106
cmake -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config Release --parallel
```

---

## License

This project is licensed under the **GNU General Public License v3.0 (GPLv3)**. See the [LICENSE](LICENSE) file for details.
