---
name: Resume Bullet Booster
description: Strengthens resume bullets with strong action verbs and structure, using only the user's real work and real metrics, and flags bullets that need a fact before they can be improved. Use when bullets read as duties instead of achievements.
author: Aryanmouli Cherupalli
---

# Resume Bullet Booster

Author: Aryanmouli Cherupalli

A strong bullet is a fact with a verb in front of it. This skill rewrites duty language into achievement language using only what the user actually did and measured, and where a bullet has no result to work with, it asks for the missing fact instead of inventing a number that could collapse in an interview.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/resume-bullet-booster`
- `/resume-bullet-booster` followed by the details the skill needs

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Improve my resume bullets"
- "Make these bullets stronger"
- "My resume sounds like duties"
- "Boost this bullet"
- "Rewrite my experience bullets"

**Help trigger** — say any of these at any time to learn what this skill does, without running it:

- "Help: /resume-bullet-booster"
- "What does /resume-bullet-booster do?"
- "Explain the Resume Bullet Booster skill"

When the help trigger is used, reply with this skill's name, its one-line purpose from the frontmatter description, its inputs, and its output format, and stop. Do not run the workflow.

If the user triggers the skill but gives none of the required inputs, ask for them in one short message, and wait. Never invent details they did not give.

## What you give it

1. The current bullets (required): pasted exactly as written.
2. The real facts behind them (required for metrics): numbers, scale, or outcomes the user can defend, supplied by the user.
3. Target role (optional): tunes which bullets to lead with.

## Bullet rules

- Structure: strong verb, what was built or changed, the technology or method, and the real result.

- Never add a metric, percentage, user count, or time saving that the user did not supply. A bullet without a supplied result is rewritten for clarity and flagged as needing a fact.

- Verbs must match the user's real role: 'led' only if they led, 'built' if they built, 'helped' stays honest where the work was shared.

- Keep each bullet to one or two lines. Cut filler words like 'responsible for' and 'worked on'.

## Workflow

Follow these steps in order.

1. Read each bullet and separate the action, the work, and the supplied result.
2. Rewrite in the structure, using only supplied facts.
3. Flag any bullet where a result is missing and name the fact that would complete it.
4. Run a verb honesty check against the user's stated role.
5. Close with the bullets most relevant to the target role, if one was supplied.

## Output format

Produce the output in exactly this structure:

```
BULLET BOOST
ORIGINAL: [bullet as supplied]
BOOSTED: [strong verb] [work] [method or stack] [real result from supplied facts only]
Needs a fact: [the missing result that would strengthen it, or 'No']

[repeat per bullet]

VERB HONESTY CHECK: [verbs matched to the user's real role, or a correction made]
```

## Honesty rules

These rules override everything else in this skill.

- **Work only from what the user supplied.** Never invent facts, metrics, experience, results, or details that are not in the inputs. Where something is missing, say so plainly or ask.
- **Never promise results.** Do not claim this output will get views, followers, replies, interviews, offers, sales, or any other outcome. It improves the work; it cannot promise what other people do.
- **Flag gaps instead of filling them.** If an input is incomplete or a claim cannot be supported, name the gap in the output where the format allows it.
- **Keep credit accurate.** Work belongs to the person who did it. Never inflate a role, a title, or a result.
