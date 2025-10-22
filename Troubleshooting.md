# Troubleshooting

## No Overlay Showing

**Check if GUI is running:**
```bash
pgrep dictation-gui || echo "GUI not running"
```

**Check Wayland display:**
```bash
echo $WAYLAND_DISPLAY  # Should output something like "wayland-0"
```

**Check GUI logs:**
```bash
tail -f /tmp/dictation-gui.log
```

**Solution:**
```bash
pkill -9 -f dictation
make install
```

## No Transcription Appearing

**Monitor transcription updates:**
```bash
tail -f /tmp/dictation-gui.log | grep "Transcription:"
```

**Check if engine is running:**
```bash
pgrep dictation-engine || echo "Engine not running"
```

**Check engine logs:**
```bash
tail -f /tmp/dictation-engine.log
```

**Verify microphone:**
```bash
pactl list sources short
pactl info | grep "Default Source"
```

**Test microphone recording:**
```bash
parecord --rate=16000 --channels=1 --format=s16le /tmp/test.wav &
# Speak for 3 seconds
sleep 3
kill %1
stat -c%s /tmp/test.wav  # Should be ~60KB+
```

## Text Not Being Typed

**Ensure text field is focused:**
- Click into a text input field before confirming

**Check wtype installation:**
```bash
which wtype  # Should show /usr/bin/wtype
```

**Check engine logs for typing:**
```bash
grep "Typing final text" /tmp/dictation-engine.log
```

**Verify keyboard injection permissions:**
```bash
# Wayland should allow input injection
echo $XDG_SESSION_TYPE  # Should be "wayland"
```

## Process Management

**Kill all dictation processes:**
```bash
pkill -9 -f dictation
```

**Remove stale sockets:**
```bash
rm -f /tmp/voice-dictation*.sock /tmp/voice-dictation-state
```

**Clean restart:**
```bash
make uninstall
make install
```

## Poor Transcription Accuracy

**Speak more clearly:**
- Slow down slightly
- Enunciate words
- Reduce background noise

**Check microphone quality:**
- Use a headset microphone
- Position 3-6 inches from mouth
- Adjust input levels in `pavucontrol`

**Try different model:**
- Edit `dictation-engine/src/main.rs`
- Change model path
- Rebuild with `make dev`

**Adjust VAD threshold:**
- Edit `dictation-engine/src/vad.rs`
- Lower `ENERGY_THRESHOLD` for quieter speech
- Raise to filter more noise

## First Words Cut Off

**Add pre-roll buffer:**
- Wait 0.5s before speaking
- Speak a filler word first ("um", "okay")

**Adjust VAD timing:**
- Edit `dictation-engine/src/vad.rs`
- Increase pre-speech buffer

## Duplicate Text

**Known issue with Vosk chunking:**
- Affects ~5-10% of transcriptions
- Try speaking in shorter phrases
- Use undo (Ctrl+Z) and retry

## Build Errors

**Missing Rust toolchain:**
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

**Missing system libraries:**
```bash
make check  # Shows what's missing

# Fedora
sudo dnf install alsa-lib-devel fontconfig-devel freetype-devel

# Arch
sudo pacman -S alsa-lib fontconfig freetype2
```

**Linker errors:**
```bash
sudo dnf install gcc pkg-config
```

## Models Not Found

**Download models:**
```bash
make deps
```

**Verify extraction:**
```bash
ls -lh models/
# Should show directories:
# vosk-model-small-en-us-0.15/
# vosk-model-en-us-0.22/
```

**Manual download:**
```bash
cd models
wget https://alphacephei.com/vosk/models/vosk-model-small-en-us-0.15.zip
wget https://alphacephei.com/vosk/models/vosk-model-en-us-0.22.zip
unzip vosk-model-small-en-us-0.15.zip
unzip vosk-model-en-us-0.22.zip
```

## High CPU Usage

**Expected during active recording:**
- ~15% single core (Vosk processing)

**Unexpected high usage:**
```bash
# Check for stuck processes
ps aux | grep dictation

# Kill and restart
pkill -9 -f dictation
make install
```

## Memory Usage

**Expected:**
- ~2.5GB (models loaded in RAM)

**If higher:**
- Check for multiple processes
- Restart system if needed

## Logs

**View all logs:**
```bash
make logs
```

**Individual logs:**
```bash
tail -f /tmp/dictation-engine.log
tail -f /tmp/dictation-gui.log
```

**Clear old logs:**
```bash
rm /tmp/dictation-*.log
```

## Still Having Issues?

1. Check [GitHub Issues](https://github.com/MasonRhodesDev/wayland-voice-dictation/issues)
2. Search existing issues
3. Create new issue with:
   - Output of `make check`
   - Relevant log excerpts
   - Steps to reproduce
