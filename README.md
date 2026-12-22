# openDucker

Volume ducking and sidechain effects plugin for making rhythmic space around kicks and percussion. Supports host-synced, MIDI, and filtered audio sidechain triggering with 16 editable curves, optional low-band ducking, lookahead, and a built-in duckable effects rack.

[Download latest release](https://github.com/alanmarcero/openDucker-releases/releases/latest) | [Install with OpenVST Manager](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest) | [All plugins](https://alanmarcero.com/plugins)

![openDucker](docs/screenshots/preview.png)

## Features

openDucker runs at zero latency when Lookahead is off (or up to 5.0 ms latency-compensated lookahead), supports mono and stereo main audio with an optional mono or stereo sidechain input, and processes in 32-bit or 64-bit precision.

| Feature | Details |
| --- | --- |
| Three trigger modes | Host-synced (Sync), MIDI note-on (MIDI), and sidechain or main input transient detection (Audio) with Retrigger toggle and Test Impact audition |
| Editable ducking curves | 16 shapes across 1/8, 1/4, 1/2, and 1/1 cycles with Mix, Slope, Shift, Tension, Floor, 4-stage Smoothing (Off, Low, Medium, High), and up to 5.0 ms Lookahead |
| Filtered audio detector | -60.0 to 0.0 dB Threshold, 24 dB/oct Detector HPF and LPF, Listen Detector monitor, and a live threshold meter in Audio mode |
| Low-band ducking | Linkwitz-Riley crossover from 30 Hz to 1 kHz with 12, 24, or 48 dB/oct slope and band solo monitoring |
| Built-in effects rack | Tempo-synced Mono/Ping-pong Delay (1/32 to 1 bar), modulated Room/Hall/Plate Reverb (0.2 to 25 s), Sustain, and Tail/Always Destroy (bitcrush, stutter, drive) |
| Flexible FX routing | Duck Dry, Wet, or Both; place ducking Before FX or After FX; run Delay and Reverb in Serial or Parallel; adjust FX Mix and Output trim |
| Presets and workflow | 16 factory presets, searchable user presets with favorites, Undo/Redo, A/B compare, right-click MIDI CC (0-127), Value menu, and Lock Param |

## Screenshots

Sync mode with effects rack active:

![openDucker Sync mode with effects active](docs/screenshots/openDucker-sync.png)

Audio trigger mode:

![openDucker Audio trigger mode](docs/screenshots/openDucker-audio.png)

MIDI trigger mode with low-band ducking:

![openDucker MIDI trigger with low-band ducking](docs/screenshots/openDucker-band-midi.png)

## Installation

Recommended: install and keep the plugin updated with [OpenVST Manager](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest).

Manual install (Windows x64):

1. Download `openDucker-Windows-x64.zip` (and optionally `SHA256SUMS.txt`) from the [latest release](https://github.com/alanmarcero/openDucker-releases/releases/latest).
2. Extract `openDucker.vst3` from the archive (`package/VST3/openDucker.vst3`) into `C:\Program Files\Common Files\VST3`.
3. Rescan plugins in your DAW.

Standard plugin folders on other platforms (when using custom builds):

- macOS VST3: `~/Library/Audio/Plug-Ins/VST3` or `/Library/Audio/Plug-Ins/VST3`
- macOS AU: `~/Library/Audio/Plug-Ins/Components` or `/Library/Audio/Plug-Ins/Components`
- Linux VST3: `~/.vst3`

## Platform status

All plugins in this collection are in beta and can change significantly between releases. Windows x64 is the current prebuilt release target. Prebuilt macOS and Linux binaries are not kept up to date in GitHub releases yet. Source code is available at [alanmarcero/openDucker](https://github.com/alanmarcero/openDucker).

## License

GNU Affero General Public License v3.0 (AGPL-3.0). JUCE remains under its own license.
