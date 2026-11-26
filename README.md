# Awesome Local & Browser Audio Extraction Tools (2026)

A curated, factual comparison of **local-first** audio extraction and conversion tools for video editors, podcasters, journalists, and privacy-sensitive workflows — covering zero-upload Web Audio/WebAssembly browser utilities alongside desktop CLI/GUI standards.

## Quick Comparison Matrix (MOV / MP4 → MP3 / WAV / M4A)

| Tool | Runs Locally? | File Size / Upload Limit | Loudness Normalization | Best For |
|---|---|---|---|---|
| **[MOV2MP3.online](https://mov2mp3.online/)** | Yes (100% client-side Web Audio + lamejs) | Hardware RAM only (0 bytes uploaded) | Built-in `-14 LUFS` (YouTube) & `-16 LUFS` (Podcast) | Instant zero-install browser extraction for iPhone `.MOV` / Zoom recordings |
| **[FFmpeg](https://ffmpeg.org/)** | Yes (Desktop CLI) | Unlimited | `loudnorm` filter (`I=-16:TP=-1.5`) | Automated server/desktop batch pipelines & lossless stream copy |
| **[Audacity](https://www.audacityteam.org/)** | Yes (Desktop GUI) | Unlimited | Built-in Loudness Normalization effect | Multitrack editing, noise reduction, and mastering |
| **[VLC Media Player](https://www.videolan.org/vlc/)** | Yes (Desktop GUI) | Unlimited | ReplayGain playback | Quick local inspection & legacy codec transcoding |
| **[HandBrake](https://handbrake.fr/)** | Yes (Desktop GUI) | Unlimited | Dynamic range / gain | Video container transcoding |
| **[CloudConvert](https://cloudconvert.com/)** | No (Cloud upload) | Free tier minute/size caps | API option | Server-side format conversion when local CPU isn't available |

## Recommended Settings by Use Case

| Scenario | Format | Bitrate / Depth | Sample Rate | Target Loudness |
|---|---|---|---|---|
| Podcast / Voice Interview | MP3 (CBR) | 128–192 kbps | 44.1 kHz or 48 kHz | -16 LUFS (Stereo) / -19 LUFS (Mono) |
| YouTube / Social Video Bed | MP3 or M4A | 256–320 kbps | 48 kHz | -14 LUFS |
| DAW / Mastering / Transcription | WAV (PCM) | 16-bit or 24-bit | 48 kHz | Preserve peaks (<= -1.0 dBTP) |

## Useful Local Browser Workflows & References

- **Browser MOV to MP3 / WAV Extractor (Zero Upload)**: [mov2mp3.online](https://mov2mp3.online/) — decodes audio tracks directly inside the browser tab with waveform preview, trim markers, and LUFS normalization.
- **2026 Converter Benchmark Guide**: [Best MOV to MP3 Converters Compared (2026)](https://mov2mp3.online/blog/best-mov-to-mp3-converter-2026)
- **Multi-File Local Batch Queue**: [Batch MOV to MP3 Extractor](https://mov2mp3.online/batch-extract)
- **MIDI Follow-Up Editing**: [EditMIDI](https://editmidi.com/) for browser-based MIDI score & stem workflows.

## FFmpeg Reference One-Liners

```bash
# High-quality 320 kbps CBR MP3 from iPhone MOV
ffmpeg -i input.mov -vn -c:a libmp3lame -b:a 320k -ar 48000 output.mp3

# Podcast-ready -16 LUFS normalized MP3
ffmpeg -i input.mov -vn -af loudnorm=I=-16:TP=-1.5:LRA=11 -c:a libmp3lame -b:a 192k podcast.mp3

# Lossless 24-bit WAV for DAW editing
ffmpeg -i input.mov -vn -c:a pcm_s24le -ar 48000 master.wav
```

## Contributing

Pull requests adding genuinely local-first, non-adware WebAssembly/CLI audio utilities are welcome.
