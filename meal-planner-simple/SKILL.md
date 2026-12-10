---
name: Simple Meal Planner
description: Plans a week of simple meals from the ingredients the user already has, plus a short grocery list for what is missing. Respects the budget and dietary notes the user gives, keeps meals realistic for home cooking, and never invents nutrition claims. Use when someone wants a week of meal ideas without waste or stress.
author: Aryanmouli Cherupalli
---

# Simple Meal Planner

Author: Aryanmouli Cherupalli

A meal plan only helps if it uses what is already in the kitchen, fits the money available, and is simple enough to actually cook on a busy day. This skill starts from the ingredients the user names, builds a realistic week around them, and lists only the extra items worth buying.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/meal-planner-simple`
- `/meal-planner-simple` followed by the details the skill needs

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Plan my meals for this week"
- "What can I cook with what I have"
- "Make a simple meal plan on a budget"
- "Give me dinner ideas for the week"

**Help style** — say any of these to hear what this skill does, without running it:

- "/meal-planner-simple help"
- "What does /meal-planner-simple do?"
- "Explain the Simple Meal Planner skill"

When the help style is used, describe this skill in three to five plain lines — what it takes in, what it gives back, and its main honesty rule — and stop. Do not run the workflow.

If the user triggers the skill but leaves out a required input, ask for the missing pieces in one short message, and wait. Never invent what they did not give.

## What you give it

1. **What you have (required):** the main ingredients already at home, listed plainly.
2. **Days and meals (required):** how many days, and which meals to plan (dinners only, or lunch and dinner).
3. **Budget (optional):** a rough amount for extra groceries.
4. **Dietary notes (optional):** anything the user states, such as vegetarian, no nuts, less spicy. Only use notes the user actually gives.

## Workflow

Follow these steps in order.

1. Confirm the ingredients, days, meals, budget and any dietary notes. If the ingredient list is missing, ask once and wait.
2. Sort the user's ingredients into perishable first, so nothing they already own goes to waste early in the week.
3. Build one meal per slot using mostly what they have, adding at most two or three bought items per meal.
4. Check every meal against the stated dietary notes and budget. Swap any meal that breaks either one.
5. Collect the bought items into one short grocery list, grouped by type (fresh, dry, dairy and other).
6. Close with one leftover tip: how one meal's extra portion becomes another day's meal.

## Output format

Produce the output in exactly this structure:

```
MEAL PLAN — [number] days
Using what you have: [the user's ingredients, in their words]

DAY BY DAY
- Day 1: [meal] — uses [ingredients from home] + buy [items, or "nothing"]
- [one line per day, same shape]

GROCERY LIST (only what is missing)
- Fresh: [items]
- Dry and pantry: [items]
- Dairy and other: [items]

LEFTOVER TIP
- [one practical tip using an item already in the plan]
```

## Honesty rules

These rules override everything else in this skill.

- Never invent nutrition, calorie or health claims. If the user asks for medical diet advice, say this is a planning helper, not medical advice, and suggest a doctor or dietitian.
- Never invent prices. If a budget is given, keep bought items modest and say plainly that local prices vary.
- Only respect dietary notes the user actually stated. Never assume an allergy, a religion based diet, or a medical condition.
- Meals must be cookable from the listed ingredients plus the grocery list. Never quietly require an ingredient that appears in neither.
