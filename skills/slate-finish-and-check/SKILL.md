---
name: slate-finish-and-check
description: Clean voice audio, find long pauses, hide private details, assemble and render in Slate, normalize loudness, and verify the final MP4 before delivery.
---

# Finish and verify in Slate

Keep source media untouched and write versioned outputs (`v1`, `v2`, …). **Once voiceover is locked, timing is locked:** late revisions change visuals, never frame counts.

## 1. Speech cleanup

- **Find long pauses:** `ffmpeg -i raw.mp4 -af silencedetect=noise=-35dB:d=0.35 -f null -`. Cut pauses longer than about 0.35 s, but leave 70 ms on each side of speech.
- **Clean a voice** into a new 48 kHz WAV:

```powershell
ffmpeg -i raw.mp4 -vn -af "highpass=f=85,afftdn=nr=12,loudnorm=I=-16:TP=-1.5" -ar 48000 -ac 2 voice-clean.wav
```

- **Private details on screen:** crop them out or cover them with an overlay. Check every frame they appear in.

## 2. Assemble and render in Slate

```powershell
slate-cli.exe --assemble plan.json --out film.ftbd --render film-raw.mp4
slate-cli.exe --render film.ftbd --out frame-check.png --frame 90 --ratio wide
```

## 3. Master export and metadata strip

Before sharing, run a final `ffmpeg` pass on `film-raw.mp4` (keep the raw master locally):
- **Strip metadata:** `-map_metadata -1` so no GPS, camera, or machine tags remain.
- **Loudness targets:** two-pass `loudnorm` to **-14 LUFS** (launch/YouTube) or **-16 LUFS** (vertical voiceover), with true peak **< -1.5 dBTP**.
- **Delivery encode:** H.264 `yuv420p`, `-movflags +faststart`, CRF 14–18 for master archival; CRF 22–24 (`< 30 MB`) for phone review.
- **Loop exports:** trim to exact frame count on a musical bar boundary.

## 4. Verify the encoded file

Always test the final encoded MP4, never just a proxy or 1 fps stills:

1. **Specs match plan:** run `ffprobe` to verify exact duration, frame count, resolution, and frame rate.
2. **Freeze gate (no accidental slideshow):**

```powershell
ffmpeg -i film-final.mp4 -vf "freezedetect=n=-60dB:d=1.5" -f null -
```

Any unintended freeze longer than 1.5 s (tighten `d` for fast social cuts) fails the cut.
3. **Cut-blink and jump check:** run `signalstats` luma and `tblend=all_mode=difference` to confirm spikes occur only on planned cuts, with no 1–2 frame flashes or black frames.
4. **Human playback check:** inspect a contact sheet covering middle frames and both sides of every join, then watch once at full speed and target size (desktop or phone) with captions on.
