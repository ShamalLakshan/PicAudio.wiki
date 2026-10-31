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
│   ├── audio/       # Bit-perfect audio output pipeline (Qt Multimedia / FFmpeg backend)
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
