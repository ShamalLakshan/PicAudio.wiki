# Parametric Equalizer & AutoEq Headphone Profiles

PicAudio features a high-precision digital equalizer module supporting both standard octave Graphic Equalizers and fully arbitrary Parametric Equalizers (PEQ) with integrated AutoEq headphone & IEM measurement database lookup.

---

## Equalizer Modes

The Equalizer overlay can be opened by clicking the Equalizer button on the right transport deck or pressing `Ctrl+E`.

### 1. Parametric (PEQ) Mode (Wavelet / Peace GUI Style)
- Arbitrary number of biquad filter bands with independent:
  - **Filter Type**: Peaking (PK), Low Shelf (LSC), High Shelf (HSC), Low Pass (LPF), High Pass (HPF), Band Pass (BP), Notch.
  - **Frequency**: 20 Hz to 20,000 Hz.
  - **Gain**: -24.0 dB to +24.0 dB.
  - **Q Factor**: 0.1 to 10.0 (determines resonance / bandwidth).
  - **Bypass / Enable**: Per-filter toggle switches.
- **Interactive Response Curve**: Real-time log-frequency response visualization with draggable filter control handles. Drag horizontally to adjust center frequency, and vertically to adjust gain in dB.
- **Master Preamp Gain**: Adjustable from -24.0 dB to +12.0 dB with headroom protection to prevent digital clipping on hot masters.

### 2. Graphic (ISO Standard) Mode
- Standard octave band equalizers with:
  - **10 Bands** (1/1 Octave: 31 Hz to 16 kHz)
  - **15 Bands** (2/3 Octave: 25 Hz to 16 kHz)
  - **31 Bands** (1/3 Octave: 20 Hz to 20 kHz)
- Built-in sound signature presets: Flat, Rock, Pop, Jazz, Classical, Electronic, Vocal Boost, Bass Boost, Treble Boost.

---

## Find Headphone / IEM (AutoEq Search)

PicAudio incorporates an offline database and hybrid online lookup powered by the **AutoEq** project.

1. In the Equalizer overlay, switch to **Parametric (PEQ)** mode.
2. Click the **"Find Headphone / IEM (AutoEq)..."** button.
3. Type the model name in the search box (e.g. `HD600`, `Blessing 2`, `Sundara`, `Zero:RED`, `AirPods Pro`, `DT 770`). The search engine automatically handles spaces, dashes, and case variations.
4. Review the measurement source (e.g. Oratory1990, Crinacle, Rtings) and target curve (e.g. Harman Over-Ear / In-Ear).
5. Click **"Apply Profile"**. PicAudio automatically configures all parametric biquad bands and sets the calculated negative preamp gain to prevent clipping.

---

## Importing & Exporting EQ Profiles

PicAudio provides seamless interchange with popular external EQ tools:

### Supported Import Formats:
1. **Equalizer APO / Peace GUI format** (`.txt`, `.peace`):
   ```text
   Preamp: -6.5 dB
   Filter 1: ON PK Fc 28 Hz Gain 4.5 dB Q 1.41
   Filter 2: ON LSC Fc 105 Hz Gain 2.0 dB Q 0.71
   Filter 3: ON HSC Fc 8000 Hz Gain -3.0 dB Q 0.71
   ```
2. **Squiglink / Wavelet GraphicEQ format**:
   ```text
   GraphicEQ: 20 0; 50 2.5; 100 3.0; 250 1.0; 500 0; 1000 -1.5; 2000 2.0; 4000 4.0; 8000 -2.0; 16000 -5.0
   ```

### How to Import:
- Click **"Import..."** in the Equalizer overlay.
- Either select a `.txt` / `.peace` file from disk or paste configuration text directly into the clipboard input drawer.
- Click **"Import & Apply"**.

### How to Export:
- Click **"Export..."** to save the active PEQ configuration as a standard Equalizer APO compatible text file.

---

## Technical Architecture & Real-Time Audio Guarantees

- **3-Tier Audio Separation**:
  - **Tier 1 (UI)**: Dispatches filter parameters asynchronously via `QtBridge`.
  - **Tier 2 (Worker Thread)**: Computes double-precision Robert Bristow-Johnson (RBJ) biquad filter coefficients and evaluates frequency response points.
  - **Tier 3 (Real-Time Audio Thread)**: Processes cascaded biquads using Transposed Direct Form II. Operates strictly with **zero allocations**, **zero mutex locks**, and **zero syscalls** in the render loop.
- **Persistence**: Both Graphic and Parametric configurations are automatically serialized and restored across application restarts.

---

## Attributions & Credits

- **AutoEq**: Developed by Jaakko Pasanen under the MIT License ([GitHub: jaakkopasanen/AutoEq](https://github.com/jaakkopasanen/AutoEq)).
- **Acoustic Measurements**: Oratory1990, Crinacle, Rtings, Super* Review.
- **Target Curves**: Harman International (In-Ear & Over-Ear target curves).
- **Filter Algorithms**: Robert Bristow-Johnson Audio EQ Cookbook biquad formulas.
