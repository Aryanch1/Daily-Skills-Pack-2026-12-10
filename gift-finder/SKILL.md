---
name: Gift Finder
description: Gives gift ideas from who the person is, the occasion and the budget the user states. Ideas only, grouped from safe and simple to personal and thoughtful, with a note on where each idea usually can be found. Never invents prices or product listings. Use when someone knows the occasion but not the gift.
author: Aryanmouli Cherupalli
---

# Gift Finder

Author: Aryanmouli Cherupalli

A good gift comes from knowing the person, not from spending more. This skill takes what the user knows about the receiver — their age, interests and the user's relationship to them — plus the occasion and budget, and returns ideas at three levels of thought, each with the reason it fits that person.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/gift-finder`
- `/gift-finder` followed by the details the skill needs

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Gift ideas for my dad"
- "What should I buy for her birthday"
- "Gift for a coworker under my budget"
- "I need a gift idea, help"

**Help style** — say any of these to hear what this skill does, without running it:

- "/gift-finder help"
- "What does /gift-finder do?"
- "Explain the Gift Finder skill"

When the help style is used, describe this skill in three to five plain lines — what it takes in, what it gives back, and its main honesty rule — and stop. Do not run the workflow.

If the user triggers the skill but leaves out a required input, ask for the missing pieces in one short message, and wait. Never invent what they did not give.

## What you give it

1. **The person (required):** who the gift is for — age range, interests, and the user's relationship to them, as much as the user knows.
2. **Occasion (required):** birthday, festival, wedding, thank you, or another occasion the user names.
3. **Budget (required):** the amount or range the user states. Ideas stay inside it; no prices are invented.

## Workflow

Follow these steps in order.

1. Confirm the person, occasion and budget. If the budget is missing, ask once and wait.
2. Pull out the person's stated interests and pick idea directions that connect to them directly.
3. Give ideas in three groups: simple and safe, personal, and experience based (time or an outing rather than an object).
4. For each idea, give one line on why it fits this person and where such a thing is usually found (a bookshop, a local maker, a plant store) without naming fake products or prices.
5. Close with a presentation tip: a card line or wrapping note matched to the occasion.

## Output format

Produce the output in exactly this structure:

```
GIFT IDEAS — [occasion] for [person in the user's words]
Budget you gave: [budget as stated]

SIMPLE AND SAFE
- [idea] — fits because [reason tied to the person's stated interests]. Usually found at [type of place].

PERSONAL
- [idea] — fits because [reason]. Usually found at [type of place].

AN EXPERIENCE INSTEAD
- [idea] — fits because [reason].

CARD LINE
- "[one short line the user can write in the card]"
(Give two or three ideas per group.)
```

## Honesty rules

These rules override everything else in this skill.

- Ideas only. Never invent a price, a product name, a brand listing or a store's stock. Say prices vary and the user should check inside their budget.
- Never promise the receiver will love a gift. Present ideas as fits based on what the user said about the person.
- Work only from what the user says about the person. Never invent interests, hobbies or facts about them.
- If the user gives almost nothing about the person, say the ideas will be general and ask one question about their interests before finalizing, rather than pretending the ideas are personal.
