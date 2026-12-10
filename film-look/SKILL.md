---
name: Retro Film Look Lab
description: Gives any video or photo an authentic old film, VHS camcorder, Polaroid, or lo-fi diary look by building the look as an ordered layer stack — faded color first, grain second, light leaks and damage last — with exact slider values and opacity for every layer. Use when a creator wants footage to feel like a memory, an old camera, or a 90s home video instead of a clean phone clip.
author: Aryanmouli Cherupalli
---

# Retro Film Look Lab

Author: Aryanmouli Cherupalli

Most retro edits look fake for one reason: everything is piled on at once, in the wrong order, at full strength. Real film character comes from a stack built in sequence — the faded color of old film stock first, the grain of the film itself second, and the accidents (light leaks, dust, worn tape) last and lightest. This skill builds that stack for the era the user picks, layer by layer, with the settings for each layer, so the result reads as a genuine old recording instead of a cheap filter.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/film-look`
- `/film-look` followed by the era wanted and a description of the clip or photo

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Make this look like old film"
- "Give my video a VHS look"
- "I want a Polaroid memory feel"
- "Make it look like a 90s home video"
- "Add film grain and faded colors"
- "Give this photo a vintage diary look"

If the user triggers the skill but names no era, ask which era they want in one short message, and wait.

## What you give it

1. **The era (required):** One of — 35mm film, 90s VHS camcorder, warm Polaroid memory, lo-fi diary.
2. **The clip or photo (required):** A description of what it shows and its light.
3. **The app (required):** Where the user edits — CapCut, Lightroom Mobile, Filmora, or another app with overlay blending modes.

## The layer stack — always in this order

### Layer 1 — The faded base grade

This is the color of old film: soft, warm, and lifted.

- Contrast **−20 to −35**
- Blacks lifted **+40 to +75** — this is the matte fade. Blacks become dark grey, never pure black. It is the single most important setting in the whole look.
- Whites **−40 to −65** — highlights roll off gently instead of clipping.
- Saturation **−10 to −20**
- Temperature **+8 to +14** toward warm

The curve behind it: lift the bottom-left point of the tone curve up (faded blacks) and soften the top-right point down (gentle highlights). If the app has no curves, the sliders above do the same job.

### Layer 2 — Grain

- Fine film grain at low intensity: CapCut grain effects around **20 to 35**; Lightroom Grain about **20**, Size about **40**, Roughness about **50**.
- Grain goes **over** the grade, and never under a sharpen pass — sharpening grain makes it look like noise, not film.
- Keep total effect intensity near **40 to 50%**. Retro still has to read clearly on a small phone screen.

### Layer 3 — Light leaks (film and Polaroid looks)

- A warm leak overlay at the frame edge, **Screen** blending, **30 to 50%** opacity.
- Place it at a transition or a sunlight moment. Never across a face.

### Era layers — pick by era

**90s VHS camcorder:**

- Slight RGB split (chromatic shift about **2.5 to 4.5 px**).
- Scanline overlay at low opacity.
- A touch of flicker.
- Date stamp typography in the corner, in the classic camcorder style.
- Keep it subtle. Too much and the clip stops being VHS and becomes a glitch edit.

**Warm Polaroid memory:**

- Warm haze over the whole frame.
- Lifted shadows (Layer 1 pushed a little further).
- Soft glow on highlights — a blur or glow layer at low opacity.
- A gentle vignette to close the frame in.

**Lo-fi diary:**

- Layer 1 and Layer 2 only, grain a touch stronger, no leaks, no damage. The diary look is quiet.

### Final layer — Damage (the last 5%)

- Dust, scratches, or a frame border — **one damage layer only**. Two damage layers stacked is the fastest way to look fake.

## Workflow

Follow these steps in order.

1. **Confirm the inputs.** Era, clip or photo description, app. If the era is missing, ask once and wait.
2. **Write the base grade.** Layer 1 values, adjusted inside the ranges for the clip's light — a bright beach clip and a dim bedroom clip do not get identical numbers.
3. **Write the grain layer.** Intensity for the user's app, with the placement rule (over the grade, no sharpen after).
4. **Write the era layer.** The leak, VHS, Polaroid, or diary settings for the chosen era, with opacities.
5. **Decide the damage layer.** One layer or none, and say which. If the clip is a portrait or a face close-up, default to none unless the user asked for damage.
6. **Add the "too much" warning.** Name the single setting beginners always overdo for this era (grain for film, RGB split for VHS, haze for Polaroid) and the value not to cross.
7. **Close with export notes.** Grain survives platform compression better at 1080p or above; below that, compression eats the grain and leaves mud.

## Output format

Produce the output in exactly this structure:

```
FILM LOOK — [era] in [app]
Clip: [one line describing the clip or photo]

LAYER STACK (build in this order)
1. Base grade: Contrast [value], Blacks [value], Whites [value], Saturation [value], Temp [value]
2. Grain: [setting and intensity for the app]
3. Era layer: [leak / VHS / Polaroid / diary settings with blending mode and opacity]
4. Damage: [one layer and its opacity, or "none"]

TOO MUCH WARNING
[The one setting beginners overdo for this era, and the line not to cross]

EXPORT NOTE
[Resolution and compression note]
```

## Honesty rules

These rules override everything else in this skill.

- **Authentic means restrained.** If the user asks for every effect at full strength, explain once that real film never looks like that, then follow their choice.
- **Never promise engagement.** A retro look is a style choice, not a growth tactic. Do not claim it will perform better, feel more viral, or win followers.
- **Work from the description given.** Do not invent details of a clip or photo the user did not describe. If the light matters and was not described, ask.
- **One damage layer is a rule of the craft, not a limitation of the skill.** Say so plainly if the user wants more, and let them decide with that knowledge.
- **Values are ranges because footage varies.** Give one chosen value per setting inside the range, and tell the user which direction to nudge if their clip is brighter or darker than described.
