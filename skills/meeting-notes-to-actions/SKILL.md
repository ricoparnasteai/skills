---
name: meeting-notes-to-actions
description: Turns messy meeting notes or a transcript into clear action items with owners, due dates, and open questions. Use after meetings, calls, or standups when the user wants next steps.
---

# Meeting notes to action items

## What this skill does

Cleans up rough notes and returns a short summary plus a usable action list.

## When to use it

- After a meeting, standup, or client call
- When the user pastes a transcript or bullet dump
- When they ask "what are the next steps?"

## What I need from you

Ask for anything missing:

1. The raw notes or transcript
2. Meeting date (if known)
3. Who was in the room (names and roles help)
4. Default due date rule if none were said (for example, end of week)

If an owner is unclear, mark it as `Owner: TBD` and list it under open questions. Do not invent owners.

## Instructions

1. Skim the notes for decisions, tasks, blockers, and questions.
2. Write a 3 to 5 bullet summary of what was decided.
3. Build an action table. One row per task.
4. Prefer verbs at the start of each task ("Send...", "Draft...", "Confirm...").
5. Separate open questions from actions.
6. If dates were vague ("next week"), keep the phrase and note it as approximate.

## Output format

```
# Meeting actions  -  [date or title]

## Summary
- ...

## Action items
| Action | Owner | Due | Notes |
| --- | --- | --- | --- |
| ... | ... | ... | ... |

## Open questions
- ...

## Decisions locked in
- ...
```

## Style rules

- No fluff summary paragraphs
- One action per row
- Keep the owner's name exactly as given
- If nothing was decided, say so plainly

## Example

**User provides:**
> Call with Sam and Priya. 12 March. Sam will send the brand kit by Friday. Priya to draft homepage copy next week. We agreed to drop the chat widget for launch. Still unsure who handles DNS.

**Skill produces:**
> Summary of brand kit, homepage copy, and chat widget decision. Actions for Sam (brand kit, Friday) and Priya (homepage copy, next week). Open question on DNS. Decision: no chat widget for launch.
