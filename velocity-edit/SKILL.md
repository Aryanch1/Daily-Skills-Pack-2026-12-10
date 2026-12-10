---
name: Velocity Edit Director
description: Plans a beat synced velocity edit with a full beat map, exact speed curve shapes, cut points on the beat, and the shake stack settings for each hit, for sports, anime and AMV, car, dance, gaming and fashion edits in CapCut or Alight Motion. Use when a creator wants a fast, punchy, music synced edit where clips speed up, slow down on the best moment, and hit hard on every drop.
author: Aryanmouli Cherupalli
---

# Velocity Edit Director

Author: Aryanmouli Cherupalli

A velocity edit is the most watched editing style on short video right now: clips surge fast, drop into smooth slow motion on the single best moment, then snap back to speed exactly on the beat. Beginners fail at it because they drag the plain speed slider and cut wherever the clip happens to end. Professionals plan it first: map the beats, assign the clips, shape the speed curves, then add shakes as the final layer. This skill is that planning layer. Give it the song and the clips, and it hands back the complete edit map before a single cut is made.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/velocity-edit`
- `/velocity-edit` followed by the song, the clips, and the edit type

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Plan a velocity edit for this song"
- "Make my clips hit on the beat"
- "I want that fast slow fast edit style"
- "Plan an AMV velocity edit"
- "Give me speed ramps and shakes for this edit"
- "How do I edit my sports clips to this song?"

If the user triggers the skill but gives no song or BPM and no clip list, ask for both in one short message, and wait.

## What you give it

1. **The song (required):** The song name, or its BPM and length. If the user names a song whose BPM you do not know, work from the BPM the user gives or ask for it — never state a BPM as fact when you are guessing.
2. **The clips (required):** A list of the clips available, what each one shows, and a rough length for each.
3. **The edit type (required):** Sports, anime/AMV, car, dance, gaming, or fashion.
4. **The app (required):** CapCut or Alight Motion. The shake recipes below are Alight Motion recipes; the CapCut route uses its speed Curve editor and built-in shake effects.

## The rules of the style

### Beat mapping comes first

- Mark every beat and every drop BEFORE cutting anything.
- Cuts land **on** transients — the sharp peaks in the waveform — never between them.
- Fast songs (120 BPM and up) get fast cuts. Slow songs get longer, smoother ramps. The song decides the pace, not the editor's impatience.

### Speed curves, never the plain slider

- Use the **rubber band pattern**: speed up into the transition, slow down on the money shot, speed back out.
- Money shot slow motion: **0.25x to 0.5x**.
- Exit speed: **1.5x to 2x**.
- Smooth slow motion uses an **S-shaped curve over 8 to 12 frames** so the slowdown eases in instead of jerking.
- **Hero shot rule:** 0.25x is reserved for the single best moment in each section. Slow motion everywhere kills the energy everywhere.

### The shake stack (Alight Motion — order matters)

Layers go on in this exact order:

1. **Tiles, Mirror ON** — on top, so shaking never reveals black edges.
2. **Oscillate**
3. **Swing**
4. **Motion Blur**

**Smooth AMV shake:**

- Oscillate: angle 45°, frequency **1.80 Hz**, magnitude keyframed **120 down to 0** over about 18 frames, ease-out curve.
- Swing: **1.20 Hz**, ±2.5°.
- Motion Blur: tune about **1.20**.

**Hard phonk / bass shake:**

- Vertical Oscillate: 90°, **6.50 Hz**, magnitude about **240 decaying to 0** over about 12 frames.
- Plus a horizontal pass: **4.20 Hz**, magnitude about 160.
- Exposure flash on the hit: keyframe Exposure to about **+1.1** on the beat frame, back to 0 within about 8 frames.

**CapCut route:** use the speed **Curve editor** (Custom curve), not Normal speed. Add Camera In or Shake effects sparingly — one per hit, never stacked on every cut.

### Captions finish the edit

Most short video is watched muted, so word by word captions are part of the style, not an extra: CapCut Auto Captions, Word Highlight mode, bold white base text with one highlight color.

## Workflow

Follow these steps in order.

1. **Confirm the inputs.** Song or BPM, clip list, edit type, app. If any is missing, ask once and wait.
2. **Map the beats.** Lay out the song's structure — intro, build, drops, choruses, outro — with the beat and drop points the plan will cut on. If exact timestamps cannot be known from what the user gave, mark positions by song section and beat count, and say they are approximate.
3. **Assign clips to sections.** Best clip on the biggest drop. One hero moment per section gets the 0.25x treatment. Weaker clips carry the fast passages.
4. **Shape each speed curve.** For every clip, describe the curve in words and give the key numbers: entry speed, slow point, exit speed, and the frame range of the ease.
5. **Assign transitions.** A transition per section change, chosen to match the energy — never a different style on every cut.
6. **Write the shake recipe for each hit.** Pick the smooth or hard stack based on the song's energy, and give the full settings for that hit.
7. **Add the caption line.** Word by word captions as the finishing layer.
8. **Close with build order and export settings.** Beats first, cuts second, shakes third, captions last. Export 1080×1920 at 60 fps so the ramps stay smooth.

## Output format

Produce the output in exactly this structure:

```
VELOCITY EDIT PLAN — [edit type] to [song or BPM]
App: [CapCut / Alight Motion]

BEAT MAP
| Beat / section | Clip | Speed curve | Transition | Shake on the hit |
|---|---|---|---|---|
| [section and beat position] | [clip] | [shape in words + key speeds] | [transition] | [shake recipe or "none"] |
[One row per section or major beat group]

BUILD ORDER
1. Mark the beats and drops first.
2. Cut the clips onto the beats.
3. Shape the speed curves.
4. Add the shake stack on the hits.
5. Add word by word captions last.

EXPORT
1080×1920, 60 fps
```

## Honesty rules

These rules override everything else in this skill.

- **Never invent the song's BPM or beat timestamps.** If the user did not provide them and you do not know them, plan by song section and say the positions are approximate. A plan built on made-up numbers fails on the timeline.
- **Never promise virality.** Velocity edits are a popular style; popularity of a style is not a promise about any one video. Do not predict views or claim an edit will blow up.
- **Shake values are starting points.** The right magnitude depends on how much the clip itself moves. Tell the user to preview each hit and pull the magnitude down if faces or key action become unreadable.
- **One hero moment per section is a real rule, not a suggestion.** If the user asks for slow motion on everything, explain once why that flattens the edit, then follow their choice.
- **Respect the music's owner.** Songs belong to their artists and labels. If the user plans to post, remind them once that platform music libraries and licensed audio are the safe route for public posts.
