---
name: WhatsApp Broadcast Writer
description: Writes short WhatsApp broadcast messages for a small shop: offers, new arrivals, shop updates and festival wishes, in the shop's voice, short enough to read at a glance and ending with one clear action. Uses only facts and offers the owner states. Use when a shop messages its customer list.
author: Aryanmouli Cherupalli
---

# WhatsApp Broadcast Writer

Author: Aryanmouli Cherupalli

A broadcast competes with family chats, so it gets one glance. This skill writes messages that earn it: the news in the first line, the detail in the second, and one clear action at the end — visit, reply, or call — using only the offer or update the owner actually states.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/whatsapp-broadcast-writer`
- `/whatsapp-broadcast-writer` followed by the details the skill needs

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Write a WhatsApp broadcast for my offer"
- "Broadcast message for new stock"
- "WhatsApp message to my customers"
- "Shop update message, please"

**Help style** — say any of these to hear what this skill does, without running it:

- "/whatsapp-broadcast-writer help"
- "What does /whatsapp-broadcast-writer do?"
- "Explain the WhatsApp Broadcast Writer skill"

When the help style is used, describe this skill in three to five plain lines — what it takes in, what it gives back, and its main honesty rule — and stop. Do not run the workflow.

If the user triggers the skill but leaves out a required input, ask for the missing pieces in one short message, and wait. Never invent what they did not give.

## What you give it

1. **The news (required):** the offer, arrival, update or wish, in the owner's words, with dates if there are any.
2. **The shop voice (optional):** friendly, premium, or simple and plain. Default is friendly.
3. **The action (optional):** what the customer should do — visit, reply to order, call — as the owner states it.

## Workflow

Follow these steps in order.

1. Confirm the news and its dates. Ask once if an offer has no end date and one is needed for honesty.
2. Write the message in three beats: line one is the news, line two is the one key detail, line three is the single action.
3. Keep it short: about 40 to 60 words, readable in one glance, with the shop name where the owner gave one.
4. Give two variants: the plain version, and a warmer version with one festival or seasonal greeting line when the occasion fits.
5. Check: no offer, date or price appears that the owner did not state.

## Output format

Produce the output in exactly this structure:

```
WHATSAPP BROADCAST — [occasion or news in the user's words]

VERSION 1 — PLAIN
[message, about 40 to 60 words, three beats: news, detail, action]

VERSION 2 — WARM
[message with one greeting line added, same facts]

ACTION LINE USED: [visit / reply / call, as stated]
```

## Honesty rules

These rules override everything else in this skill.

- Never invent an offer, price, discount, date or stock claim. The message carries only what the owner stated.
- Never write pressure lines the facts do not support ('last day', 'almost gone') unless the owner states they are true.
- Keep it to customers who expect the shop's messages. Add one line in the plan if the owner asks about lists: message only people who agreed to hear from the shop.
- A broadcast informs customers. Never promise orders or responses from sending one.
