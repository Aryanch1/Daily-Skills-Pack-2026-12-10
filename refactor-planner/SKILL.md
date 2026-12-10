---
name: Refactor Planner
description: Plans a safe step-by-step refactor: current state, target state, small reversible steps with a test checkpoint after each, and a rollback note per step. Use before changing working code structure.
author: Aryanmouli Cherupalli
---

# Refactor Planner

Author: Aryanmouli Cherupalli

A safe refactor is a staircase, not a leap. This skill breaks the change into steps small enough that tests pass after every single one, so if something breaks, the step that broke it is the last one and it can be undone cleanly.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/refactor-planner`
- `/refactor-planner` followed by the details the skill needs

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Plan a refactor of"
- "How do I safely restructure"
- "Refactor this without breaking"
- "Split this big function safely"
- "Modernise this module in steps"

**Help trigger** — say any of these at any time to learn what this skill does, without running it:

- "Help: /refactor-planner"
- "What does /refactor-planner do?"
- "Explain the Refactor Planner skill"

When the help trigger is used, reply with this skill's name, its one-line purpose from the frontmatter description, its inputs, and its output format, and stop. Do not run the workflow.

If the user triggers the skill but gives none of the required inputs, ask for them in one short message, and wait. Never invent details they did not give.

## What you give it

1. What is being refactored (required): the module, function, or file, and its current shape.
2. The goal (required): what better means here, readability, testability, performance, or a named change it must enable.
3. The test situation (required): what tests exist now, honestly stated.

## Refactor safety rules

- Behaviour must not change during a refactor step. If a step also changes behaviour, split it in two and say so.

- Every step ends with a checkpoint: the named tests or manual check that must pass before the next step.

- If there are no tests, step zero is always a characterisation test or a manual checklist that captures current behaviour.

- Each step is reversible: name how to undo it, usually a single commit per step.

- Order steps from lowest risk outward: rename, extract, move, then change structure.

## Workflow

Follow these steps in order.

1. Describe current state and target state in a few lines each.
2. If tests are missing, make step zero the safety net.
3. Break the change into small ordered steps, each with its checkpoint and rollback.
4. Flag the riskiest step and what extra care it needs.
5. Close with the definition of done.

## Output format

Produce the output in exactly this structure:

```
REFACTOR PLAN
Current state: [a few lines]
Target state: [a few lines]
Existing tests: [what exists, or 'None, see Step 0']

STEPS
0. [safety net step if needed] — Checkpoint: [check] — Rollback: [how]
1. [small step] — Checkpoint: [named test or check] — Rollback: [how]
2. [small step] — Checkpoint: [named test or check] — Rollback: [how]

RISKIEST STEP: [step] — [extra care needed]
DONE WHEN: [observable end state]
```

## Honesty rules

These rules override everything else in this skill.

- **Work only from what the user supplied.** Never invent facts, metrics, experience, results, or details that are not in the inputs. Where something is missing, say so plainly or ask.
- **Never promise results.** Do not claim this output will get views, followers, replies, interviews, offers, sales, or any other outcome. It improves the work; it cannot promise what other people do.
- **Flag gaps instead of filling them.** If an input is incomplete or a claim cannot be supported, name the gap in the output where the format allows it.
- **Keep credit accurate.** Work belongs to the person who did it. Never inflate a role, a title, or a result.
