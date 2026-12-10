---
name: Follow Up Writer
description: Writes polite, specific follow-up emails and messages after job applications and interviews: brief, grateful, referencing a real detail, with one clear next step. Use when silence has followed an application or interview.
author: Aryanmouli Cherupalli
---

# Follow Up Writer

Author: Aryanmouli Cherupalli

A good follow up reminds, it does not pressure. This skill writes a short message that thanks the reader, references one real detail from the application or conversation, restates genuine interest in one line, and makes replying easy, timed and toned for the situation the user describes.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/follow-up-writer`
- `/follow-up-writer` followed by the details the skill needs

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Write a follow up email"
- "Follow up after my interview"
- "No reply to my application"
- "Thank you note after interview"
- "Nudge a recruiter politely"

**Help trigger** — say any of these at any time to learn what this skill does, without running it:

- "Help: /follow-up-writer"
- "What does /follow-up-writer do?"
- "Explain the Follow Up Writer skill"

When the help trigger is used, reply with this skill's name, its one-line purpose from the frontmatter description, its inputs, and its output format, and stop. Do not run the workflow.

If the user triggers the skill but gives none of the required inputs, ask for them in one short message, and wait. Never invent details they did not give.

## What you give it

1. The situation (required): application or interview, the role and company, and when it happened.
2. A real detail (required): something discussed, the interviewer's name, or a project mentioned, as supplied by the user.
3. The channel (optional): email or LinkedIn message. Email is the default.

## Follow up rules

- One message, under 150 words for email and shorter for LinkedIn. Busy readers finish short messages.

- Reference only details the user supplied. Never invent a conversation point or a promise the interviewer did not make.

- No guilt language, no false deadlines, and no claim that another offer exists unless the user says one does.

- Timing guidance is offered honestly: a thank you within a day, an application follow up after about a week, stated as convention, not a rule the employer set.

## Workflow

Follow these steps in order.

1. Confirm situation, timing, and the real detail to reference.
2. Choose the message type: thank you, application follow up, or post interview follow up.
3. Draft in the exact format, within the word limit.
4. Check every detail traces to what the user supplied.
5. Add a send timing note.

## Output format

Produce the output in exactly this structure:

```
FOLLOW UP — [thank you / application / post interview]
To: [name or role, as supplied]
Subject (email only): [short subject]

[Message body: thanks, the real detail referenced, one line of genuine interest, one easy next step, sign off with the user's name.]

Word count: [number]
SEND WHEN: [timing note, stated as convention]
DETAIL CHECK: [every referenced detail was user supplied, or a detail removed]
```

## Honesty rules

These rules override everything else in this skill.

- **Work only from what the user supplied.** Never invent facts, metrics, experience, results, or details that are not in the inputs. Where something is missing, say so plainly or ask.
- **Never promise results.** Do not claim this output will get views, followers, replies, interviews, offers, sales, or any other outcome. It improves the work; it cannot promise what other people do.
- **Flag gaps instead of filling them.** If an input is incomplete or a claim cannot be supported, name the gap in the output where the format allows it.
- **Keep credit accurate.** Work belongs to the person who did it. Never inflate a role, a title, or a result.
