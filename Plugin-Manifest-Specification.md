# Plugin Manifest Specification

Every PicAudio dynamic plugin must include a `plugin.json` file in its root directory. This manifest provides the runtime loader with metadata, author identity, targeted API version, and declared capabilities.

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
    "id": { "type": "string" },
    "name": { "type": "string" },
    "version": { "type": "string" },
    "author": { "type": "string" },
    "description": { "type": "string" },
    "homepage": { "type": "string" },
    "targetApiVersion": { "type": "string" },
    "capabilities": {
      "type": "array",
      "items": {
        "type": "string",
        "enum": ["visualizer", "lyrics", "scrobbler", "dsp", "library", "theme", "ui"]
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
  }
}
```

---

## Manifest Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `id` | `string` | **Yes** | Unique reverse-DNS identifier (e.g. `com.picaudio.spectrum`). Must contain alphanumeric characters, dots, or underscores. |
| `name` | `string` | **Yes** | Display name presented in UI views and preferences. |
| `version` | `string` | **Yes** | Semantic version string of the plugin (e.g. `1.0.0`). |
| `author` | `string` | **Yes** | Author name or organization. |
| `description` | `string` | **Yes** | Human-readable explanation of features. |
| `homepage` | `string` | No | Project URL or repository. |
| `targetApiVersion` | `string` | **Yes** | Target PicAudio SDK API version (e.g. `1.0.0`). |
| `capabilities` | `array` | **Yes** | List of capability flags implemented by the plugin. |
| `actions` | `array` | No | Custom action buttons rendered on the plugin's card in Preferences (`id`, `label`, `tooltip`, `iconName`, `isPrimary`). |
| `entryPoint` | `string` | No | Custom dynamic library filename. If omitted, PicAudio searches standard platform library names (`*.so`, `*.dll`, `*.dylib`). |
| `minHostVersion` | `string` | No | Minimum supported PicAudio player version. |

---

## Capabilities

Plugins declare supported capability ports via the `capabilities` array:

- `"visualizer"`: Consumes real-time PCM audio buffer streams via `IVisualizerPlugin` to calculate spectrum bands and meters.
- `"lyrics"`: Retrieves synchronized `.lrc` or plain text lyrics via `ILibraryPlugin`.
- `"scrobbler"`: Listens to track play completion events via `ILibraryPlugin` to log or submit plays.
- `"dsp"`: Provides pre- and post-processing audio hooks via `IPlayerPlugin`.
- `"library"`: Enriches metadata tags, indexes tracks, and monitors audio files.
- `"theme"`: Overrides runtime UI theme color tokens and provides dynamic external palette synchronization (e.g. Pywal, wallpaper-derived accents) via `IThemePlugin`.
- `"ui"`: Provides custom popup dialogs/windows (`IUiPlugin::showWindow`), registers dynamic action buttons (`PicAudioCustomAction`), and triggers host UI navigation and toast banners.

---

## Versioning Rules

PicAudio uses independent API versioning:
- **`targetApiVersion` Major Version**: Must match the host's `PICAUDIO_PLUGIN_API_VERSION_MAJOR` (currently `1`).
- If an incompatible major version is detected on startup, PicAudio refuses to load the plugin and logs a clear error in the **Plugins & Extensions** preferences tab.
