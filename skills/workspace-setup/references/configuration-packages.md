# Configuration packages: operation shapes

`prepare_configuration` takes a `title` and an `operations` list. Each call carries the whole set of email templates and Automation Rules; anything left out is removed from the package. Every operation has a `kind` and a `ref` that is unique in the package (letters, digits, `_` or `-`, starting with a letter, at most 40).

## email_template

A new template for the organization's library. Its first automatic send waits in the Review queue.

| Field | Required | Notes |
|---|---|---|
| `name` | yes | Must be new to the library. If the library has it, use that template's id in the rule instead. |
| `subject` | yes | Starts `{{property_full_address}} - ` and then says what the email is for. |
| `body` | yes | The user's own words. Merge fields only from `get_merge_fields`. |
| `category` | no | Omit for the default. |

## automation_rule

An organization-wide rule. It prepares the email and holds it in the Review queue; a package can never make a rule that sends by itself, email a typed address, act on one deal or delete a rule.

| Field | Required | Notes |
|---|---|---|
| `action` | yes | `create`, or `update` with `ruleId` from `explain_automation`. |
| `triggerType` | yes | `stage_entered`, `task_completed` or `document_filed`. |
| `triggerStatusName` | stage_entered | One of the organization's deal statuses, e.g. `Under Contract`. |
| `triggerTaskTemplateId` | task_completed | A task-library task id. A Playbook task drafted in the package can't be used. |
| `documentCategory` | document_filed | One of the organization's document categories. |
| `emailTemplateRef` or `emailTemplateId` | one of them | The ref of an `email_template` operation in this package, or an existing template's id from `list_email_templates`. |
| `recipientRoles` | yes | Contact roles on the deal, e.g. `Buyer`, `Buyer's Agent`. Roles only. |

## Example

```json
{
  "title": "Under-contract email for buyers",
  "operations": [
    { "kind": "email_template", "ref": "t1", "name": "Under contract - buyer",
      "subject": "{{property_full_address}} - You're under contract",
      "body": "Hi {{buyer_first_name}}, great news: we're under contract." },
    { "kind": "automation_rule", "ref": "r1", "action": "create",
      "triggerType": "stage_entered", "triggerStatusName": "Under Contract",
      "emailTemplateRef": "t1", "recipientRoles": ["Buyer", "Buyer's Agent"] }
  ]
}
```

## What blocks a package

- A template name the library already has, or two templates in the package with one name.
- A rule identical to one that is already on (same trigger, email and roles).
- A ref that names nothing in the package.
- A value the organization does not have (a status, category or role); the finding lists the allowed values.
- More than 500 items: split the setup into one package per Playbook.

A Playbook with the same name, state and side as an existing one is a warning, not a block.

## After apply

`apply_configuration` returns `undoUntil`. `undo_configuration` switches created rules off (never deletes them), puts changed rules back, deletes a created template nothing uses and archives one a deal already used, and removes or archives a created Playbook. Anything changed by hand since is kept and listed. Emails already sent stay sent, and drafts already in the Review queue stay there.
