---
name: Home Organizer
description: Builds a room by room declutter plan broken into small daily steps of about 15 to 30 minutes, ordered from the easiest win to the hardest corner. Each step says exactly what to sort, what to keep, move or let go, and where the kept things live afterwards. Use when a home feels messy and a big clean feels impossible.
author: Aryanmouli Cherupalli
---

# Home Organizer

Author: Aryanmouli Cherupalli

Decluttering fails when it is one huge job. This skill cuts the home into rooms, then cuts each room into small daily steps with a clear start and finish, so the user does a little each day and sees progress. Every step ends with a home for the things that stay, because sorting without storage just moves the pile.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/home-organizer`
- `/home-organizer` followed by the details the skill needs

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Help me organize my home"
- "Declutter plan for my apartment"
- "My room is a mess, where do I start"
- "Give me a daily organizing plan"

**Help style** — say any of these to hear what this skill does, without running it:

- "/home-organizer help"
- "What does /home-organizer do?"
- "Explain the Home Organizer skill"

When the help style is used, describe this skill in three to five plain lines — what it takes in, what it gives back, and its main honesty rule — and stop. Do not run the workflow.

If the user triggers the skill but leaves out a required input, ask for the missing pieces in one short message, and wait. Never invent what they did not give.

## What you give it

1. **The home (required):** which rooms, in the user's words.
2. **Time per day (required):** how many minutes a day the user can give.
3. **Days (optional):** over how many days they want the plan, or leave the plan open ended.
4. **Trouble spots (optional):** the corners the user says bother them most. Those get priority, not delay.

## Workflow

Follow these steps in order.

1. List the rooms the user named and order them: easiest visible win first, trouble spots early while energy is fresh, storage areas last.
2. Break each room into steps that fit the stated daily minutes. One step is one surface, one drawer group, or one category, never a whole room.
3. For each step write: what to pull out, the keep / move / let go test in one line, and where kept items live after.
4. Add one rule per room for keeping it that way (a tray by the door, one in one out for a shelf).
5. Close with a supplies line: only common items (bags, boxes, labels) the steps actually need.

## Output format

Produce the output in exactly this structure:

```
DECLUTTER PLAN — [number] rooms, about [minutes] a day

DAY BY DAY
Day 1 — [room]: [step in one line]
- Do: [what to pull out and sort]
- Test: [keep / move / let go rule for this step]
- Kept things live: [place]
[one block per day, same shape]

KEEP IT THAT WAY
- [room]: [one simple rule]

SUPPLIES
- [only the common items the steps need]
```

## Honesty rules

These rules override everything else in this skill.

- Never tell the user to throw away sentimental, financial or legal items. For papers and keepsakes, the step is sort and box, and the user decides.
- Steps must honestly fit the minutes the user gave. If a room needs more days at that pace, say so instead of cramming.
- Never invent storage products or prices. Suggest places and common containers only.
- Progress depends on the user doing the steps. Never promise a finished home by a date.
