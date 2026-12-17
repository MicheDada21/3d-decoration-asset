# Cursor-following mascot (sprite states)

Use when the tier is **aligned image states** driven by cursor x/y (same behavior as a cursor-mapped sprite sheet in the host project). A real 3D mesh is not required.

## Question first

**Must the torso, limbs, tail, and wings stay pixel-locked across every pose?**

| Answer | Pipeline |
|--------|----------|
| Yes | **Head-patch** (below): video or stills only move the head; body comes from one key frame. |
| No (e.g. loose costume, rope sway OK) | **Full-frame** extraction from video: every frame is matted and cropped; optional alignment only for subtle drift. |

If unsure, assume **yes** for quadrupeds, wings, long tails, or wide stances.

## Head-patch pipeline

1. **Key frame** on neutral gray 16:9: subject identity, lighting, and **frozen** body pose. Matte to PNG with alpha (`runware:112@9` or project matte script).
2. **Pilot one axis** (e.g. look left): one 4–8 s clip, model documented in manifest (often `google:veo@3.1-lite`, first and last frame = same key image UUID, `generateAudio=false`).
3. **Inspect** for duplicate limbs, tail, camera motion, or identity drift. If the body moves in the clip, do **not** batch more axes; escalate (see SKILL.md escalation).
4. **Align** each video frame to the key with optical flow on **stable body regions** (torso, legs, not the head). Project example: an `extract.py` in the work directory under `output/mascotte/<slug>/`.
5. **Head mask** polygon in key image space; composite head from aligned frame onto key (`head_patch` in same script).
6. **Sample** frames along the clip by **motion progress**, not uniform time (`pick()` in extract.py).
7. **Segments** file: per axis, clip name, frame range `times`, gaze `from`/`to`, sample count `n`, head `poly`. Regenerate poses JSON from segments + extract.
8. **Matte** each flat PNG, **union crop** (feet on bottom edge shared across frames), export WebP to `public/`.
9. **Poses** in the app: `{ id, x, y }` in [-1, 1], hysteresis ~0.03, `headY` for vertical aim pivot.

## Close-up escalation

When full-body head-turn video fails (double tail, sliding feet, wrong return direction):

1. Crop or generate a **close plate**: head + upper chest + both feet still in frame (still diffusion on the key crop is OK, `google:4@3` + reference UUID).
2. Run Veo **first→last** between center close plate and extreme close plate (left/right stills from the same script).
3. Run head-patch align + composite onto the **full-body key**, not the close plate, so wings and tail stay from the key.

## Still escalation (single pose)

After three failed video rounds for one extreme (e.g. profile `l9`):

- One image edit on the key crop with explicit gaze instruction (`google:4@3` + reference), matte, manual inspect.
- Do not re-run video for that pose unless the user approves extra budget.

## Default gaze grid (match existing mascots)

- `c` center; `l1`–`l9` / `r1`–`r9` horizontal; `u*` / `d*` vertical; `lu`, `ld`, `ru`, `rd` diagonals from three-quarter start poses.
- Diagonal videos: separate clip or second segment on same clip with different frame range; three-quarter **reference still** as Veo first/last lock if needed.

## Runware hints

| Step | Typical model | Notes |
|------|----------------|-------|
| Key / still poses | `google:4@3` | `inputs.referenceImages.0` = uploaded key |
| Head motion clip | `google:veo@3.1-lite` | 720p 4s often enough; `inputs.frameImages.0.frame=first` and `.1.frame=last` |
| Matte | `runware:112@9` | `outputFormat=PNG` |

Always `includeCost=true` and append cost from each `run.log` to `spend.log` in the work directory.

## Work directory layout (outside repo)

```
output/mascotte/<slug>/
  reference.*
  segments.json
  extract.py / segments.py  (or project copies)
  flat/*.png
  matte/<id>/result.png
  cut/*.png
  web-final/*.webp
  spend.log
  MANIFEST.md
```