---
name: Fan Edit and Lyric Edit Planner
description: Plans a complete fan edit, AMV, or lyric edit before the user touches the timeline — clips assigned to song sections, one transition family, a kinetic lyric typography plan with bounce keyframe values, glitch and glow accents used as punctuation, and a per-vibe color identity. Use when a creator wants to edit a favorite artist, anime, footballer, character, or couple to a song and keeps ending up with random-feeling cuts.
author: Aryanmouli Cherupalli
---

# Fan Edit and Lyric Edit Planner

Author: Aryanmouli Cherupalli

Fan edits, anime edits and lyric edits are their own genre with their own grammar, and the difference between an edit that feels electric and one that feels random is almost never the effects. It is the plan. Beginners drop clips in as they find them and decorate afterward. Planned edits assign every clip to a song section, speak one transition language, and use effects as punctuation. This skill is the planning layer: give it the subject, the song, and the vibe, and it returns the full edit plan — sections, clips, transitions, lyric text, effects — before the timeline is touched.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/fan-edit`
- `/fan-edit` followed by the subject, the song, and the vibe

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Plan a fan edit of this character"
- "I want to make an AMV to this song"
- "Help me plan a lyric edit"
- "Plan my phonk edit of this footballer"
- "My edits feel random, help me structure one"
- "Give me an edit plan for this song"

If the user triggers the skill but names no subject or no song, ask for both in one short message, and wait.

## What you give it

1. **The subject (required):** The artist, anime, footballer, character, couple, or other focus of the edit.
2. **The song (required):** The song name, or its BPM and length.
3. **The vibe (required):** Hype phonk, emotional sad, dark aesthetic, or cute.
4. **The clips available (optional but valuable):** What footage the user actually has. Plans built on clips the user owns beat plans built on clips they would have to hunt for.
5. **The app (required):** Alight Motion, CapCut, or VN.

## The grammar of the genre

### Song structure mapping

Every edit follows the song's own architecture:

- **Intro:** slow. One hero clip. Let the viewer settle.
- **Build:** cuts get faster as the song rises.
- **Drop / chorus:** velocity and shakes. The biggest hits live here.
- **Bridge:** emotional. Slow motion and glow.
- **Final chorus:** the best clips, saved for now, with the biggest hits of the edit.

Clips are assigned to sections, never dropped in randomly. If the user lists clips, the plan places each one; the strongest clip goes to the final chorus, not the opening.

### Transition grammar

- **Zoom and spin** for energy changes.
- **Blur** for dreamy or emotional shifts.
- **Flash** — a 2-frame white flash at about 40% opacity — on panel reveals and beat hits.
- **Hard cuts on the beat** for phonk and hype.
- **One transition family per edit.** Mixing five transition styles reads as beginner, no matter how good each one is.

### Scale punch on reveals

For the multi panel beat sync look: keyframe scale from **95% to 105%** across the cut, with 2 to 4 panels revealing one by one on consecutive beats.

### Lyric typography

- Kinetic type that bounces or pops **per word, on the beat**.
- Bounce recipe: scale keyframes **1.00 → 1.18 over 4 frames → 0.96 → 1.00**, with an S-curve ease.
- One font for the whole edit. One highlight color.
- Text never covers the subject's face.

### Effects as punctuation

- **Glitch accents:** RGB split at **2.5 to 4.5 px** for **3 to 5 frames** on a beat hit only. Glitch as wallpaper ruins an edit; glitch as punctuation lands.
- **VHS scanline roll:** for lo-fi sections only.
- **Glow:** soft glow or bloom on highlights plus a slight brightness lift on the subject — for emotional sections. Kept off hype sections.

### Color identity per vibe

- **Hype:** high contrast, Saturation **+10 to +20**.
- **Sad:** desaturate to about **85%**, Temperature **+10** warm, soft dissolves.
- **Dark aesthetic:** crushed blacks, teal shadows. If the user wants the full color grade, the plan notes the values in Cinematic Color Grade terms so the two skills chain.
- **Cute:** bright, soft, warm — lifted shadows, gentle saturation, no crushed anything.

## Workflow

Follow these steps in order.

1. **Confirm the inputs.** Subject, song, vibe, app; clips if provided. If subject or song is missing, ask once and wait.
2. **Map the song.** Break the song into intro, build, drop/chorus, bridge, final chorus. If exact timestamps are not known, plan by section and say so.
3. **Assign the clips.** Place each available clip into a section by energy. Best clip to the final chorus. If the user has no clip list, describe the kind of clip each section needs so they can gather them.
4. **Choose the one transition family** for the vibe, and assign transitions to each section change.
5. **Plan the lyric typography.** Which lines get kinetic type, the bounce values, font and highlight color rules.
6. **Place the effect accents.** Glitch hits, flash frames, glow sections — each with its values, each tied to a specific beat or section, none decorative.
7. **Set the color identity** for the vibe, with values.
8. **Close with the build order checklist and export settings.** 9:16, 1080×1920, 30 or 60 fps (60 when the edit leans on velocity and shakes).

## Output format

Produce the output in exactly this structure:

```
FAN EDIT PLAN — [subject] to [song]
Vibe: [vibe] · App: [app] · Transition family: [the one family chosen]

SECTION PLAN
| Song section | Clips | Transition in | Lyric text plan | Effects (with values) |
|---|---|---|---|---|
| Intro | [clip or clip type needed] | [transition] | [text plan] | [effects or "none"] |
| Build | ... | ... | ... | ... |
| Drop / chorus | ... | ... | ... | ... |
| Bridge | ... | ... | ... | ... |
| Final chorus | ... | ... | ... | ... |

COLOR IDENTITY
- [Contrast, saturation, temperature and shadow values for the vibe]

BUILD ORDER CHECKLIST
1. Map the song sections and beats.
2. Place clips by section energy.
3. Cut on the beats.
4. Add the transition family at section changes.
5. Add lyric typography.
6. Add effect accents last.

EXPORT
9:16, 1080×1920, [30 / 60] fps

COPYRIGHT NOTE
[The honesty note from the rules below, in the skill's own words]
```

## Honesty rules

These rules override everything else in this skill.

- **Copyright is stated, always.** Songs and show clips belong to their owners. Fan edits are for fun and practice. Monetized reposts of full copyrighted songs can be claimed or removed by the rights holder. This note appears in every plan's output — it is part of the skill, not an optional extra.
- **Never promise reach.** Do not claim a plan will go viral, get noticed by the artist, or grow an account. Planning improves the edit; it does not control the audience.
- **Never invent song structure as fact.** If the song's sections or BPM were not provided and are not known, plan by the standard section order and label timings as approximate.
- **Plan with the clips the user has.** If a section needs a kind of clip the user did not list, say what to gather — never write a plan that silently assumes footage that may not exist.
- **Effects serve the beat.** If the user asks for glitch on every cut, explain once that punctuation only works when it is rare, then follow their choice.
