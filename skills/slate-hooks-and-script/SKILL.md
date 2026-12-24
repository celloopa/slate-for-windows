---
name: slate-hooks-and-script
description: Write and audit short-form vertical video hooks (0-4 s), beat sheets, on-screen captions, platform calls to action, and seamless loop endings in Slate.
---

# Hooks, beats, and captions

Treat a 7–45 s vertical video as three synchronized tracks per beat: **said** (voiceover), **seen** (visual action), and **on-screen** (text overlays). A visual that only repeats the voiceover is wasted space.

## Opening hook (0–4 s)

- Show concrete visual proof on frame 1.
- Establish context across picture, speech, and on-screen text simultaneously.
- Open a clear question or expectation by **1.5 s**, then pay it off or overturn it with a real detail before **4 s**. If the setup is negative, turn toward the fix.
- Proven hook shapes: visual proof, specific number, contrarian turn, visible open loop (for example, a numbered list with upcoming items blurred until revealed), or POV.
- Never invent metrics or claims; verify every spoken and shown number before locking the script.

## Beat rhythm and visual layout

- **Pin the hook:** keep the hook text on screen from frame 1 (shrink it to a compact title pill after the opener) so viewers joining late keep context.
- **Change something every ~1 s:** pair discrete beat changes (a new card, chip, or state per spoken sentence) with continuous motion tied to speech (a rolling counter, progress fill, or playhead).
- **One visual world:** keep graphics on one consistent canvas rather than unrelated slides. Flip background polarity (dark ↔ light) or swap a numbered heading hard to mark new sections.
- **Vertical safe zones (1080x1920):**
  - Top 10–40%: primary art and headlines.
  - Middle 40–60%: captions.
  - Bottom 20–22% and right 12–14%: keep clear of platform controls.

## Captions in Slate

Caption spoken words from the actual recording (not an outdated draft), and skip lines already displayed verbatim on screen. Slate's caption pipeline converts SRT, VTT, or Whisper JSON into an editable 30 fps track (`*.captions.json`) and clamps text inside platform safe zones (Tall margins: top 0.14, bottom 0.22, left 0.08, right 0.14; Wide: 0.06/0.10/0.06/0.06).

```powershell
slate-cli.exe --captions-import captions.srt --out track.captions.json --ratio tall --style style.json
slate-cli.exe --captions-render track.captions.json --out captions.mov --ratio tall --project edit.ftbd --project-out edit-cap.ftbd --clip 0 --render preview.mp4
```

Use `.png` for a single transparent frame check, `.mov` for straight-alpha ProRes 4444 overlays, or `.mp4` for an opaque preview.

## Calls to action and seamless loops

- Match the ask to each platform (for example, avoid "link below" on YouTube Shorts where description links are not clickable). If platforms need different asks, cut separate endings.
- **Seamless loop:** interrupt the final spoken line cleanly into the opening hook so the replay reads as one sentence. Overlay the ask in the last 2–3 s with no end card or logo, match the last frame to frame 1, and end music on a bar line with no ring-out.
