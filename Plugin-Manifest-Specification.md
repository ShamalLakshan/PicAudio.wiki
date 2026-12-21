# Plugin Manifest Specification

Every PicAudio dynamic plugin must include a `plugin.json` file in its root directory (or one directory level deep inside a `.paplugin` archive). The manifest describes identity, targeted C ABI version, entry library, and declared capabilities.

The formal JSON Schema is maintained in the repository at `docs/plugin-schema.json`.

---

## Schema Overview

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "PicAudioPluginManifest",
  "type": "object",
  "required": [
    "id",
    "name",
    "version",
    "author",
    "description",
    "targetApiVersion",
    "capabilities"
  ],
  "properties": {
    "id": { "type": "string", "pattern": "^[a-zA-Z0-9_.-]+$" },
    "name": { "type": "string" },
    "version": { "type": "string", "pattern": "^[0-9]+\\.[0-9]+\\.[0-9]+(-[a-zA-Z0-9.]+)?$" },
    "author": { "type": "string" },
    "description": { "type": "string" },
    "homepage": { "type": "string", "format": "uri" },
    "targetApiVersion": { "type": "string", "pattern": "^[0-9]+\\.[0-9]+\\.[0-9]+$" },
    "capabilities": {
      "type": "array",
      "uniqueItems": true,
      "items": {
        "type": "string",
        "enum": [
          "playback_events",
          "lyrics",
          "scrobbler",
          "metadata_enricher",
          "library_events",
          "dsp",
          "visualizer",
          "theme",
          "ui",
          "codec",
          "settings"
        ]
      }
    },
    "actions": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["id", "label"],
        "properties": {
          "id": { "type": "string" },
          "label": { "type": "string" },
          "tooltip": { "type": "string" },
          "iconName": { "type": "string" },
          "isPrimary": { "type": "boolean" }
        }
      }
    },
    "entryPoint": { "type": "string" },
    "minHostVersion": { "type": "string" }
  },
  "additionalProperties": true
}
```

---

## Manifest Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `id` | `string` | **Yes** | Unique reverse-DNS identifier (e.g. `com.example.listenbrainz`). Allowed characters: alphanumeric, `.`, `_`, `-`. |
| `name` | `string` | **Yes** | Human-readable display name shown in Preferences. |
| `version` | `string` | **Yes** | Semantic version string of the plugin (e.g. `1.0.0`). |
| `author` | `string` | **Yes** | Author or team name. |
| `description` | `string` | **Yes** | Short summary of what the plugin does. |
| `homepage` | `string` | No | Project URL or repository. |
| `targetApiVersion` | `string` | **Yes** | Target PicAudio C ABI version (e.g. `"2.1.0"` or `"2.0.0"`). |
| `capabilities` | `array` | **Yes** | Unique list of capability names implemented by the plugin. |
| `actions` | `array` | No | Optional static descriptors for custom action buttons (`id`, `label`, `tooltip`, `iconName`, `isPrimary`). |
| `entryPoint` | `string` | No | Optional safe relative path to the shared library inside the plugin directory. Path traversal sequences are rejected. |
| `minHostVersion` | `string` | No | Optional minimum PicAudio host version requirement. |

---

## Capabilities

Plugins declare implemented C ABI vtables via `capabilities`:

- `"playback_events"`: Receives track start, state change, position, and seek events (`PicAudioPlaybackEventsVtable`).
- `"lyrics"`: Provides plain or synchronized `.lrc` lyrics off the UI thread (`PicAudioLyricsVtable`).
- `"scrobbler"`: Receives now-playing and scrobble threshold notifications (`PicAudioScrobblerVtable`).
- `"metadata_enricher"`: Enriches track metadata tags (`PicAudioMetadataVtable`).
- `"library_events"`: Receives track-indexed and library scan completion events (`PicAudioLibraryEventsVtable`).
- `"dsp"`: Registers an audio DSP processing node into `DspRegistry` (`PicAudioDspVtable`).
- `"visualizer"`: Supplies a custom spectrum visualizer alongside built-in modes (`PicAudioVisualizerVtable`).
- `"theme"`: Supplies dynamic color token overrides via `PicAudioThemeVtable` and `host->set_theme_overrides`.
- `"ui"`: Exposes custom card actions and/or a standalone popup window (`PicAudioUiVtable`).
- `"codec"`: Registers an audio decoder and metadata probe into `AudioLoader` (`PicAudioCodecVtable`).
- `"settings"`: Exposes a declarative configuration schema rendered natively in the host's Configure dialog (`PicAudioSettingsVtable`).

---

## API Versioning Rules

- `targetApiVersion` major version must match `PICAUDIO_PLUGIN_API_VERSION_MAJOR` (currently `2`).
- Minor version additions (such as `2.0.0` → `2.1.0`) preserve compatibility by appending new fields to `PicAudioHostApi`. Plugins targeting `2.0.0` continue to load on a `2.1.0` host; plugins calling v2.1 host functions must check `host->struct_size` first.
- If a plugin targets an incompatible major version, PicAudio skips loading it and shows an **Incompatible API** badge with diagnostics in **Preferences → Plugins & Extensions**.
