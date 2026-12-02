---
name: who-changed-this
description: Find who changed an invoice, customer, payment, or setting in Streamlined, and when. Use when the user asks who edited, voided, issued, or deleted something, what an AI assistant did, or what a team member did on a day.
---

# Who changed this?

Answers from the Streamlined audit log. It only reads. The audit log needs the **Settings** permission; without it, `list_audit_logs` refuses, so tell the user to ask a teammate who has it.

## Steps

1. Find the record's uuid:
   - An invoice: `get_invoice` with its invoice number, or `list_invoices` with `query`.
   - A customer: `search_customers`.
   - A payment or note: `list_transactions`.
2. Call `list_audit_logs` with `resource_type` (`invoice`, `customer`, `customer_group`, `transaction`, or `draft_invoice`) and `resource` (the uuid). Give both or neither.
3. To narrow down, add `date_from` and `date_to` (YYYY-MM-DD), `user_email` for one team member, or `auth_method: "ai_app"` for what AI assistants did (`api_key` for changes through the API).

## Answer

- List the changes newest first: when (in the merchant's local time), who, what, and how they signed in.
- Rows made by an AI assistant show which one, such as "via Claude". Rows made through the API show "via API".
- If nothing matches, say so, and suggest widening the dates or checking a related record (for example the customer instead of the invoice).
