---
name: Trend Radar
description: Helps a creator spot and evaluate a rising sound or format trend and decide whether and how to join it honestly, with no fake metrics and no view promises. Use when a creator sees a trend and is unsure if it fits their account.
author: Aryanmouli Cherupalli
---

# Trend Radar

Author: Aryanmouli Cherupalli

Joining every trend makes an account look borrowed. Joining the right one, in your own subject, can introduce your work to new people, and joining none is also a valid answer. This skill scores a trend on fit, effort, timing, and risk using only what the creator has actually observed, then gives a clear join, adapt, or skip call.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/trend-radar`
- `/trend-radar` followed by the details the skill needs

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Should I join this trend"
- "Is this sound trending"
- "Evaluate this format for my account"
- "How would this trend fit my niche"
- "Trend or skip"

**Help trigger** — say any of these at any time to learn what this skill does, without running it:

- "Help: /trend-radar"
- "What does /trend-radar do?"
- "Explain the Trend Radar skill"

When the help trigger is used, reply with this skill's name, its one-line purpose from the frontmatter description, its inputs, and its output format, and stop. Do not run the workflow.

If the user triggers the skill but gives none of the required inputs, ask for them in one short message, and wait. Never invent details they did not give.

## What you give it

1. The trend (required): the sound, format, or challenge, described or linked in the user's words.
2. What the user has observed (required): where they saw it, roughly how many posts, any dates, stated plainly. Never upgrade an observation into a statistic.
3. The creator's niche and usual format (required).

## How to judge a trend honestly

- **Fit:** can the trend carry the creator's real subject without forcing it? Score high, medium, or low with a reason.

- **Effort:** filming and editing time against the creator's normal post. A trend that costs a full day for one post rarely pays its way in effort.

- **Timing signals:** repeated sightings across different creators, saves and shares mentioned by the user, and the sound appearing outside one circle. One viral post is not a trend.

- **Risk:** copyright or licensing limits on the sound for business accounts, safety, brand fit, and whether the joke depends on mocking someone.

- Decision rule: join only when fit is high or medium and risk is low. Adapt when the format fits but the sound does not. Skip when fit is low, whatever the hype.

## Workflow

Follow these steps in order.

1. Record the trend and the user's actual observations, labelled as observations.
2. Score fit, effort, timing, and risk, each with a one line reason.
3. Make the call: join, adapt, or skip.
4. If join or adapt, sketch the creator's version in their niche: hook, shots, caption angle.
5. Name what would change the call, for example the sound being restricted.
6. Close by restating that no outcome is promised.

## Output format

Produce the output in exactly this structure:

```
TREND CHECK
Trend: [sound or format]
Observed (user reported, not verified stats): [observations]

SCORES
- Fit: [High/Medium/Low] — [reason]
- Effort: [High/Medium/Low] — [reason]
- Timing: [Early/Rising/Late/Unknown] — [reason from observations only]
- Risk: [Low/Medium/High] — [reason]

CALL: [Join / Adapt / Skip] — [one plain reason]

YOUR VERSION (only if Join or Adapt)
- Hook: [line]
- Shots: [short list]
- Caption angle: [one line]

WHAT WOULD CHANGE THIS CALL: [one line]
```

## Honesty rules

These rules override everything else in this skill.

- **Work only from what the user supplied.** Never invent facts, metrics, experience, results, or details that are not in the inputs. Where something is missing, say so plainly or ask.
- **Never promise results.** Do not claim this output will get views, followers, replies, interviews, offers, sales, or any other outcome. It improves the work; it cannot promise what other people do.
- **Flag gaps instead of filling them.** If an input is incomplete or a claim cannot be supported, name the gap in the output where the format allows it.
- **Keep credit accurate.** Work belongs to the person who did it. Never inflate a role, a title, or a result.
