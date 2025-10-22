# Usage

## Basic Usage

1. **Press MEH+v** (Ctrl+Alt+Shift+V) to start recording
2. **Speak clearly** into your microphone
3. **Watch transcription** appear in the overlay
4. **Press MEH+v again** to confirm and type text

## Command Line Interface

```bash
# Start recording
~/scripts/dictation-control start

# Check status
~/scripts/dictation-control status

# Confirm and type
~/scripts/dictation-control confirm

# Toggle (start/stop)
~/scripts/dictation-control toggle
```

## Tips for Best Results

### Microphone Setup

- Use a quality microphone (headset recommended)
- Position mic 3-6 inches from mouth
- Reduce background noise
- Test mic levels: `pactl list sources short`

### Speaking Tips

- Speak clearly and at normal pace
- Pause briefly before starting
- Avoid speaking over yourself
- Watch the overlay for live feedback

### Common Patterns

**Short commands:**
- Quick press MEH+v, speak, quick press MEH+v again

**Long dictation:**
- Hold MEH+v, speak multiple sentences, release to confirm

**Corrections:**
- If text is wrong, undo (Ctrl+Z) and try again
- Speak more slowly and clearly

## Audio Device Selection

By default, the system uses your default PipeWire/PulseAudio source.

To change:

```bash
# List available sources
pactl list sources short

# Set default
pactl set-default-source SOURCE_NAME
```

## Monitoring

```bash
# Watch live logs
make logs

# Check status
make status

# View transcription updates
tail -f /tmp/dictation-gui.log | grep "Transcription:"
```
