---
name: month-end-ar-review
description: Review accounts receivable in Streamlined at month end or any time. Use when the user asks for an AR review, aging summary, collections update, who owes the most, or which customers to chase.
---

# Month-end AR review

Builds a short AR report from the user's Streamlined account. It only reads. Nothing is sent to customers.

## Steps

1. Call `get_ar_aging` for the total owed, the overdue amount, unapplied credits, and each aging bucket.
2. Call `get_collections_report` (13 weeks unless the user asks for 26 or 52) for the collection rate, the usual rate, this week's estimate, the customers to follow up first, and customers who have gone quiet.
3. Call `list_invoices` with `states: ["overdue"]`, `sort_by: "open_balance"`, `sort_direction: "desc"` for the largest overdue invoices.
4. For the top three to five customers, call `get_customer` for their aging, payment history, and whether they pay by QuickPay (`paying_account.quick_pay_enabled`).

## Report

- Lead with the total owed and the overdue share, in the account's currency.
- Then the aging buckets, the collection rate against the usual rate, and this week's estimate.
- Then the customers to chase, each with what they owe, the oldest invoice, and how they usually pay.
- Note customers on QuickPay: their past-due invoices are charged automatically, so they rarely need a reminder.

Amounts from the tools are in cents next to a currency code. Show them as money (12345 USD is $123.45). Rates are fractions (0.25 is 25%).

## Reminders

If the user asks, draft a short, polite reminder for each customer to chase, naming the invoice numbers, amounts, and due dates. Show the drafts to the user. Don't send anything: there is no tool that emails a reminder, and the user sends them.
