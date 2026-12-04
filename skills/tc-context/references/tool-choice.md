# Which DocJacket tool, and in what order

The tool descriptions say what each tool does, takes and returns. This reference holds the guidance that goes with them: which tool fits which request, what to read first, and where the user's yes is needed. Read it with `get_procedure` and the name `tool-choice`.

Rules that hold everywhere:

- Read before you write. Take ids from the read tool named below, never guess one.
- Every write waits for the user's yes in chat. A tool that returns a preview and a confirmToken or confirmCode on its first call changes or sends nothing until you call it again with that token, after the user has seen the preview and said yes.
- On `parked_for_review` an email waits in DocJacket's review queue: say it is awaiting approval, never that it was sent. On `awaiting_confirmation`, show the complete email (recipients, subject, full body, attachments) and call `confirm_email_send` with the confirmCode only on an explicit yes, or with decision `discard` on a no.
- After a change, tell the user what changed and offer the undo and link from the result's change object.
- Never infer a deal's state, status or outcome from an address, email or document; use what the user said or the deal records.

## General: context, approval, changes and undo

- Writes that run on the first call (apply_playbook, cancel_reminder, create_tasks, create_transaction, delete_tasks, complete_task, reassign_task, reschedule_task, update_key_date, update_reminder, update_task, manage_key_date, manage_deal_contact, restore_deal, set_key_date_outcome, undo_playbook): confirm with the user in chat before calling. The chat is the approval gate.
- `get_working_context`: call it once at the start of a session, before the first change, and use member.today and member.timeZone for every date you work out. For the organization's settings use get_organization_summary; for plan limits use get_plan.
- `get_transaction_context`: prefer it over orchestrating get_transaction + get_contacts + get_key_dates + get_open_tasks yourself.
- `undo_change` / `undo_task_outcome` / `undo_task_deletion`: use only when the user asks to take back that change. A Playbook apply is undone with undo_playbook, organization settings with undo_setting_change, email templates with undo_template_change; a date changed with update_key_date is not undone by undo_change.
- `undo_task_outcome`: if the call reopened completed tasks, complete them again with set_task_outcome.
- `mcp_health_check`: Call it first when integrating, or when a tool call surprises you with an auth or scope error.
- `mcp_catalog`: Use it with no query when planning a workflow that touches more than a couple of tools. Pass a `query` when you are unsure which tool or procedure fits, or for a state's reviewed rule with no deal open; open what it points to (get_procedure with the returned name, or the skill:// file) before answering, and quote the rule id and version.
- `search_transactions`: Use it when the user asks which deals match a query, or as the first step to find the transactionId before calling other tools.
- `search_transaction_context`: Use it to answer a specific question about a deal without fetching the full context packet (get_transaction_context).
- `get_plan`: Use it when the person asks what plan they are on or why a limit stopped them. It does not list deals or team members (list_active_transactions, list_team_members).
- `get_report`: Use it for questions such as how many deals closed last quarter, what is in the pipeline or how much TC income is owed; one call is enough. Never present a member's own tc_fees figure as the organization's. For refused reports (agent_production, contract_to_close, on_time_close_rate), say so and do not estimate them from other tools. For a list of deals matching a filter use search_deals, and for one deal call get_transaction_context.

## Daily review and cross-deal questions

- `get_next_required_actions`: use it for "what should I work on next?", "give me a TC briefing", "what's at risk?": one call returns everything, already prioritized. Raise limit (max 100) or pass transactionId when truncated. Pass rollup: true for a daily briefing so no per-deal calls are needed; for one deal's missing-document list use get_missing_documents.
- `get_open_tasks`: use for "what tasks do I have?", "what's open on the Johnson deal?", "what's overdue?", or whether a task is on the report or was sent to someone. Prefer get_key_dates for contract-level deadlines.
- `search_deals`: use it for a question about several deals at once (key date in a range, a given contact/lender/title company, status/side/type/state/assignee). With no status filter it covers open deals: pass statusType closed, cancelled, offer or any for others. For one deal's details call get_transaction_context, for its key dates get_key_dates; it also finds one deal by address.
- `get_deal_schedule`: use it to answer what is going out on a deal and what got stuck; view all adds sent and cancelled. Not for reading an email body or changing anything; get_reminders, get_deal_section and the change tools stay as they are.
- `get_upcoming_key_dates`: Use when the user asks "what's due this week?", "what's on the calendar?" or "what's coming up?"; much faster than calling get_key_dates per transaction. For overdue items use get_next_required_actions. When truncated, read hint, then pass offset or lower horizonDays.
- `list_deal_playbooks`: Use for "which transactions do not have a Playbook set up?" (onlyMissing true) or "which Playbook is each deal using?". For one deal call get_playbook with its transactionId; for how many deals use each Playbook, list_playbooks.
- `list_earnest_money`: Use for "do we have all the EMD for all transactions?" or "which deals are missing their earnest money?" (status not_received). For one deal's dates call get_key_dates; to record a receipt use set_key_date_outcome.
- `list_open_contingencies`: Use when the user asks "what contingencies are still open?", "is the inspection contingency satisfied?", or to check before sending a contingency-removal letter.

## One deal: reading and changing it

- review_deal_health: call it first whenever the user says something on a deal looks wrong, overdue, duplicated, missing or stuck, and before explaining any date, badge or task on that deal, or why a person is on the deal or shown as its agent. Do not use it to list every key date or task (get_key_dates / get_open_tasks), for documents, or across deals (get_upcoming_key_dates).
- `get_key_dates`: use when the user asks "what's the deadline for X?" or "is the inspection contingency past due?"; never decide overdue from the date yourself. Prefer get_transaction if you also need party/price/address context, and review_deal_health when something on the deal looks wrong.
- `get_transaction_knowledge`: use before explaining WHY a date exists, or when asked what a deadline means.
- `set_key_date_outcome`: use when the user says a deadline was met, waived or does not apply, or wants a closed date reopened; take keyDateId from review_deal_health or get_key_dates. Do not use it to change a date (call update_key_date), and never on a contract-start date such as Effective Date or Contract Date. Confirm with the user first.
- `manage_key_date`: to move a date use update_key_date; to complete, waive or reopen one use set_key_date_outcome. Confirm with the user first.
- `update_key_date`: confirm with the user first.
- `update_deal`: use it only for a value the user gave or confirmed; read the current values with get_transaction_context and custom field ids with get_custom_fields first. Do not use it for key dates or the closing date (call update_key_date), the deal's status, close out or archive, who is on the deal (manage_deal_contact), the TC fee or portal settings; never infer a property's state.
- `change_deal_status`: read the statuses and what each would do with get_deal_section section status first. Closing out or cancelling cannot be undone: show the user what the first call says would end, and call again with the confirmCode only after they agree. Archiving (action archive) works the same way over MCP; restore_deal brings an archived deal back. Do not use it for an archived deal (restore_deal) or to delete a deal, and never infer that a deal closed or fell through from an email or document without the user saying so.
- `restore_deal`: use it when the user wants an archived deal back, or before changing anything on an archived deal; take transactionId from the deal in context, or pass address. Do not use it on a deal that is not archived, and never to reopen a closed or cancelled deal (that is change_deal_status). Confirm with the user first.
- `get_deal_section`: use it when the user asks what was said, sent, scheduled, changed, agreed, billed or filed on a deal. For the deal's parties, key dates or tasks call get_transaction_context, get_key_dates or get_open_tasks.
- `manage_note`: take noteId from get_deal_section. Write only what the user asked you to record; never use it for the client portal note or a task's own notes field.
- `explain_automation`: use it when someone asks whether an email will send by itself, wait for review, or what will go out on a deal or Playbook. Do not use it for how automation works in general, or to change a rule.
- `get_reminders`: use it to find the reminderId before updating or cancelling a reminder.
- `find_transaction_by_property`: Use when the user names a property but you don't have the transaction ID. Prefer search_transactions when the user wants a paginated list (e.g. "show me all my Main Street deals"). If ambiguous is true, confirm the match with the user before acting.
- `get_transaction`: Use after search_transactions has resolved the transaction ID, or when the user references a specific deal. Prefer get_key_dates if the user is only asking about deadlines.
- `log_activity`: Use when you helped the user with something that doesn't fit the send_* / create_tasks / update_key_date tools (e.g. "log that you just called the lender and got verbal CTC confirmation"). The user must have asked you to log it; don't fabricate activity.
- `get_portal_link`: Use when the user asks "send the portal link to the buyer". On PORTAL_NOT_FOUND, tell the user to create a Buyer/Seller link in the DocJacket UI (creating links via the AI is a future feature).
- `send_key_date_invites` / `cancel_key_date_invites`: Show the preview to the user; only if they approve, call again with that confirmCode. On CONTENT_CHANGED, preview again.
- `create_deal_calendar_event`: Confirm the details with the user first (the event is created immediately). To invite deal contacts to key dates use send_key_date_invites.

## Tasks, reminders and Playbooks on a deal

- `create_tasks`: confirm with the user in chat BEFORE calling; to assign by name, call list_team_members for the id.
- `list_team_members`: use it to find a teammate's id before assigning a task by name. For "me", use the signed-in user's id, not this list.
- `reassign_task`: to assign to a teammate by name, call list_team_members first and pass the id as assigneeUserId. The user must have confirmed the assignee in chat before you call it.
- `reschedule_task`: the user must have confirmed the new date in chat before you call it.
- `update_task`: to complete, skip or reopen a task use set_task_outcome; to move the due date use reschedule_task; to change the assignee use reassign_task. Read current values with get_open_tasks (pass taskId for the status list) first. The user must have confirmed the change in chat.
- `set_task_outcome`: use it when the user says tasks are done, not needed, or were closed by mistake; take taskIds from get_open_tasks (status "closed" for closed tasks). Do not use it to rename, re-date, reassign or delete (update_task, reschedule_task, reassign_task, delete_tasks). For two or more tasks: show the user the first call's preview and, only after they say yes, call again with the same arguments plus confirmToken.
- `complete_task` / `set_task_outcome`: DocJacket sends or holds the emails linked to the task; never send them again. When completionEmailsHeld is true the held emails are never yours to send: show each with prepare_held_email_approval and call confirm_email_send only on an explicit yes, or discard it. For several tasks, a skip or a reopen use set_task_outcome, which offers a 7-day undo. The user must have confirmed completion in chat before complete_task.
- `delete_tasks`: the user must have confirmed deletion in chat. Get task ids from get_open_tasks; call once per transaction.
- `create_reminder`: use when the user says things like "remind the buyer's agent 2 days before EMD". Confirm timing and recipients with the user BEFORE calling. If the result is awaiting_confirmation, show the user the preview (who, when, subject and body, note) and only if they say yes call confirm_email_send with the confirmCode.
- `update_reminder` / `cancel_reminder`: confirm the change with the user in chat before calling.
- `preview_playbook`: call it before apply_playbook; get playbookId from list_playbooks or the deal's suggested Playbook.
- `apply_playbook`: the user must have approved this in chat before you call it; run preview_playbook first and show the counts. Replacing a deal's existing checklist: the user does it in DocJacket.
- `undo_playbook`: the user must have approved this in chat before you call it.
- `get_playbook`: use to answer "what's in our Colorado buyer Playbook?", "what playbook is this deal on?".
- `get_customer_process`: use for "what is our normal process for this?", "which checklist do we use for a Colorado buyer?", "how does this deal differ from our default?".

## Setting up a deal from a contract

- `create_transaction`: before calling, show the user the exact list you will create and get their confirmation (the deals are created immediately). To create a deal from a contract PDF, use the contract-intake ladder (server instructions / ContractIntakeGuidance.Ladder), not this tool.
- `add_key_dates_batch`: Useful at intake when the timeline was extracted or proposed. The user must have confirmed the timeline in chat; the tool runs immediately. To change an existing date use update_key_date. On a Cash deal, tell the user about the financing/appraisal dates returned in `warnings`.
- `apply_checklist`: Use after the user picks a template via list_checklist_templates (typical at contract intake, a new deal needs a checklist). The user must have confirmed the choice in chat; it runs immediately (chat is the approval gate).
- `list_checklist_templates`: Use as the first step when starting a new transaction: pick the matching template, then call apply_checklist.
- `apply_extraction`: Use after get_extraction_results returns status='complete' and the user has reviewed the extracted fields in chat; pass user-edited fields as overrides. Confirm with the user in chat BEFORE calling: the transaction is created immediately. Pin follow-up calls to the returned transactionId. If suggestedWorkflow comes back, let the user choose the Playbook.
- `approve_new_deal_proposal`: This creates a deal: before calling, show the user the proposal and get explicit confirmation and which side they represent. Pass createDuplicate: true only when the user explicitly agreed to a second deal at an address that already has one; pass fileAsHistorical only if the user chose. Afterwards call list_new_deal_intake to get the transactionId.
- `create_upload_link`: Use it only after the user has said they want to upload a contract, never to answer a "how do I get this into DocJacket" question (answer that in words; the other ways in, an email address or a direct upload, are in the server instructions). Tell the user to open the link and drop the PDF, then call get_upload_link_status (it waits on the server); extraction continues with get_extraction_results and apply_extraction.
- `get_upload_link_status`: On submitted, continue with get_extraction_results, show the user the fields, confirm, then apply_extraction. On failed, relay errorCode. On expired, create a new link. While waiting or uploading, call again straight away.
- `get_extraction_results`: Call after extract_existing_document, kick_off_extraction or upload_document_for_extraction starts a job. If status is still pending or processing, call it again straight away (no need to pause between calls). When complete, present fullResult to the user for review, then call apply_extraction. Stop after 10 minutes in total.
- `extract_existing_document`: The canonical intake path. Pass the documentId returned by list_documents; call get_extraction_results until complete, then apply_extraction.
- `kick_off_extraction`: Pass the uploadId from request_upload_url; call get_extraction_results until complete, then apply_extraction.
- `list_documents`: Use as the first step of contract intake when the user says "extract the contract I uploaded" or "process the file from this morning": find the document, then call extract_existing_document(documentId).
- `list_new_deal_intake`: Use after the user says they emailed or forwarded a contract. Poll no more than every 30 seconds.
- `get_intake_status`: Use when the user resumes an intake conversation on a new chat surface, after a follow-up tool call partially failed, or whenever you need to re-orient on what's done vs. what isn't for a transaction.
- `request_upload_url`: If the PUT fails with a network or DNS error, stop and use the email path (intake address) instead. After the PUT, call kick_off_extraction with the returned uploadId. (The ContractIntakeGuidance.Ladder was also embedded; it stays in the server instructions.)
- `upload_document_for_extraction`: LAST RESORT (bytes ride in chat context). After it returns an extractionJobId, call get_extraction_results (it waits on the server) until status='complete', then call apply_extraction. (Ladder removed from the description too.)
- `reject_new_deal_proposal`: Take proposal.actionId from list_new_deal_intake. Confirm with the user before calling.

## Matching email and the review queue

- `find_contact_by_email`: Use FIRST when matching an incoming email to a transaction (it's the definitive match). Fall back to search_transactions only if no contact matches. On an empty result, ask the user which deal the email belongs to.
- `list_active_transactions`: The foundational inbox-triage tool: call it once at the start of a triage session (include_parties=true when matching incoming emails to deals) and cache the result for the conversation. When truncated, read hint, then pass offset or drop the expansions.
- `confirm_email_send`: Call this ONLY after you have shown the user the complete preview from the send/prepare/create_reminder call and they explicitly said yes. Use decision "discard" if the user says no. On CONTENT_CHANGED, preview again.
- `discard_held_email`: Call it only after the user says they do not want that email; show them the email with get_held_email first.
- `prepare_held_email_approval`: Lets the user approve a held email here instead of in DocJacket; pass the actionId from list_held_emails. On "awaiting_confirmation", show the user the COMPLETE email from preview (recipients, subject, full body, attachments, send time); only if they explicitly say yes, call confirm_email_send with confirmCode (decision "discard" if they say no).
- `list_held_emails`: Use it when the user asks what is waiting, stuck or unsent, or before telling them an automatic email went out. Use get_held_email to read one in full and discard_held_email to remove one; to write a new email use a send_* tool. person_must_approve can only be released by a team member in DocJacket, never by an assistant.
- `get_held_email`: Use it to show the user a held email before they decide, or to check what happened to an email later. Use list_held_emails to find actionIds, and discard_held_email to remove one.

## Writing and sending email

- `send_email_to_agent`: Less-opinionated variant of send_agent_followup; use when the user describes the email intent plus a few talking points rather than a specific topic.
- send_* (SendToolReviewHelpers.OutcomeGuidance, shared by send_email_to_agent, send_client_update, send_document_request, send_agent_followup): On "parked_for_review", tell the user it is awaiting approval, never that it was sent. On "awaiting_confirmation", show the user the COMPLETE email from preview (recipients, subject, full body, attachments); only if they say yes, call confirm_email_send with confirmCode (or decision "discard" if they say no).
- `send_client_update`: Call get_transaction, get_contacts and get_key_dates first to gather context, then compose subject and body and call this tool.
- `send_agent_followup`: Use send_client_update for buyer/seller clients; use send_document_request to chase a missing document.
- send_client_update / send_document_request / send_agent_followup (old OutcomeGuidance): On "parked_for_review", tell the user it is awaiting approval, never that it was sent. On "awaiting_confirmation", show the user the COMPLETE email from preview (recipients, subject, full body, attachments); only if they say yes, call confirm_email_send with confirmCode (or decision "discard" if they say no).
- `list_email_templates`: Use it first when the user asks about a templated email, then call get_email_template for the full text or render_email_template to fill it in for a deal. Do not use it to read a template's body or to see a deal's values.
- `get_email_template`: Use it after list_email_templates to read a template before explaining or changing it, or directly by slug for a DocJacket starter. Do not use it to see how the template reads on a deal (call render_email_template) or to find templates (call list_email_templates).
- `get_merge_fields`: With a transactionId, use it to write an email without a template or to fix the gaps render_email_template reports. Use the catalog before writing {{field}} tokens so only fields that exist are used; call it before saying what a contact block includes; to leave a block line out, use the individual fields. Do not use the catalog to read a deal's values, and do not guess a field name that is not in it.
- `render_email_template`: Use it to show how a template reads on a real deal and before any send tool, which wants a finished subject and body; ask the user for fields the deal could not fill or pick another template. Do not use it to read the raw template (call get_email_template) or to look at a deal's field values (call get_merge_fields).
- `save_email_template`: Leave out templateId to create; pass a templateId from list_email_templates to change. Do not use it to send an email, change recipients or attachments, or for starter packs (call install_template_pack).
- `install_template_pack`: Use it when the user wants the starter emails; to write or change one template call save_email_template.
- `undo_template_change`: Use it only when the user asks to take back a change this assistant made; to change a template again, call save_email_template.

## Contacts

- `manage_deal_contact`: use it only after the user names the person and says they should not be in that seat, should hold another role, or should be the main one; take transactionContactId from review_deal_health, or pass contactId with currentRole. Do not use it to add someone (call add_contact_to_transaction), to change a team member's own team role, or to rename a role. Confirm with the user first.
- `get_contacts`: Use when the user asks "who's the listing agent on X?", "what's the lender's email?", or to look up someone's contact info before drafting an email.
- `create_contact_role`: Only create a role after add_contact_to_transaction's ROLE_NOT_FOUND confirms nothing existing fits and the user has agreed to add a new role. On SIMILAR_ROLES_EXIST, use one of the near-matches; re-emit with ignoreSimilar=true only if the user confirms the role is distinct. To edit or archive a role, or to get a 7-day undo, use save_setup_item.
- `search_contacts`: Use when the TC asks "do we have a contact for X", "look up the lender at Y", or to find a contact before linking them to a transaction. For exact-email matches from inbound mail, prefer find_contact_by_email.
- `create_contact`: Use after search_contacts confirms no match; follow with add_contact_to_transaction to link the new contact to a deal.
- `add_contact_to_transaction`: Use after search_contacts / find_contact_by_email / create_contact produced a contactId and search_transactions / find_transaction_by_property produced a transactionId. To make someone already on the deal primary for a role, or to change or remove their role, use manage_deal_contact.
- `update_contact`: Use search_contacts first to find the contactId. To add to existing notes, read them with search_contacts (contactId), merge the text yourself and send the combined result.
- `search_agents`: Use it whenever the user names an agent that propose_setup_from_evidence did not list, before saying the agent was not found. To search every contact (lenders, title companies) call search_contacts.

## Documents and signature review

- `manage_document`: read the files, folders and ids with get_deal_section section documents first, and categories with get_document_categories. Do not use it to upload, extract, share, send for signature, or change what the client portal shows.
- `manage_document_checklist`: read the rows and ids with get_deal_section section documents_needed and the deal's files with section documents first. Do not use it to upload, rename or remove a document (manage_document), add or remove a row, or send a document request.
- `get_missing_documents`: use when the user asks "what docs are we still waiting on?", "what's missing on this deal?", or before sending a closing-week summary. A non-purchase deal with no configured set returns nothing: apply a document set or Playbook for coverage.
- `classify_document`: Use this before proposing a file action so the TC can confirm the type. For compliance-sensitive types (closing_statement, title_commitment, wire instructions), ALWAYS ask the TC to confirm even when confidence is high.
- `review_signatures`: Tell the user a new review costs money and, only after they say yes, call again with the same arguments plus confirmToken. Do not use it for a document that is not a signed or partly signed form, and do not call it again to refresh a result.
- `get_signature_review`: Poll it every 20 to 30 seconds while the status is queued or running. To start a review use review_signatures.

## Filing with the brokerage compliance system

- `get_compliance_system`: Call it before filing or exporting a deal to the brokerage, and before asking the user which system they use. It is also the first step when the user asks to change the compliance system for a deal (a wrong one was picked): read it, then save the new value with set_compliance_system. When duplicates is not empty, another company has almost the same name and a different system; ask the user which one is the agent's brokerage before saving. When status is not_set or conflict, ask the user and save their answer with set_compliance_system; never save DocJacket's suggestion without asking. Do not use it to look up logins or passwords.
- prepare_compliance_handoff: Call it when the user asks to enter, file or set up a deal in the brokerage's system. On system_not_set, ask the user and save the answer with set_compliance_system. Do not use it for deadlines (get_key_dates).
- `set_compliance_system`: Ask the user first and save only the answer they give; never save a suggestion from get_compliance_system on your own. Save it on the agent unless the user says the whole brokerage uses it.
- `get_document_file`: Use the documentId values from prepare_compliance_handoff or list_documents, and upload the file into the folder or checklist item the packet names. Do not use it to read or summarise a document's contents.
- `send_compliance_documents`: This sends real email: confirm with the user which documents go and to which address before calling. Use it after get_compliance_system says the deal's system is Dotloop or SkySlope; do not use it for any other recipient or system. For dotloop each folder of a loop has its own address and the user must give it to you; never invent or guess an address. On parked_for_review tell the user it is awaiting approval; on awaiting_confirmation show the user the preview and, only if they say yes, call confirm_email_send with that code.

## Workspace setup, online forms and organization reads

- The form-authoring tools below (every form tool except `list_form_templates`, `get_form_definition`, `list_form_submissions`, `get_form_submission` and `list_form_links`) need the Forms toolset, ticked at consent. If one is missing from the tool list, the user reconnects DocJacket and ticks Forms.
- `create_email_template`: Call get_merge_fields to see which merge fields are available; subject and body are recommended. Test the template with render_email_template.
- `list_form_templates`: Use this first whenever the user names a form ("add these fields to my listing intake form", "what does my buyer intake collect"): every other forms tool needs a form id that only this tool finds by name. Then call get_form_definition for the full field list.
- `get_form_definition`: Read it before previewing a submission (to see what the form collected), before generating a share link (to confirm the right template), and before update_form_template / update_form_template_fields / remove_form_template_fields / reorder_form_template_fields (it shows every key and setting they take). Warn the user that SYSTEM forms cannot be edited.
- `clone_form_template`: When the user wants a form close to one that exists, especially a SYSTEM starter from list_form_templates, clone it; it is almost always less work than authoring from scratch. Extend the copy with add_form_template_fields. Prefer create_form_template only when nothing existing is close.
- `create_form_template`: Use when the user wants a new intake form built from a document, a checklist or a description ("build me a listing intake form from this agreement"). Check list_form_templates first: cloning a SYSTEM starter is usually less work. To publish or link in the same call, call preview_form (action 'create') with the same arguments first, show the user the result, ask, and pass the confirmToken. For a create_transaction form, save the person who fills it onto the deal (Buyer / BuyerEmail / BuyerPhone, or the Seller targets when they are selling); if the request does not say which, preview without the mapping and the preview will ask.
- `add_form_template_fields`: Use when the user wants an existing form extended. Find the form with list_form_templates and read it with get_form_definition first so you don't duplicate a question. To change, remove or reorder existing fields use update_form_template_fields, remove_form_template_fields or reorder_form_template_fields.
- `update_form_template_fields` / `remove_form_template_fields` / `reorder_form_template_fields` / `update_form_template`: Use when the user wants an existing form corrected ("make the budget field required", "drop the nickname field", "put Lender above the budget", "rename the form", "use the Rose Gold theme"). Read the form first with get_form_definition. To remove a field use remove_form_template_fields; to reorder, reorder_form_template_fields; for settings, update_form_template. When a removed field drives another field's showWhen, change those rules first or pass clearDependentRules: true. When turning embedding on or changing its allowed websites, tell the user it opens the form to those sites.
- `preview_form`: Call it before create_form_template with publish or link, publish_form, create_form_link, delete_draft_form or deactivate_form_link, passing action plus the exact arguments you will give the write. Show the user what it returns, ask its question, and call the write only after they say yes, with the same arguments and the confirmToken. Preview again after any change to the arguments.
- `publish_form`: Use it after the user has built or reviewed a draft and asked for it to be published; call preview_form (action 'publish') first, show the user, ask. Do not use it on a SYSTEM starter (clone it first).
- `create_form_link`: Use it when the user wants to send a form out. Call preview_form (action 'create_link') first, show the user who can fill it, the expiry and the cap, ask, and pass the confirmToken. Give the user the shareUrl exactly as written. For a form with upload or picker fields the preview also says what the link lets people do through them; show that too.
- `deactivate_form_link`: Use it when the user wants a shared form taken offline, or when a published form can't be deleted. Call preview_form (action 'deactivate_link') first, show the user, ask.
- `delete_draft_form`: Use it to undo a form you just created for the user, when they say they do not want it. Call preview_form (action 'delete_draft') first, show the user, ask. For a published form or one with a submission, the only option is deactivate_form_link or the form builder.
- `list_form_links`: Use to answer "what forms are outstanding on this deal?" or to find the public URL for a follow-up.
- `list_form_submissions`: Use for "did I get any form submissions today?" (no transactionId).
- `get_form_submission`: Use to review a submission before deciding to apply it; surface conflicts to the TC by name, those are explicit decisions, not auto-applies.
- `apply_configuration`: Call it only after the user has seen the preview and approved it; pass the draftVersion you showed them. If it refuses with CONFIGURATION_CHANGED, prepare the package again and show the new preview. Do not use it for a Playbook builder draft (commit_playbook_draft).
- `archive_setup_item`: Archiving is how to remove a custom field. To rename or change an item, use save_setup_item.
- `change_org_setting`: Show the user the before/after from the first call and, only after they say yes, call again with the same arguments plus confirmToken. Use it only for a value the user stated: never take a state from an address, contract or deal, and never invent a fee. For a client agent's own fee or coordinator call set_agent_defaults.
- `get_configuration_package`: Use it to show the user the package again before they approve it (show the preview word for word), to get the current draftVersion after apply_configuration answered STALE_DRAFT, or to report what an apply or undo did. Do not use it for a Playbook builder draft (get_draft) or to list Automation Rules (explain_automation).
- `prepare_configuration`: Use it whenever a setup touches more than one item. Show the preview to the user word for word. Add a Playbook to the same package with the Playbook draft tools, passing this sessionId. Do not use it for one deal, or to send anything. After the user approves the preview, call apply_configuration.
- `save_setup_item`: To reverse an edit, call save_setup_item again with the old values; to take back an item it created, archive it with archive_setup_item. Use archive_setup_item to remove an item. For a DocJacket system role, create the organization's own role. To set a custom field's value on one deal, use update_deal; to bring back a retired custom field, edit it with fields.isActive true.
- `set_agent_defaults`: Confirm with the user BEFORE calling, and never invent a fee amount.
- `set_coordinator_for_agents`: Use it when the user asks for the same coordinator on all or many agents; for one agent, or for a TC fee, use set_agent_defaults. Confirm with the user BEFORE calling.
- `save_automation_rule`: Call explain_automation for the existing rules and their ids, and list_email_templates for the email.
- `undo_configuration`: Call it only when the user asks to reverse the package. Do not use it for a Playbook builder draft (undo_playbook_setup) or after the window closes (change things in Settings).
- `undo_setting_change`: Use it only when the user asks to take back a change this assistant made; to set a different value, call set_agent_defaults (a client agent), change_org_setting (the organization) or set_compliance_system (a compliance system).
- `get_contact_roles`: Use for 'do we have a role for X?', 'why can't I add a second lender?', or before suggesting a role.
- `get_custom_fields`: Use for 'do we have a field for X?', 'what merge code is Y?', 'why isn't this field being extracted?', or to get the id that update_deal, save_setup_item and archive_setup_item take. To change a field use save_setup_item; to set its value on a deal use update_deal.
- `get_default_fees`: Use for 'what do we charge by default?', 'why did this deal get a fee?', or before suggesting a fee change.
- `get_document_categories`: Use for 'why are my documents going to Uncategorized?', 'which categories do we have?', or before suggesting a category change.
- `get_organization_summary`: Use before diagnosing any 'why does DocJacket do X for us?' question; most behaviour differences are a toggle on this account. To start a deal from a contract the user has, give them intake_addresses.new_deal.address to email it to. For the plan's limits and current use, who can subscribe and a checkout link, call get_plan. For "how is my workspace set up / what is missing or conflicting", call review_workspace_setup.
- `get_recent_support_history`: Use to spot a repeat question, to avoid filing a bug that is already open, or to see whether an earlier reply was sent.
- `get_setup_status`: Call it first when the user asks what to set up next, how far along they are, or to get started.
- `list_playbooks`: For a Playbook's items call get_playbook with its id, or get_customer_process. Use for 'which Playbooks do we have for Colorado?', 'why did my deal get this checklist?', or before suggesting one. Duplicates found through duplicate_group can be archived with archive_playbooks.
- `propose_setup_from_evidence`: Use it when the user wants to set up their agents, or after a first deal arrives. Every suggestion must be confirmed by the user before anything is changed.
- `review_workspace_setup`: Use it for "what's wrong with my setup?", "do I have duplicate templates?" or "what should I set up next?", and call it once before changing anything. Do not use it to see what will send on one deal or Playbook (call explain_automation) or for the next required setup step only (call get_setup_status).
- `explain_playbook_choice`: Use it for "why did this deal get this checklist?", "why wasn't anything applied?" or two Playbooks that matched equally, on one existing deal. It reads only; give its reason and its one suggested fix in plain words. For which Playbook a kind of deal would get before any deal, call simulate_playbook_selection.
- `list_clarifications`: Use it for "what is Sofia waiting on?", "which deal is that email about?" or before answering one of her questions. It reads only; each question lists its candidate deals with the evidence for and against. Its ids are what answer_clarification takes.
- `answer_clarification`: Use it only after the person has chosen which deal an email belongs to (or that it is about none, or about several). It answers one question from list_clarifications and links the email in the background; it never picks a deal for them. Say what you did in plain words.
- `simulate_playbook_selection`: Use it for "which Playbook would a deal get?", "why do new deals get the wrong checklist?" or to test Playbooks before live deals. It reads only; explain each flagged cell (ambiguous, gap, wildcardWinner) in plain words, and fix a tie or a wildcard in the Playbook builder.

## Building a Playbook

- `archive_playbooks`: Show the user the first call's statuses and, only after they say yes, call again with the same playbookIds plus confirmToken. Undo with undo_playbook_archive within 7 days; use restore_playbooks later.
- `commit_playbook_draft`: The user must have approved the draft in chat before you call it; show them get_draft first. Run validate_draft before committing. Pass the draftVersion you last read.
- `import_playbook_materials`: Use it right after start_playbook_draft when the user has an existing checklist to bring in; pass the text of the checklist and the template pack if they have one. Do not use it to edit one task or email (use the draft_* tools), to change an existing Playbook (improve mode), or without the user's own text. commit_playbook_draft needs the user's yes after they have seen get_draft.
- `restore_playbooks`: Show the statuses and only after the user says yes, call again with the same playbookIds plus confirmToken. Within 7 days of an archive, prefer undo_playbook_archive, which puts back exactly what that archive changed.
- `undo_playbook_archive`: Use it only when the user asks to take the archive back; after 7 days use restore_playbooks.
- `undo_playbook_setup`: The user must have confirmed the undo.
- Playbook draft tools (all) need the Playbook builder toolset, ticked at consent; if `start_playbook_draft` is missing from the tool list, the user reconnects DocJacket and ticks it. Pass the sessionId from start_playbook_draft; the draft is only committed by commit_playbook_draft.
- `draft_key_date`: Prefer a library key date (source library) when list_vocabulary has one.
- `draft_task`: Keep a task name the user wrote exactly and set nameIsVerbatim. To list checks under a task, add each check as its own task with subtaskOf set to that task's ref. Never put such a list in a description.
- `edit_tasks`: Use this instead of many draft_task calls when more than two existing tasks change the same way. A new task with a rule takes two calls, draft_task and then edit_tasks. If no condition in rule_conditions fits what the user asked for, say so in one sentence and suggest a Dropdown custom field added under Settings > Custom Fields, which a rule can then test; do not leave the condition in a note.
- `add_tasks`: Send each task's name exactly as the user wrote it, and only the other fields you have a reason to set. Use this instead of draft_task whenever more than two new tasks are added at once. At most 100 tasks per call; send more in a second call.
- `draft_finish`: Replacing an existing default is the user's choice on the review card, not yours.
- `list_vocabulary`: Use query to filter by a word.
- `propose_key_dates` / `propose_tasks` / `propose_task_emails`: Use these for bulk work instead of many draft_key_date / draft_task / draft_task_email calls.
- `draft_task_email`: Add timing to prepare it on a date relative to a key date instead of when the task is completed.
- `draft_email_template`: Merge fields: look one up by word in list_vocabulary (merge_fields) before using it. Then pass the ref as the template of a draft_task_email.
- `propose_document_list`: Use this first when the draft has no document list. When the Playbook has no side, it returns the list for each side to ask the user about.
- `read_playbook`: Use it before copy_tasks or copy_documents, and to answer which Playbook uses which list.
- `copy_tasks`: Never retype another Playbook's tasks with draft_task.
- `copy_documents`: Never retype another Playbook's lists with draft_document_list.

## Where ids and tokens come from

- confirm_email_send: confirms previews from send_client_update, send_agent_followup, send_email_to_agent, send_document_request, prepare_held_email_approval and create_reminder; after a "queued" answer, get_held_email with the actionId shows whether it was sent or failed.
- discard_held_email: the actionId comes from list_held_emails or get_held_email.
- approve_new_deal_proposal: proposal.actionId comes from list_new_deal_intake; the new transactionId appears there about a minute later.
- list_new_deal_intake: the intake address is get_organization_summary > intake_addresses.new_deal.
- create_upload_link / get_upload_link_status / extract_existing_document / kick_off_extraction / get_extraction_results: link status via get_upload_link_status; documentId from list_documents; uploadId from request_upload_url; jobs from extract_existing_document, kick_off_extraction or upload_document_for_extraction are read with get_extraction_results; the transaction is created only by apply_extraction.
- apply_checklist / list_checklist_templates: templateId comes from list_checklist_templates and is applied with apply_checklist.
- create_contact_role: the role is for use with add_contact_to_transaction.
- reject_new_deal_proposal: the actionId is proposal.actionId in list_new_deal_intake.
- request_upload_url: after the PUT, pass the uploadId to kick_off_extraction.
- upload_document_for_extraction: read the job with get_extraction_results until complete, then apply_extraction.
- prepare_held_email_approval: the confirmCode is confirmed with confirm_email_send.
- the form writes create_form_link, publish_form, delete_draft_form, deactivate_form_link and create_form_template (with publish/link) take the confirmToken from preview_form with the matching action; publishing alone gives no URL, create_form_link makes one.
- get_document_file takes documentId values from prepare_compliance_handoff or list_documents. set_compliance_system's change is undone with undo_setting_change within 7 days.
- search_agents returns the contactId that set_agent_defaults and search_contacts take; use search_agents when the user names an agent propose_setup_from_evidence did not list.
- review_signatures returns a runId; read the flags with get_signature_review (poll every 20 to 30 seconds while queued or running).
- archive_setup_item / save_setup_item take ids from get_contact_roles, get_document_categories or get_custom_fields; a created item is taken back with archive_setup_item. get_custom_fields ids are what update_deal, save_setup_item and archive_setup_item take.
- apply_configuration applies a package from prepare_configuration; get_configuration_package reports after apply_configuration answered STALE_DRAFT; an applied package is undone with undo_configuration.
- set_agent_defaults, set_coordinator_for_agents, change_org_setting and set_compliance_system changes are undone with undo_setting_change.
- save_automation_rule takes a rule id from explain_automation and a template id from list_email_templates.
- archive_playbooks and restore_playbooks take ids from list_playbooks (include_archived true for restore); undo an archive with undo_playbook_archive, later use restore_playbooks. list_playbooks returns counts; get_playbook or get_customer_process return a Playbook's contents.
- draft tools take the sessionId from start_playbook_draft or list_playbook_drafts; nothing is saved until commit_playbook_draft; undo a commit with undo_playbook_setup. Draft vocabulary lists come from list_vocabulary; copy_tasks takes names from read_playbook; a new task gets a condition rule with draft_task then edit_tasks; a drafted template is attached by passing its ref as the template of a draft_task_email.
- get_email_template / render_email_template take ids from list_email_templates; merge field keys come from get_merge_fields; template saves and pack installs are undone with undo_template_change; render_email_template reports the gaps get_merge_fields can fill.

<!-- docjacket-toolsets: forms playbook_builder -->
