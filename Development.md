# Development

## Setup

```bash
git clone git@github.com:MasonRhodesDev/wayland-voice-dictation.git
cd wayland-voice-dictation

make check    # Verify dependencies
make deps     # Download models
make install  # Build and install
```

## Development Workflow

### Quick Iteration

```bash
make dev           # Fast rebuild + install
make test-manual   # Test with real mic
```

### Code Quality

```bash
make fmt           # Format code
make lint          # Run clippy
make fmt && make lint  # Both
```

### Testing

```bash
# Automated test (virtual audio)
make test

# Manual test (real microphone)
make test-manual

# Monitor logs
make logs
```

### Debugging

```bash
# Check system status
make status

# Kill stuck processes
pkill -9 -f dictation

# View logs
tail -f /tmp/dictation-engine.log
tail -f /tmp/dictation-gui.log

# Watch transcription
tail -f /tmp/dictation-gui.log | grep "Transcription:"
```

## Project Structure

```
wayland-voice-dictation/
├── Cargo.toml              # Workspace config
├── Makefile                # Developer commands
├── README.md               # Main documentation
├── dictation-engine/       # Audio → Vosk → Keyboard
│   ├── Cargo.toml
│   └── src/
│       ├── main.rs         # Main loop
│       ├── control_ipc.rs  # Control socket server
│       ├── ipc.rs          # Audio socket server
│       ├── keyboard.rs     # wtype injection
│       └── vad.rs          # Voice activity detection
├── dictation-gui/          # Wayland overlay
│   ├── Cargo.toml
│   └── src/
│       ├── main.rs         # Event loop
│       ├── control_ipc.rs  # Control socket client
│       ├── ipc.rs          # Audio socket client
│       ├── wayland.rs      # Layer-shell setup
│       ├── renderer.rs     # Spectrum + text rendering
│       └── fft.rs          # FFT analysis
├── models/                 # Vosk models (gitignored)
│   └── download-models.sh  # Fetch script
└── scripts/
    ├── dictation-control   # Toggle script
    ├── check-deps.sh       # Dependency check
    └── send_confirm.py     # Confirm helper
```

## Code Style

- **Format:** `cargo fmt` (max 100 chars)
- **Linting:** `cargo clippy` (no warnings)
- **Logging:** Use `tracing::info!`, not `println!`
- **Errors:** Use `anyhow::Result` for error handling

## Adding Features

1. Create feature branch
2. Implement changes
3. Run `make fmt && make lint`
4. Test with `make test` and `make test-manual`
5. Update README if needed
6. Commit with clear message
7. Open pull request

## Common Tasks

### Add New Vosk Model

1. Download model to `models/`
2. Update path in `dictation-engine/src/main.rs`
3. Test accuracy

### Change Keyboard Shortcut

Update `~/.config/hypr/hyprland.conf`:
```
bind=$Meh, V, exec, ~/scripts/dictation-control toggle
```

### Adjust Audio Buffer Size

Edit `dictation-engine/src/main.rs`:
```rust
const BUFFER_SIZE: usize = 512;  // Change this
```

### Modify VAD Threshold

Edit `dictation-engine/src/vad.rs`:
```rust
const ENERGY_THRESHOLD: f32 = 0.01;  // Adjust sensitivity
```

## Troubleshooting Dev Issues

**Build fails with linker errors:**
```bash
make check  # Verify all dev libs installed
```

**Models not loading:**
```bash
make deps   # Re-download models
ls -lh models/  # Verify extraction
```

**IPC socket errors:**
```bash
rm -f /tmp/voice-dictation*.sock
pkill -9 -f dictation
```

**Wayland overlay not showing:**
```bash
echo $WAYLAND_DISPLAY  # Should be set
pgrep -a dictation-gui  # Check if running
```
