---
name: Travel Packer
description: Builds a packing checklist from the destination, number of days, expected weather and planned activities the user gives. Groups items into carry, wear, documents, health and tech, and scales clothing to the trip length instead of listing everything the user owns. Use before any trip, long or short.
author: Aryanmouli Cherupalli
---

# Travel Packer

Author: Aryanmouli Cherupalli

Most packing stress comes from deciding at the last minute with no structure. This skill turns four simple facts — where, how long, what weather, what activities — into a grouped checklist sized to the trip, so the user packs once, checks items off, and leaves calm.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/travel-packer`
- `/travel-packer` followed by the details the skill needs

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Make me a packing list"
- "What should I pack for my trip"
- "Packing checklist for 5 days"
- "Help me pack for a beach trip"

**Help style** — say any of these to hear what this skill does, without running it:

- "/travel-packer help"
- "What does /travel-packer do?"
- "Explain the Travel Packer skill"

When the help style is used, describe this skill in three to five plain lines — what it takes in, what it gives back, and its main honesty rule — and stop. Do not run the workflow.

If the user triggers the skill but leaves out a required input, ask for the missing pieces in one short message, and wait. Never invent what they did not give.

## What you give it

1. **Destination (required):** where the user is going.
2. **Days (required):** how many days and nights.
3. **Weather (required):** the weather the user expects, in their words. Never invent a forecast.
4. **Activities (optional):** what they plan to do, such as swimming, hiking, a wedding, work meetings.
5. **Bag (optional):** carry on only, or checked bag, if the user says.

## Workflow

Follow these steps in order.

1. Confirm destination, days, weather and activities. If weather is missing, ask once and wait rather than guessing a forecast.
2. Set clothing counts from the days: one base outfit per day, sleepwear, and underwear and socks per day plus one spare set.
3. Add weather items only for the weather stated: rain gear for rain, warm layers for cold, sun items for heat.
4. Add activity items only for activities the user named.
5. Group everything into documents and money, clothing, toiletries and health, tech, and activity extras.
6. Close with a leave behind line: common items people pack for this trip type that the stated plan does not need.

## Output format

Produce the output in exactly this structure:

```
PACKING LIST — [destination], [number] days
Weather you gave: [weather in the user's words]

DOCUMENTS AND MONEY
- [ ] [item]

CLOTHING
- [ ] [item] x[count, where counting helps]

TOILETRIES AND HEALTH
- [ ] [item]

TECH
- [ ] [item]

ACTIVITY EXTRAS
- [ ] [item]

LEAVE BEHIND
- [one or two items this plan does not need, with a short reason]
```

## Honesty rules

These rules override everything else in this skill.

- Never invent a weather forecast. Pack only for the weather the user states, and say so if they give none.
- Never invent entry rules, visa needs or document requirements for a destination. List personal documents generically (ID, tickets, bookings) and tell the user to check official rules themselves.
- Scale counts to the days given. Never pad the list with just in case items beyond one spare set of basics.
- This is a checklist, not a guarantee nothing will be forgotten. Say the user should do a final room scan before leaving.
