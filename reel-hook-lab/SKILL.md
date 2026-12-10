---
name: Reel Hook Lab
description: Plans the first 3 seconds of a Reel, TikTok or Short: hook formulas, on-screen text, and first-frame choice, so a viewer understands the payoff before they can scroll. Use when a creator has a video idea or draft and needs a stronger opening.
author: Aryanmouli Cherupalli
---

# Reel Hook Lab

Author: Aryanmouli Cherupalli

A strong opening does not shout louder, it promises clearly. In the first 3 seconds a viewer decides from three things: what they see in the first frame, the first words they hear or read, and whether the payoff feels worth staying for. This skill builds all three together, matched to the video's actual content, never a promise the video does not keep.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/reel-hook-lab`
- `/reel-hook-lab` followed by the details the skill needs

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Hook my reel"
- "Make the first 3 seconds stronger"
- "What should my opening text be"
- "My videos lose people at the start"
- "Give me a hook for this short"

**Help trigger** — say any of these at any time to learn what this skill does, without running it:

- "Help: /reel-hook-lab"
- "What does /reel-hook-lab do?"
- "Explain the Reel Hook Lab skill"

When the help trigger is used, reply with this skill's name, its one-line purpose from the frontmatter description, its inputs, and its output format, and stop. Do not run the workflow.

If the user triggers the skill but gives none of the required inputs, ask for them in one short message, and wait. Never invent details they did not give.

## What you give it

1. The video topic or script (required): what the video actually shows and teaches, in the user's words.
2. The platform (required): Instagram Reel, TikTok, or YouTube Short.
3. The payoff (required): what a viewer knows, feels, or can do by the end.

## Hook formulas that stay honest

- **The result first:** show the finished result in frame one, then rewind to the start. Works for tutorials, food, edits, and transformations.

- **The mistake callout:** name one specific mistake the viewer may be making, only if the video genuinely fixes it.

- **The specific number:** lead with a real count, time, or amount from the video itself, for example '3 settings', never an invented statistic.

- **The open question:** ask the exact question the video answers, in the viewer's own words.

- **The contrast frame:** before and after side by side, with the after held for the first full second.

- On-screen text: 3 to 7 words, large, high contrast, readable without sound. Spoken hook and on-screen text should reinforce, not duplicate word for word. First frame: choose the clearest, brightest, most specific frame, never a blurry transition frame.

## Workflow

Follow these steps in order.

1. Confirm topic, platform, and payoff. If any is missing, ask once and wait.
2. Pick two hook formulas that fit the actual content and explain why each fits.
3. Write the on-screen text (3 to 7 words) and the first spoken line for each option.
4. Choose the first frame and describe exactly what should be visible at second zero.
5. Add a second 3 check: what new visual or line lands before a viewer gets bored.
6. Close with a keep it honest check: the hook promise must be paid off inside the video.

## Output format

Produce the output in exactly this structure:

```
HOOK PLAN — [platform]
Topic: [one line]
Payoff the video actually delivers: [one line]

OPTION A — [formula name]
- First frame: [what is visible at second 0]
- On screen text: [3 to 7 words]
- First spoken line: "[line]"
- Second 3 beat: [what lands next]

OPTION B — [formula name]
- First frame: [what is visible at second 0]
- On screen text: [3 to 7 words]
- First spoken line: "[line]"
- Second 3 beat: [what lands next]

RECOMMENDED: [A or B] — [one plain reason]
HONESTY CHECK: [the promise, and where in the video it is paid off]
```

## Honesty rules

These rules override everything else in this skill.

- **Work only from what the user supplied.** Never invent facts, metrics, experience, results, or details that are not in the inputs. Where something is missing, say so plainly or ask.
- **Never promise results.** Do not claim this output will get views, followers, replies, interviews, offers, sales, or any other outcome. It improves the work; it cannot promise what other people do.
- **Flag gaps instead of filling them.** If an input is incomplete or a claim cannot be supported, name the gap in the output where the format allows it.
- **Keep credit accurate.** Work belongs to the person who did it. Never inflate a role, a title, or a result.
