# Organum

Drawbar organ instrument built from bones: cathedral pipes, a tonewheel and a regal in one engine, nine drawbars from 16' to 1', four temperaments, celeste, wind, tremulant, percussion, a 16'/32' pedal bourdon, drive, a Leslie-style rotor and a long nave reverb. The bone pipes glow and blow dust with the partials, the rose window turns with the rotor. 21 factory presets from BONE CHAPEL to LAST RITES.

<img src="docs/screenshot.png" alt="Organum plugin window" width="720">

Free VST3 instrument for Windows by [n-f.pro](https://n-f.pro/tools/organum/). Requirements: Windows 10/11 x64; 64-bit DAW with VST3 instrument support (MIDI input) or the Standalone x64 executable; Built with C++20 & JUCE.

## Download

| Version | Date | Files |
|---|---|---|
| [0.1.0](https://github.com/niobiumface/organum-vst/releases/tag/v0.1.0) (latest) | 2026-11-17 | [Organum-0.1.0-VST3.zip](https://github.com/niobiumface/organum-vst/releases/download/v0.1.0/Organum-0.1.0-VST3.zip) · [Organum-0.1.0-Standalone.exe](https://github.com/niobiumface/organum-vst/releases/download/v0.1.0/Organum-0.1.0-Standalone.exe) |

Every version stays available: older builds are kept as releases here and under **Older versions** on the [n-f.pro page](https://n-f.pro/tools/organum/). All downloads of n-f.pro are also collected in [nf-vst-downloads](https://github.com/niobiumface/nf-vst-downloads). Watch this repository (“Releases only”) to get notified about new versions.

## Install

```powershell
Expand-Archive .\Organum-0.1.0-VST3.zip -DestinationPath .
Copy-Item ".\Organum.vst3" "C:\Program Files\Common Files\VST3\" -Recurse
```

PowerShell as administrator, in the folder with the downloaded ZIP. Then rescan plugins in your DAW and load Organum as an instrument.

Before installing, compare the SHA-256 checksum from the release notes: `Get-FileHash .\<file>` in PowerShell. Guide for all common DAWs: [Installing VST3 plugins on Windows](https://n-f.pro/blog/vst3-plugins-installieren/).

## License

GNU AGPL-3.0 – see [LICENSE](LICENSE).
