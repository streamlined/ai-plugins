---
name: bill-a-new-customer
description: Set up a new customer in Streamlined and send their first invoice, from an application or from scratch. Use when the user wants to onboard, approve, or add a customer and bill them, or invite them to QuickPay.
---

# Bill a new customer

Takes a customer from sign-up to their first invoice. Several steps email the customer or set who gets charged, so confirm each one. Needs **Read and write** access.

## 1. Find or add the customer

- **They applied:** `list_customer_applications`, then `get_customer_application`. Show the user the business, the contact, and whether they asked for net terms. On a yes, call `approve_customer_application` with the terms the user picks. Approving makes them a customer and emails nothing.
- **No application:** look for them first with `search_customers`, since there's no duplicate check. If they're new, confirm the details with the user and call `create_customer`.

## 2. Billing account (Scale plan and above)

If the customer is in a group whose invoices another member pays, ask the user whether to make one member its billing account with `set_billing_account`. That account's saved payment method is charged for the whole group's past-due invoices, so confirm first.

## 3. Draft the invoice

Find catalog items with `search_products`, then `create_draft_invoice`. Show the user the draft: the customer, each line, the total with its currency, the due date or terms, and the PO number. Change it until they're happy. For billing milestones, use `set_milestones`.

## 4. Issue

Issuing emails the invoice to the customer and can't be undone. Show the user the recipient, the total, and the due date. If the customer pays by QuickPay (`get_customer`, `paying_account.quick_pay_enabled`), warn that it's charged automatically once past due. On a yes, call `issue_invoice`.

## 5. QuickPay invite (optional)

Offer to invite the customer to QuickPay so they save a card or bank account. In a group with a billing account, invite the billing account. Confirm the customer and email with the user, then call `send_quickpay_invite`. It only sends to an email on file or at the customer's own domain.

Amounts from the tools are in cents next to a currency code. Show them as money.
