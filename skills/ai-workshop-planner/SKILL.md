---
name: ai-workshop-planner
description: Plans an AI training workshop for a company from goals, audience, and timebox. Use when designing a team workshop, lunch-and-learn, or paid AI training session for a business.
---

# AI training workshop planner

## What this skill does

Builds a practical workshop plan companies can run or buy: outcomes, agenda, exercises, and follow-up.

## When to use it

- Scoping a paid AI training for a client company
- Planning an internal lunch-and-learn
- Turning "can you train our team on Claude / ChatGPT?" into a real agenda

## What I need from you

Ask for:

1. Company type and team roles in the room
2. Workshop goal (what people should do differently after)
3. Length (60, 90, 180 minutes, half day)
4. Tools available (Claude, ChatGPT, Copilot, and so on)
5. Experience level
6. Any sensitive constraints (no customer data in prompts, approved tools only)

Do not invent the client's internal tools or policies.

## Instructions

1. Write 3 measurable learning outcomes.
2. Build a timed agenda with teaching blocks and hands-on blocks.
3. For each exercise, list the prompt or task, the artifact people create, and how you debrief.
4. Add a pre-work note (optional, short).
5. Add a post-workshop follow-up plan for the next 7 days.
6. List risks (blank stares, tool access, oversharing data) and how you handle them.
7. If useful, include a simple pricing package outline for selling the workshop.

## Output format

```
# Workshop plan: [title]

## Audience and goal
...

## Learning outcomes
1. ...

## Timed agenda
| Time | Block | What happens |
| --- | --- | --- |
| ... | ... | ... |

## Exercises
### Exercise 1
- Task:
- Artifact:
- Debrief:

## Pre-work
- ...

## 7-day follow-up
- ...

## Risks and mitigations
- ...

## Optional offer package
- ...
```

## Style rules

- Practical over theoretical
- Role-relevant examples (sales, ops, support, founders)
- Clear timeboxes
- No buzzword soup

## Example

**User provides:**
> 90-minute workshop for a 12-person property management office. Goal: use Claude for tenant email drafts and maintenance update summaries. Beginners. No tenant personal data in prompts. Need a sellable outline.

**Skill produces:**
> Outcomes around safer prompting and two reusable workflows, a timed 90-minute agenda with two exercises, a data-safety risk note, a 7-day practice plan, and a simple offer package block.
