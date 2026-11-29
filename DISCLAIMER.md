# Disclaimer

The DocJacket plugin surfaces DocJacket transaction data inside Codex or ChatGPT. It does **not** provide legal, real-estate, lending, or compliance advice.

## What this plugin is

- A connection to your DocJacket organization's transactions, key dates, tasks, contacts, and document checklists.
- A skill library that helps your AI assistant look up what needs attention, create and update records, upload documents, and send emails or messages on your behalf after you confirm (where those tools require confirmation).

## What this plugin is NOT

- **Legal advice.** Real-estate transactions involve contractual obligations, state-specific disclosures, and licensure requirements that vary by jurisdiction. This plugin's output is data from your DocJacket account — interpret it with your own professional judgment or consult an attorney for legal questions.
- **A replacement for your broker, attorney, or compliance officer.** Sign-off authority for closings, contingency releases, and disclosure adequacy lives with licensed humans, not with this plugin.
- **An auto-executor.** Write and send tools run only with the access you grant on the DocJacket consent screen. Emails and messages are shown in full and go out only after you say yes, or they wait in a DocJacket review queue if your organization reviews assistant-written emails. Tasks, dates, contacts, documents, and similar records can be created or updated when those tools are called.

## Per-state coverage

The `get_missing_documents` tool's baseline (Purchase Agreement, Seller Disclosure, EM Receipt, Lead-Based Paint Disclosure, Wire Fraud Advisory) is intentionally universal — it does NOT cover state-specific requirements like California TDS / SPQ / Wood Destroying Pest report, Florida HOA Disclosure, Texas Seller's Disclosure, etc. Per-state customization lands as a future tool revision. The response from this tool always includes a `disclaimer` field flagging this scope.

## Liability

You are responsible for what your AI assistant does with DocJacket data. Audit the [Activity Log](https://app.docjacket.com/settings/ai-access/activity) regularly. Disconnect any assistant you no longer use in **Settings › AI Access**, and don't let anyone else sign in to DocJacket as you.

For support: support@docjacket.com.
