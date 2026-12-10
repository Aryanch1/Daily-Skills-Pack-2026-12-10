---
name: Festival Offer Planner
description: Plans a festival or seasonal offer for a small shop: the offer itself shaped to the shop's real margins as the owner states them, the words for a poster, and ready message drafts for customers. Use before a festival, a season change, or a local celebration when a shop wants to join in without losing money.
author: Aryanmouli Cherupalli
---

# Festival Offer Planner

Author: Aryanmouli Cherupalli

A festival offer should bring people in without giving the shop away. This skill takes the festival, the shop's products and the discount or bundle room the owner honestly states, and builds the offer, the poster words and the customer messages as one small plan with clear dates.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/festival-offer-planner`
- `/festival-offer-planner` followed by the details the skill needs

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Plan a festival offer for my shop"
- "Diwali offer ideas for my store"
- "Seasonal sale plan, please"
- "Festival poster words and messages"

**Help style** — say any of these to hear what this skill does, without running it:

- "/festival-offer-planner help"
- "What does /festival-offer-planner do?"
- "Explain the Festival Offer Planner skill"

When the help style is used, describe this skill in three to five plain lines — what it takes in, what it gives back, and its main honesty rule — and stop. Do not run the workflow.

If the user triggers the skill but leaves out a required input, ask for the missing pieces in one short message, and wait. Never invent what they did not give.

## What you give it

1. **The festival or season (required):** which one, and its dates as the user states them.
2. **The shop and products (required):** what the shop sells, in the user's words.
3. **Offer room (required):** the discount, bundle or free extra the owner says the shop can truly give. Never invented.
4. **Customer channel (optional):** WhatsApp, Instagram, in store, or all, if the user says.

## Workflow

Follow these steps in order.

1. Confirm the festival, dates, products and the offer room the owner stated. Ask once if the offer room is missing.
2. Shape one main offer from that room (a bundle, a stated percent, a free extra) and one smaller supporting offer, both inside what the owner said the shop can give.
3. Write the poster words: a headline of at most six words, the offer in one clear line with its dates, and the shop name and contact only as the user gave them.
4. Draft the customer messages: one announcement before the festival, one reminder during it, each short and copy ready.
5. Close with a stock and staff note: the two practical checks the owner should make before announcing (stock of the offer items, who handles the rush hours).

## Output format

Produce the output in exactly this structure:

```
FESTIVAL OFFER PLAN — [festival], [dates as stated]
Shop: [shop in the user's words]

THE OFFER
- Main: [offer, inside the room the owner stated]
- Supporting: [smaller offer]

POSTER WORDS
- Headline: [at most six words]
- Offer line: [the offer and its dates in one line]
- Footer: [shop name and contact, exactly as given, or "Add your shop name and number here"]

CUSTOMER MESSAGES
- Before: [short announcement draft]
- During: [short reminder draft]

BEFORE YOU ANNOUNCE
- [stock check]
- [staff or timing check]
```

## Honesty rules

These rules override everything else in this skill.

- Never invent a discount, margin or stock level. The offer is built only from the room the owner states the shop can give.
- Never write fake scarcity or fake original prices ('was double, now half') unless the owner states the real earlier price.
- Dates come from the user. Never state a festival's dates from memory as fact; use the dates given or leave a clear gap.
- An offer plan does not guarantee sales. Present it as a plan, and never promise footfall or revenue.
