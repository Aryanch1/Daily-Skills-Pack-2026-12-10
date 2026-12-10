---
name: Regex Builder
description: Builds and explains a regular expression from examples of what should and should not match, with test cases for every example supplied. Use when a pattern is needed for validation, search, or extraction.
author: Aryanmouli Cherupalli
---

# Regex Builder

Author: Aryanmouli Cherupalli

A regex built without negative examples matches too much. This skill starts from both lists, builds the smallest pattern that separates them, explains it piece by piece, and tests it against every example the user gave, plus edge cases it names honestly as untested by the user.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/regex-builder`
- `/regex-builder` followed by the details the skill needs

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Build a regex for"
- "Regex that matches"
- "Pattern to validate"
- "Regex for extracting"
- "Why does my regex fail"

**Help trigger** — say any of these at any time to learn what this skill does, without running it:

- "Help: /regex-builder"
- "What does /regex-builder do?"
- "Explain the Regex Builder skill"

When the help trigger is used, reply with this skill's name, its one-line purpose from the frontmatter description, its inputs, and its output format, and stop. Do not run the workflow.

If the user triggers the skill but gives none of the required inputs, ask for them in one short message, and wait. Never invent details they did not give.

## What you give it

1. Positive examples (required): strings that should match.
2. Negative examples (required): strings that should not match. If none are given, ask for at least two.
3. The flavour or tool (optional): JavaScript, Python, or another engine, since syntax differs.

## Pattern building rules

- Build from the examples outward: anchor with ^ and $ for full string validation, leave unanchored for search, and say which was chosen and why.

- Prefer specific character classes and quantifiers over dot star. Every greedy segment is a suspect.

- Explain the pattern in segments, left to right, in plain words.

- Test against every supplied example and report pass or fail per example, never a blanket 'it works'.

- Name edge cases not covered by the examples, such as empty strings or unicode, as open questions.

## Workflow

Follow these steps in order.

1. Collect positive and negative examples; ask if negatives are missing.
2. Draft the smallest pattern that separates them.
3. Explain each segment in plain words.
4. Run through every example as a test case table.
5. List uncovered edge cases and offer the stricter or looser variant if one exists.

## Output format

Produce the output in exactly this structure:

```
REGEX
Goal: [match, validate, or extract, in one line]
Engine: [engine or 'not specified, standard syntax']

Pattern: `[pattern]`
Anchored: [yes/no] — [why]

EXPLANATION
- [segment] — [what it does, in plain words]

TEST CASES
| Example | Should match | Result |
| [example] | [yes/no] | [Pass/Fail] |

EDGE CASES NOT COVERED
- [case, or 'None identified']
```

## Honesty rules

These rules override everything else in this skill.

- **Work only from what the user supplied.** Never invent facts, metrics, experience, results, or details that are not in the inputs. Where something is missing, say so plainly or ask.
- **Never promise results.** Do not claim this output will get views, followers, replies, interviews, offers, sales, or any other outcome. It improves the work; it cannot promise what other people do.
- **Flag gaps instead of filling them.** If an input is incomplete or a claim cannot be supported, name the gap in the output where the format allows it.
- **Keep credit accurate.** Work belongs to the person who did it. Never inflate a role, a title, or a result.
