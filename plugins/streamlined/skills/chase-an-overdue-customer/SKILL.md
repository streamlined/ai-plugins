---
name: chase-an-overdue-customer
description: Follow up with a customer whose invoices are overdue in Streamlined. Use when the user asks why a customer hasn't paid, wants to chase or nudge them, or needs payment details or a confirmation letter to send them.
---

# Chase an overdue customer

Gathers what the user needs to follow up, then helps them reach out. Only the QuickPay invite emails the customer, so confirm it first.

## 1. The picture

- `search_customers`, then `get_customer`: what they owe by age, how they usually pay (average days to pay, on-time rate, last payment), and whether they pay by QuickPay (`paying_account.quick_pay_enabled`).
- `list_invoices` with `customer_uuid` and `status: "unpaid"`: each open invoice, its due date and what it owes. Add `include_group_invoices` for a group.
- `list_transactions` with `customer_uuid` for recent payments, in case one is waiting to be applied.

Summarize: total overdue, the oldest invoice, and whether this is unusual for them.

## 2. Before chasing

- A payment on file that's not on an invoice yet: suggest applying it first (the `apply-a-remittance` skill).
- On QuickPay: their past-due invoices are charged automatically, so check with the user before chasing.

## 3. Reach out

Offer what helps:
- **A reminder email** for the user to send: polite and short, naming each invoice number, amount, and due date. There's no tool that sends it.
- **How to pay:** `get_payment_instructions` for the bank transfer, wire, and check details.
- **A payment confirmation letter:** `get_payment_confirmation_letter`, a PDF the user can send to the customer's accounts payable team.
- **A QuickPay invite**, so future invoices are paid automatically. Confirm the customer and email with the user, then `send_quickpay_invite`.

Amounts from the tools are in cents next to a currency code. Show them as money.
