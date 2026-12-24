---
name: slate-plan-a-video
description: Plan a short-form clip, teaser, hero loop, or launch video in Slate, including shot structure, source selection, and 9:16 vertical re-composition.
---

# Plan a video in Slate

Start from one concrete idea that works in a single sentence. Read every beat aloud at viewing speed before rendering; models consistently underestimate spoken and reading time.

## Pick format and length

- **Hero loop:** 12–25 s (cut cleanly from the last shot back into the first).
- **Social clip / teaser:** 7–45 s (9:16 vertical or 4:5 post).
- **Product launch film:** 30–60 s (16:9 wide, optionally adapted to 9:16).
- **Slate ratios:** `wide` (1920x1080), `tall` (1080x1920), `square` (1080x1080), `post` (1080x1350), default 30 fps.

## Shot arc and pacing

For launch films and demos, use a six-beat arc:
1. **Hero close-up** (headline or key detail, 3–3.5 s)
2. **Wide reveal** (full view or product in motion, 4.5–5 s)
3. **Proof close-up** (one concrete value or action, 3–3.5 s)
4. **Feature walkthrough** (demo or card sequence, 4.5–5 s)
5. **Secondary detail / shift** (contrast view, 3–4.5 s)
6. **Payoff and call to action** (4–5 s)

Rules that keep pacing alive:
- Vary shot lengths (2.5–5 s; up to 8 s for a long scroll or recording). Six equal-length shots feel like a slideshow.
- Alternate close and wide scales. Every cut should change scale or angle.
- Keep launch cuts and seamless loop cuts separate.

## Choose footage sources

- Animate real or staged UI when showcasing your own product. Never pan across flat static screenshots.
- Keep genuine screen recordings and benchmarks intact when proving behavior; label any speed-ups or staged steps.
- Inspect raw footage before building a plan:

```powershell
slate-cli.exe --inspect-clip clip.mp4 --strip-out strip.jpg --scene-thresh 0.30
```

## Initialize screenplay and storyboard

```powershell
slate-cli.exe --screenplay-init project.ftbd --premise "One-line idea" --hook "Opening hook" --ratio wide --target-sec 30
slate-cli.exe --screenplay-status project.ftbd
slate-cli.exe --screenplay-assemble project.ftbd --out rough.ftbd --render rough.mp4
slate-cli.exe --storyboard-export project.ftbd --out storyboard.v1.json
slate-cli.exe --storyboard-sync storyboard.v1.json --project project.ftbd
```

## Adapt wide edits to vertical (9:16)

Re-compose every scene for `1080x1920` instead of center-cropping or adding blurred bars.

- **Preserve timing:** keep scene order, frame counts, and hit frames identical so music and sound effects fit without re-editing.
- **Reflow layouts:** side-by-side → stacked vertically; three-column row → vertical zigzag; desktop page → mobile viewport; wide screen recording → cropped regions arranged vertically in sync.
- **Type sizes at 1080x1920:** headlines ≥ 120 px, body ≥ 46 px, code ~40 px.
- **Safe margins:** keep text between y = 200 and y = 1500, and at least 60 px from left/right edges. Leave room on the right for cursor labels.
- **Redraw joins:** match-cut start/end positions shift in tall frames. Review a 3-frame-per-scene contact sheet before rendering the full cut, then watch once at phone size.
