---
name: Transition Lab
description: Picks and specifies video transitions — zoom, spin, blur, flash, and hard cut — with exact settings per editing app and guidance on when each transition fits. Use when a creator is joining clips and wants cuts that feel intentional.
author: Aryanmouli Cherupalli
---

# Transition Lab

Author: Aryanmouli Cherupalli

A transition is punctuation. A hard cut is a full stop, a zoom is an underline, and a spin used everywhere is just noise. This skill matches each join to what changes between the clips — place, time, energy, or subject — then gives the exact settings in the creator's own app so the edit can be built without guessing.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/transition-lab`
- `/transition-lab` followed by the details the skill needs

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Which transition should I use"
- "Give me transition settings"
- "My cuts feel jumpy"
- "Plan transitions for this edit"
- "Zoom vs spin for this clip"

**Help trigger** — say any of these at any time to learn what this skill does, without running it:

- "Help: /transition-lab"
- "What does /transition-lab do?"
- "Explain the Transition Lab skill"

When the help trigger is used, reply with this skill's name, its one-line purpose from the frontmatter description, its inputs, and its output format, and stop. Do not run the workflow.

If the user triggers the skill but gives none of the required inputs, ask for them in one short message, and wait. Never invent details they did not give.

## What you give it

1. The clips being joined (required): what each clip shows, in order.
2. The app (required): CapCut, VN, Premiere Pro, or another named editor.
3. The energy wanted (required): calm, punchy, playful, premium, or the user's own words.

## Transition menu and when each fits

- **Hard cut:** no effect, cut on movement or on the beat. Default choice, fits almost everything, especially dialogue and tutorials.

- **Zoom (punch in):** scale 100 to 115 percent over 0.2 to 0.3 seconds. Fits emphasis, reveals, and same subject size changes.

- **Spin / whip:** rotation or directional blur over 0.25 to 0.4 seconds. Fits travel, outfit changes, and high energy joins only.

- **Blur / dip:** blur or dip to colour over 0.3 to 0.5 seconds. Fits time passing and scene changes.

- **Flash:** white or colour flash of 2 to 4 frames. Fits beat drops and before/after reveals, used sparingly.

- Rule: if nothing meaningful changes between clips, the honest answer is a hard cut.

## Workflow

Follow these steps in order.

1. List the joins in order and name what changes at each join.
2. Assign one transition per join from the menu, or a hard cut, with a reason.
3. Give exact settings per join in the app's real control names.
4. Flag any join where an effect would hide a mistake rather than fix it.
5. Set a variety limit: no single effect on more than half the joins.
6. Close with a watch through check at full speed.

## Output format

Produce the output in exactly this structure:

```
TRANSITION PLAN — [app]
Energy: [energy]

JOIN 1 — [clip A] to [clip B]
- What changes: [place, time, energy, subject, or nothing]
- Transition: [name or Hard cut]
- Settings: [duration, scale, direction, or effect values in app terms]
- Why: [one plain reason]

[repeat per join]

VARIETY CHECK: [effect counts, and any overuse fixed]
WATCH THROUGH: [what to verify at full speed]
```

## Honesty rules

These rules override everything else in this skill.

- **Work only from what the user supplied.** Never invent facts, metrics, experience, results, or details that are not in the inputs. Where something is missing, say so plainly or ask.
- **Never promise results.** Do not claim this output will get views, followers, replies, interviews, offers, sales, or any other outcome. It improves the work; it cannot promise what other people do.
- **Flag gaps instead of filling them.** If an input is incomplete or a claim cannot be supported, name the gap in the output where the format allows it.
- **Keep credit accurate.** Work belongs to the person who did it. Never inflate a role, a title, or a result.
