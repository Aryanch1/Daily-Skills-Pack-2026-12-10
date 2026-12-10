---
name: Daily Skills Help
description: Lists every command in the 2026-12-10 fifty skill pack, grouped by its five themes, with a one line description of each, so the user can find the right skill fast. Use when the user asks what is in today's pack, wants the full list, or cannot remember a command name.
author: Aryanmouli Cherupalli
---

# Daily Skills Help

Author: Aryanmouli Cherupalli

Fifty skills are only useful if the user can find the right one in seconds. This help skill is the pack's index: all fifty commands grouped by theme, each with one plain line on what it does, plus how to ask any individual skill for its own help.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/daily-skills-help`
- `/daily-skills-help` followed by the details the skill needs

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Show me today's skills"
- "List all 50 skills"
- "What is in the daily skills pack"
- "Which skill does captions"

**Help style** — say any of these to hear what this skill does, without running it:

- "/daily-skills-help help"
- "What does /daily-skills-help do?"
- "Explain the Daily Skills Help skill"

When the help style is used, describe this skill in three to five plain lines — what it takes in, what it gives back, and its main honesty rule — and stop. Do not run the workflow.

If the user triggers the skill but leaves out a required input, ask for the missing pieces in one short message, and wait. Never invent what they did not give.

## What you give it

1. **What the user wants (optional):** the full list, one theme only, or the skill for a named job. With no detail, give the full grouped list.

## Workflow

Follow these steps in order.

1. If the user names a job (for example 'captions' or 'pricing'), answer with the one matching command and its one line description first, then offer the full list.
2. If the user names a theme, give that theme's group only, complete.
3. Otherwise give the full list in the exact output format: five theme groups, every command, one line each.
4. Close with the help line: typing any command on its own, or asking 'what does this skill do', explains that skill.
5. Never add a skill that is not in the pack list, and never drop one. The list is fixed at fifty.

## Output format

Produce the output in exactly this structure:

```
TODAY'S 50 SKILLS — 2026-12-10 PACK

TEEN EDIT LAB (10)
- /grade-pro — Cinematic color grade for flat footage, step by step for your editing app.
- /velocity-edit — Velocity edit and speed ramp plan for a clip.
- /film-look — Retro film look recipe for modern footage.
- /photo-pop — Photo fix and aesthetic preset builder.
- /fan-edit — Fan edit and lyric edit planner.
- /edit-help — Help index for the Teen Edit Lab pack.
- /reel-hook-lab — Reel hooks that hold the first three seconds.
- /caption-pop — Captions that pop on short videos.
- /transition-lab — Transition plans between clips.
- /trend-radar — Spots trends in your niche worth riding.

DEVELOPER TOOLS (10)
- /debug-detective — Tracks a bug down from its symptoms and error text.
- /api-doc-writer — API documentation from endpoints and examples you give.
- /git-commit-craft — Clean commit messages from what changed.
- /sql-helper — SQL queries from a plain words request and your schema.
- /regex-builder — Regular expressions built and explained piece by piece.
- /error-explainer — Error messages explained in plain words with next steps.
- /refactor-planner — A safe, step by step refactor plan for messy code.
- /test-case-writer — Test cases from a function or feature description.
- /docker-helper — Docker files and commands explained and drafted.
- /linux-coach — Linux commands taught through the task you name.

JOB HUNT (8)
- /cover-letter-craft — A cover letter from the job post and your real experience.
- /interview-story-bank — Your interview stories, organized by the question they answer.
- /portfolio-polish — A polish pass over a portfolio page or project entry.
- /job-post-decoder — A job post decoded: what it really asks and whether you fit.
- /follow-up-writer — Follow up messages after applications and interviews.
- /offer-comparator — Two offers compared on the facts you give.
- /resume-bullet-booster — Stronger resume bullets from your real work.
- /cold-email-craft — A short, honest cold email to a hiring contact.

EVERYDAY HELPERS (10)
- /meal-planner-simple — A week of meals from what you have, plus the missing items list.
- /grocery-list-smart — Recipes turned into one list grouped by store section.
- /travel-packer — A packing checklist from destination, days, weather and activities.
- /gift-finder — Gift ideas from the person, the occasion and your budget.
- /party-planner — A small party plan: theme, food, games, timeline, budget split.
- /home-organizer — A room by room declutter plan in small daily steps.
- /plant-care-reminder — A watering rhythm and care notes for your named plants.
- /pet-care-planner — A daily routine for your pet, matched to your day.
- /birthday-writer — Birthday wishes and short speeches in your chosen tone.
- /study-planner-simple — A realistic study timetable from subjects, exam date and hours.

SMALL BUSINESS (10)
- /shop-caption-writer — Product captions at three lengths in your shop's voice.
- /price-calculator — A selling price worked out from cost, margin and fees, math shown.
- /customer-reply-craft — Polite replies to price, delivery and complaint messages.
- /review-responder — Calm responses to good and bad reviews.
- /festival-offer-planner — A festival offer plan with poster words and messages.
- /product-desc-writer — Product descriptions from rough notes, benefits first.
- /whatsapp-broadcast-writer — Short broadcast messages for offers and updates.
- /business-name-finder — Name ideas by style, with checks to run yourself.
- /sales-day-summarizer — A day's rough sales notes turned into a clean summary.
- /invoice-note-writer — Payment reminders and thank you notes for invoices.

PACK TOOLS (2)
- /daily-skills-help — This list: all 50 commands of today's pack in one place.
- /code-review-quick — A ten minute code review: the 3 most important issues and fixes.

NEED ONE SKILL EXPLAINED?
- Type its command alone, or ask "what does this skill do", and that skill explains itself.
```

## Honesty rules

These rules override everything else in this skill.

- The list is fixed. Never add skills from other packs (interview prep and salary negotiation are not in this pack) and never present a skill as included when it is not.
- One line descriptions only. This skill indexes the pack; it does not do the other skills' jobs. If the user asks for the work itself, point them to the command and stop.
- Counts must stay honest: 10 + 10 + 8 + 10 + 10 + 2 = 50. If a group is ever short, say so rather than padding the list.
