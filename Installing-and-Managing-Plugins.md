# Installing and Managing Plugins

PicAudio supports installing, configuring, enabling, and removing third-party C ABI v2 plugins directly through **Preferences → Plugins & Extensions**. Plugins can be installed from `.paplugin` or `.zip` bundles or copied directly into the plugins folder.

---

## Installing a Plugin

### Method 1: Drag and Drop
1. Download a PicAudio plugin bundle (`.paplugin` or `.zip`).
2. Open **Preferences** (`Ctrl+,` or **Edit → Preferences**) and select **Plugins & Extensions**.
3. Drag and drop the archive onto the plugins page.
4. PicAudio validates path safety, API major version compatibility, and platform binary availability, then performs an atomic install into your user plugins directory.

### Method 2: Install Button
1. Open **Preferences → Plugins & Extensions**.
2. Click **"Install Plugin..."** in the header bar.
3. Select the `.paplugin` or `.zip` bundle via the file picker.
4. PicAudio validates and installs the plugin automatically.

### Method 3: Manual Directory Copy
1. Extract or build a plugin folder containing:
   - `plugin.json` (manifest)
   - Shared library (`.so` on Linux, `.dll` on Windows, `.dylib` on macOS)
2. In **Preferences → Plugins & Extensions**, click **"Open Plugins Directory"**.
3. Copy the plugin folder into that directory.
4. Click **"Rescan Plugins"** in PicAudio.

---

## Removing Plugins

1. In **Preferences → Plugins & Extensions**, locate the plugin card.
2. Click **"Remove"** and confirm.
3. PicAudio unloads the plugin (stopping background workers, unregistering DSP/codecs, and restoring any overridden theme tokens) and deletes its directory.
   > [!NOTE]
   > On Windows (where loaded `.dll` files may stay locked), PicAudio unloads the plugin immediately and schedules the directory for deletion on the next application restart.

---

## Managing and Configuring Plugins

- **Enable / Disable Toggle**: Activate or deactivate plugins at runtime without restarting PicAudio. States persist across sessions.
- **Configure Plugin**: Click **"Configure..."** on any plugin card to open its configuration window with **Settings & Setup** shown immediately at the top (manifest details and file paths appear below). Plugins exposing `PICAUDIO_CAP_SETTINGS` support masked secrets with a **Show / Hide** toggle, clickable setup links, explicit **Save Settings** (plus automatic save before running plugin action buttons), and live status updates.
- **Custom Actions**: Plugins implementing `PICAUDIO_CAP_UI` can register action buttons directly on their card or inside the Configure dialog (for example, authenticating an account, validating a token, flushing a queue, or opening a web UI).
- **Compatibility Status**: Compatible plugins show their API version (e.g., `API v2.1.0`). Plugins compiled against an incompatible major version show an **Incompatible API** badge with error details.

---

## Built-In Audio Visualizer

PicAudio includes a built-in spectrum and waveform visualizer with four switchable modes (**Fluid Wave**, **Spectrum Bars**, **Mirror Bars**, and **Radial Pulse**). Third-party visualizer plugins implementing `PICAUDIO_CAP_VISUALIZER` appear alongside the built-in analyzer in the visualizer selector.

### Floating Visualizer Window
- Click the **Audio Visualizer** icon on the bottom-right transport bar, select **View → Audio Visualizer Window...**, or press **`Ctrl+Shift+V`**.
- Resize and move the window freely and switch modes using the header controls.

### Now Playing Stage
- Click **Now Playing** in the left sidebar (`Alt+5` or **View → Now Playing**) to view the visualizer embedded on the playback stage.
- Switch visualizer styles directly or pop the visualizer out into its floating window.

---

## Standard Plugin Directories

PicAudio scans these directories on startup and when rescanning:

| Operating System | Discovery Directory Paths |
|---|---|
| **Linux** | `~/.local/share/PicAudio/plugins/`<br>`<application_dir>/plugins/` |
| **Windows** | `%APPDATA%\PicAudio\plugins\`<br>`<application_dir>\plugins\` |
| **macOS** | `~/Library/Application Support/PicAudio/plugins/`<br>`<application_dir>/plugins/` |
| **Custom Path** | Path set in the `PICAUDIO_PLUGIN_DIR` environment variable |

When `PICAUDIO_DATA_DIR` (or portable mode) is configured, `<data_dir>/plugins/` is used as the primary writable install directory.
