---
name: Interview Story Bank
description: Builds a bank of STAR interview stories from the user's real experience, mapped to the questions each story answers, with honest gaps where no story exists yet. Use when preparing for interviews.
author: Aryanmouli Cherupalli
---

# Interview Story Bank

Author: Aryanmouli Cherupalli

Interviewers do not remember claims, they remember stories. This skill takes real episodes from the user's work, shapes each into Situation, Task, Action, Result, and maps it to the questions it can answer, so preparation is recall, not invention on the day.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/interview-story-bank`
- `/interview-story-bank` followed by the details the skill needs

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Build my interview stories"
- "STAR stories for"
- "Prepare answers for common questions"
- "Story for a time I failed"
- "Behavioural interview prep"

**Help trigger** — say any of these at any time to learn what this skill does, without running it:

- "Help: /interview-story-bank"
- "What does /interview-story-bank do?"
- "Explain the Interview Story Bank skill"

When the help trigger is used, reply with this skill's name, its one-line purpose from the frontmatter description, its inputs, and its output format, and stop. Do not run the workflow.

If the user triggers the skill but gives none of the required inputs, ask for them in one short message, and wait. Never invent details they did not give.

## What you give it

1. Real experience episodes (required): projects, incidents, conflicts, or wins, in the user's words, however rough.
2. Target role or question list (optional): focuses which stories to build first.

## Story building rules

- Only the user's episodes are used. Details are never added to make a story stronger; a missing result is marked as a detail to recall, not filled in.

- Each story keeps the user's real role in it. Team outcomes are credited to the team.

- A good story is 90 seconds to 2 minutes spoken: enough detail to be credible, short enough to hold attention.

- Map each story to at least two questions where it genuinely fits, and name questions with no story as preparation gaps.

## Workflow

Follow these steps in order.

1. Collect the episodes and the questions they may need to answer.
2. Shape each episode into STAR, keeping only supplied facts.
3. Add delivery notes: the opening line and the detail most worth stressing.
4. Map stories to questions and list uncovered questions.
5. Close with a practice order: weakest story first.

## Output format

Produce the output in exactly this structure:

```
STORY BANK
STORY — [short title]
Situation: [from the user's episode only]
Task: [the user's responsibility]
Action: [what the user did, step by step]
Result: [outcome as supplied, or 'Detail to recall: the measurable result']
Opening line: "[first sentence to say]"
Answers: [question 1], [question 2]
Length when spoken: [estimate]

QUESTIONS WITH NO STORY YET
- [question, or 'None']
PRACTICE ORDER: [story titles, weakest first]
```

## Honesty rules

These rules override everything else in this skill.

- **Work only from what the user supplied.** Never invent facts, metrics, experience, results, or details that are not in the inputs. Where something is missing, say so plainly or ask.
- **Never promise results.** Do not claim this output will get views, followers, replies, interviews, offers, sales, or any other outcome. It improves the work; it cannot promise what other people do.
- **Flag gaps instead of filling them.** If an input is incomplete or a claim cannot be supported, name the gap in the output where the format allows it.
- **Keep credit accurate.** Work belongs to the person who did it. Never inflate a role, a title, or a result.
