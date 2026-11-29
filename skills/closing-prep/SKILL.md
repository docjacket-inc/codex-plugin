---
name: closing-prep
description: Walks the standard pre-closing checks against a DocJacket transaction and reports what is done, what needs attention and what is missing, so the TC arrives at closing day with no surprises. Produces a pre-closing report grouped by status (complete / needs attention / overdue) and offers to send follow-ups or create tasks for any gaps. Use when the TC asks for a closing-prep check, a pre-closing review, or what is still open before a deal closes.
license: MIT
---

<!--
docjacket-title: Run a pre-closing checklist for a transaction and surface what's missing or at risk
docjacket-tools: get_transaction_context review_deal_health get_deal_section find_contact_by_email send_document_request send_agent_followup create_tasks
docjacket-scopes: read draft
docjacket-version: 1.3.0
-->

# Closing Preparation

## When this fires

- The TC says "closing prep" / "pre-closing" / "final review" / "ready for closing?"
- A transaction has a closing date in the next 7 days
- The TC asks "what's left on [transaction]?" with a deal that's near closing

## The recipe

### Step 1 — Pull the deal state (one read, plus the header)

1. **`review_deal_health`** with the `transactionId` and `focus: "closing"` — the closing date and days to it, the open key dates due before it (each with its own overdue verdict), the tracked open contingencies, and the Documents Needed rows not received grouped by who owes them, plus what is wrong with the deal's dates, tasks, side and agents. It uses DocJacket's own overdue rule: report its findings, do not decide overdue from a date yourself
2. **`get_transaction_context`** with the `transactionId` — only for the header facts: address, parties, side, price, status
3. **`get_deal_section`** with `section: "documents_needed"` and `limit: 25` — only when the TC wants the full report or you need a received date (item 2 below): one item per row, each with `received`, `applies`, `executed`, its linked file and its due date

### Step 2 — Apply the pre-closing checklist

For each item below, report status using the `closing` block from step 1.

**What the block says.** `owedBy` lists the Documents Needed rows that are not received, grouped by who owes them (`unassigned` when the row names no one). A document in `owedBy` is not received. If `documentsTracked` is false the deal has no Documents Needed rows: say documents are **not tracked on this deal**, never "received" and never "missing". A document that is in no group and has a row is received or does not apply; one with no row at all is not tracked. `contingencies.none_tracked: true` means no contingency is tracked on the deal, never "all released". A `closing_date_missing` finding or a `closingDateNote` means there is no single closing date: say so and ask the TC. A `note` of `deal_already_closed` or `deal_cancelled` means the deal is finished: report that and stop; do not suggest closing it. Do not use `get_missing_documents` for this: it lists only rows that are missing, so a document nobody tracked never appears in it.

| # | Item | How to check |
|---:|---|---|
| 1 | **Closing Disclosure (CD) received** | The CD in `owedBy` means not received; otherwise its Documents Needed row, or "not tracked on this deal" if no row |
| 2 | **CD received in time before closing** | Show the CD row's `receivedDate` (from `get_deal_section`) beside the `closingDate` from step 1; leave the timing rule to the TC's brokerage and state forms |
| 3 | **Final walkthrough scheduled** | A key date in `datesBeforeClosing`, or a task referencing the walkthrough in `get_transaction_context` |
| 4 | **Wire instructions received and verified** | The wire-instructions row, if the deal has one, plus a task or note confirming verification — flag if unconfirmed |
| 5 | **Title commitment received** | The title commitment's Documents Needed row, or "not tracked on this deal" |
| 6 | **Contingencies** | `contingencies.items`: every item listed is still open. `none_tracked` means "no contingencies are tracked on this deal", never "all released" |
| 7 | **Loan approved / Clear to Close** (if financed) | A loan approval row, or a task |
| 8 | **Homeowner's insurance binder received** | The insurance row, or "not tracked on this deal" |
| 9 | **HOA transfer documents** (if applicable) | The HOA row, or "not tracked on this deal" |
| 10 | **Amendments / addenda all signed** | The row's `executed` flag; for a PDF, offer a signature review (see Compliance and signatures) |
| 11 | **Commission details confirmed** | Look for a related task |
| 12 | **Closing location and time confirmed** | A key date with time/location in `datesBeforeClosing`, plus a task |

### Step 3 — Group results by status

```
🎯 412 Oak St — Closing Friday 6/15 (3 days)

✅ Complete (5)
  • CD received 6/9 (closing is 6/15)
  • Title commitment received 5/30
  • Insurance binder received 6/8
  • Wire instructions received 6/10 (verified by phone per Casey's note)
  • Walkthrough scheduled Thu 6/13 at 5pm

⚠️ Needs Attention (3)
  • Buyer's HOA estoppel — requested 6/1, not received
    → Suggested: chase the HOA management company today
  • Loan commitment letter — verbal clear-to-close but no written letter
    → Suggested: ask the lender to send the CTC letter for the file
  • Contingencies — none are tracked on this deal, so I can't tell you any were released
    → Suggested: ask the TC whether any contingency is still open

❌ Overdue / Missing (1)
  • Property survey — was due 6/5, not received
    → Suggested: chase the title company today (overdue 6 days)
```

### Step 4 — Offer to act

Bundle related actions:

> _"Want me to send chases for the HOA estoppel + loan letter + survey? Three emails, one confirmation."_

On user yes, call:
- **`send_document_request`** for each missing-doc chase (one call per recipient — bundle items going to the same person into one email)
- **`send_agent_followup`** for non-doc-specific follow-ups (e.g. asking the agent about a contingency status)
- **`create_tasks`** for items the TC wants to track but not chase yet

Per `execution-workflow`, **one confirmation can authorize multiple bundled calls** — but only if the user saw every draft and clearly said yes to the bundle. If unclear, confirm each. Each email still gets its own preview and its own `confirm_email_send` call; an email that comes back `parked_for_review` is waiting for approval in DocJacket, not sent.

## Compliance and signatures

If the brokerage files deals in a compliance system (Dotloop, SkySlope, KW Command), offer the `compliance-filing` skill before closing: it prepares the deal for that system and can check signed PDFs for blank signature, initials and date lines.

## State-specific awareness

Different states have different required disclosures, addendum forms, and timing rules. The classifier + missing-docs baseline cover federal items (LBP for pre-1978 properties, CD timing, etc.); state-specific compliance is handled by per-state skill files in DocJacket's QA review system (see Phase 6.5 substrate).

Treat the checklist above as the universal floor. If the user's brokerage / state requires additional items, ask the user and remember them within the conversation.

## Don't do

- **Don't speculate about what's missing without checking the tools.** Read `owedBy` and the Documents Needed rows, not assumptions, and say "not tracked on this deal" for a document with no row.
- **Don't claim a contingency is released.** The `contingencies` block shows only contingencies a person tracked; `none_tracked` says none are tracked, not that all were released.
- **Don't bury done items.** Only call out completed items if they're compliance-relevant (CD timing) or the user asked for a full report.
- **Don't recommend actions that need a signature or wire transfer.** Users make those calls; you surface the gap.
- **Don't call `send_*` / `create_*` without an explicit user yes** — per `execution-workflow`. Bundle confirmations when sensible. Don't say an email is on its way unless `confirm_email_send` returned `queued`.
