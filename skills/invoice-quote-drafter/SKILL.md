---
name: invoice-quote-drafter
description: Drafts a clear quote or invoice from line items, rates, and client details. Use when pricing work, sending a quote, or writing a simple invoice before it goes into accounting software.
---

# Invoice and quote drafter

## What this skill does

Builds a clean quote or invoice you can paste into email or your billing tool.

## When to use it

- User needs a quote, estimate, or invoice draft
- They have line items and rates but not the wording
- They want a client-ready summary of costs

## What I need from you

Ask for:

1. Quote or invoice (which one)
2. Your business name and client name
3. Line items (description, quantity, rate)
4. Currency
5. Tax or VAT rules if any
6. Payment terms and due date
7. Invoice or quote number if they have one

Never invent tax rates, bank details, or legal entity info. Leave placeholders if missing.

## Instructions

1. Confirm whether this is a quote (offer) or invoice (payment request).
2. List each line item with qty, unit rate, and line total.
3. Show subtotal, tax if provided, and total.
4. Add payment terms in plain language.
5. For quotes, add validity (for example, 14 days) if the user wants it.
6. For invoices, include a due date and what to pay.
7. Double-check maths before you deliver.

## Output format

```
# [Quote|Invoice] [number]  -  [Client]

From: [your business]
To: [client]
Date: [date]
[Due date / Valid until]: ...

| Item | Qty | Rate | Amount |
| --- | --- | --- | --- |
| ... | ... | ... | ... |

Subtotal: ...
Tax: ...
Total due: ...

Payment terms: ...
Notes: ...
```

## Style rules

- Exact numbers, not rounded guesses
- Clear item names a client understands
- No legalese unless the user supplies it

## Example

**User provides:**
> Quote for Bright Desk Co. Brand refresh workshop 1 day at 750 GBP. Follow-up slide deck 4 hours at 85 GBP/hour. No VAT. Valid 14 days. Friendly note that travel outside London is extra.

**Skill produces:**
> A quote table with both lines, subtotal 1090 GBP, valid 14 days, and a short note about travel.
