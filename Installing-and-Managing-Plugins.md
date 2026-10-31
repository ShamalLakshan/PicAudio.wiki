# Installing and Managing Plugins

PicAudio allows installing, enabling, and managing third-party extensions directly through its graphical interface.

---

## Installing a Plugin

1. Download or compile the plugin directory. Every plugin must contain:
   - `plugin.json` (manifest)
   - Compiled shared library (`.so` on Linux, `.dll` on Windows, `.dylib` on macOS)
2. Open **PicAudio**.
3. Open **Preferences** by pressing `Ctrl+,` or navigating to **Edit → Preferences** from the top menu bar.
4. Select the **Plugins & Extensions** category on the left sidebar.
5. Click the **"Open Plugins Directory"** button. This opens the operating system plugin directory in your native file manager (Nautilus, Dolphin, Windows Explorer, Finder).
6. Copy or extract your plugin folder into this directory.
7. Return to PicAudio and click **"Rescan Plugins"**.
8. The newly installed plugin will appear in the list with its name, version, author, and compatibility badge.

---

## Managing Plugins in the UI

- **Enable / Disable Toggle**: Easily turn any plugin on or off without restarting the player. The state is remembered across sessions.
- **Configure Plugin**: Click the **"Configure..."** button on any plugin card to view detailed manifest data, file paths, active capability ports, and initialization status.
- **Compatibility Badge**: PicAudio verifies the SDK API major version against the compiled binary. Compatible plugins will display a green `API v1.0.0` badge; mismatched plugins will display an `Incompatible` badge along with descriptive diagnostics.

---

## Viewing the Audio Spectrum Visualizer

When a visualizer plugin (such as the reference `com.picaudio.spectrum` plugin) is enabled:
- **Direct Transport Deck Button**: Click the **Equalizer** icon in the right controls of the bottom playback deck.
- **Preferences Shortcut**: Click the **"Open Visualizer View"** button directly on the visualizer plugin card in **Preferences → Plugins & Extensions**.
- **Keyboard Shortcut**: Press `Ctrl+N` to open the full-screen **Now Playing & Visualizer** stage.
- **Sidebar & Menu**: Select **Now Playing** in the left sidebar or select **View → Now Playing** from the top menu bar.
- **Toggle Wave vs Multi-Band Bars**: In the Now Playing view, click the style pill ("Wave" / "Bars") or click directly on the visualizer card to toggle between fluid harmonic waveform and the plugin's real-time FFT spectrum bars.

---

## Standard Plugin Directories (Cross-Platform)

PicAudio scans the following directories on startup and when rescanning:

| Operating System | Discovery Directory Paths |
|---|---|
| **Linux** | `~/.local/share/PicAudio/plugins/`<br>`~/.local/share/ParakeetAudio/Parakeet/plugins/`<br>`<application_dir>/plugins/` |
| **Windows** | `%APPDATA%\PicAudio\plugins\`<br>`<application_dir>\plugins\` |
| **macOS** | `~/Library/Application Support/PicAudio/plugins/`<br>`<application_dir>/plugins/` |
| **Custom Path** | Path set in `PICAUDIO_PLUGIN_DIR` environment variable |
