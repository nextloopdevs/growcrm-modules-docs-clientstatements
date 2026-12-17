---
title: Emails
---

The Client Statements module sends one email: the statement email, with the statement PDF attached. This page
covers how to edit it and the variables you can use.

> New to Client Statements? Start with **[Getting started](/getting-started)** (what the module does,
> where to find it, permissions). Those concepts apply to everything below and are not repeated here.

## The statement email

| Sent to | Default subject | When it is sent |
|---|---|---|
| The chosen contact, or the client's account owner for bulk and auto-send | Statement of Account - {client_name} | A team member emails a statement, bulk email is used, or **[Auto-send](/auto-send)** runs. |

The default email says: "Please find attached your {statement_type} for {statement_period}. The balance due
is {balance_due}." It has a **View Statement** button and the date the link is available until.

The statement PDF is always attached.

## Editing the email

Go to **Settings → Client Statements → Email Template**. You can change:

- **Subject**
- **Email body**, in an HTML editor

The editor lists the **Template Variables** and the CRM's **General Variables** (such as
`{our_company_name}`, `{email_signature}` and `{email_footer}`). Click **Save Changes** to save. Both the
subject and the body are required.

## Variables

| Variable | Value |
|---|---|
| `{first_name}` | The recipient's first name. |
| `{last_name}` | The recipient's last name. |
| `{client_name}` | The client's company name. |
| `{statement_type}` | **Activity Statement** or **Open Items Statement**. |
| `{statement_period}` | The statement's dates, for example `01-11-2026 - 30-11-2026`, or `As at 17-12-2026` for open items. |
| `{balance_due}` | The balance when the statement was sent, for example `$370.00`, or `$50.00 (In Credit)`. |
| `{statement_url}` | The link to view the statement online. See **[Statement links](/statement-links)**. |
| `{link_expiry_date}` | The date the link stops working. |

Keep `{statement_url}` in the body if you want clients to be able to view the statement online. The PDF is
attached either way.

All emails are sent through the CRM's normal email settings. Statement emails are sent by the module's own
background process, which runs every minute and creates each PDF as it sends.
