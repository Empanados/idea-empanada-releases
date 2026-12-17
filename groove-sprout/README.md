[← All Idea Empanada Plugins](../README.md)

# Groove Sprout

**Groove Sprout** is a 4-lane rhythmic sample slicer, groove generator, and drum sequencer plugin for macOS and Windows.

Drop any audio sample (or record directly from your mic/sidechain), auto-slice it into playable hits, sculpt patterns with musical macros, and drag the resulting groove straight into your DAW as MIDI.

## Features

- **Audio Source & Slicing:** Drag-and-drop WAV / AIFF / MP3 / FLAC / OGG / M4A / CAF *(note: encrypted Ableton Factory Pack `.aif` files must be consolidated in Live with `Cmd+J` first or recorded via `REC`)*, built-in demo kit, live mic/sidechain recording (up to 10s), transient auto-slicer, and expandable manual slice editor (up to 32 slices).
- **4-Lane Step Sequencer & Macros:** Interactive 4×16 grid with DAW transport sync (`1/2x`, `1x`, `2x`), genre presets, one-click randomization, and real-time macros (*Density*, *Syncopation*, *Symmetry*, *Swing*, *SoundVar*).
- **Per-Lane Mixer & Groove Tools:** Slice selection, Pitch, Decay, Filter, Pan, Level, Reverse, Mute/Solo per lane, plus a built-in Kick synth, sidechain Ducker, and drag-and-drop MIDI export.
- **Built-in 1-Click Updates:** Checks for new releases automatically (at most once every 24 hours), verifies installer SHA-256 checksums, and launches the installer directly from the plugin header.

## Supported Formats

| Platform | Requirements | Formats |
|---|---|---|
| **macOS** | macOS 12.0+ (Universal: Apple Silicon & Intel) | VST3, Audio Unit (AU), CLAP, Standalone |
| **Windows** | Windows 10/11 (64-bit) | VST3, CLAP, Standalone |
| **Max for Live** | Ableton Live + Max for Live | `.amxd` |

---

## Installation

Download the latest installer from the **[Releases](https://github.com/Empanados/idea-empanada-releases/releases)** page.

### macOS (`GrooveSprout-<version>-macOS.pkg`)

1. Download `GrooveSprout-<version>-macOS.pkg`.
2. Double-click the `.pkg` file and follow the installer steps (you can choose which formats to install).
   - **Pre-release Gatekeeper note:** While builds are in pre-release (`0.x.y`, not yet notarized with an Apple Developer ID), macOS may show *"Apple could not verify…"* on the first click. Click **Done**, open **System Settings → Privacy & Security**, scroll down, and click **Open Anyway** next to `GrooveSprout-...pkg`.
3. Restart your DAW.

Installed locations:
- **VST3:** `/Library/Audio/Plug-Ins/VST3/Groove Sprout.vst3`
- **AU:** `/Library/Audio/Plug-Ins/Components/Groove Sprout.component`
- **CLAP:** `/Library/Audio/Plug-Ins/CLAP/Groove Sprout.clap`
- **Standalone:** `/Applications/Groove Sprout.app`

### Windows (`GrooveSprout-<version>-Windows-Setup.exe`)

1. Download `GrooveSprout-<version>-Windows-Setup.exe`.
2. Run the installer and choose the components you want.
   - **Pre-release SmartScreen note:** If Windows SmartScreen appears, click **More info → Run anyway**.
3. Restart your DAW.

Installed locations:
- **VST3:** `C:\Program Files\Common Files\VST3\Groove Sprout.vst3`
- **CLAP:** `C:\Program Files\Common Files\CLAP\Groove Sprout.clap`
- **Standalone:** `C:\Program Files\Groove Sprout\Groove Sprout.exe`

### Max for Live (`Groove Sprout.amxd`)

*(Requires Ableton Live Suite or Ableton Live Standard with the Max for Live add-on.)*

1. Download the Max for Live device from **[Gumroad](https://ideaempanada.gumroad.com/l/groove_sprout)** (unpack the archive if zipped).
2. Drag and drop `Groove Sprout.amxd` directly onto any **MIDI track** in Ableton Live.
3. *(Recommended)* To access it from Ableton's Browser, copy `Groove Sprout.amxd` into your **User Library**:
   - **macOS:** `~/Music/Ableton/User Library/Presets/Instruments/Max Instrument/`
   - **Windows:** `%USERPROFILE%\Documents\Ableton\User Library\Presets\Instruments\Max Instrument\`

---

## Uninstalling

### macOS
Delete the installed plugin bundles and app (or run the Terminal command below):
- `/Library/Audio/Plug-Ins/VST3/Groove Sprout.vst3`
- `/Library/Audio/Plug-Ins/Components/Groove Sprout.component`
- `/Library/Audio/Plug-Ins/CLAP/Groove Sprout.clap`
- `/Applications/Groove Sprout.app`

```bash
sudo rm -rf "/Library/Audio/Plug-Ins/VST3/Groove Sprout.vst3" \
  "/Library/Audio/Plug-Ins/Components/Groove Sprout.component" \
  "/Library/Audio/Plug-Ins/CLAP/Groove Sprout.clap" \
  "/Applications/Groove Sprout.app"
```

*(Optional: to also remove cached license and update state, delete `~/Library/Application Support/Groove Sprout/`.)*

### Windows
Open **Settings → Apps → Installed apps**, find **Groove Sprout**, and click **Uninstall**.

*(Optional: to also remove cached license and update state, delete `%APPDATA%\Groove Sprout\`.)*

### Max for Live
Delete `Groove Sprout.amxd` from your Ableton **User Library** (`Presets/Instruments/Max Instrument/`) or wherever you saved the device file.
