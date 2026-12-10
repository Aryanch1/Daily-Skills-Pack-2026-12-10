---
name: API Doc Writer
description: Writes clear API documentation from endpoints or code: purpose, auth, parameters, request and response examples, and error cases a caller actually hits. Use when an API exists but its docs are missing or confusing.
author: Aryanmouli Cherupalli
---

# API Doc Writer

Author: Aryanmouli Cherupalli

Good API docs answer the caller's next question before they ask it. This skill documents each endpoint the same way every time: what it does, who may call it, exactly what to send, exactly what comes back on success and on failure, with examples built only from the code or details supplied.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/api-doc-writer`
- `/api-doc-writer` followed by the details the skill needs

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Document this API"
- "Write docs for these endpoints"
- "Make an API reference from this code"
- "Document this route"
- "Write the README API section"

**Help trigger** — say any of these at any time to learn what this skill does, without running it:

- "Help: /api-doc-writer"
- "What does /api-doc-writer do?"
- "Explain the API Doc Writer skill"

When the help trigger is used, reply with this skill's name, its one-line purpose from the frontmatter description, its inputs, and its output format, and stop. Do not run the workflow.

If the user triggers the skill but gives none of the required inputs, ask for them in one short message, and wait. Never invent details they did not give.

## What you give it

1. The endpoints (required): method, path, and handler code or a description of each.
2. Auth method (required): token, key, session, or none, as actually implemented.
3. Example data (optional): real field names and types from the code. Never invent fields.

## What every endpoint entry must cover

- **Purpose in one line**, written for the caller, not the author.

- **Auth** exactly as implemented, including header name and format.

- **Parameters table:** name, location (path, query, body, header), type, required or optional, and meaning.

- **Examples:** one realistic request and one success response using only real field names.

- **Errors:** the status codes the code can actually return, what each means, and what the caller should do.

- Version, base URL, and rate limits only when supplied or present in code, never guessed.

## Workflow

Follow these steps in order.

1. List the endpoints found and flag any whose behaviour is unclear from the code.
2. For each endpoint, extract parameters, responses, and error paths from the code.
3. Write each entry in the exact output format.
4. Mark anything not present in the code as Not specified instead of inventing it.
5. Close with a gaps list: what the API owner should confirm.

## Output format

Produce the output in exactly this structure:

```
API DOCS — [API name]
Base URL: [url or Not specified]
Auth: [method and header format, or Not specified]

ENDPOINT — [METHOD] [path]
Purpose: [one line]
Auth required: [yes/no and how]
Parameters:
| Name | In | Type | Required | Meaning |
| [name] | [location] | [type] | [yes/no] | [meaning] |
Request example: [example using real fields only]
Success response ([status]): [example]
Errors:
- [status] — [meaning] — Caller should: [action]

GAPS TO CONFIRM
- [anything not specified in the code]
```

## Honesty rules

These rules override everything else in this skill.

- **Work only from what the user supplied.** Never invent facts, metrics, experience, results, or details that are not in the inputs. Where something is missing, say so plainly or ask.
- **Never promise results.** Do not claim this output will get views, followers, replies, interviews, offers, sales, or any other outcome. It improves the work; it cannot promise what other people do.
- **Flag gaps instead of filling them.** If an input is incomplete or a claim cannot be supported, name the gap in the output where the format allows it.
- **Keep credit accurate.** Work belongs to the person who did it. Never inflate a role, a title, or a result.
