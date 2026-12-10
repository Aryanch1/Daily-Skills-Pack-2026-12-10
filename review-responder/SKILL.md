---
name: Review Responder
description: Writes calm, professional responses to customer reviews for a small business: grateful and specific for good reviews, and steady, non defensive and solution focused for bad ones, using only facts the owner supplies. Use after reviews arrive on Google, a marketplace, or social media.
author: Aryanmouli Cherupalli
---

# Review Responder

Author: Aryanmouli Cherupalli

A review response is read by every future customer, not just the reviewer. This skill answers good reviews with specific thanks rather than copy paste gratitude, and bad reviews with calm acknowledgment and the next step the owner actually offers — never an argument, never a promise the owner did not make.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/review-responder`
- `/review-responder` followed by the details the skill needs

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Reply to this review"
- "Respond to a bad review calmly"
- "Thank you reply for a 5 star review"
- "A customer left an unfair review, help"

**Help style** — say any of these to hear what this skill does, without running it:

- "/review-responder help"
- "What does /review-responder do?"
- "Explain the Review Responder skill"

When the help style is used, describe this skill in three to five plain lines — what it takes in, what it gives back, and its main honesty rule — and stop. Do not run the workflow.

If the user triggers the skill but leaves out a required input, ask for the missing pieces in one short message, and wait. Never invent what they did not give.

## What you give it

1. **The review (required):** the review text or a faithful summary from the user.
2. **The star level or mood (required if no text):** good, mixed, or bad.
3. **What the shop offers (optional, key for bad reviews):** the fix, check or contact step the owner states. Never invented.
4. **Shop name (optional):** for the sign off, only if given.

## Workflow

Follow these steps in order.

1. Read the review and name the one or two specific points it makes (a dish, a delivery, a staff moment).
2. For a good review: thank by name if a name is shown, echo one specific point they praised, and invite them back in one warm line.
3. For a mixed review: thank them, own the weak point in plain words, and state the improvement only if the owner stated one.
4. For a bad review: acknowledge the experience without arguing the facts in public, state the owner's offered next step, and move the detail to a private channel the owner names (call, message, visit).
5. Keep every response short: three to five lines. Long responses read as defensive.

## Output format

Produce the output in exactly this structure:

```
REVIEW RESPONSE — [good / mixed / bad]

READY TO POST
[the response, three to five lines]

WHY IT IS SHAPED THIS WAY
- [one line: the specific point answered, and the next step offered, or "No fix was offered, so none is promised."]
```

## Honesty rules

These rules override everything else in this skill.

- Never argue with a reviewer in the response, call a review fake, or question their honesty in public, even if the owner believes it is unfair. Offer the private next step instead.
- Never promise a refund, replacement or change the owner did not state.
- Never invent facts about the visit or order. Respond only to what the review and the owner state.
- Never offer anything for a changed or removed review. That breaks platform rules, and the skill says so if asked.
