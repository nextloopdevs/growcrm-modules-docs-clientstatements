---
title: Emailing statements
---

Statements can be emailed to clients one at a time, in bulk, or automatically each month. This page covers
emailing a single statement, and what the client receives.

> New to Client Statements? Start with **[Getting started](/getting-started)** (what the module does,
> where to find it, permissions). Those concepts apply to everything below and are not repeated here.

Emailing statements needs the `Manage` permission.

## Email a statement

1. Open the client's statement. See **[Viewing statements](/viewing-statements)**.
2. Choose the type and period you want, and click **Update**.
3. Click **Email Statement**.
4. In **Send To**, choose the contact. The client's account owner is chosen by default. Only active contacts
   with an email address are listed.
5. Check the type and period. They start with the options shown on the statement, and can be changed here.
6. Click **Submit**.

The email is queued and sent within a minute or two. The statement appears in **Sent Statements** straight
away. See **[Viewing statements](/viewing-statements#sent-statements)**.

You can also email a statement from the **[Statements list](/statements-list)**: use the row's actions menu
and choose **Email Statement**. This opens the same form with the default type and period.

## What the client receives

| Part | Content |
|---|---|
| **Email** | The **Statement of Account** email, with the client's name, the statement type, period and balance due. See **[Emails](/emails)**. |
| **PDF attachment** | The statement as a PDF, the same as **Download PDF**. |
| **View Statement link** | A link to view the statement online without logging in. It works for the number of days in **Statement Link Expiry (days)**. See **[Statement links](/statement-links)**. |

The PDF is created when the email is sent, so it shows the figures at that time.

## When statements cannot be emailed

- **Client emails are turned off.** When the CRM's **Disable all client emails** setting is on, emailing
  shows "Statements cannot be emailed because all client emails are disabled in the CRM settings".
  This applies to single, bulk and automatic statements.
- **No email address.** A contact with no email address cannot be chosen. In bulk email and auto-send, a
  client whose account owner has no email address is skipped.
- **Email template problem.** If the email template's subject or body is empty, sending shows "The
  statement email could not be queued. Please check the email template settings."

## Other ways to send

- **[Bulk email](/statements-list#bulk-email)** from the statements list.
- **[Auto-send](/auto-send)** every month.
