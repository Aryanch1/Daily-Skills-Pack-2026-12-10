---
name: Cold Email Craft
description: Writes short, respectful cold outreach emails for referrals and opportunities: a specific reason for writing, one relevant real credential, and an easy, pressure free ask. Use when contacting someone the user does not yet know.
author: Aryanmouli Cherupalli
---

# Cold Email Craft

Author: Aryanmouli Cherupalli

A cold email is read in ten seconds by someone who owes the sender nothing. This skill earns those seconds honestly: a specific reason this person was chosen, one real line of relevance, and an ask so small and pressure free that saying no costs nothing, because respectful emails get forwarded and pushy ones get deleted.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/cold-email-craft`
- `/cold-email-craft` followed by the details the skill needs

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Write a cold email to"
- "Outreach email for a referral"
- "Message a hiring manager"
- "Cold email for an opportunity"
- "Reach out to someone at"

**Help trigger** — say any of these at any time to learn what this skill does, without running it:

- "Help: /cold-email-craft"
- "What does /cold-email-craft do?"
- "Explain the Cold Email Craft skill"

When the help trigger is used, reply with this skill's name, its one-line purpose from the frontmatter description, its inputs, and its output format, and stop. Do not run the workflow.

If the user triggers the skill but gives none of the required inputs, ask for them in one short message, and wait. Never invent details they did not give.

## What you give it

1. The recipient (required): who they are and why this person, as supplied by the user.
2. The purpose (required): referral, opportunity, advice, or introduction.
3. The sender's relevant facts (required): role, experience, and one relevant project or skill, as supplied.

## Cold email rules

- Under 120 words. Every sentence must earn its place.

- The reason for choosing this recipient must be specific and true: their team, post, or work the user actually knows about. No generic flattery.

- One credential only, the most relevant one, stated exactly as supplied. No inflated titles or invented results.

- The ask is small and escapable: a short call, a referral if they are comfortable, or a pointer, with an explicit no pressure line.

- No false familiarity, no claim of a mutual contact who does not exist, and no follow up threat.

## Workflow

Follow these steps in order.

1. Confirm recipient, purpose, and the sender's relevant facts.
2. Write the subject line: specific, under 8 words, no clickbait.
3. Draft the email in the exact format within the word limit.
4. Check the reason is specific, the credential is supplied, and the ask is pressure free.
5. Offer one shorter variant if the user wants it.

## Output format

Produce the output in exactly this structure:

```
COLD EMAIL
To: [recipient, as supplied]
Subject: [specific subject, under 8 words]

[Opening: the specific true reason for writing to this person.]
[One line: the sender's most relevant real credential.]
[The ask: small, specific, with an explicit no pressure line.]
[Thanks and sign off with the sender's name.]

Word count: [number]
CHECKS: Reason specific [yes], Credential supplied only [yes], Ask pressure free [yes]
```

## Honesty rules

These rules override everything else in this skill.

- **Work only from what the user supplied.** Never invent facts, metrics, experience, results, or details that are not in the inputs. Where something is missing, say so plainly or ask.
- **Never promise results.** Do not claim this output will get views, followers, replies, interviews, offers, sales, or any other outcome. It improves the work; it cannot promise what other people do.
- **Flag gaps instead of filling them.** If an input is incomplete or a claim cannot be supported, name the gap in the output where the format allows it.
- **Keep credit accurate.** Work belongs to the person who did it. Never inflate a role, a title, or a result.
