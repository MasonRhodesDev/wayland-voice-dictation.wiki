# Architecture

## System Overview

```
┌─────────────────┐         ┌──────────────────┐
│ dictation-gui   │◄────────┤ dictation-engine │
│ (Wayland)       │  IPC    │ (Audio + Vosk)   │
└─────────────────┘         └──────────────────┘
        │                            │
        │                            ▼
        │                    ┌──────────────┐
        │                    │ Vosk Models  │
        │                    │ - Small (40M)│
        │                    │ - Large (1.8G)│
        └────────────────────┴──────────────┘
```

## Components

### dictation-engine

**Responsibilities:**
- Audio capture via `cpal`
- Voice activity detection (VAD)
- Speech recognition via Vosk
- Two-model transcription (fast + accurate)
- Keyboard injection via `wtype`
- IPC server (audio + control)

**Key Files:**
- `main.rs` - Event loop, model management
- `control_ipc.rs` - Control socket server
- `ipc.rs` - Audio socket server
- `keyboard.rs` - Wayland keyboard injection
- `vad.rs` - Voice activity detection

### dictation-gui

**Responsibilities:**
- Wayland layer-shell overlay
- Audio spectrum visualization
- Live transcription display
- IPC client (audio + control)

**Key Files:**
- `main.rs` - Event loop, state management
- `wayland.rs` - Layer-shell window setup
- `renderer.rs` - Spectrum + text drawing
- `fft.rs` - FFT analysis for spectrum
- `ipc.rs` - Audio socket client
- `control_ipc.rs` - Control socket client

### dictation-control

**Shell script** for start/stop/toggle commands.

## Communication

### Audio Socket (`/tmp/voice-dictation.sock`)

**Protocol:** Raw f32 audio samples
**Direction:** Engine → GUI
**Format:** 512 samples per packet @ 16kHz

```
Engine: [f32; 512] → Socket → GUI: FFT → Spectrum
```

### Control Socket (`/tmp/voice-dictation-control.sock`)

**Protocol:** JSON messages with length prefix
**Direction:** Bidirectional
**Format:** `<length:u32><json_payload>`

**Messages:**
```json
{"type": "transcription_update", "text": "hello world"}
{"type": "confirm"}
{"type": "status"}
```

## State Machine

```
┌─────────┐  start   ┌───────────┐  confirm  ┌────────┐
│ Stopped ├─────────►│ Recording ├──────────►│ Typing │
└─────────┘          └───────────┘           └───┬────┘
     ▲                                            │
     └────────────────────────────────────────────┘
                      complete
```

## Two-Model Approach

### Fast Model (Preview)
- **vosk-model-small-en-us-0.15** (40MB)
- ~90% accuracy
- ~50ms latency
- Updates every 100ms
- Shows in overlay

### Accurate Model (Final)
- **vosk-model-en-us-0.22** (1.8GB)
- ~94% accuracy
- ~200ms latency
- Runs on confirm
- Typed to input field

## Voice Activity Detection

Simple energy-based VAD:

```
Energy = sum(samples^2) / N
if Energy > threshold:
    voice detected
```

Threshold tuned for typical speech levels.

## Data Flow

```
Microphone
    ↓ (cpal)
Audio Buffer (512 samples)
    ↓
    ├─→ VAD Check → Discard silence
    ├─→ Socket → GUI (spectrum)
    └─→ Fast Model → Transcription
              ↓
         Overlay Display
              ↓
         User confirms
              ↓
         Accurate Model
              ↓
         wtype (keyboard)
```

## Performance

- **Startup:** ~2s (model loading)
- **Fast model latency:** 50-100ms
- **Accurate model latency:** 200-300ms
- **Memory:** ~2.5GB (models in RAM)
- **CPU:** ~15% single core (active)
