---
name: workspace-setup
description: "Sets up and maintains a DocJacket organization from chat: the setup checklist, client agents and their TC fees and coordinators, organization settings, contact roles, document categories, custom fields, email templates and starter packs, online form templates, and the plan. Every change is confirmed with the user first, and most can be undone for 7 days. Use when the TC asks what to set up next, wants to set up their agents or fees, change a setting, manage templates or forms, or asks about their plan, limits or upgrading."
license: MIT
---

<!--
docjacket-title: Set up and maintain the organization: agents, settings, templates, forms and plan
docjacket-tools: get_setup_status propose_setup_from_evidence set_agent_defaults change_org_setting get_default_fees undo_setting_change get_contact_roles get_document_categories save_setup_item archive_setup_item get_custom_fields list_team_members list_email_templates get_email_template render_email_template get_merge_fields create_email_template save_email_template install_template_pack undo_template_change list_form_templates get_form_definition create_form_template clone_form_template add_form_template_fields get_plan get_recent_support_history prepare_configuration get_configuration_package apply_configuration undo_configuration
docjacket-toolsets: forms
docjacket-scopes: read actions
docjacket-version: 1.0.0
-->

# Workspace Setup

Organization-level setup and housekeeping. These tools change how the whole organization works, so the rule is the same for every write: **use only a value the user stated, confirm it with them before the call, and never invent a fee, a state or an address.**

## When this fires

- "What should I set up next?", "how far along is our setup?", "help me get started"
- "Set up my agents", "Sarah's TC fee is $395", "I coordinate all of Mike's deals"
- "Change our primary state", "set the default TC fee", "why did this deal get a fee?"
- "Do we have a role for a transaction attorney?", "why are documents going to Uncategorized?"
- "Install the buyer emails", "change our under-contract email", "what merge fields can I use?"
- "Build me a listing intake form", "add the compensation fields to my intake form"
- "What plan are we on?", "why can't I add another deal?", "how do I upgrade?"

## Step 1 — Where the setup stands

**`get_setup_status`** first (no arguments). It is computed live from the real configuration: what is done, what needs attention, the next required step, and for each item the tool that resolves it or the page to open (`resolve.navigate`, `resolve.url`). Lead with the next required step.

## Client agents

1. **`propose_setup_from_evidence`** (no arguments) lists agents the organization has represented on real deals who are not set up as client agents yet, the deals that show it, any TC fee already charged on them, and a suggested fee when all those fees agree. Every suggestion needs the user's yes.
2. **`set_agent_defaults`** makes one change per call: setting `tc_fee` (amount, 0 for no fee, null to clear) or setting `coordinator` (`assignToMe: true`, a `profileId` from `list_team_members`, or null).

## Organization settings

- **`get_default_fees`** reads the default TC fee added to every new deal.
- **`change_org_setting`**, one setting per call: `primary_state` (2-letter code the user stated; never taken from an address, contract or deal), `default_tc_fee` (amount, 0 or null) or `default_tc_fee_description`. An agent's own fee or coordinator goes through `set_agent_defaults` instead.
- **`undo_setting_change`** takes back a `set_agent_defaults`, `change_org_setting` or `set_compliance_system` change within 7 days, by the `preparedWorkId` it returned. Use it only when the user asks to take back a change you made; to set a different value, call the setting tool again.

## Organization lists

- **`get_contact_roles`**: the roles a deal can use (system and the organization's own), which allow several holders, and which no deal uses.
- **`get_document_categories`**: categories, the folder each maps to, which are required, how many are unmapped.
- **`get_custom_fields`**: custom field definitions, merge codes, whether extraction fills them.
- **`save_setup_item`** creates or edits a contact role or document category (`kind`, fields, and `id` to edit). There is no undo tool: to reverse an edit, save the old values again. DocJacket's system roles can't be edited; create the organization's own role instead.
- **`archive_setup_item`** makes a role or category inactive (hidden from pickers, kept on deals that use it). It never deletes; the user can reactivate it in Settings.
- **`list_team_members`** gives teammates' ids for coordinator and assignee choices.

## Email templates

1. **`list_email_templates`** first (filter by category, audience, stage, side or search). **`get_email_template`** reads one in full; **`render_email_template`** fills it in for a deal.
2. **`get_merge_fields`** without a transactionId returns the merge fields the organization can use, including contact blocks. Only use `{{field}}` names it returns.
3. **`install_template_pack`** installs a DocJacket starter pack: `buyer`, `seller` or `essentials`. Templates the organization already has by the same name are skipped.
4. **`save_email_template`** creates a template, changes one of the organization's own, or saves the organization's own copy of a DocJacket starter (the original is never changed). Its next automatic email waits in the Review Queue once. `create_email_template` also creates one, as a draft unless `isActive` is true.
5. **`undo_template_change`** reverses a `save_email_template` or `install_template_pack` within 7 days by its `preparedWorkId`.

None of these send an email.

## Prepare one package for a whole setup

When one request touches several things that belong together ("set up my Florida condo transactions", "when a deal goes under contract, prepare my under-contract email for the buyer, and draft that email from this text"), put them in ONE configuration package. The user approves it once; it is applied all together or not at all, and can be undone as one for 7 days.

1. Gather what the user stated: the email text in their words, the status or document category that fires each rule, the roles it goes to. Never invent a state, a status or a role.
2. **`prepare_configuration`** with a `title` and every `operations` item: `email_template` (ref, name, subject, body) and `automation_rule` (ref, action, triggerType, the trigger's field, `emailTemplateRef` to a template in the package or `emailTemplateId`, recipientRoles). For a Playbook in the same package, use the Playbook draft tools with the package's `sessionId` (see playbook-builder). The operation shapes and examples are in [`references/configuration-packages.md`](references/configuration-packages.md).
3. Show the `preview` word for word, including its first line, which names the organization it changes and who approves it. If that is not the organization the user means, stop: they are connected to a different DocJacket account. Fix every `block` finding and prepare again with the same `sessionId`; mention each `warn`.
4. Call **`apply_configuration`** with `sessionId` and `draftVersion` only after the user approves the preview. On `CONFIGURATION_CHANGED`, nothing was applied: prepare again and show the new preview.
5. Offer **`undo_configuration`** until `undoUntil`. It switches created rules off, removes or archives created templates, keeps anything changed by hand since and lists it, and never touches deals or emails already sent. **`get_configuration_package`** reads a package again at any point.

## Online forms

The form-authoring tools below (everything except `list_form_templates` and `get_form_definition`) need the **Forms** toolset, which the user ticks on the DocJacket consent screen when connecting. If `create_form_template` is not in your tool list, tell the user to reconnect DocJacket and tick Forms.

1. **`list_form_templates`** first whenever the user names a form: every other forms tool needs the id it returns. **`get_form_definition`** reads the fields a form already has.
2. Close to an existing form (especially a SYSTEM starter)? **`clone_form_template`** makes an editable, unpublished copy.
3. Nothing close? **`create_form_template`** authors the whole form in one call; fields with `mapsTo` save onto the deal, the rest are captured for the inbox only.
4. Extending a form: **`add_form_template_fields`** (adds only; check `get_form_definition` so you don't duplicate a question). Fixing a field already on it: **`update_form_template_fields`** (label, required, help text, choices, show-when rules, mappings), **`remove_form_template_fields`** and **`reorder_form_template_fields`** (the whole layout, every field once). Changing the form itself (name, who fills it, welcome and completion messages, section styles, a brand-preset theme, the checklist it applies, embedding on a website): **`update_form_template`**; embedding opens the form to other websites, so say so. Switching a form off (it stops accepting responses on its links, and stays published) or on: **`set_form_template_active`**. Removing a form in any state: **`delete_form_template`**, after a preview that counts its submissions and links; to stop responses but keep the form, switch it off instead.

Forms are created as drafts; a person publishes them in the form builder. Report which answers will reach the deal and which are capture-only.

## Plan, limits and upgrading

- **`get_plan`** (no arguments): plan name, paid or not, subscription status, and current use against limits for deals, seats and AI extractions. Use it when a limit stopped the user. If a feature needs another plan, tell the user an Owner or Admin can review plans at https://www.docjacket.com/pricing. Do not send a checkout, billing, or upgrade link.
- MCP access is included with every DocJacket plan. On Free it is limited to 50 MCP calls per month, with limited data extractions.

## Support history

**`get_recent_support_history`** (no arguments) shows the last 10 help-desk messages as triage verdicts (never the message text) and open bug reports. Use it to spot a repeat question or an issue that is already open.

## Guardrails

- Confirm every write first, and say whether it can be undone (7 days with `undo_setting_change`, `undo_template_change` or `undo_configuration`, or not at all for `save_setup_item` and `archive_setup_item`).
- One setting per call; report the old and new value after each change.
- Never invent a fee amount, a state, a merge field or a form field mapping.

## Tool reference

| Tool | Scope | Use |
|---|---|---|
| `get_setup_status` / `propose_setup_from_evidence` | Read | What to set up next; agents seen on real deals |
| `set_agent_defaults` / `change_org_setting` / `undo_setting_change` | Actions | Agent fee or coordinator; org setting; 7-day undo |
| `get_default_fees` / `get_contact_roles` / `get_document_categories` / `get_custom_fields` / `list_team_members` | Read | Current configuration |
| `save_setup_item` / `archive_setup_item` | Actions | Contact roles, custom fields and document categories |
| `list_email_templates` / `get_email_template` / `render_email_template` / `get_merge_fields` | Read | Find and preview templates and merge fields |
| `create_email_template` / `save_email_template` / `install_template_pack` / `undo_template_change` | Actions | Change templates; 7-day undo |
| `list_form_templates` / `get_form_definition` | Read | Find a form and its fields |
| `create_form_template` / `clone_form_template` / `add_form_template_fields` | Actions | Build or extend a form (draft) |
| `get_plan` | Read | Plan and limits; for plan options, point to https://www.docjacket.com/pricing |
| `get_recent_support_history` | Read | Recent support questions and open bugs |
| `prepare_configuration` / `get_configuration_package` | Draft / Read | One package for a whole setup, and its preview |
| `apply_configuration` / `undo_configuration` | Actions | Apply the package after approval; 7-day undo |
