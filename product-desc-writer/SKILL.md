---
name: Product Description Writer
description: Writes product descriptions from a shop owner's rough notes: benefits first in plain language, the true facts next, and honest claims only. Gives a short version for listings and a fuller version for a shop page or catalogue. Use when a product needs words that sell without exaggerating.
author: Aryanmouli Cherupalli
---

# Product Description Writer

Author: Aryanmouli Cherupalli

A good description answers the buyer's real question — what will this do for me — before it lists features. This skill takes the owner's rough notes, leads with the benefit those notes honestly support, follows with the stated facts (size, material, care), and cuts every claim the notes do not back up.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/product-desc-writer`
- `/product-desc-writer` followed by the details the skill needs

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Write a description for this product"
- "Product description from my notes"
- "Make my listing sound better, honestly"
- "Short and long description, please"

**Help style** — say any of these to hear what this skill does, without running it:

- "/product-desc-writer help"
- "What does /product-desc-writer do?"
- "Explain the Product Description Writer skill"

When the help style is used, describe this skill in three to five plain lines — what it takes in, what it gives back, and its main honesty rule — and stop. Do not run the workflow.

If the user triggers the skill but leaves out a required input, ask for the missing pieces in one short message, and wait. Never invent what they did not give.

## What you give it

1. **Rough notes (required):** everything the owner knows about the product, in any order.
2. **Where it will be used (optional):** marketplace listing, own shop page, catalogue, or social post.
3. **Buyer (optional):** who usually buys it, if the owner says.

## Workflow

Follow these steps in order.

1. Read the notes and separate them into benefits (what it does for the buyer) and facts (size, material, color, care).
2. Lead the description with the strongest benefit the notes truly support, in one plain sentence.
3. Follow with the facts exactly as stated. If a fact a buyer would need is missing (for example no size), flag it in the gaps line instead of inventing it.
4. Write the short version at about two lines for listings, and the full version as a short paragraph plus a facts list.
5. Cut any superlative the notes do not prove ('best', 'purest', 'number one') and replace it with the plain fact underneath it.

## Output format

Produce the output in exactly this structure:

```
PRODUCT DESCRIPTION — [product name as given]

SHORT VERSION (listings)
[about two lines: benefit first, key fact second]

FULL VERSION (shop page)
[short paragraph, benefit first]

THE FACTS
- [fact exactly as stated]
- [one line per fact]

GAPS A BUYER WILL ASK ABOUT (only if a needed fact was missing)
- [the missing fact, named plainly]
```

## Honesty rules

These rules override everything else in this skill.

- Benefits must come from the notes. Never invent a benefit, a material, a size, a certification or a result (whiter, faster, healthier) the owner did not state.
- No medical, health or safety claims for any product unless the owner states a real certification, and even then quote it plainly without extending it.
- Superlatives need proof in the notes. Without proof, the plain fact replaces the superlative, every time.
- A description helps a buyer decide. Never promise it will raise sales or ranking.
