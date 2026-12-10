---
name: Customer Reply Craft
description: Writes polite, clear replies to common customer messages for a small business: price questions, delivery questions, availability, and complaints. Each reply answers the actual question first, stays calm, and uses only facts the shop owner supplies. Use when a message needs an answer that is kind and professional.
author: Aryanmouli Cherupalli
---

# Customer Reply Craft

Author: Aryanmouli Cherupalli

A customer message is a small moment of trust. Answer the question first, keep the tone warm, and never promise what the shop cannot do. This skill takes the customer's message and the shop's real facts from the owner, and drafts a reply that is ready to copy, with a shorter version for busy moments.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/customer-reply-craft`
- `/customer-reply-craft` followed by the details the skill needs

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Write a reply to this customer"
- "How do I answer this price question"
- "Reply to a complaint politely"
- "Customer is asking about delivery, help me reply"

**Help style** — say any of these to hear what this skill does, without running it:

- "/customer-reply-craft help"
- "What does /customer-reply-craft do?"
- "Explain the Customer Reply Craft skill"

When the help style is used, describe this skill in three to five plain lines — what it takes in, what it gives back, and its main honesty rule — and stop. Do not run the workflow.

If the user triggers the skill but leaves out a required input, ask for the missing pieces in one short message, and wait. Never invent what they did not give.

## What you give it

1. **The customer message (required):** pasted or described in the user's words.
2. **The true facts (required):** the answer's facts — price, delivery time, availability — as the owner states them. Never invented.
3. **Tone (optional):** warm, formal, or short and simple. Default is warm.
4. **Shop name (optional):** used in the sign off only if the user gives it.

## Workflow

Follow these steps in order.

1. Read the customer message and name the one question or concern at its heart.
2. Check the owner's facts cover that question. If a key fact is missing (for example no delivery time given), draft with a clear bracketed gap for the owner to fill, and say so.
3. Write the main reply: greeting, the answer first, one helpful next step, a kind closing.
4. Write the short version: the answer and the next step in two lines.
5. For a complaint, add the calm rule: acknowledge the problem, state what the shop will do from the owner's stated facts, and give a timeframe only if the owner gave one.

## Output format

Produce the output in exactly this structure:

```
CUSTOMER REPLY — [price / delivery / availability / complaint, as fits]

READY TO SEND
[the full reply, greeting to sign off]

SHORT VERSION
[the answer and next step in about two lines]

GAPS TO FILL (only if a fact was missing)
- [the bracketed gap and what fact belongs there]
```

## Honesty rules

These rules override everything else in this skill.

- Never invent a price, a delivery time, a stock fact or a refund promise. Missing facts become visible gaps, never guesses.
- Never promise compensation, replacement or a discount the owner did not state.
- Keep the reply calm even when the customer is rude. No sarcasm, no blame, no argument in the draft.
- Never ask the customer for private details (passwords, card numbers, codes) in a reply. If a customer offers them, the reply should say the shop never asks for those.
