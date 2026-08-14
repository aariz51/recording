<div align="center">

<img src="public/app-icons/recordly-256.png" width="120" alt="Recordia" />

# Recordia

**Create polished demo videos in minutes.**

Recordia is a free, open-source screen recorder and editor for walkthroughs, demos, and product videos — with auto-zoom, cursor polish, webcam overlays, styled backgrounds, annotations, and MP4/GIF export built in.

macOS · Windows · Linux · AGPL-3.0

</div>

---

## Attribution

Recordia is a rebranded distribution of **[Recordly](https://github.com/webadderallorg/Recordly)** (© webadderall), which itself started as a fork of **[OpenScreen](https://github.com/siddharthvaddem/openscreen)** by Siddharth Vaddem. Recordia is **not** affiliated with or endorsed by the Recordly or OpenScreen projects.

In keeping with the AGPL-3.0 license, the complete corresponding source — including all modifications — is published in this repository, and credit to the upstream projects is retained here and in the app.

## License

Recordia is licensed under the **GNU Affero General Public License v3.0 (AGPL-3.0)**. See [LICENSE.md](LICENSE.md).

- You may use, distribute, and modify this code.
- If you modify it or use it to power a network service, you must publish your complete source under AGPL-3.0.
- You must retain attribution to the upstream project(s).

## Features

- Record a full display or a single window, with microphone and system audio
- Automatic zoom suggestions, cursor smoothing, click bounce, and a rendered cursor overlay
- Webcam bubble overlay with presets, mirroring, roundness, shadow, and zoom-reactive scaling
- Drag-and-drop timeline: trims, manual/auto zooms, speed regions, annotations, extra audio, cropping
- Styled frames: wallpapers, solid/gradient backgrounds, padding, rounded corners, blur, drop shadows
- Export to MP4 or GIF with quality, frame-rate, loop, and dimension controls
- Save and reopen work as project files

## Platforms

- macOS 14.0+ (native ScreenCaptureKit capture)
- Windows 10 Build 19041+ (native Windows Graphics Capture)
- Linux on modern distros (Electron capture)

## Build from source

Prerequisites:
- **macOS:** Xcode Command Line Tools (`xcode-select --install`); CMake (for auto-caption whisper runtime)
- **Linux (Ubuntu/Debian):** `sudo apt install build-essential cmake libx11-dev libxtst-dev libxrandr-dev libxt-dev`
- **Windows:** Visual Studio 2022 (C++ workload) with CMake

```bash
git clone https://github.com/aariz51/recording.git recordia
cd recordia
npm install
npm run dev
```

Packaged builds:

```bash
npm run build:mac     # or build:win / build:linux
```

## Contributing

Contributions are welcome — keep pull requests focused and test the record / edit / export flows. Bug reports and feature requests: https://github.com/aariz51/recording/issues
