# Streamlined for AI assistants

Connect Claude, ChatGPT, Cursor, and other AI assistants to [Streamlined](https://streamlinedpayments.com), then ask about your customers, invoices, and payments.

The assistant signs in as you, so it can only see and do what you can. With **Read and write** access it can also draft and issue invoices, record and apply payments, and send QuickPay invites. It checks with you before any change.

## Before you start

- Your company needs a paid Streamlined plan.
- Your company's AI assistant access must be on. A team member with **Settings** access manages it in **Settings > Integrations > AI assistants**.

## Connect

The server URL is:

```
https://mcp.streamlinedpayments.com/mcp
```

### Claude Code

Install the plugin. It connects the server and adds the skills below.

```
/plugin marketplace add streamlined/ai-plugins
/plugin install streamlined@streamlined
```

Then run `/mcp` and sign in to Streamlined.

### Claude, ChatGPT, Cursor, and others

Add a custom connector with the URL above, then sign in when the assistant asks. The [step-by-step guide](https://docs.streamlinedpayments.com/guides/ai-assistant-access) covers each assistant.

## Skills

| Skill | What it does |
|---|---|
| `month-end-ar-review` | Aging, collection rate, the largest overdue customers, and draft reminders for you to send. |
| `who-changed-this` | Who changed an invoice, customer, or payment, and when, from the audit log. |

Both only read.

## Help

- [Connect an AI assistant](https://help.streamlinedpayments.com/en/articles/18695850)
- [Manage AI assistants for your company](https://help.streamlinedpayments.com/en/articles/18705076)
- Questions: help@streamlinedpayments.com
