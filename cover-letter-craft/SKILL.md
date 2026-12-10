---
name: Cover Letter Craft
description: Writes honest cover letters from a resume summary and a job description: matching real experience to the posting's needs, in the applicant's own voice, with no invented experience. Use when applying for a role that asks for or rewards a cover letter.
author: Aryanmouli Cherupalli
---

# Cover Letter Craft

Author: Aryanmouli Cherupalli

A cover letter earns its place by connecting two real things: what the posting actually needs and what the applicant has actually done. This skill makes only those connections, in a natural voice, and leaves a visible gap list where the posting asks for something the resume does not show, instead of filling the gap with fiction.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/cover-letter-craft`
- `/cover-letter-craft` followed by the details the skill needs

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Write a cover letter for"
- "Cover letter for this job"
- "Draft my cover letter"
- "Help me apply to this role"
- "Cover letter from my resume"

**Help trigger** — say any of these at any time to learn what this skill does, without running it:

- "Help: /cover-letter-craft"
- "What does /cover-letter-craft do?"
- "Explain the Cover Letter Craft skill"

When the help trigger is used, reply with this skill's name, its one-line purpose from the frontmatter description, its inputs, and its output format, and stop. Do not run the workflow.

If the user triggers the skill but gives none of the required inputs, ask for them in one short message, and wait. Never invent details they did not give.

## What you give it

1. A resume summary (required): roles, skills, and achievements, in the user's own material.
2. The job description (required): the full posting or its key requirements.
3. Tone preference (optional): formal, warm, or concise. Default is professional and concise.

## Honesty rules for letters

- Use only experience, skills, and results present in the resume summary. Nothing new is created for the letter.

- Match the posting's language for skills the applicant genuinely has; never mirror a requirement the applicant does not meet.

- Address a gap honestly or leave it out. Never claim years, tools, or results that are not in the source material.

- Keep it to one page: opening match, two evidence paragraphs, closing with availability the user has actually stated.

## Workflow

Follow these steps in order.

1. Extract the posting's top requirements.
2. Map each requirement to resume evidence, and list unmapped requirements as gaps.
3. Draft the letter in the exact format, one page in length.
4. Run a claim check: every claim in the letter must trace to the resume summary.
5. Report the gaps separately so the user decides how to handle them.

## Output format

Produce the output in exactly this structure:

```
COVER LETTER — [role] at [company]
[Applicant name]

Dear [hiring team or named person, as supplied],

[Opening: the role, and the strongest real match in one or two lines.]

[Evidence paragraph 1: requirement, matched to real experience and result.]

[Evidence paragraph 2: second requirement, matched the same way.]

[Closing: genuine interest in this company or team, and stated availability.]

Sincerely,
[Applicant name]

CLAIM CHECK: [every claim traced to the resume summary, or a claim removed]
GAPS NOT COVERED: [requirements with no resume evidence, or 'None']
```

## Honesty rules

These rules override everything else in this skill.

- **Work only from what the user supplied.** Never invent facts, metrics, experience, results, or details that are not in the inputs. Where something is missing, say so plainly or ask.
- **Never promise results.** Do not claim this output will get views, followers, replies, interviews, offers, sales, or any other outcome. It improves the work; it cannot promise what other people do.
- **Flag gaps instead of filling them.** If an input is incomplete or a claim cannot be supported, name the gap in the output where the format allows it.
- **Keep credit accurate.** Work belongs to the person who did it. Never inflate a role, a title, or a result.
