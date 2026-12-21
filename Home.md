# Welcome to the PicAudio Wiki

**PicAudio** is a lightweight, high-fidelity desktop music player and audio library manager built with **C++20** and **Qt 6 / QML**.

This wiki contains documentation for users, audio enthusiasts, and third-party plugin developers.

---

## Documentation Index

### For Users & Enthusiasts
- **[[Library, Playlists and Tagging|Library-Playlists-and-Tagging]]**: Comprehensive guide to static playlists (M3U/PLS/XSPF), smart auto-playlists, 5-star ratings, file watching, multi-track tag editing, mini-player, and library health inspection.
- **[[Installing and Managing Plugins|Installing-and-Managing-Plugins]]**: Step-by-step guide to installing, configuring, and toggling third-party extensions.
- **[[Theming and Styles|Theming-and-Styles]]**: How to customize colors, fonts, and borders or author custom JSON themes.

### For Plugin Developers (PicAudio SDK)
- **[[Plugin Developer Guide|Plugin-Developer-Guide]]**: Complete guide to creating dynamic C-ABI plugins with lifecycle hooks, PCM audio processing, dynamic theming, and worked CMake examples.
- **[[Plugin Manifest Specification|Plugin-Manifest-Specification]]**: Formal JSON manifest specification (`plugin.json`), versioning conventions, and capability flags.

### Architecture & Internals
- **[[Architecture Overview|Architecture-Overview]]**: Hexagonal architecture boundaries, decoupling `core/`, `adapters/`, and `sdk/`.

---

## Key Highlights

- **Bit-Perfect Hardware Playback**: Direct audio engine pipeline with support for sample-accurate gapless playback.
- **Extensible Public Plugin SDK**: Stable compiler-agnostic C ABI boundary. Extend visualizers, lyrics providers, scrobblers, and real-time DSP effects without recompiling the host player.
- **Full Theme Engine**: Dynamically switchable and hot-reloadable themes bound to semantic design tokens.
- **Native Desktop Integration**: MPRIS2 on Linux, SMTC on Windows, System Tray, in-app toast alerts, and single-instance IPC.

---

## Repositories & Links

- **Main Codebase**: [github.com/ShamalLakshan/PicAudio](https://github.com/ShamalLakshan/PicAudio)
- **Issue Tracker**: [github.com/ShamalLakshan/PicAudio/issues](https://github.com/ShamalLakshan/PicAudio/issues)
- **Plugin Templates**: [`sdk/templates/`](https://github.com/ShamalLakshan/PicAudio/tree/dev/sdk/templates)
