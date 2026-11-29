---
name: email-intake
description: Starts a DocJacket deal by emailing the contract PDF to the organization's new-deal intake address from the user's own mailbox, then follows it until DocJacket shows the deal. Use when you have an email tool (a Gmail or Outlook connector) and the contract is already in the user's mail or files, and the user wants a deal created from it. Not for a contract the user can drop in an upload link or attach to chat (use contract-intake).
license: MIT
---

<!--
docjacket-title: Create a deal by emailing a contract PDF to the new-deal intake address
docjacket-tools: get_organization_summary list_new_deal_intake get_intake_status get_transaction approve_new_deal_proposal
docjacket-scopes: read actions
docjacket-version: 1.0.0
-->

# Email Intake

DocJacket reads a contract emailed to the organization's new-deal address and creates the deal. You send the email for the user; they approve it first.

## When to use it

Use it when you have an email tool and the contract PDF is already in the user's mail (send the original email on) or in files you can attach. Otherwise use `contract-intake`: the upload link needs no mailbox, and a PDF already in DocJacket needs no email at all.

## Steps

1. **Get the address.** Call `get_organization_summary` and read `intake_addresses.new_deal.address` and `intake_addresses.new_deal.enabled`. If `enabled` is false or there is no address, stop and tell the user; use the upload link instead. Never guess the address and never type one from memory.
2. **Ask the user to confirm before you send.** Show the address, the PDF (file name and the email it came from) and the mailbox it will go from. Wait for a clear yes. Never send without one, and a yes to something else is not a yes to this.
3. **Send from the user's own mailbox** with the PDF attached. Forwarding the original email is fine. Send to the intake address only: never send to any other address, and do not add anyone as cc or bcc. Keep the message plain; DocJacket reads the PDF, not the text.
4. **Follow it.** Poll `list_new_deal_intake` no more than every 30 seconds; reading takes 1 to 6 minutes. Match the email by sender, subject and `receivedAt`. `received` and `reading` mean it is still being read.
   - **Stop point:** if nothing matches after about 10 minutes (20 polls), stop polling and do not resend. Tell the user DocJacket has not shown that email to them. A member who is not an owner, admin or TC sees only emails they sent from their own DocJacket address, so mail sent from another mailbox, or with no PDF recognized, may never appear in their list. Ask them to have a team member check the Review Queue, or use the upload link (`contract-intake`).
5. **Report what it shows, and only that.** Do not say the deal is created until the item's outcome is `created` or `created_from_proposal` and it has a `transactionId`.
   - `created` or `created_from_proposal` (a proposal that was approved): read the deal with `get_intake_status` (and `get_transaction`) and tell the user what is set up and what is missing. Change nothing without their OK.
   - `linked`: the email was filed to an existing deal (`transactionId`); no new deal was made.
   - `proposed` or `limit_reached`: the deal is waiting in the Review Queue. Show the user the proposal and ask which side they represent. Call `approve_new_deal_proposal` only after their yes, or send them to the item's `review_url`. After approving, poll again for `created_from_proposal`.
   - Anything else (`no_pdf_attachment`, `extraction_skipped`, a rejected or expired proposal): say what `next_step` says. No deal was created; do not resend unless the user asks.

## Limits to tell the user

- PDF attachments only, and up to 15 emails per sender per 24 hours. At the cap, DocJacket keeps the email but does not read it.
- Mail from a sender who is not an active member of the organization lands in the Review Queue for a team member to approve. Say so before you send if the user's mailbox is not their DocJacket address.
- Mail providers cap attachments near 25 MB. DocJacket accepts up to about 35 MB of attachments in one email.

## Never

- Never send without the user's yes, and never send to anything but the intake address.
- Never claim the deal exists, or that the contract was read, before `list_new_deal_intake` says so.
- Never resend because it is slow; check the list first.
