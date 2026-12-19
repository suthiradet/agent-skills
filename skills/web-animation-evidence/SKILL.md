---
name: web-animation-evidence
description: Build, deliver and review a web animation (CSS, canvas, WebGL shader) with frame evidence instead of opinion. Use when making or reviewing a timed visual effect, iterating on its look round by round, or checking that a new round did not get slower, holier or flickerier than the last.
example-prompt: The card reveal animation still looks off. Make the next round and send frames so I can compare with the last one.
---

# Web animation evidence

Goal: every round of an animation comes with the same set of evidence, so the lead and the reviewer can compare rounds by eye and by number.

## Maker: deliver this set every round
- Use the real assets (real photo, real overlay). A placeholder hides real problems; say so if you could not.
- Drive the animation with a manual clock (fixed progress steps), not wall time, so frames are repeatable.
- Save to one folder per round (`vN/`):
  - frames at fixed progress points: 2,4,6,8,10% (the start matters most), then every 10% to 100%, and one frame during reverse/unlock
  - 2x crops of the hardest areas (start point, front edge, the end)
  - one contact sheet of the main frames
  - a short mp4 (H.264 yuv420p) of the full run at real speed
- Report: commit hash, test result, frame time (avg / p95 / max, at DPR 1 and 2) next to the previous round measured in the same session, the parameters you changed, and what you are unsure about.
- Keep a fallback (no WebGL, context lost, reduced motion) and do no heavy work inside the click handler (warm up at idle).

## Lead: look before you forward
- Extract frames yourself (`ffmpeg -i clip.mp4 -fps_mode passthrough f%03d.png`) and build sequences of the start and the end with PIL. Many problems show only between the saved percentages.
- Judge against the user's own words for this round, one point at a time. Forward to the reviewer only when the look passes.

## Reviewer: measure, and say how
- Compare with the previous commit in the same browser and session. Before you call something slow, measure a baseline page without the effect; harness lag is not a bug.
- Useful numbers: frame time with repeated draws or GPU timer queries when sync readback hides shader cost; holes (fully transparent pixels enclosed by opaque ones) per frame; one-frame flicker (pixels that jump and return); left/right balance near the start point; final-frame checksum against the previous round.
- Always write the method in one or two lines so the maker can reproduce a number. If the maker cannot reproduce it, the finding is not finished.
- Severity: Critical (broken, crash), Important (visible to users or a real regression), Minor (numbers only, invisible at real size).

## Done when
The lead has seen the new frames, the reviewer's numbers are not worse than the last round (or the reason is accepted), and the user has seen the clip.
