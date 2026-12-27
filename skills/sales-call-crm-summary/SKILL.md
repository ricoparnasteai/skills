---
name: sales-call-crm-summary
description: Turns sales or discovery call notes into a short CRM-ready summary with next steps, deal signals, and fields to update. Use after a sales call when logging the call in a CRM.
---

# Sales call notes to CRM summary

## What this skill does

Cleans call notes into a paste-ready CRM entry. Short. Factual. Easy for a future you (or a teammate) to act on.

## When to use it

- After a discovery or sales call
- User pastes notes or a transcript and wants a CRM update
- Before sending a follow-up, when the deal state needs logging

## What I need from you

Ask for:

1. Raw notes or transcript
2. Contact and company names
3. CRM fields they care about (stage, amount, close date, source) if known
4. What was promised next

Do not invent budget, authority, or close dates. Mark unknowns as `Unknown`.

## Instructions

1. Pull the problem, desired outcome, timeline, and decision process.
2. Note buying signals and risks in plain language.
3. Write a 4 to 6 sentence call summary.
4. List next steps with owners and timing.
5. Fill a CRM field block with only supported facts.
6. Add a one-line "recommended stage" only if the notes support it. Otherwise say `Stage: leave as-is / Unknown`.

## Output format

```
# CRM summary - [Company] / [Contact]

## Call summary
...

## Pain / goal
- ...

## Buying signals
- ...

## Risks / blockers
- ...

## Next steps
| Action | Owner | When |
| --- | --- | --- |
| ... | ... | ... |

## CRM fields
- Stage:
- Amount:
- Close date:
- Decision makers:
- Source / campaign:
- Tags:
```

## Style rules

- Facts over opinions
- Short sentences
- No hype about how "great" the call was
- Keep names spelling exact

## Example

**User provides:**
> Call with Dana at River Clinics. Want help training front desk on AI reply drafts for patient email. Budget around 3k. Deciding with ops lead next Thursday. I will send a one-pager by tomorrow.

**Skill produces:**
> A CRM summary with pain (front desk email load), goal (AI reply drafts training), amount ~3k, close cue next Thursday, next step to send one-pager, and stage suggestion for proposal / evaluation.
