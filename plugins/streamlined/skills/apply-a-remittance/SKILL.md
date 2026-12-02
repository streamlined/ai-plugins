---
name: apply-a-remittance
description: Match a customer's payment to their invoices in Streamlined and apply it, from a remittance advice, email, or the user's notes. Use when the user says a customer paid, sends a remittance, or asks to apply, record, or match a payment.
---

# Apply a remittance

Matches a payment to invoices and applies it. This changes what customers owe, so confirm before applying. Needs **Read and write** access.

## 1. Read the remittance

Note the customer, the total paid, the date, and each invoice number with its amount. If the remittance lists none, ask the user which invoices it pays.

## 2. Find the payment

- If the payment already arrived in Streamlined (a bank transfer, wire, or lockbox check), find it with `list_transactions` (search by customer or amount), then `get_transaction`. Its `unapplied_amount` is what's left to apply.
- If the merchant got it outside Streamlined (a check they deposited, cash, a card taken elsewhere), it isn't there yet. You'll record it in step 4.

## 3. Match the invoices

Look up each invoice with `get_invoice` (by invoice number). Check that it belongs to this customer, or another customer in their group, and that it still owes at least the amount you'll apply.

The amounts must add up to the whole payment, and none can be more than its invoice owes. If they don't fit (a short payment, an overpayment, a deduction), stop and ask the user how to split it.

## 4. Confirm, then apply

Show the user a table: the payment, and each invoice with its amount, what it owes now, and what it will owe. Amounts are in cents next to a currency code. Show them as money.

On a yes:
- An existing payment: `apply_payment`.
- A payment made outside Streamlined: `record_payment`.

Set `notify_customer` only if the user asks to email the customer.

## 5. Check

Show what each invoice owes now, and `undo_until`. The apply is held for 15 minutes, and until then `undo_payment_application` reverses it. Ask the user to check now, because after that it's final. Undoing can leave an invoice past due, and if the customer pays by QuickPay, it's charged that night. Say so before undoing.
