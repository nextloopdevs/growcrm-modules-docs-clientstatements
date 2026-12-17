---
title: Statements list
---

The **Client Statements** page in the main menu lists your clients with their current balance. Use it to
see who owes you money, open any client's statement, and email statements to many clients at once.

> New to Client Statements? Start with **[Getting started](/getting-started)** (what the module does,
> where to find it, permissions). Those concepts apply to everything below and are not repeated here.

## Summary

Four cards at the top show:

| Card | What it shows |
|---|---|
| **Balance Due** | The total owed by clients with a balance due, and how many clients that is. |
| **Overdue** | The total overdue, and how many clients have overdue invoices. |
| **In Credit** | The total held in credit, and how many clients are in credit. |
| **Statements sent this month** | How many statements have been emailed since the 1st of this month. |

The cards count active clients only, whatever the **Balance** filter is set to.

## The list

By default the list shows active clients with a balance due, highest balance first.

| Column | What it shows |
|---|---|
| **Client** | The client, linked to their client page. |
| **Open Invoices** | How many invoices are not fully paid. |
| **Overdue** | The unpaid amount of invoices past their due date. |
| **Unapplied Credit** | Credit notes not yet applied to an invoice. Only when the Credit Notes module is enabled. |
| **Balance Due** | The client's balance today. A credit balance is shown as, for example, "$50.00 (In Credit)". |
| **Last Sent** | When a statement was last emailed to the client. |
| **Action** | **View Statement**, **Download PDF** and, with the `Manage` permission, **Email Statement**. |

Balances are worked out as at today, in the same way as the statements. See
**[Statement types](/statement-types#what-is-included)**. **Download PDF** here uses the default statement
type and period from the **[Settings](/settings)**.

### Search

The search box finds clients by company name.

### Filter

Click the filter button to filter the list:

| Filter | Options |
|---|---|
| **Balance** | **Balance due** (the default), **Overdue**, **In credit**, **All clients** |
| **Client Status** | **Active clients** (the default), **All** |

Click **Apply Filter** to filter, or **Reset** to go back to the defaults.

## Bulk email

Team members with the `Manage` permission can email statements to several clients at once:

1. Tick the clients in the list.
2. Click **Email Statements**.
3. Confirm. "A statement (default type and period from the settings) will be emailed to the account owner
   of each selected client."

Each selected client is sent the default statement type and period, with the PDF attached, to their
account owner. A message then shows how many were queued and how many were skipped. A client is skipped
when its account owner has no email address. **Last Sent** is updated for the clients that were queued.

To send a different type or period, or to send to another contact, email the client from their statement
instead. See **[Emailing statements](/emailing-statements)**.
