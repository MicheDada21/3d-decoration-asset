---
name: 3d-decoration-asset
description: "Builds 3D and animated web assets from a reference image or a prompt, with paid cloud generation only after cost approval. Use when a site needs a cursor-following mascot, a scroll sequence or a GLB model."
---

# 3D decoration asset

Deliver an asset that keeps the reference identity, uses the **lightest rendering tier** that achieves the behavior, and is verified in a real browser. Prefer cloud generation through the provider adapter so the machine needs no local weights or DCC suite.

## Rendering tiers

| The behavior needs | Deliver |
|---|---|
| A transform of an existing image (tilt, glow, mask, reveal) | CSS, SVG or Canvas |
| A character that turns toward the cursor | Aligned **image states** (WebP/PNG), not seeking video |
| An object turned by drag or scrubbed by scroll, up to 360° | Image sequence |
| An ambient loop with no input | Muted inline video |
| Free rotation, dynamic lighting or articulated motion | Textured **GLB** |

A rendered picture is an image asset. Call something 3D only when it is a GLB that passes `scripts/inspect-glb.mjs`.

## Pick an execution stack

After the tier is fixed, choose **one** primary stack. You may switch stack after a failed pilot without asking again if the new stack stays within the approved budget; going over budget always needs approval.

| Tier | Stack options (simplest first) | When to use |
|---|---|---|
| CSS / SVG / Canvas | Hand-coded or export from design | Parallax, hover reveals, no new pixels |
| Cursor mascot (sprites) | **A** Full-frame video → matte → grid poses | Subject can move slightly (fox, ninja with local head comp) |
| | **B** Head-patch video + key frame | Body, tail, wings, feet must not move between poses (dragon, heavy props) |
| | **C** Still grid only (diffusion per pose) | Video fails twice; ≤12 poses; higher per-frame cost OK |
| Image sequence 360° | **D** Local turntable render (`mascot-render` + GLB) | Predictable spin, no generative drift |
| | **E** Generative multi-view | No GLB yet; budget for many stills |
| Ambient loop | **F** One loop video (Veo / render) + poster WebP | No pointer mapping |
| GLB | **G** Photo → Trellis / similar → inspect GLB | True 3D interaction later |

Playbook for stack **B**: [references/cursor-mascot-pipeline.md](references/cursor-mascot-pipeline.md).

Provider defaults: [references/runware.md](references/runware.md).

## Steps

1. **Brief.** Read the request, reference images, target page/components, stack and viewports. Done when one line states: behavior, input driver, **tier + stack letter**, and whether existing assets already suffice. If they do, jump to step 5.

2. **Asset plan.** Fix camera, framing, scale, lighting, palette, identifying traits. Table every state (id, gaze x/y or angle, source: video segment / still / render). One shared crop; safe margin; mark inferred sides. For stack B, list head polygon strategy and body anchor regions for alignment. Done when each state has a row.

3. **Cost approval.** Pick models via the adapter; read live price and license. Show: model AIR, price per attempt, **pilot cost + batch cost + matte/export**, total. Generate only after budget approval; ask again before exceeding it. Ask before uploading confidential references. Done when approved.

4. **Pilot, then batch — mandatory order.**

   - Run **exactly one pilot** before any batch: one clip, one axis, or one GLB, as defined in the plan.
   - Reject: identity drift, wrong anatomy, framing drift, extra limbs, camera motion when forbidden, perspective mismatch.
   - **Per state or axis:** max **three** generation rounds; then stop, log the defect, ship best effort only if the user accepts it in writing.
   - **Escalation ladder** (cursor mascot, body must stay locked):
     1. Full-body Veo with first=last frame lock on key image.
     2. **Close plate** head-turn clips → head-patch onto full-body key (see playbook).
     3. Single-pose still diffusion for failed extremes only.
   - Do **not** start parallel clips on all axes until the pilot for the hardest axis (usually horizontal profile or diagonal) passes inspection.
   - Label deliverables (pilot vs production, mock-up vs final).

5. **Interaction.** Map assets to normalized input (cursor x/y, angle, scroll, hover). Smooth, clamp, touch behavior defined. Sprites/sequences for pointer-driven poses; video only for ambient loops. Done when both ends of each input range match the plan.

6. **Integration.** Smallest code change; design system intact. Web files in project `public/`; generation artifacts **outside** the repo. Pause offscreen loops; static frame under `prefers-reduced-motion`. Done when shipped and debug code removed.

7. **Proof.** Project checks; real browser at desktop + mobile widths. Movement, crop, alpha, pointer, loading, console, transfer size. GLB: `node scripts/inspect-glb.mjs <file>` exit 0. Side-by-side still vs reference. Done when evidenced or listed unverified.

## Spending and logs

In the work directory (outside the repo), maintain **`spend.log`**: one line per paid call with date, model AIR, task UUID, cost, purpose. Sum before each new batch and compare to the approved cap.

Append every Runware JSON `cost` from `run.log` files; do not guess totals.

## Manifest

Deliver **MANIFEST.md** with the component path and:

| Field | Content |
|---|---|
| Tier + stack | e.g. cursor mascot B (head-patch) |
| Models | AIR, resolution, duration per step |
| Sources | Reference files, licenses (CC0, user photo, etc.) |
| Outputs | Public paths + work dir paths |
| Poses / states | Count, ids, known bad frames |
| **Total spend** | From `spend.log` |
| Interaction | Input mapping, `headY` or equivalent |
| Sizes | Total KB, per-frame average |
| Checks | Tests run, browser proof |
| Open defects | e.g. `l9` alignment artifact at full size |

## Pioneer stacks (optional, same steps)

Use when the simplest stack cannot meet the plan; record the choice in the manifest.

| Goal | Tools | Tradeoff |
|---|---|---|
| Max body lock | OpenCV LK align + head mask (no AI comp) | Build script once; cheap batch |
| Max identity on stills | IP-Adapter / ref-image batch (`google:4@3`) | No motion between stills; more API calls |
| GLB from one photo | Trellis 2, Meshy, CSM | inspect-glb; local turntable for spin |
| No video at all | 9–52 stills with shared ref | Highest control, highest matte cost |
| Lightweight “3D” | Layered PNG parallax | Not true rotation |

Flexibility is in **which stack letter** you pick, not in skipping pilot, cost logging, or manifest.