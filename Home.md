# Wayland Voice Dictation

Offline voice dictation for Linux (Hyprland/Wayland) using Vosk speech recognition.

## Features

- **Two-model approach**: Fast model for live preview, accurate model for final text
- **Preview-then-type**: See transcription in overlay before it's typed
- **Wayland overlay**: Shows audio spectrum and live transcription text
- **Toggle interface**: MEH+v to start, MEH+v again to confirm and type

## Quick Links

- [Installation](Installation)
- [Usage](Usage)
- [Architecture](Architecture)
- [Development](Development)
- [Troubleshooting](Troubleshooting)

## Prerequisites

- **Linux** (Fedora/Arch tested)
- **Wayland compositor** (Hyprland, Sway, etc.) - X11 not supported
- **Rust 1.70+**
- **2GB disk space** for Vosk models

## Quick Start

```bash
git clone git@github.com:MasonRhodesDev/wayland-voice-dictation.git
cd wayland-voice-dictation

make check    # Verify dependencies
make deps     # Download models (2GB)
make install  # Build and install
make test     # Verify it works
```

## Support

- Issues: [GitHub Issues](https://github.com/MasonRhodesDev/wayland-voice-dictation/issues)
- Discussions: [GitHub Discussions](https://github.com/MasonRhodesDev/wayland-voice-dictation/discussions)
