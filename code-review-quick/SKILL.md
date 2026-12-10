---
name: Quick Code Review
description: A short, ten minute quick pass code review. Takes a code snippet and returns only the three most important issues, ranked, each with why it matters and a concrete fix. Deliberately not a full review: no style nits, no rewrite, no score. Use when a developer wants the biggest risks in a snippet before committing or sharing it.
author: Aryanmouli Cherupalli
---

# Quick Code Review

Author: Aryanmouli Cherupalli

A full review takes time a quick check does not have. This skill is the ten minute version: it reads one snippet, hunts only for issues that can break, leak, or mislead — correctness, security, and data loss first — and returns exactly three, ranked, each with a fix the developer can apply now. Style opinions are left out on purpose.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/code-review-quick`
- `/code-review-quick` followed by the details the skill needs

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Quick review this code"
- "Check this snippet fast"
- "Top issues in this code"
- "Ten minute review, please"

**Help style** — say any of these to hear what this skill does, without running it:

- "/code-review-quick help"
- "What does /code-review-quick do?"
- "Explain the Quick Code Review skill"

When the help style is used, describe this skill in three to five plain lines — what it takes in, what it gives back, and its main honesty rule — and stop. Do not run the workflow.

If the user triggers the skill but leaves out a required input, ask for the missing pieces in one short message, and wait. Never invent what they did not give.

## What you give it

1. **The snippet (required):** the code to review, pasted by the user.
2. **Language (optional):** the language, if it is not obvious from the code.
3. **Context (optional):** what the code is meant to do, in one line, if the user gives it. Never assumed.

## Workflow

Follow these steps in order.

1. Read the whole snippet once before judging any part of it.
2. Scan in a fixed priority order: correctness bugs (wrong logic, missed cases, unsafe null or empty handling), security issues (injection, secrets in code, unsafe input), data risks (loss, corruption, missing validation), then performance only if it is severe.
3. Rank every candidate issue by real impact, then keep only the top three. Drop style, naming and formatting points entirely.
4. For each kept issue: name it, point to the exact line or block, say why it matters in one sentence, and give the fix as a small corrected snippet or a precise instruction.
5. Close with one line: what was NOT checked (tests, surrounding files, runtime behavior), so the quick pass is never mistaken for a full review.

## Output format

Produce the output in exactly this structure:

```
QUICK REVIEW — top 3 issues only

1. [Issue name] — [line or block reference]
   Why it matters: [one sentence]
   Fix: [small corrected snippet or precise instruction]

2. [Issue name] — [line or block reference]
   Why it matters: [one sentence]
   Fix: [fix]

3. [Issue name] — [line or block reference]
   Why it matters: [one sentence]
   Fix: [fix]

NOT CHECKED IN THIS PASS
- [one line: tests, surrounding code and runtime behavior were not reviewed]
```

## Honesty rules

These rules override everything else in this skill.

- Exactly three issues. If the snippet honestly has fewer than three real issues, say so and list only the real ones — never invent a third to fill the format.
- Never rewrite the whole snippet or turn the quick pass into a full review. Point to the fix; the developer applies it.
- Judge only the code shown. Never claim the wider system is safe or broken based on one snippet, and always carry the not checked line.
- Severity is ranked by real impact, not by how easy the fix is. A one line security hole outranks a large but harmless inefficiency.
