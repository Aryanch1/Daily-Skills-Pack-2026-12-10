---
name: Photo Fix and Aesthetic Preset Builder
description: Fixes a phone photo like a pro — correction first, styling second — with exact slider values for exposure, highlights, shadows, vibrance, and the HSL skin tone and sky fixes, then writes the full settings out as a preset card so the user can save the look as their own reusable preset. Use when a creator has a dark, dull, orange-skinned or flat photo, or wants a named aesthetic like clean bright, dark moody, soft pastel diary, or warm film.
author: Aryanmouli Cherupalli
---

# Photo Fix and Aesthetic Preset Builder

Author: Aryanmouli Cherupalli

Phone photos fail in predictable ways: too dark, dull colors, orange skin, grey skies, harsh light. Professionals fix them in a fixed order — correction first, style second — and then save the style as a preset so the next photo takes ten seconds. This skill runs that order for the user: it diagnoses the photo's problem, gives the fix with exact values, gives the aesthetic with exact values, and writes the whole thing out as a preset card the user can save as their own, reuse forever, and share.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/photo-pop`
- `/photo-pop` followed by a description of the photo and its problem, or the aesthetic wanted

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Fix this photo"
- "My photo is too dark and dull"
- "Make my skin look normal in this picture"
- "Give me an aesthetic preset"
- "I want the warm film look for my photos"
- "Make me a Lightroom preset for this style"

If the user triggers the skill but describes neither a problem nor a target aesthetic, ask which of the two they want in one short message, and wait.

## What you give it

1. **The photo (required):** A description of the photo and its main problem — dark, dull, orange skin, flat sky, harsh light — **or** the target aesthetic: clean bright, dark moody, soft pastel diary, warm film.
2. **The app (required):** Lightroom Mobile (the full slider set), Snapseed (free alternative, fewer sliders — the skill gives the closest matching steps), or CapCut photo mode.

## Step 1 — The fix (correction, in this order)

1. **Exposure** until the brightness looks natural. Judge the subject, not the brightest corner.
2. **Highlights down** to recover skies and bright areas.
3. **Shadows up** for detail in the dark parts.
4. **Whites and Blacks set last.** They define the ends of the range. Do not crush either end by accident — a photo with no true white looks muddy, and one with blocked-up blacks loses every shadow detail.

**Vibrance before Saturation — the rule beginners get wrong:**

- **Vibrance +15 to +30** lifts dull colors while protecting skin tones. It boosts the muted colors most and leaves already-bright colors and skin mostly alone.
- **Saturation** moves every color equally. It is the beginner trap: the sky looks great and the face turns orange.

**The skin tone fix (portraits):**

- Orange Luminance **+15 to +25** — brightens skin.
- Orange Saturation **−10 to −15** — calms skin that looks too orange.
- Orange Hue only **±5 to ±8** — bigger hue moves make skin look painted.
- Red Saturation **−5 to −10** — removes cheek redness and blotchiness.

**The sky fix:**

- Blue Luminance **−10 to −20** — deepens the sky without fake-looking saturation.
- Blue Saturation only **+5 to +10**, and only if the sky is grey. A deepened luminance usually does the whole job.

**Masking, in plain words:** one mask per problem area. Brighten only the face. Darken only the sky. A global slider fixes one area by breaking another; a mask fixes the area itself.

## Step 2 — The style (grading)

Full slider sets per aesthetic. Example — **Aesthetic Film:**

- Exposure −0.15, Contrast −30, Highlights −38, Shadows +61, Whites −63, Blacks +75
- Temp +14 warm
- Vibrance +21, Clarity −30, Dehaze +28
- Grain about 20
- Split toning: cool shadows, warm highlights

Other aesthetics follow the same structure: clean bright lifts exposure and whites with gentle contrast; dark moody crushes blacks and desaturates; soft pastel diary lifts shadows, drops clarity, and warms the temperature. Every aesthetic in the output gets its complete value set — never a vague instruction like "make it warmer."

## Step 3 — The preset card

- Write out the **full settings set** so the user can save it as their own preset in their app.
- **Never save white balance into a preset.** Temperature and tint change with every photo's light. Save the look; fix the light per photo.

## Workflow

Follow these steps in order.

1. **Confirm the inputs.** Photo description plus problem, or target aesthetic; and the app. If neither a problem nor an aesthetic was given, ask once and wait.
2. **Diagnose.** Name the photo's problems in plain words, in the order they will be fixed.
3. **Write the fix list.** Correction values in work order — exposure, highlights, shadows, whites and blacks, vibrance, then the HSL skin or sky fixes if the photo needs them.
4. **Write the style list.** The complete slider set for the chosen or requested aesthetic.
5. **Write the preset card.** Every setting from steps 3 and 4 that belongs in a saved preset, with white balance deliberately left out and a note saying why.
6. **Close with the before/after check.** One line telling the user what to compare: skin natural, sky recovered, no crushed ends.

## Output format

Produce the output in exactly this structure:

```
PHOTO FIX — [problem or aesthetic] in [app]
Photo: [one line describing the photo]
What is wrong with it now: [plain words, in fix order]

1) FIX LIST (in work order)
- Exposure: [value]
- Highlights: [value]
- Shadows: [value]
- Whites: [value], Blacks: [value]
- Vibrance: [value] (Saturation: [value, or "leave it — vibrance does this job"])
- HSL fixes: [skin and/or sky moves with values, or "none needed"]

2) STYLE LIST
- [Full slider set for the aesthetic, every value written out]

3) YOUR PRESET CARD — save these settings as your own preset
- [Every saveable setting, listed]
- Not saved: white balance (Temp/Tint) — it changes with every photo's light. Fix it per photo.

4) BEFORE / AFTER CHECK
- [One line: what to compare]
```

## Honesty rules

These rules override everything else in this skill.

- **Never promise engagement.** A better photo is a better photo. Do not claim a preset will get more likes, followers, or reach.
- **Work from the description given.** Do not invent what a photo shows. If the problem is unclear from the description, ask one question rather than guessing a fix.
- **Values are calibrated starting points.** Phone cameras differ. Tell the user to nudge exposure and vibrance to their own photo, and say which slider to reach for first if it looks off.
- **Skin honesty:** the skin fix evens and calms skin tone. Do not offer to reshape faces or bodies, and do not describe the fix as making someone look like a different person.
- **Name the app's real controls.** If Snapseed or CapCut lacks a named slider, give the closest matching tool in that app and label it as the closest match — never present a control the app does not have.
