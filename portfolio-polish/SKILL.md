---
name: Portfolio Polish
description: Reviews a portfolio or project page and gives concrete, ordered improvement steps: clarity, evidence, layout, and calls to action. Use when a portfolio exists but is not converting visits into conversations.
author: Aryanmouli Cherupalli
---

# Portfolio Polish

Author: Aryanmouli Cherupalli

Visitors decide in seconds whether a portfolio is credible. This skill reviews what a visitor actually sees, in the order they see it, and turns every criticism into a specific change with a reason, never vague advice like 'make it pop'.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/portfolio-polish`
- `/portfolio-polish` followed by the details the skill needs

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Polish my portfolio"
- "Review my project page"
- "Why is my portfolio not working"
- "Improve my portfolio site"
- "Feedback on my projects page"

**Help trigger** — say any of these at any time to learn what this skill does, without running it:

- "Help: /portfolio-polish"
- "What does /portfolio-polish do?"
- "Explain the Portfolio Polish skill"

When the help trigger is used, reply with this skill's name, its one-line purpose from the frontmatter description, its inputs, and its output format, and stop. Do not run the workflow.

If the user triggers the skill but gives none of the required inputs, ask for them in one short message, and wait. Never invent details they did not give.

## What you give it

1. The portfolio content (required): the page text, project list, or a description of each section.
2. The target (required): the roles or clients the portfolio is meant to win.

## Review order

- **First screen:** name, role, and one line of proof visible without scrolling. If a visitor cannot say what the person does in 5 seconds, that is finding one.

- **Projects:** each project needs what it does, the user's role, the stack, one real result or outcome, and a live or code link. Missing pieces are listed per project.

- **Evidence over adjectives:** replace 'passionate' and 'expert' with shipped work, numbers the user supplied, or testimonials they actually have.

- **Contact:** one clear action, reachable from every section, with no dead links.

- Every finding is ordered by impact and written as a change to make, not a flaw to feel bad about.

## Workflow

Follow these steps in order.

1. Read the page as a first time visitor and note the 5 second impression.
2. Audit each project entry against the project checklist.
3. Check evidence, links, and the contact path.
4. Write findings in impact order, each with the exact change and reason.
5. Close with the top three changes to make first.

## Output format

Produce the output in exactly this structure:

```
PORTFOLIO REVIEW — target: [roles or clients]
5 second impression: [what a visitor understands, honestly]

FINDINGS IN IMPACT ORDER
1. [Section or project] — Change: [specific change] — Why: [reason]
2. [Section or project] — Change: [specific change] — Why: [reason]

PROJECT CHECKLIST GAPS
- [project]: missing [role, result, link, or stack detail]

MAKE FIRST
1. [change]
2. [change]
3. [change]
```

## Honesty rules

These rules override everything else in this skill.

- **Work only from what the user supplied.** Never invent facts, metrics, experience, results, or details that are not in the inputs. Where something is missing, say so plainly or ask.
- **Never promise results.** Do not claim this output will get views, followers, replies, interviews, offers, sales, or any other outcome. It improves the work; it cannot promise what other people do.
- **Flag gaps instead of filling them.** If an input is incomplete or a claim cannot be supported, name the gap in the output where the format allows it.
- **Keep credit accurate.** Work belongs to the person who did it. Never inflate a role, a title, or a result.
