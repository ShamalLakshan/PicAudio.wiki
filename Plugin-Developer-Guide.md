# Plugin Developer Guide & SDK API Reference

This guide covers building, debugging, and packaging dynamic C ABI v2.1 extensions for PicAudio using the public SDK.

---

## 1. Overview & Architecture

PicAudio loads third-party plugins through a pure C ABI boundary defined in `sdk/include/picaudio/plugin/picaudio_plugin.h`. No C++ types, vtables, STL containers, or exceptions cross the shared library boundary, so plugins can be written in C, C++, Rust, Zig, or any language capable of exporting a C symbol and built with a different compiler toolchain than the host application.

A plugin directory contains:
1. `plugin.json`: Metadata manifest defining identity, API version, and declared capabilities.
2. Compiled shared library: `.so` (Linux), `.dll` (Windows), or `.dylib` (macOS).

Plugins can be **headless** (scrobblers, reporters, DSP effects, audio codecs, metadata enrichers, web servers) or provide **UI extensions** (custom actions and standalone popup windows). Headless plugins do not need a GUI toolkit or a popup window to expose user-configurable settings—they can implement `PICAUDIO_CAP_SETTINGS` and let the host render a native configuration form inside **Preferences → Plugins & Extensions → Configure...**.

### SDK Header

The entire C ABI contract lives in a single header:
- `sdk/include/picaudio/plugin/picaudio_plugin.h`

Every ABI struct begins with `uint32_t struct_size` for forward and backward compatibility. Always initialize `struct_size = sizeof(StructType)` on structs you return to the host, and check `host->struct_size` before calling fields added in minor versions (such as v2.1).

---

## 2. Plugin Manifest (`plugin.json`)

Every plugin directory must include a `plugin.json` manifest matching `docs/plugin-schema.json`. See [[Plugin Manifest Specification|Plugin-Manifest-Specification]] for the full schema.

```json
{
  "id": "com.example.sample_reporter",
  "name": "Sample Playback Reporter",
  "version": "1.0.0",
  "author": "Third-Party Developer",
  "description": "Minimal pure-C headless plugin demonstrating playback events, scrobbling, and persistent host settings.",
  "targetApiVersion": "2.1.0",
  "entryPoint": "sample_plugin.so",
  "capabilities": [
    "playback_events",
    "scrobbler"
  ]
}
```

### Supported Capabilities

| Flag | Manifest Name | Vtable Struct | Purpose |
|---|---|---|---|
| `PICAUDIO_CAP_PLAYBACK_EVENTS` | `"playback_events"` | `PicAudioPlaybackEventsVtable` | Track started, state change, position updates, and seek notifications. |
| `PICAUDIO_CAP_LYRICS` | `"lyrics"` | `PicAudioLyricsVtable` | Off-UI-thread lyrics provider receiving full `PicAudioTrackInfo`. |
| `PICAUDIO_CAP_SCROBBLER` | `"scrobbler"` | `PicAudioScrobblerVtable` | Now-playing and scrobble threshold notifications. |
| `PICAUDIO_CAP_METADATA_ENRICHER` | `"metadata_enricher"` | `PicAudioMetadataVtable` | Metadata tag enrichment hook. |
| `PICAUDIO_CAP_LIBRARY_EVENTS` | `"library_events"` | `PicAudioLibraryEventsVtable` | Track indexed and library scan completion notifications. |
| `PICAUDIO_CAP_DSP` | `"dsp"` | `PicAudioDspVtable` | Audio DSP node registered into the engine's `DspRegistry`. |
| `PICAUDIO_CAP_VISUALIZER` | `"visualizer"` | `PicAudioVisualizerVtable` | Custom spectrum visualizer selectable alongside built-in modes. |
| `PICAUDIO_CAP_THEME` | `"theme"` | `PicAudioThemeVtable` | Dynamic theme color token overrides (restored on unload). |
| `PICAUDIO_CAP_UI` | `"ui"` | `PicAudioUiVtable` | Custom card actions and standalone popup window controls. |
| `PICAUDIO_CAP_CODEC` | `"codec"` | `PicAudioCodecVtable` | Audio decoder and metadata probe registered into `AudioLoader`. |
| `PICAUDIO_CAP_SETTINGS` | `"settings"` | `PicAudioSettingsVtable` | Declarative settings schema rendered in the host Configure dialog. |

---

## 3. Entry Point & Lifecycle

Each shared library must export a single C symbol (`PICAUDIO_PLUGIN_ENTRY_SYMBOL`):

```c
PICAUDIO_PLUGIN_EXPORT const PicAudioPluginDescriptor *picaudio_plugin_entry(void);
```

### `PicAudioPluginDescriptor`

```c
typedef struct PicAudioPluginDescriptor {
  uint32_t struct_size;
  uint32_t api_version; /* PICAUDIO_PLUGIN_API_VERSION (currently 2.1.0) */
  PicAudioPluginInfo info;

  PicAudioPluginHandle (*create)(const PicAudioHostApi *host);
  void (*destroy)(PicAudioPluginHandle plugin);
  void (*start)(PicAudioPluginHandle plugin);   /* optional */
  void (*stop)(PicAudioPluginHandle plugin);    /* optional */
  const void *(*get_interface)(PicAudioPluginHandle plugin, uint32_t capability);
} PicAudioPluginDescriptor;
```

### Lifecycle Sequence

1. **Discover & Validate**: Host reads `plugin.json`, validates `targetApiVersion` major version (`2`), and locates the platform binary.
2. **Load & Resolve**: Host loads the shared library and resolves `picaudio_plugin_entry()`. It checks `struct_size` and `api_version` major version.
3. **`create(host)`**: Host allocates a plugin-scoped `PicAudioHostApi` table and passes it to `create()`. Allocate plugin state here and read persisted settings via `host->get_setting`.
4. **`get_interface(handle, cap)`**: Host queries vtables for each declared capability flag and registers DSP nodes, codecs, theme overrides, visualizers, and settings schemas.
5. **`start(handle)`** *(optional)*: Invoked after `create()` and capability registration. Start background workers or servers here.
6. **Active Calls**: Host dispatches events, audio hooks, setting updates, and custom actions while enabled.
7. **`stop(handle)`** *(optional)*: Invoked when disabling or unloading. Stop background threads and close sockets before returning.
8. **`destroy(handle)`**: Host unregisters active hooks/DSP/codecs/theme overrides and calls `destroy()` to free plugin memory.

> [!NOTE]
> `PicAudioDspVtable::process_f32` executes on the audio thread and must avoid heap allocations, blocking syscalls, and contended mutex locks.

---

## 4. Host API (`PicAudioHostApi`)

Every plugin receives its own `PicAudioHostApi` instance scoped to that plugin's ID (for logging, storage directories, persisted settings, and theme overrides).

### Core Services (v2.0+)

| Function | Description |
|---|---|
| `log(ctx, level, message)` | Thread-safe log entry (`DEBUG`, `INFO`, `WARN`, `ERROR`). |
| `get_data_dir(ctx, out_buf, max_len)` | UTF-8 writable data directory for this plugin (respects portable mode). |
| `get_config_dir(ctx, out_buf, max_len)` | UTF-8 writable config directory for this plugin. |
| `get_setting(ctx, key, out_buf, max_len)` | Read a persisted string setting scoped to this plugin. |
| `set_setting(ctx, key, value)` | Persist a string setting scoped to this plugin. |
| `remove_setting(ctx, key)` | Delete a persisted setting scoped to this plugin. |
| `invoke_on_main_thread(ctx, cb, user_data)` | Schedule a callback asynchronously on the host UI thread. |
| `navigate_to_view(ctx, view_mode)` | Request main window navigation to a workspace view index. |
| `show_toast(ctx, message, level)` | Display a non-blocking toast (`"info"`, `"success"`, `"warning"`, `"error"`). |
| `refresh_plugins_ui(ctx)` | Request the host to re-query this plugin's custom actions and UI state. |
| `get_theme_token(ctx, key, out_buf, max_len)` | Read an active theme color token value (e.g., `"accent"`, `"background"`). |
| `set_theme_overrides(ctx, tokens, count)` | Push dynamic theme color overrides (thread-safe). |
| `clear_theme_overrides(ctx)` | Remove all theme overrides owned by this plugin. |
| `get_playback_state(ctx)` | Return `PICAUDIO_STATE_STOPPED`, `PLAYING`, or `PAUSED`. |
| `get_current_track(ctx, out_track, str_buf, str_buf_len)` | Copy active track info into `out_track`, backing strings in `str_buf`. |
| `get_position_ms(ctx)` | Track-relative playback position in milliseconds. |
| `get_duration_ms(ctx)` | Active track duration in milliseconds. |
| `get_volume(ctx)` / `set_volume(ctx, vol)` | Normalized playback volume in `[0.0, 1.0]`. |
| `control_playback(ctx, cmd, arg_ms)` | Execute `PLAY`, `PAUSE`, `TOGGLE_PLAY_PAUSE`, `STOP`, `NEXT`, `PREVIOUS`, or `SEEK`. |

### Extended Services (v2.1+)

Always check `host->struct_size` (e.g., `host->struct_size >= offsetof(PicAudioHostApi, open_url) + sizeof(host->open_url)`) and non-null function pointers before calling v2.1 fields:

| Function | Description |
|---|---|
| `open_url(ctx, url)` | Open an `http://` or `https://` URL in the default browser. Other schemes are rejected. |
| `get_track_artwork(ctx, out_buf, max_len, out_mime, mime_max_len)` | Copy raw cover art bytes and magic-byte-verified MIME type. Pass `out_buf = NULL` or `max_len = 0` to query required byte count. |
| `get_queue_count(ctx)` | Number of upcoming items in the playback queue. |
| `get_queue_item(ctx, index, out_track, str_buf, str_buf_len)` | Copy metadata for upcoming queue item at `index`. |
| `play_queue_index(ctx, index)` | Jump playback to upcoming queue item at `index`. |
| `get_playback_modes(ctx, out_repeat, out_shuffle, out_muted)` | Query repeat mode (`NONE`/`ALL`/`ONE`), shuffle mode (`OFF`/`TRACK`/`ALBUM`), and mute flag. |
| `set_repeat_mode(ctx, mode)` | Set repeat mode (`PicAudioRepeatModeValue`). |
| `set_shuffle_mode(ctx, mode)` | Set shuffle mode (`PicAudioShuffleModeValue`). |
| `set_muted(ctx, muted)` | Set mute state (`0` unmuted, non-zero muted). |

Buffer-filling functions return the number of bytes written (excluding null terminator) or the required size when `out_buf` is `NULL` / `max_len == 0`.

---

## 5. Declarative Settings (`PICAUDIO_CAP_SETTINGS`)

Plugins can expose configuration fields without shipping any GUI code. When a user opens **Preferences → Plugins & Extensions → Configure...**, the host queries `PicAudioSettingsVtable::get_fields()` and renders controls matching each field's `PicAudioSettingType`.

```c
typedef struct PicAudioSettingField {
  uint32_t struct_size;
  const char *key;
  const char *label;
  const char *description;
  const char *default_value;
  const char *options_csv; /* Comma-separated options for ENUM fields */
  int32_t min_val;         /* Minimum for INT fields */
  int32_t max_val;         /* Maximum for INT fields */
  PicAudioSettingType type;
} PicAudioSettingField;

typedef struct PicAudioSettingsVtable {
  uint32_t struct_size;
  size_t (*get_fields)(PicAudioPluginHandle plugin,
                       PicAudioSettingField *out_fields, size_t max_fields);
  void (*on_setting_changed)(PicAudioPluginHandle plugin, const char *key,
                             const char *value);
} PicAudioSettingsVtable;
```

### Supported Field Types

| Enum | Rendered Control | Storage Format |
|---|---|---|
| `PICAUDIO_SETTING_STRING` | Single-line text input | UTF-8 string |
| `PICAUDIO_SETTING_SECRET` | Masked password input | UTF-8 string |
| `PICAUDIO_SETTING_BOOL` | Toggle switch | `"true"` or `"false"` |
| `PICAUDIO_SETTING_INT` | Numeric input clamped to `[min_val, max_val]` | Base-10 integer string |
| `PICAUDIO_SETTING_ENUM` | Dropdown selector from `options_csv` | Selected option string |
| `PICAUDIO_SETTING_READONLY` | Non-editable status line | Returned dynamically via `get_fields()` / `default_value` |

When a value changes, the host persists it under the plugin's namespace (`host->set_setting`) and immediately invokes `on_setting_changed(plugin, key, value)`. In the **Configure...** dialog, **Settings & Setup** is displayed first (above plugin details and file paths), `PICAUDIO_SETTING_SECRET` fields include a **Show / Hide** toggle, `http://` and `https://` URLs inside descriptions and `READONLY` cards are rendered as clickable links, text edits are saved via **Save Settings** (and flushed automatically before triggering custom actions), and `READONLY` status cards refresh dynamically without disturbing active text inputs.

---

## 6. Dynamic Theming (`PICAUDIO_CAP_THEME`)

Plugins can override UI theme tokens at runtime (for example, syncing with Pywal/Matugen palettes, desktop accents, or album art):

1. Advertise `"theme"` in `plugin.json` and include `PICAUDIO_CAP_THEME` in `descriptor->info.capabilities`.
2. Implement `PicAudioThemeVtable`:
   - `get_theme_overrides(plugin, out_tokens, max_tokens)`: Return initial color overrides.
   - `on_base_theme_changed(plugin, theme_id)`: Optional hook invoked when the user switches the base theme.
3. Push live updates anytime from any thread using `host->set_theme_overrides(host->host_context, tokens, count)`.
4. Clear overrides on request with `host->clear_theme_overrides(host->host_context)`. The host automatically restores base theme tokens when a theme plugin is disabled or unloaded.

### Common Modifiable Color Tokens

| Token Key | Description |
|---|---|
| `background` | Primary application window and panel background. |
| `surface` | Surface background for lists, cards, and views. |
| `surfaceElevated` | Elevated card surfaces, popups, and floating decks. |
| `panelBorder` | Border separators between sidebars, viewport, and decks. |
| `accent` | Main accent color (playback progress, active buttons, focus). |
| `accentHover` | Hover/pressed accent tint. |
| `textPrimary` | High-contrast body and heading text. |
| `textSecondary` | Subdued secondary metadata (artist, album, duration). |
| `textMuted` | Low-contrast tertiary text (track numbers, file formats). |
| `selection` | Item selection highlight background. |
| `error` | Error badges and failure alerts. |
| `warning` | Warning notifications and caution chips. |
| `success` | Success banners and confirmations. |

---

## 7. UI Extensions & Popup Windows (`PICAUDIO_CAP_UI`)

Plugins that provide custom buttons or standalone windows implement `PicAudioUiVtable`:

```c
typedef struct PicAudioUiVtable {
  uint32_t struct_size;
  size_t (*get_custom_actions)(PicAudioPluginHandle plugin,
                               PicAudioCustomAction *out_actions,
                               size_t max_actions);
  int (*trigger_action)(PicAudioPluginHandle plugin, const char *action_id);
  int (*has_window)(PicAudioPluginHandle plugin);
  int (*show_window)(PicAudioPluginHandle plugin);
  int (*hide_window)(PicAudioPluginHandle plugin);
  int (*is_window_visible)(PicAudioPluginHandle plugin);
} PicAudioUiVtable;
```

- When `out_actions == NULL` or `max_actions == 0`, return the total number of custom actions.
- Custom action buttons appear on the plugin card in Preferences and inside its Configure dialog (for example, `"Validate Token"`, `"Flush Queue"`, `"Start Browser Auth"`, or `"Open Web UI"`).
- Headless plugins may implement `get_custom_actions` and `trigger_action` while returning `0` from `has_window` to provide action buttons without owning a popup window.

---

## 8. Minimal Pure-C Worked Example

A complete working starter lives at `sdk/templates/sample_plugin.c` with `sdk/templates/CMakeLists.txt`.

### `sample_plugin.c`

```c
#include <picaudio/plugin/picaudio_plugin.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct SamplePluginState {
  const PicAudioHostApi *host;
  uint64_t plays_count;
} SamplePluginState;

static void on_track_started(PicAudioPluginHandle handle,
                             const PicAudioTrackInfo *track) {
  SamplePluginState *state = (SamplePluginState *)handle;
  if (!state || !state->host || !track) return;

  char msg[512];
  snprintf(msg, sizeof(msg), "Now playing: %s - %s",
           track->artist ? track->artist : "Unknown",
           track->title ? track->title : "Untitled");
  if (state->host->log) {
    state->host->log(state->host->host_context, PICAUDIO_LOG_INFO, msg);
  }
}

static void on_track_scrobbled(PicAudioPluginHandle handle,
                               const PicAudioTrackInfo *track,
                               uint64_t timestamp_unix_sec) {
  SamplePluginState *state = (SamplePluginState *)handle;
  if (!state || !state->host || !track) return;

  state->plays_count++;
  char count_buf[32];
  snprintf(count_buf, sizeof(count_buf), "%llu",
           (unsigned long long)state->plays_count);
  if (state->host->set_setting) {
    state->host->set_setting(state->host->host_context, "plays_count", count_buf);
  }
  (void)timestamp_unix_sec;
}

static const PicAudioPlaybackEventsVtable kPlaybackVtable = {
    sizeof(PicAudioPlaybackEventsVtable), on_track_started, NULL, NULL, NULL};

static const PicAudioScrobblerVtable kScrobblerVtable = {
    sizeof(PicAudioScrobblerVtable), NULL, on_track_scrobbled};

static PicAudioPluginHandle plugin_create(const PicAudioHostApi *host) {
  SamplePluginState *state = (SamplePluginState *)calloc(1, sizeof(SamplePluginState));
  if (!state) return NULL;
  state->host = host;

  if (host && host->get_setting) {
    char buf[32];
    if (host->get_setting(host->host_context, "plays_count", buf, sizeof(buf)) > 0) {
      state->plays_count = strtoull(buf, NULL, 10);
    }
  }
  return state;
}

static void plugin_destroy(PicAudioPluginHandle handle) { free(handle); }

static const void *plugin_get_interface(PicAudioPluginHandle handle,
                                        uint32_t capability) {
  (void)handle;
  if (capability == PICAUDIO_CAP_PLAYBACK_EVENTS) return &kPlaybackVtable;
  if (capability == PICAUDIO_CAP_SCROBBLER) return &kScrobblerVtable;
  return NULL;
}

static const PicAudioPluginDescriptor kDescriptor = {
    sizeof(PicAudioPluginDescriptor),
    PICAUDIO_PLUGIN_API_VERSION,
    {sizeof(PicAudioPluginInfo), "com.example.sample_reporter",
     "Sample Playback Reporter", "1.0.0", "Third-Party Developer",
     "Minimal pure-C headless plugin demonstrating playback events, "
     "scrobbling, and persistent host settings.",
     PICAUDIO_PLUGIN_API_VERSION,
     PICAUDIO_CAP_PLAYBACK_EVENTS | PICAUDIO_CAP_SCROBBLER},
    plugin_create,
    plugin_destroy,
    NULL,
    NULL,
    plugin_get_interface};

PICAUDIO_PLUGIN_EXPORT const PicAudioPluginDescriptor *picaudio_plugin_entry(void) {
  return &kDescriptor;
}
```

### `CMakeLists.txt`

```cmake
cmake_minimum_required(VERSION 3.20)
project(PicAudioSamplePlugin VERSION 1.0.0 LANGUAGES C)

set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)

if(NOT TARGET picaudio_sdk)
    find_package(PicAudioSdk REQUIRED)
endif()

add_library(sample_plugin SHARED sample_plugin.c)
target_compile_definitions(sample_plugin PRIVATE PICAUDIO_PLUGIN_BUILD)
target_link_libraries(sample_plugin PRIVATE picaudio_sdk)

set_target_properties(sample_plugin PROPERTIES
    PREFIX ""
    OUTPUT_NAME "sample_plugin"
)
```

---

## 9. Packaging & Distributing Bundles (`.paplugin`)

PicAudio supports drag-and-drop installation of `.paplugin` (or `.zip`) archives.

### Standard Bundle Layout

```text
myplugin.paplugin (ZIP)
├── plugin.json               (Root manifest, or one directory deep)
├── linux-x64/
│   └── libmyplugin.so
├── linux-arm64/
│   └── libmyplugin.so
├── windows-x64/
│   └── myplugin.dll
├── windows-arm64/
│   └── myplugin.dll
├── macos-arm64/
│   └── libmyplugin.dylib
├── README.md                 (Optional)
├── LICENSE                   (Optional)
└── assets/                   (Optional)
```

Single-platform archives with the shared library adjacent to `plugin.json` are also accepted, though the multi-platform layout is recommended. On installation, PicAudio validates archive paths against traversal attacks, checks API major version compatibility, verifies a matching platform binary exists, and performs an atomic backup/replace install.

### CMake Packaging Helper

```cmake
include(PicAudioPluginPackaging)

picaudio_create_plugin_bundle(myplugin
    NAME "myplugin"
    RESOURCES
        "${CMAKE_CURRENT_SOURCE_DIR}/README.md"
        "${CMAKE_CURRENT_SOURCE_DIR}/LICENSE"
)
```

Build the archive with `cmake --build build --target myplugin_bundle`, producing `<build>/myplugin.paplugin`.

---

## 10. Developing with the Standalone SDK

Third-party developers do not need the full PicAudio source tree:

1. Download `picaudio-sdk-<version>-<platform>.zip` from [PicAudio Releases](https://github.com/ShamalLakshan/PicAudio/releases).
2. Extract it to a directory containing:
   - `include/picaudio/plugin/picaudio_plugin.h`
   - `cmake/PicAudioPluginPackaging.cmake`
   - `templates/` (`sample_plugin.c`, `CMakeLists.txt`, `plugin.json`)
   - `sdk-manifest.json`
3. Build your plugin against the extracted SDK:
   ```bash
   cmake -B build -S . -DCMAKE_PREFIX_PATH=/path/to/extracted/sdk
   cmake --build build --target myplugin_bundle
   ```
4. From the PicAudio repository, `cmake --build build --target package_sdk` generates a fresh SDK archive under `<build>/sdk/`.
