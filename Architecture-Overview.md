# Architecture Overview

PicAudio is built using a **Hexagonal (Ports and Adapters)** architecture designed to isolate pure business logic from hardware frameworks, GUI widgets, and platform-specific desktop services.

---

## Directory & Module Layout

```
PicAudio/
├── core/            # Pure domain logic (entities, ports, and services)
│   ├── include/core/ports/       # Abstract port interfaces
│   └── include/core/services/    # Core domain services (PlayerService, LibraryService, QueueService)
├── adapters/        # Concrete implementations of core ports:
│   ├── audio/       # Bit-perfect audio output pipeline (ALSA hw:, PipeWire lock-free client, SPSC ring buffer, Qt Multimedia)
│   │   ├── alsa/     # Dedicated direct hardware ALSA driver (hw:X,Y, plughw:X,Y)
│   │   └── pipewire/ # Native libpipewire-0.3 stream client
│   ├── storage/     # SQLite database adapter
│   ├── metadata/    # TagLib metadata extraction engine
│   ├── desktop/     # MPRIS2 (Linux), SMTC (Windows), Tray icon, notifications, IPC
│   ├── plugin/      # Dynamic PluginManager loader and capability router
│   └── ui_qt/       # Qt Quick / QML bridge and presentation view models
├── sdk/             # Public C-ABI plugin SDK (compiler-agnostic dynamic headers)
├── plugins/         # Reference plugins (spectrum visualizer, lyrics & scrobbler)
├── app/             # Application entry point wiring adapters to domain services
└── tests/           # Unit tests (GoogleTest)
```

---

## Boundary Isolation Rules

1. **`core/` Boundary**:
   - Pure C++20 only.
   - Zero Qt includes, zero SQLite headers, zero platform-specific headers.
   - Depends only on the standard library and public SDK headers.
2. **`adapters/` Boundary**:
   - Implements ports defined under `core/include/core/ports/`.
   - Isolates hardware and OS-dependent code into dedicated subdirectories.
3. **`sdk/` Boundary**:
   - Public plugin C ABI headers.
   - Does NOT include internal `core/` or `adapters/` headers.
   - C-ABI safe POD structs and pure virtual interfaces ensuring compiler independence across dynamic library boundaries.

---

## Power-User Configurability Standards

Every service, audio backend, DSP module, decoder, and metadata provider that contains modifiable parameters or runtime behaviors must expose corresponding configuration controls and enable/disable toggles in the **Preferences Dialog**. Configuration is stored persistently and applied dynamically at runtime to give power users complete control over playback behavior, system resource usage, and application ergonomics.

---

## Audio Pipeline, DSP & Multi-Channel Engine

PicAudio features a high-fidelity hardware audio pipeline designed for bit-perfect audio delivery and flexible multi-channel routing:

1. **`BitPerfectAudioEngine`**:
   - Primary playback engine orchestrating hardware sinks, DSP processors, and format decoders.
   - Lock-free SPSC (`LockFreeRingBuffer`) circular buffer bridging decoding threads to real-time audio threads.
   - Real-time thread priority scheduling via POSIX `pthread_setschedparam` (`SCHED_RR`/`SCHED_FIFO`) with unprivileged `nice(-10)` fallback.
   - Dedicated low-latency hardware sinks:
     - **ALSA Direct Hardware (`hw:X,Y` / `plughw:X,Y`)**: Direct memory mapping and ring buffer writes bypassing desktop mixers for bit-perfect integer PCM.
     - **PipeWire Lock-Free Client**: Native `libpipewire-0.3` stream client with SPA channel position mapping and low-latency quantum negotiation.

2. **Multi-Channel DSP Matrix Processor (`ChannelMatrixDsp`)**:
   - Extends native engine `DspNode` integrated directly into the `DspChain` pipeline.
   - Complete channel layout support from Mono (1.0) up to 7.1 Surround (FL, FR, FC, LFE, RL, RR, SL, SR).
   - Dynamic downstream stream format negotiation: `outputFormat(input)` adapts downstream pipeline channel counts cleanly.
   - Fast in-place mixing when input and output channel counts match, with buffer allocation via `ProcessingBufferList` when rechanneling.
   - Arbitrary $8 \times 8$ gain routing matrix with normalized mixing presets:
     - **Passthrough**: Direct channel identity mapping.
     - **Downmix to Stereo (ITU-R BS.775)**: Normalized downmix coefficients ($1 / (1 + \sqrt{2}) \approx 0.4142$) preventing digital summing clip.
     - **Downmix to Mono**: Uniform energy summing across active channels.
     - **Upmix to 5.1 Surround**: Center dialogue extraction, subwoofer LFE summing, and out-of-phase ambient surround synthesis.
     - **Upmix to 7.1 Cinema**: Extended side-surround matrix synthesis for cinema spatialization.
   - Anti-clipping soft-knee hyperbolic tangent limiter preventing digital wrapping under extreme matrix gain boosts.
   - Live 8-channel input and output RMS VU metering via atomic level relays.
   - Interactive matrix routing UI (`ChannelMatrixDialog.qml`) featuring clickable gain buttons, right-click precision gain sliders, live meter bars, and JSON preset export/import.

3. **Dynamic Parametric Equalizer (`EqualizerDsp`)**:
   - Extends native engine `DspNode` integrated directly into the `DspChain` pipeline.
   - Multi-resolution ISO standard frequency bands:
     - **10 Bands (ISO 1 Octave)**: 31 Hz to 16 kHz ($Q = 1.414$).
     - **15 Bands (ISO 2/3 Octave)**: 25 Hz to 16 kHz ($Q = 2.14$).
     - **31 Bands (ISO 1/3 Octave)**: 20 Hz to 20 kHz ($Q = 4.32$).
   - 64-bit Direct Form II Transposed peaking biquad IIR filters with $\pm15$ dB band gain control and master preamplification ($\pm15$ dB).
   - Logarithmic curve interpolation for audio presets (Rock, Pop, Jazz, Classical, Vocal, Bass Boost, Treble Boost) maintaining identical acoustic profiles across 10, 15, and 31 band counts.
   - **Lock-Free Atomic Configuration Swapping**: Live parameter updates utilize lock-free atomic double buffering (`supportsLiveSettings() == true`) with atomic acquire/release synchronization. The real-time audio thread reads active filter coefficients lock-free with zero mutex contention.
   - **Bit-Perfect Fast Passthrough**: Audio processing pipeline skips DSP math entirely when bypassed, performing zero-overhead bit-perfect frame copying.
   - Anti-clipping soft-knee hyperbolic tangent limiter and anti-denormal guards preventing harsh digital distortion.

4. **Native DSP Chain Pipeline & Execution Sequence (`DspChain` / `BitPerfectAudioAdapter`)**:
   - Native integration with `PicAudioEngine::DspRegistry` registering `"equalizer"` and `"channel_matrix"` with stable instance IDs (`kEqualizerInstanceId = 1001`, `kChannelMatrixInstanceId = 1002`).
   - **Dedicated Real-Time DSP Audio Processing**: Executed inside `PipelineRenderer::processChunks` on the audio thread before hardware output sinks and visualizer analysis taps.
   - **Lock-Free Live Parameter Dispatching**: Runtime parameter adjustments (gain adjustments, preamp changes, matrix coefficient modifications) are dispatched via `Engine::LiveDspSettingsUpdate` queues without stopping playback or causing dropouts.
   - **Flexible Dynamic Routing Sequence**: User-configurable execution ordering:
     - `Equalizer → Channel Matrix`: EQ bands shape individual source channels prior to surround panning or matrix downmixing.
     - `Channel Matrix → Equalizer`: Channel downmixing/upmixing occurs first, followed by equalization on the resulting output channels.
   - **Master Bypass**: Global and per-node DSP enable toggles allowing immediate bit-perfect passthrough directly to hardware sinks.
   - Pull-based visualization architecture: spectrum analyzers and peak meters pull analysis data from `VisualisationSession`, automatically visualizing the active EQ curve and matrix transformations without high-frequency Qt signal overhead.

5. **Cross-Platform Bit-Perfect Backends & Formal Engine Architecture**:
   - `DirectHardwareAudioEngine` / `StudioMasterAudioEngine` (formal aliases for `BitPerfectAudioEngine`) orchestrates hardware audio output, sample-accurate gapless transitions, DSP stages, and in-process decoding.
   - Dedicated hardware output sinks:
     - **Linux**: ALSA direct hardware mode (`hw:X,Y` / `plughw:X,Y`) and low-latency native PipeWire client (`adapters/audio/alsa/`, `adapters/audio/pipewire/`).
     - **Windows**: Native WASAPI Exclusive Mode (`adapters/audio/wasapi/`) utilizing `IAudioClient` with event-driven callback timing down to 10ms and automatic fallback to Shared Mode.
     - **macOS**: Native CoreAudio output unit (`adapters/audio/coreaudio/`) with Hog Mode device exclusivity reservation and automatic DAC nominal sample rate switching.

6. **Dedicated In-Process Format Decoders (`adapters/audio/decoders/`)**:
   - High-performance, zero-middleware in-process decoding via `AudioDecoderFactory`:
     - **WAV & AIFF**: Uncompressed PCM (8, 16, 24, 32-bit integer) and 32/64-bit IEEE floating-point stream decoding with big-endian handling.
     - **FLAC**: Lossless audio decoding up to 32-bit / 384kHz with direct metadata and frame parsing.
     - **DSD / DoP (DSD over PCM)**: Native parsing of DSF and DFF 1-bit audio files (DSD64, DSD128, DSD256) with decimation playback and DoP marker packing for USB audiophile DACs.
     - **Fallback**: Qt Multimedia / FFmpeg pipeline for compressed codecs (MP3, AAC, ALAC, Ogg Vorbis, Opus).

7. **Loudness Normalization, Limiter & Dithering (`LoudnessAndDitherProcessor`)**:
   - Full support for ReplayGain 2.0 and EBU R128 loudness tags (`REPLAYGAIN_TRACK_GAIN`, `REPLAYGAIN_ALBUM_GAIN`, `R128_TRACK_GAIN`) extracted during library scans.
   - User-selectable loudness mode: Track Gain (playlist/shuffle), Album Gain (whole album dynamics), or Smart Gain (automatic context detection).
   - Pre-amplification gain sliders (-12 dB to +12 dB) for tagged and untagged audio tracks.
   - Soft-knee true-peak anti-clipping limiter preventing digital wrapping distortion.
   - High-precision 64-bit Triangular Probability Density Function (TPDF) dithering for quantization noise elimination during bit-depth truncation.

8. **Customizable Crossfade & Gapless Engine (`CrossfadeEngine`)**:
   - Configurable crossfade transition duration slider (0.5s to 10.0s).
   - Multiple mathematical crossfade curve profiles: Equal-Power (sine/cosine constant energy), Linear, and Logarithmic.
   - Gapless album protection: crossfading is automatically suppressed when consecutive tracks belong to the same album, ensuring seamless transitions across concept albums, opera, and live recordings.

9. **CUE Sheet Monolithic Multi-Track Parsing (`CueSheetParser`)**:
   - Parses external `.cue` files and embedded metadata sheets to slice monolithic FLAC, WAV, and APE files into discrete virtual tracks.
   - Extracts track boundaries (`INDEX 01`), performer, songwriter, and song titles with millisecond precision.
   - Virtual tracks appear seamlessly in library tables and playlists with accurate start/end durations and instant seek routing.

10. **Peak Waveform Visualization Seekbar (`WaveformExtractor`)**:
    - Asynchronous background thread computes 128-bucket min/max RMS amplitude profiles.
    - Persistent disk caching (`.waveform` binary files in user cache directory) for instant retrieval.
    - Interactive QML Canvas seekbar in `PlayerDeck.qml` with high-contrast played / unplayed rendering using `Theme.accent` and `Theme.surfaceElevated`.

11. **Audiophile Playback Diagnostics & Utilities**:
    - **Audio Pipeline Diagnostics Modal (`DiagnosticsDialog.qml`)**: Real-time display of active decoder, source format, bit depth, container bits, sample rate, channels, hardware buffer latency, underruns/xruns, and dynamic buffer health gauge.
    - **Sleep Timer (`SleepTimerDialog.qml`)**: Configurable duration timers, countdowns, "stop after current track/album ends", and smooth 30-second volume fade-out.
    - **A-B Looping**: Timeline loop points with hotkeys (`[` set A, `]` set B, `\` clear) and visual markers rendered directly on the waveform seekbar.

---

## Movable & Scalable UI Ergonomics

All secondary windows, dialogs, floating overlays, and popup views adhere to consistent movable and scalable ergonomics:

1. **Draggable & Movable Positioning**:
   - Every dialog (`PreferencesDialog`, `TagEditorDialog`, `ShortcutsDialog`, `DiagnosticsDialog`, `AboutDialog`, `SleepTimerDialog`, `NewPlaylistDialog`, `RenamePlaylistDialog`, `DeleteConfirmDialog`, `OpenUrlDialog`, `QueueView` dialogs) incorporates a `MovableHeaderArea` allowing users to freely drag the window across the screen.
   - Positions are bounded safely within viewport margins (`Overlay.overlay` safe constraints) to prevent off-screen loss.
   - The DSP `EqualizerOverlay` can be repositioned anywhere over the player stage.
   - The `MiniPlayer` leverages native window drag (`Window.startSystemMove`) to move seamlessly across Wayland, X11, Windows, and macOS.

2. **Corner & Edge Scalability (Resizing)**:
   - All popups, overlays, and mini-player containers provide a visual `ResizeGrip` handle at the bottom-right corner.
   - Users can scale dimensions smoothly with enforced minimum constraints (`minWidth`, `minHeight`) preventing UI collapse.
   - Internal layout managers and custom canvas elements (e.g. parametric EQ filter curves, album art, responsive grid cards) adapt dynamically to new sizes.
