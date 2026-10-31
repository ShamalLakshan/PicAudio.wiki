# Plugin Developer Guide & SDK API Reference

This guide covers building, debugging, and packaging dynamic C-ABI extensions for PicAudio using the public SDK.

---

## 1. Overview & Architecture

PicAudio uses a compiler-agnostic C ABI boundary for runtime dynamic plugin loading. This ensures binary compatibility even if third-party plugins are compiled with different toolchains or standard library versions than the host application.

All dynamic plugins are packaged as self-contained directories containing:
1. `plugin.json`: Metadata manifest defining capabilities, identity, and version.
2. Shared dynamic library: `.so` (Linux), `.dll` (Windows), or `.dylib` (macOS).

### SDK Include Headers

Public SDK headers are located in `sdk/include/picaudio/plugin/`:
- `Defines.hpp`: Export macros, API version definitions, and POD structures.
- `IPlugin.hpp`: Base plugin lifecycle interface and factory function types.
- `IVisualizerPlugin.hpp`: Real-time audio PCM buffer and frequency spectrum interface.
- `ILibraryPlugin.hpp`: Lyrics fetching, metadata enrichment, and scrobbling interface.
- `IPlayerPlugin.hpp`: Pre/post DSP audio processing hooks and playback event callbacks.

Compatibility headers are also provided under `sdk/include/parakeet/plugin/` for backwards compatibility.

---

## 2. Plugin Manifest (`plugin.json`)

Every plugin directory must contain a valid `plugin.json` adhering to the manifest specification.

```json
{
  "id": "com.example.myplugin",
  "name": "My Custom Plugin",
  "version": "1.0.0",
  "author": "Jane Developer",
  "description": "Custom visualizer and scrobbler for PicAudio.",
  "homepage": "https://example.com/myplugin",
  "targetApiVersion": "1.0.0",
  "capabilities": [
    "visualizer",
    "scrobbler"
  ]
}
```

### Manifest Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `id` | string | Yes | Unique reverse-DNS identifier (e.g. `com.example.myplugin`). |
| `name` | string | Yes | Display name shown in preferences. |
| `version` | string | Yes | Plugin semantic version string (e.g. `1.0.0`). |
| `author` | string | Yes | Author or organization name. |
| `description` | string | Yes | Brief description of functionality. |
| `homepage` | string | No | Website or repository URL. |
| `targetApiVersion` | string | Yes | Targeted PicAudio SDK version (`1.0.0`). |
| `capabilities` | array | Yes | List of implemented capabilities: `"visualizer"`, `"lyrics"`, `"scrobbler"`, `"dsp"`, `"library"`. |
| `entryPoint` | string | No | Custom shared library file name. If omitted, PicAudio auto-detects libraries in the directory. |
| `minHostVersion` | string | No | Minimum supported PicAudio player version. |

---

## 3. Plugin Lifecycle & Entry Points

Each shared library must export two `extern "C"` functions:

```cpp
extern "C" {
    PICAUDIO_PLUGIN_EXPORT picaudio::plugin::IPicAudioPlugin* create_plugin();
    PICAUDIO_PLUGIN_EXPORT void destroy_plugin(picaudio::plugin::IPicAudioPlugin* plugin);
}
```

### Lifecycle Sequence

1. **Load**: Host loads dynamic library and resolves `create_plugin()`.
2. **`initialize()`**: Invoked once to allocate internal buffers and state. Return `true` on success.
3. **`start()`**: Invoked when the plugin is activated/enabled.
4. **Capability Calls**: Host calls interface methods (`processAudioBuffer`, `fetchLyrics`, etc.).
5. **`stop()`**: Invoked when the plugin is disabled or prior to shutdown.
6. **`shutdown()`**: Releases all resources and thread pools.
7. **`destroy_plugin()`**: Destroys the plugin instance via `delete`.

---

## 4. Capability Interfaces

### IVisualizerPlugin

Implemented for spectrum analyzers, VU meters, and waveforms.

```cpp
class IVisualizerPlugin {
public:
    virtual ~IVisualizerPlugin() = default;

    virtual void processAudioBuffer(const float* buffer, size_t frames,
                                   uint32_t sampleRate, uint8_t channels) = 0;

    virtual size_t getFrequencyBands(float* outBands, size_t maxBands) const = 0;

    virtual bool isEnabled() const noexcept = 0;
    virtual void setEnabled(bool enabled) = 0;
};
```

### ILibraryPlugin

Implemented for metadata providers, synchronized lyrics, and scrobblers.

```cpp
class ILibraryPlugin {
public:
    virtual ~ILibraryPlugin() = default;

    virtual bool enrichMetadata(const PicAudioTrackInfo* inTrack,
                                PicAudioTrackInfo* outEnriched);

    virtual size_t fetchLyrics(const char* artist, const char* title,
                               char* outBuffer, size_t maxLen);

    virtual void onTrackScrobbled(const PicAudioTrackInfo* track, uint64_t timestamp);

    virtual void onTrackIndexed(const PicAudioTrackInfo* track);
};
```

### IPlayerPlugin

Implemented for real-time DSP effects (equalizers, compressors) and transport listeners.

```cpp
class IPlayerPlugin {
public:
    virtual ~IPlayerPlugin() = default;

    virtual void onPreDsp(float* buffer, size_t frames, uint32_t sampleRate, uint8_t channels);
    virtual void onPostDsp(float* buffer, size_t frames, uint32_t sampleRate, uint8_t channels);
    virtual void onTrackStarted(const PicAudioTrackInfo* track);
    virtual void onPlaybackStateChanged(PicAudioPlaybackState state);
};
```

---

## 5. Minimal Worked Example

### `MyVisualizerPlugin.cpp`

```cpp
#include <picaudio/plugin/Defines.hpp>
#include <picaudio/plugin/IPlugin.hpp>
#include <picaudio/plugin/IVisualizerPlugin.hpp>
#include <algorithm>
#include <vector>

namespace {

class MyVisualizerPlugin final : public picaudio::plugin::IPicAudioPlugin,
                                 public picaudio::plugin::IVisualizerPlugin {
public:
    [[nodiscard]] const char* getId() const noexcept override { return "com.example.visualizer"; }
    [[nodiscard]] const char* getName() const noexcept override { return "Simple Visualizer"; }
    [[nodiscard]] const char* getVersion() const noexcept override { return "1.0.0"; }
    [[nodiscard]] const char* getAuthor() const noexcept override { return "Community"; }
    [[nodiscard]] const char* getDescription() const noexcept override {
        return "Example audio visualizer plugin.";
    }

    [[nodiscard]] uint32_t getCapabilities() const noexcept override {
        return picaudio::plugin::PICAUDIO_CAP_VISUALIZER;
    }

    bool initialize() override {
        m_bands.assign(32, 0.0f);
        m_enabled = true;
        return true;
    }

    void shutdown() override {}

    void* getCapabilityInterface(uint32_t capability) override {
        if (capability == picaudio::plugin::PICAUDIO_CAP_VISUALIZER) {
            return static_cast<picaudio::plugin::IVisualizerPlugin*>(this);
        }
        return nullptr;
    }

    void processAudioBuffer(const float* buffer, size_t frames,
                            uint32_t sampleRate, uint8_t channels) override {
        (void)sampleRate;
        if (!buffer || frames == 0 || channels == 0) return;

        // Simple RMS energy calculation
        float energy = 0.0f;
        for (size_t i = 0; i < frames * channels; ++i) {
            energy += std::abs(buffer[i]);
        }
        energy /= static_cast<float>(frames * channels);

        for (size_t b = 0; b < m_bands.size(); ++b) {
            m_bands[b] = std::clamp(energy * (1.0f + static_cast<float>(b) * 0.1f), 0.0f, 1.0f);
        }
    }

    size_t getFrequencyBands(float* outBands, size_t maxBands) const override {
        const size_t count = std::min(maxBands, m_bands.size());
        for (size_t i = 0; i < count; ++i) {
            outBands[i] = m_bands[i];
        }
        return count;
    }

    [[nodiscard]] bool isEnabled() const noexcept override { return m_enabled; }
    void setEnabled(bool enabled) override { m_enabled = enabled; }

private:
    bool m_enabled{true};
    std::vector<float> m_bands;
};

} // namespace

extern "C" {

PICAUDIO_PLUGIN_EXPORT picaudio::plugin::IPicAudioPlugin* create_plugin() {
    return new (std::nothrow) MyVisualizerPlugin();
}

PICAUDIO_PLUGIN_EXPORT void destroy_plugin(picaudio::plugin::IPicAudioPlugin* plugin) {
    delete plugin;
}

}
```

### `CMakeLists.txt`

```cmake
cmake_minimum_required(VERSION 3.20)
project(MyVisualizerPlugin VERSION 1.0.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

if(NOT TARGET picaudio_sdk)
    find_package(PicAudioSdk REQUIRED)
endif()

add_library(my_visualizer SHARED
    MyVisualizerPlugin.cpp
)

target_compile_definitions(my_visualizer PRIVATE PICAUDIO_PLUGIN_BUILD)
target_link_libraries(my_visualizer PRIVATE picaudio_sdk)

set_target_properties(my_visualizer PROPERTIES
    PREFIX ""
    OUTPUT_NAME "my_visualizer"
)
```

---

## 6. Beginner Plugin Projects & Ideas

Here are five beginner-friendly projects that demonstrate key SDK features:

### 1. Discord Rich Presence (RPC)
- **Interface**: `IPlayerPlugin` (`capabilities: ["dsp"]`)
- **What it does**: Displays what you are listening to in Discord ("Listening to *Artist - Track*").
- **Key Methods**:
  ```cpp
  void onTrackStarted(const PicAudioTrackInfo* track) override {
      // Send track->title and track->artist to discord-rpc library
  }
  void onPlaybackStateChanged(PicAudioPlaybackState state) override {
      // Update Discord presence to playing / paused / stopped
  }
  ```

### 2. Stereo Channel Panner / Balance Controller
- **Interface**: `IPlayerPlugin` (`capabilities: ["dsp"]`)
- **What it does**: Adds a stereo balance knob (panning left/right).
- **Key Methods**:
  ```cpp
  void onPreDsp(float* buffer, size_t frames, uint32_t sampleRate, uint8_t channels) override {
      if (channels != 2) return;
      for (size_t i = 0; i < frames; ++i) {
          buffer[i * 2 + 0] *= leftGain;   // Left channel
          buffer[i * 2 + 1] *= rightGain;  // Right channel
      }
  }
  ```

### 3. Listening History / CSV Diary Exporter
- **Interface**: `ILibraryPlugin` (`capabilities: ["scrobbler", "library"]`)
- **What it does**: Logs every track that plays past the scrobble threshold into a local CSV file on disk.
- **Key Methods**:
  ```cpp
  void onTrackScrobbled(const PicAudioTrackInfo* track, uint64_t timestamp) override {
      std::ofstream logFile(m_logPath, std::ios::app);
      logFile << timestamp << ",\"" << track->artist << "\",\""
              << track->title << "\",\"" << track->album << "\"\n";
  }
  ```

### 4. Simple Stereo Peak / VU Meter
- **Interface**: `IVisualizerPlugin` (`capabilities: ["visualizer"]`)
- **What it does**: Computes peak volume levels for Left and Right channels for rendering in VU meter UI components.
- **Key Methods**:
  ```cpp
  void processAudioBuffer(const float* buffer, size_t frames,
                          uint32_t sampleRate, uint8_t channels) override {
      float peakL = 0.0f, peakR = 0.0f;
      for (size_t i = 0; i < frames; ++i) {
          peakL = std::max(peakL, std::abs(buffer[i * channels + 0]));
          if (channels > 1) {
              peakR = std::max(peakR, std::abs(buffer[i * channels + 1]));
          }
      }
      m_peakLeft = peakL;
      m_peakRight = peakR;
  }
  ```

### 5. Custom Lyrics Directory Loader
- **Interface**: `ILibraryPlugin` (`capabilities: ["lyrics"]`)
- **What it does**: Automatically looks for synchronized `.lrc` files in a dedicated central directory (e.g. `~/Music/Lyrics/`).
- **Key Methods**:
  ```cpp
  size_t fetchLyrics(const char* artist, const char* title,
                     char* outBuffer, size_t maxLen) override {
      std::string fileName = std::string(artist) + " - " + title + ".lrc";
      std::filesystem::path lrcPath = m_lyricsDir / fileName;
      if (std::filesystem::exists(lrcPath)) {
          // Read into outBuffer up to maxLen bytes
      }
      return bytesRead;
  }
  ```
