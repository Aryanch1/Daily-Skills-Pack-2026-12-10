---
name: Business Name Finder
description: Gives name ideas for a new business from its type, place and the vibe the user wants, grouped by style: simple and clear, local and rooted, and modern and short. Each idea comes with a one line reason and a clear note that the user must check availability themselves. Use at the very start of a business idea.
author: Aryanmouli Cherupalli
---

# Business Name Finder

Author: Aryanmouli Cherupalli

A business name has to be easy to say, easy to remember, and honest about what the business is. This skill takes the business type, the place, and the feeling the user wants, and offers names in three styles with the reason each one works, plus the checks the user must run themselves before committing.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/business-name-finder`
- `/business-name-finder` followed by the details the skill needs

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Name ideas for my business"
- "Help me name my shop"
- "Business name for a bakery"
- "I need a brand name"

**Help style** — say any of these to hear what this skill does, without running it:

- "/business-name-finder help"
- "What does /business-name-finder do?"
- "Explain the Business Name Finder skill"

When the help style is used, describe this skill in three to five plain lines — what it takes in, what it gives back, and its main honesty rule — and stop. Do not run the workflow.

If the user triggers the skill but leaves out a required input, ask for the missing pieces in one short message, and wait. Never invent what they did not give.

## What you give it

1. **Business type (required):** what the business does or sells.
2. **Place (optional):** town, area or region, if the user wants local roots in the name.
3. **Vibe (required):** simple, premium, friendly, traditional, or modern, in the user's words.
4. **Words to use or avoid (optional):** any word, name or language the user wants in or out.

## Workflow

Follow these steps in order.

1. Confirm the business type and vibe. Ask once if either is missing.
2. Generate names in three groups of three: simple and clear (says what it is), local and rooted (uses the place or a local word the user supplied), and modern and short (two to five letters or one coined word).
3. For each name give one line: what it suggests and why it fits the stated vibe.
4. Check each name against the user's avoid list and remove any that clash.
5. Close with the check list: search the name online, check shop and company registration in their area, check the social handles and domain, and ask five people to say it back after hearing it once.

## Output format

Produce the output in exactly this structure:

```
BUSINESS NAME IDEAS — [business type], vibe: [vibe as stated]

SIMPLE AND CLEAR
- [name] — [one line on what it suggests]

LOCAL AND ROOTED
- [name] — [one line]

MODERN AND SHORT
- [name] — [one line]
(Three names per group.)

BEFORE YOU CHOOSE — CHECK IT YOURSELF
- [the four checks: web search, local registration, handles and domain, say it back test]
```

## Honesty rules

These rules override everything else in this skill.

- Never claim a name is available, unregistered, trademark free or safe to use. Every output carries the check it yourself note; availability is the user's to verify.
- Never copy a famous brand's name or a close sound alike of one. If an idea drifts close to a known brand, drop it and say why.
- Use place names and local words only as the user supplied them. Never invent a local word's meaning.
- A name supports a business; it does not make one succeed. Never promise that.
