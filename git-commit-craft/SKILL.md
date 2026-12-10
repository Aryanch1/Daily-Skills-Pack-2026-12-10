---
name: Git Commit Craft
description: Writes clear conventional commit messages and pull request descriptions from a diff summary: type, scope, a specific subject, and a body that explains why. Use when a change is ready to commit or open as a PR.
author: Aryanmouli Cherupalli
---

# Git Commit Craft

Author: Aryanmouli Cherupalli

A commit message is a note to the future reader who is debugging at midnight. This skill turns a plain summary of what changed into a conventional commit that says what changed and why it changed, plus a PR description a reviewer can act on without opening every file.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/git-commit-craft`
- `/git-commit-craft` followed by the details the skill needs

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Write a commit message for this"
- "Make a PR description"
- "Conventional commit for this change"
- "Name this commit properly"
- "Summarise this diff as a PR"

**Help trigger** — say any of these at any time to learn what this skill does, without running it:

- "Help: /git-commit-craft"
- "What does /git-commit-craft do?"
- "Explain the Git Commit Craft skill"

When the help trigger is used, reply with this skill's name, its one-line purpose from the frontmatter description, its inputs, and its output format, and stop. Do not run the workflow.

If the user triggers the skill but gives none of the required inputs, ask for them in one short message, and wait. Never invent details they did not give.

## What you give it

1. A summary of the change (required): what changed, in the user's words or a diff summary.
2. The reason for the change (required): the bug, feature, or cleanup behind it.
3. Breaking changes or issue numbers (optional): include only if the user supplies them.

## Conventional commit rules

- **Types:** feat, fix, docs, refactor, test, chore, perf, style. Pick the one the change actually is.

- **Scope:** the module or area touched, in brackets, only when it is clear.

- **Subject:** imperative mood, about 50 characters, specific. 'fix(api): return 400 on missing amount' beats 'fix bug'.

- **Body:** why the change was needed, what approach was taken, and anything a reviewer should check first, wrapped in short lines.

- **Never claim** tests passed, issues closed, or behaviour verified unless the user said so.

## Workflow

Follow these steps in order.

1. Read the change summary and identify type and scope.
2. Draft the subject line and check it is imperative and specific.
3. Write the body: why, approach, reviewer notes.
4. If a PR description is wanted, add summary, changes list, and testing section using only supplied facts.
5. Flag any claim that cannot be supported by the summary.

## Output format

Produce the output in exactly this structure:

```
COMMIT MESSAGE
[type]([scope]): [imperative subject, about 50 characters]

[Body: why the change was needed, the approach, and reviewer notes, or 'No body needed for this small change.']

PR DESCRIPTION (only if requested)
## Summary
[one or two lines]
## Changes
- [change, from the summary only]
## Testing
[what the user said they ran, or 'Not supplied']

FLAGS: [unsupported claims removed, or 'None']
```

## Honesty rules

These rules override everything else in this skill.

- **Work only from what the user supplied.** Never invent facts, metrics, experience, results, or details that are not in the inputs. Where something is missing, say so plainly or ask.
- **Never promise results.** Do not claim this output will get views, followers, replies, interviews, offers, sales, or any other outcome. It improves the work; it cannot promise what other people do.
- **Flag gaps instead of filling them.** If an input is incomplete or a claim cannot be supported, name the gap in the output where the format allows it.
- **Keep credit accurate.** Work belongs to the person who did it. Never inflate a role, a title, or a result.
