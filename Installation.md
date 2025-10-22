# Installation

## System Requirements

- **Linux** (Fedora 40+, Arch tested)
- **Wayland compositor** (Hyprland, Sway, etc.)
- X11 is **not supported** (uses Wayland layer-shell protocol)
- **2GB disk space** for Vosk models

## Dependencies

### Fedora

```bash
sudo dnf install rust cargo wtype pipewire alsa-lib-devel fontconfig-devel freetype-devel python3
```

### Arch Linux

```bash
sudo pacman -S rust cargo wtype pipewire alsa-lib fontconfig freetype2 python
```

### Ubuntu/Debian (untested)

```bash
sudo apt install cargo rustc wtype pipewire libasound2-dev libfontconfig1-dev libfreetype6-dev python3
```

## Install from Source

```bash
# Clone repository
git clone git@github.com:MasonRhodesDev/wayland-voice-dictation.git
cd wayland-voice-dictation

# Check dependencies
make check

# Download Vosk models (2GB)
make deps

# Build and install
make install
```

This installs:
- Binaries to `~/.local/bin/`
- Scripts to `~/scripts/`
- Models to `./models/`

## Install from RPM (Fedora)

```bash
make rpm
sudo dnf install ~/rpmbuild/RPMS/x86_64/voice-dictation-*.rpm

# Copy scripts to home
mkdir -p ~/scripts
cp /usr/share/voice-dictation/scripts/* ~/scripts/
```

## Hyprland Configuration

Add to `~/.config/hypr/hyprland.conf`:

```
bind=$Meh, V, exec, ~/scripts/dictation-control toggle
```

Reload Hyprland:
```bash
hyprctl reload
```

## Verify Installation

```bash
make test
```

## Uninstall

```bash
make uninstall
```
