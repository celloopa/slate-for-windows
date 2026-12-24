---
name: slate-motion-and-cuts
description: Choreograph UI motion, hard cuts, Slate transitions, match cuts, and versioned shot swaps without breaking timeline timing or audio sync.
---

# Motion, cuts, and transitions

Start motion on its trigger, stagger related elements, and let secondary motion settle after contact. Verify every timing choice at playback speed, not from single stills.

## Motion and UI craft

- **Glide through cuts:** ease in over the first quarter of a shot, then hold steady speed through the cut. Easing to a stop before a hard cut reads as a stutter. Ease out only on the final shot.
- **Type and UI timing:** fast masked text enters take 9–15 frames (15–30 frames for an end card). Quick object slides take 0.2–0.4 s with motion blur; captions and chips pop in cleanly.
- **Typing and cursors:** vary keystroke intervals (never uniform linear typing or mid-word cuts). Omit cursors by default; when needed to show agency, ease cursor travel and scale down slightly on click.
- **Restraint:** allow at most one signature transition or hero animation per video. Avoid decorative wipes, spins, or flashes.

Use Slate's `--animate` for controlled camera zoom or parallax overlays:

```powershell
slate-cli.exe --animate clip.mp4 --out clip-anim.mp4 --zoom 1.12 --ease ease-out --fg overlay.png --parallax 0.25
```

## Hard cuts first

Default to zero-length hard cuts on motion, changing scale or angle at every join.
- Compare outgoing motion direction against the first incoming eye target.
- Listen audio-only to test rhythm; keep short pauses when they change meaning.
- Enter slightly before a musical or vocal accent so visual contact lands on the beat.

## Slate transitions

Attach `transition` to the **arriving** clip in `plan.json`. Clip lengths and audio stay unchanged (120 frames max).

```json
{ "path": "b.mp4", "transition": { "style": "push", "before": 9, "after": 9 } }
```

- **Quiet change:** none, or `dissolve` / `wipe` (`frames`, default 12).
- **Directional moves:** `push`, `zoom`, `iris`, or `whip`.
- **Shared object (`match`):** list objects back-to-front with `from` and `to` pixel boxes (`x`, `y`, `w`, `h`, optional `radius`, `angle`, `arc`, `window`, `fade`). Use `only: "from"` or `"to"` so non-shared pieces move away instead of cross-fading. Prefer transparent `art`/`artTo` PNGs or `cutout: true`.
- **Reusable style:** save `transitions/<name>.json` beside `plan.json` (finish on `b` at rest to prevent an end jump).
- **Custom join movie:** `{ "clip": "joins/bridge.mp4", "before": 14 }` when layout, color, and shapes all morph at once.

Preview and measure a single join before rendering the full film:

```powershell
slate-cli.exe --join plan.json --at "Clip name" --out join-check --context 15
```

Inspect `sheet.png` and `jumps` output for doubled objects, overlapping text, or box edges.

## Swap a shot safely

Replace one shot across wide and tall plans without copying the folder or overwriting prior versions:

```powershell
slate-cli.exe --swap wide.json --with shot-v2.mp4 --at "Scene 2" --name v2 --out renders
```

Slate refuses unchanged source files, stills, or mismatched dimensions/frame counts. If an adjacent custom join movie shows the old shot, swap that join too.
