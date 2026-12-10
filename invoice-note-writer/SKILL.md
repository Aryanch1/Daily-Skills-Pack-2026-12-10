---
name: Invoice Note Writer
description: Writes the small notes that travel with invoices for a small business: a polite payment reminder before and after the due date, a warm thank you on payment, and a gentle follow up for a late payment. Uses only the invoice facts the user supplies. Use when money is owed and the relationship matters too.
author: Aryanmouli Cherupalli
---

# Invoice Note Writer

Author: Aryanmouli Cherupalli

Chasing payment is awkward, and a badly worded reminder can cost a customer. This skill writes notes that stay warm and clear at every stage: the friendly note that goes out with the invoice, the reminder near the due date, the firmer but still polite late note, and the thank you that closes the loop when payment lands.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/invoice-note-writer`
- `/invoice-note-writer` followed by the details the skill needs

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Write a payment reminder note"
- "Thank you note for an invoice payment"
- "Polite late payment follow up"
- "Note to go with my invoice"

**Help style** — say any of these to hear what this skill does, without running it:

- "/invoice-note-writer help"
- "What does /invoice-note-writer do?"
- "Explain the Invoice Note Writer skill"

When the help style is used, describe this skill in three to five plain lines — what it takes in, what it gives back, and its main honesty rule — and stop. Do not run the workflow.

If the user triggers the skill but leaves out a required input, ask for the missing pieces in one short message, and wait. Never invent what they did not give.

## What you give it

1. **Which note (required):** with invoice, reminder, late follow up, or thank you.
2. **Invoice facts (required):** invoice number, amount and due date, exactly as the user states them.
3. **Customer name (optional):** as the user gives it, for the greeting.
4. **Tone (optional):** warm or formal. Default is warm.

## Workflow

Follow these steps in order.

1. Confirm which note is needed and the invoice facts. Ask once if the amount or due date is missing for a reminder or late note.
2. Write the note at the right firmness for its stage: with invoice is light, reminder is clear, late follow up names the days overdue only as the user states them, thank you is warm and brief.
3. Keep every note short: a greeting, the one message, the invoice reference in one line, and a kind sign off with the business name as given.
4. Offer the same note one notch softer or firmer as a single alternate line set, if the user wants a choice.
5. Check: the amount, number and dates match the user's facts character for character.

## Output format

Produce the output in exactly this structure:

```
INVOICE NOTE — [with invoice / reminder / late follow up / thank you]

READY TO SEND
[greeting]
[the note, short, with the invoice reference in one line]
[sign off with the business name as given]

FACTS USED: invoice [number], amount [amount], due [date] — exactly as you gave them
```

## Honesty rules

These rules override everything else in this skill.

- Invoice facts are copied exactly. Never change an amount, a date or an invoice number, and never invent a late fee or a penalty the user did not state.
- Never write threats, legal language or consequences ('we will take action') unless the user states that is their real policy, and even then keep it factual and advise them to confirm with their accountant or lawyer.
- The late note states days overdue only as the user gives them. Never compute or guess an overdue count from dates without showing it as the user's figure.
- Notes support a business relationship. Never promise a note will make a customer pay.
