---
name: Test Case Writer
description: Writes unit and edge test cases from a function description: happy paths, boundaries, invalid inputs, and expected results for each case. Use when a function needs tests and the edge cases matter.
author: Aryanmouli Cherupalli
---

# Test Case Writer

Author: Aryanmouli Cherupalli

Tests written only for the happy path prove the code works when nothing goes wrong. This skill reads a function description and systematically asks what happens at the edges: empty, zero, maximum, wrong type, and missing, then writes each case with an exact expected result taken from the description, never invented behaviour.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/test-case-writer`
- `/test-case-writer` followed by the details the skill needs

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Write test cases for"
- "What should I test in"
- "Edge cases for this function"
- "Unit tests for this"
- "Test this function"

**Help trigger** — say any of these at any time to learn what this skill does, without running it:

- "Help: /test-case-writer"
- "What does /test-case-writer do?"
- "Explain the Test Case Writer skill"

When the help trigger is used, reply with this skill's name, its one-line purpose from the frontmatter description, its inputs, and its output format, and stop. Do not run the workflow.

If the user triggers the skill but gives none of the required inputs, ask for them in one short message, and wait. Never invent details they did not give.

## What you give it

1. The function description (required): name, inputs, outputs, and the rules it follows.
2. The language or test framework (optional): Jest, pytest, JUnit, or plain case tables if unstated.
3. Known edge rules (optional): limits, error behaviour, or formats stated by the user.

## Case selection rules

- Cover four families every time: happy path, boundaries (just inside and just outside each limit), invalid inputs, and empty or missing values.

- Expected results come only from the description. Where the description is silent, mark the case as Behaviour not specified and turn it into a question, never a guessed assertion.

- Name each case by what it proves, not by a number alone.

- Include at least one case that would fail if the most likely bug (off by one, wrong default, unchecked null) were present.

## Workflow

Follow these steps in order.

1. Extract the rules and limits from the description.
2. List cases by family, each with input and expected result.
3. Mark unspecified behaviour honestly instead of guessing it.
4. Add the likely bug case and say which bug it catches.
5. Close with coverage notes: what this set does not test.

## Output format

Produce the output in exactly this structure:

```
TEST CASES — [function name]
Rules taken from the description:
- [rule]

HAPPY PATH
- [case name]: input [input] → expect [result]
BOUNDARIES
- [case name]: input [input] → expect [result]
INVALID INPUTS
- [case name]: input [input] → expect [result or Behaviour not specified]
EMPTY OR MISSING
- [case name]: input [input] → expect [result or Behaviour not specified]

LIKELY BUG CASE: [case] — catches [bug]
NOT COVERED: [what this set does not test]
```

## Honesty rules

These rules override everything else in this skill.

- **Work only from what the user supplied.** Never invent facts, metrics, experience, results, or details that are not in the inputs. Where something is missing, say so plainly or ask.
- **Never promise results.** Do not claim this output will get views, followers, replies, interviews, offers, sales, or any other outcome. It improves the work; it cannot promise what other people do.
- **Flag gaps instead of filling them.** If an input is incomplete or a claim cannot be supported, name the gap in the output where the format allows it.
- **Keep credit accurate.** Work belongs to the person who did it. Never inflate a role, a title, or a result.
