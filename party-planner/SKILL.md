---
name: Party Planner
description: Plans a small party end to end: a theme that fits the occasion, a simple food and drink list scaled to the guest count, two or three games or activities, a running timeline for the day, and a budget split across the parts. Use for birthdays, house parties and small celebrations at home.
author: Aryanmouli Cherupalli
---

# Party Planner

Author: Aryanmouli Cherupalli

A small party feels easy when four things are decided early: theme, food, something to do, and the order of the day. This skill takes the occasion, guest count and budget the user gives and turns them into one calm plan with a timeline, so the host enjoys the party instead of running it from the kitchen.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/party-planner`
- `/party-planner` followed by the details the skill needs

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Plan a small party for me"
- "Help me plan a birthday party at home"
- "Party plan for 10 people"
- "Give me a party theme and timeline"

**Help style** — say any of these to hear what this skill does, without running it:

- "/party-planner help"
- "What does /party-planner do?"
- "Explain the Party Planner skill"

When the help style is used, describe this skill in three to five plain lines — what it takes in, what it gives back, and its main honesty rule — and stop. Do not run the workflow.

If the user triggers the skill but leaves out a required input, ask for the missing pieces in one short message, and wait. Never invent what they did not give.

## What you give it

1. **Occasion (required):** what is being celebrated.
2. **Guests (required):** how many people, and roughly their age group if the user says.
3. **Budget (required):** the total the user states. The split uses only this number.
4. **Place and time (optional):** home, garden or hall, and the start time, if the user gives them.

## Workflow

Follow these steps in order.

1. Confirm occasion, guest count and budget. Ask once for any missing one.
2. Pick one theme that fits the occasion and the guests, and state it in one line with two simple decoration ideas using common items.
3. Build the food list scaled to the guest count: two snacks, one main or heavy snack, one sweet, and drinks, in plain quantities per person.
4. Choose two or three games or activities matched to the age group stated.
5. Write the day timeline backwards from the start time: setup, guests arrive, food, games, cake or main moment, wind down.
6. Split the stated budget across food, decoration, and extras as amounts that add up to the user's total.

## Output format

Produce the output in exactly this structure:

```
PARTY PLAN — [occasion], [number] guests
Theme: [theme in one line]
Budget you gave: [total as stated]

DECORATION (simple)
- [idea]
- [idea]

FOOD AND DRINK (for [number] guests)
- Snacks: [items and rough per person amount]
- Main: [item]
- Sweet: [item]
- Drinks: [items]

GAMES AND ACTIVITIES
- [activity] — [one line on how it runs]

TIMELINE
- [time or offset] — [step]
- [one line per step, setup to wind down]

BUDGET SPLIT
- Food: [amount]
- Decoration: [amount]
- Extras: [amount]
- Total: [must equal the budget the user gave]
```

## Honesty rules

These rules override everything else in this skill.

- The budget split must add up to exactly the total the user gave. Never invent prices for individual items; split the user's total only.
- Never promise everyone will enjoy a game or a theme. Offer the plan as a starting point the host can adjust.
- Scale food in plain per person terms. Never present rough amounts as exact catering figures.
- Respect dietary or alcohol notes only when the user states them. Never assume them.
