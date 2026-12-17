---
title: Getting started
---

The Client Statements module gives each client a statement of account. A statement shows the client's
invoices, payments, refunds and credit notes in one place, with their balance and how much is overdue.
You can view a statement in the CRM, download it as a PDF, email it to the client, or send statements
automatically every month. Clients can also see their own statement in the client portal.

## Requirements

- **The CRM's scheduled tasks (cron job) must be running.** Statement emails, with their PDF attached,
  are sent by a background process that runs every minute. Auto-send runs once an hour and sends on
  the day you choose.
- **Email** set up in the CRM, to email statements.
- **The Credit Notes module** is optional. When it is enabled, credit notes are included in statements
  automatically.

## Where to find it

| Who | Where | What |
|---|---|---|
| Team members | **Client Statements** (main menu) | Every client's balance, with filters and bulk email. See **[Statements list](/statements-list)**. |
| Team members | A client's page → **Financial → Statement** | That client's statement, with PDF download, email and the statements sent so far. |
| Administrators | **Settings → Client Statements → General** | Default statement type and period, link expiry and statement notes. |
| Administrators | **Settings → Client Statements → Auto-Send** | Monthly automatic statements. |
| Administrators | **Settings → Client Statements → Email Template** | The statement email. |
| Clients | **Statement** (client portal menu) | The client's own statement. Account owners only. |
| Clients | The link in a statement email | The statement, without logging in, until the link expires. |

## How it works

1. **Statement.** Open a client's statement. Choose an **Activity Statement** for a period, or an
   **Open Items Statement** of what is unpaid. See **[Statement types](/statement-types)**.
2. **Download or email.** Click **Download PDF** for a copy, or **Email Statement** to send it. The
   email has the PDF attached and a link to view the statement online. See
   **[Emailing statements](/emailing-statements)**.
3. **Link.** The client can open the link without logging in, until it expires. See
   **[Statement links](/statement-links)**.
4. **Monthly.** Optionally, turn on **Auto-Send** to email every client with a balance on a set day each
   month. See **[Auto-send](/auto-send)**.

Statements are always worked out from the live invoice, payment, refund and credit note data. Nothing
needs to be prepared or saved first.

## Key concepts

| Term | Meaning |
|---|---|
| **Activity Statement** | Everything that happened in a period, from the opening balance to the closing balance. |
| **Open Items Statement** | The invoices that are not fully paid, as at a date. |
| **Balance Due** | What the client owes. When the client has paid more than they owe, the statement shows **In Credit** instead. |
| **Overdue** | The unpaid part of invoices whose due date has passed. |
| **Aging** | The balance split by how late it is: Current, 1-30 days, 31-60 days, 61-90 days and 90+ days. |
| **Account owner** | The client's primary contact. Statements are emailed to them by default. |
| **Sent statement** | A statement that was emailed. Each one has its own link and appears in **Sent Statements**. |

## Permissions

Access for team members is set per role in **Settings → User Roles**, under the role's module
permissions. The Client Statements module has four levels:

| Level | What the team member can do |
|---|---|
| `None` | No access. The **Client Statements** menu and the client page **Statement** item are hidden. |
| `View` | See the statements list and any client's statement, and download PDFs. |
| `Manage` | Everything in `View`, plus email statements, one at a time or in bulk. |
| `Admin` | Everything in `Manage`, plus **Settings → Client Statements**. |

In the client portal, only the client's account owner sees the **Statement** menu item. Other client
contacts do not.

## Uninstalling

Uninstalling the module deletes the record of sent statements, the module settings and email template,
and any statement emails still waiting to be sent. Links in statement emails that were already sent stop
working.

Invoices, payments, refunds and credit notes are not changed in any way.

## What is not included

The module does not include statements for leads, editing a statement by hand, or choosing which
invoices to include. Statements cannot be scheduled for a single client.

## Next steps

- **[Settings](/settings)**: default statement type and period, link expiry and notes.
- **[Statement types](/statement-types)**: what each statement shows.
- **[Viewing statements](/viewing-statements)**: the statement page, PDF and options.
- **[Statements list](/statements-list)**: every client's balance, and bulk email.
- **[Emailing statements](/emailing-statements)**: sending statements to clients.
- **[Auto-send](/auto-send)**: monthly automatic statements.
