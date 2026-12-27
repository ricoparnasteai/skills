---
name: sop-from-transcript
description: Builds a step-by-step SOP from a screen recording or walkthrough transcript. Use when the user wants documentation, a checklist, or a standard operating procedure from how they (or a teammate) actually do a task.
---

# SOP writer from screen recording transcript

## What this skill does

Turns a spoken walkthrough into a clean SOP someone else can follow.

## When to use it

- User pastes a Loom or screen recording transcript
- They want an SOP, checklist, or training doc
- They say "document this process"

## What I need from you

Ask for:

1. The transcript
2. Process name
3. Who will follow the SOP (role)
4. Tools used (software names)
5. Any must-not-skip warnings

If steps are out of order in speech, reorder them into a sensible sequence and note assumptions.

## Instructions

1. Identify the start state and the done state.
2. Break the work into numbered steps. One action per step.
3. Call out clicks, fields, and decisions in plain language.
4. Add a short "Before you start" list (access, files, logins).
5. Add a "Done when" checklist at the end.
6. Put risks or common mistakes in a Warnings section.
7. Keep tool names exact.

## Output format

```
# SOP: [process name]

## Purpose
...

## Who this is for
...

## Before you start
- ...

## Steps
1. ...
2. ...

## Done when
- [ ] ...

## Warnings
- ...

## Notes
...
```

## Style rules

- Imperative voice ("Open...", "Click...", "Paste...")
- No transcript filler ("um", jokes) unless it teaches a real tip
- If a step is unclear, mark it with `CONFIRM:` instead of guessing

## Example

**User provides:**
> Transcript of Rico showing how he exports invoices from FreeAgent and drops the PDF in a client Drive folder. For a VA.

**Skill produces:**
> An SOP with login/access prerequisites, numbered export and upload steps, a done-when checklist, and a warning not to share the master Drive link publicly.
