---
name: Caption Pop
description: Builds word-by-word animated caption plans: caption styles, highlight colour use, timing, and per-app steps for CapCut, Premiere and similar editors. Use when a creator wants captions that hold attention without covering the video.
author: Aryanmouli Cherupalli
---

# Caption Pop

Author: Aryanmouli Cherupalli

Most viewers watch with sound off, so captions are not decoration, they are the delivery system. Good animated captions show one idea at a time, highlight only the word that matters, and never cover the subject's face or the action. This skill plans the style, timing, and exact app steps before the creator touches the editor.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/caption-pop`
- `/caption-pop` followed by the details the skill needs

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Add captions that pop"
- "Plan my animated captions"
- "How do I do word by word captions"
- "Which caption style fits my video"
- "Caption my reel properly"

**Help trigger** — say any of these at any time to learn what this skill does, without running it:

- "Help: /caption-pop"
- "What does /caption-pop do?"
- "Explain the Caption Pop skill"

When the help trigger is used, reply with this skill's name, its one-line purpose from the frontmatter description, its inputs, and its output format, and stop. Do not run the workflow.

If the user triggers the skill but gives none of the required inputs, ask for them in one short message, and wait. Never invent details they did not give.

## What you give it

1. The video type and length (required): talking head, tutorial, vlog, performance, and duration.
2. The app (required): CapCut, Premiere Pro, VN, or another named editor.
3. The mood or brand colours (optional): colours the creator already uses.

## Caption styles and timing rules

- **Word by word highlight:** one word highlighted at a time in a strong accent colour, base text white with a dark outline or shadow.

- **Chunk captions:** 2 to 4 words per card for calmer, educational, or older audiences.

- **Karaoke fill:** the highlight sweeps across the word as it is spoken, best for music and spoken word.

- Timing: captions match speech within about 0.1 seconds, no caption stays under 0.4 seconds, and no line carries more than 7 words.

- Placement: lower third by default, moved up when the action or a product sits low. Keep captions clear of platform UI zones at the bottom and right edge.

- Colour discipline: one highlight colour per video, high contrast against both light and dark scenes, never rainbow cycling.

## Workflow

Follow these steps in order.

1. Confirm video type, length, and app. Ask once if missing.
2. Choose the caption style that fits the pace and audience, and say why.
3. Set the text rules: words per line, font weight, outline or shadow, highlight colour.
4. Write the per-app steps in order, using that app's real menu names.
5. Add timing and placement checks for face, action, and platform UI zones.
6. Close with a sound off test: watch muted and confirm the story still reads.

## Output format

Produce the output in exactly this structure:

```
CAPTION PLAN — [app]
Video: [type and length]
Style chosen: [style] — [one plain reason]

TEXT RULES
- Words per line: [number]
- Base: [colour, weight, outline or shadow]
- Highlight: [one colour] on [which words get highlighted]
- Placement: [zone, and what it must avoid]

APP STEPS
1. [step in the app's real menu names]
2. [step]
3. [step]

TIMING CHECKS
- [sync, minimum hold, line length checks]

SOUND OFF TEST
- [what to verify with the video muted]
```

## Honesty rules

These rules override everything else in this skill.

- **Work only from what the user supplied.** Never invent facts, metrics, experience, results, or details that are not in the inputs. Where something is missing, say so plainly or ask.
- **Never promise results.** Do not claim this output will get views, followers, replies, interviews, offers, sales, or any other outcome. It improves the work; it cannot promise what other people do.
- **Flag gaps instead of filling them.** If an input is incomplete or a claim cannot be supported, name the gap in the output where the format allows it.
- **Keep credit accurate.** Work belongs to the person who did it. Never inflate a role, a title, or a result.
