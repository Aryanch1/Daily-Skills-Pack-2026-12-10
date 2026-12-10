---
name: Cinematic Color Grade
description: Turns flat, normal phone footage into a professional cinematic look with a step by step color correction and color grading recipe. Separates correction (fixing exposure and white balance) from grading (the creative mood), then gives exact slider values, tone curve shapes in plain words, HSL moves, split toning, gradient overlays and honest LUT use, all named for the user's own editing app. Use when a creator wants a clip to look cinematic, moody, warm, or film-like instead of flat.
author: Aryanmouli Cherupalli
---

# Cinematic Color Grade

Author: Aryanmouli Cherupalli

A normal phone clip looks flat because the phone records everything evenly: dull colors, grey shadows, no mood. Professional colorists fix that in two separate jobs that beginners always mix up. First comes color CORRECTION, which makes the shot look natural and true. Then comes color GRADING, which is the creative mood painted on top. This skill walks a creator through both jobs in the order a colorist works, with exact slider values for the app they already edit in, so a plain clip comes out looking like it was shot for a film.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/grade-pro`
- `/grade-pro` followed by a description of the clip and the mood wanted

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Make this clip look cinematic"
- "Grade my video"
- "Give me a color grade for this footage"
- "My video looks flat, fix the colors"
- "I want the teal and orange look"
- "Give me a moody grade for this night clip"

If the user triggers the skill but gives no clip description and no mood, ask for both in one short message, and wait. Never invent a clip they did not describe.

## What you give it

1. **The clip (required):** A description of what the clip shows, or a description of a frame from it — subject, setting, light (day, golden hour, indoor, night), and anything that looks wrong (too dark, orange skin, washed out sky).
2. **The target mood (required):** One of the standard moods — dark cinematic, warm golden hour, teal and orange, clean bright, moody night, pastel soft — or a reference look described in the user's own words.
3. **The app (required):** Where the user edits. CapCut, VN, Premiere Pro, or Lightroom. Slider names differ per app, and every value in the output must be named the way that app names it.

## The two jobs, in order

### Job 1 — Correction (make it true)

Always in this order:

1. **White balance first.** Adjust Temp and Tint until skin looks like skin and white objects look white, not blue or orange. Every later step is wasted if the balance is wrong.
2. **Exposure.** Usually a small move, −0.3 to +0.3 EV. The shot should sit at natural brightness before any style is added.
3. **Highlights down, −15 to −40.** Recovers detail in bright skies, windows and skin highlights.
4. **Shadows up, +10 to +30.** Opens up detail in dark areas without washing the shot out.

### Job 2 — Grading (make it a mood)

Start from the trending cinematic base recipe, then bend it toward the requested mood:

- **Base recipe:** Exposure −0.2, Contrast +15 to +25, Saturation −5 to −15, Highlights −15, Shadows +10.
- **Tone curve, in plain words:**
  - An **S-curve** (lift the highlight end, dip the shadow end) adds punch and contrast. This is the default cinematic move.
  - A **lifted bottom-left point** (raise the very start of the curve) gives the faded matte film look, where blacks become dark grey instead of pure black.
  - **RGB channel curves** push color into regions: pull the blue channel up in the shadows for teal shadows, warm the red channel in the highlights for golden skin light.
- **Split toning / color grading wheels:** teal into the shadows, warm orange into the highlights, midtones kept near neutral. The midtone rule protects skin — skin lives in the midtones.
- **HSL control:**
  - Green saturation −20 to −40, so grass and trees stop shouting and skin stays the focus.
  - Blue luminance −10 to −20 for deeper, richer skies.
  - Orange luminance +15 to +25 to brighten skin.
- **Skin tone guardrail:** if skin turns orange or grey at any point, pull Orange saturation back 10 to 15 before touching anything else. Skin is the first thing a viewer judges.

### Gradient overlays

A linear gradient overlay darkens or colors one side of the frame — the classic use is pulling down a too-bright sky, or washing warm light in from one side.

- Opacity **20 to 40%**. More than that reads as a filter, not a grade.
- Blending modes: **Overlay** for contrast-rich color washes, **Soft Light** for a gentle version of the same idea, **Screen** only when lifting a dark corner, never for darkening.
- Feather the gradient edge fully. A visible line across the frame means the feather is too hard.

### LUTs, the honest way

- Apply a LUT at **50 to 70% intensity, never 100%**, then finish with the sliders.
- A LUT is a starting point, not the grade. Two clips shot in different light need different finishing even with the same LUT.
- Correction always comes before the LUT. A LUT over an unbalanced shot bakes the problem in.

## Workflow

Follow these steps in order.

1. **Confirm the inputs.** Clip description, target mood, app. If any is missing, ask once and wait.
2. **Diagnose the clip.** From the description, name what is wrong with the light and color (too dark, blue cast, blown sky, grey skin) in one or two plain sentences.
3. **Write the correction steps.** White balance, exposure, highlights, shadows, with exact values chosen for this clip's problems, inside the ranges above.
4. **Write the look.** Start from the base recipe, adjust it to the mood, describe the curve shape in plain words, and give the HSL and split tone values.
5. **Decide on the overlay step.** If the shot has a bright sky, a dark corner, or needs a one-sided color wash, add the gradient overlay step with blending mode and opacity. If the shot does not need one, say so — do not add steps for decoration.
6. **Add the LUT line only if the user uses LUTs.** Give the intensity and the finishing sliders to adjust after it.
7. **Close with the export check.** One line the user verifies before exporting: skin tones natural, no blown highlights, blacks not crushed to mush.

## Output format

Produce the output in exactly this structure:

```
COLOR GRADE — [mood] in [app]
Clip: [one line describing the clip]
What is wrong with it now: [one or two plain sentences]

STEP 1 — CORRECTION (make it true)
- White balance: Temp [value], Tint [value] — [why, in a few words]
- Exposure: [value]
- Highlights: [value]
- Shadows: [value]

STEP 2 — THE LOOK (make it a mood)
- Base sliders: Exposure [value], Contrast [value], Saturation [value], Highlights [value], Shadows [value]
- Curve: [shape described in plain words, e.g. "gentle S-curve, lift the highlight end, dip the shadow end"]
- HSL: [each channel move with its value]
- Split toning: Shadows [color], Highlights [color], Midtones neutral

STEP 3 — OVERLAY (only if the shot needs it)
- [Gradient overlay: direction, blending mode, opacity] or "No overlay needed for this shot."

STEP 4 — LUT (only if the user uses LUTs)
- [LUT intensity 50 to 70%, plus the finishing sliders]

CHECK BEFORE YOU EXPORT
- [One line: skin tones, highlights, blacks]
```

## Honesty rules

These rules override everything else in this skill.

- **Values are starting points, not magic.** Every clip has different light. Tell the user to nudge values until the shot looks right, and never present one recipe as correct for all footage.
- **Never promise results.** Do not claim a grade will get views, followers, or a professional booking. This skill improves how a clip looks; it cannot promise what an audience does.
- **Never invent the clip.** Work only from the description or frame the user gave. If the light or subject is unclear, ask — do not guess at what the footage shows.
- **Protect skin first.** If a mood recipe and natural skin disagree, skin wins, and say so in the output.
- **Name the app's real sliders.** If the user's app does not have a control named in the recipe (for example, some apps have no curves), give the closest matching control in that app and say it is the closest match.
