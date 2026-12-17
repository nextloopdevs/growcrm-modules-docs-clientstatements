---
title: Statement types
---

There are two types of statement: an **Activity Statement** for a period, and an **Open Items Statement**
as at a date. This page explains what each one shows, what is included, and how the balance and aging
are worked out.

> New to Client Statements? Start with **[Getting started](/getting-started)** (what the module does,
> where to find it, permissions). Those concepts apply to everything below and are not repeated here.

## What is included

Both types use the same data:

| Included | Shown as |
|---|---|
| Invoices | A debit (the amount owed). Draft and cancelled invoices are left out. |
| Payments on those invoices | A credit. |
| Refunds of those payments | A debit, with the details "Refund of payment". |
| Credit notes | A credit, with the credit note's reason. Only when the Credit Notes module is enabled. |

Items are included by their own date: the invoice date, payment date, refund date or credit note date.
Items dated after the statement's end date are not included.

All amounts are in the CRM's currency.

## Activity Statement

An Activity Statement shows everything that happened in a period, like a bank statement.

| Column | What it shows |
|---|---|
| **Date** | The date of the item. |
| **Type** | **Invoice**, **Payment**, **Refund** or **Credit Note**. |
| **Reference** | The invoice or credit note number. Payments and refunds show the invoice they belong to. |
| **Details** | The invoice's due date, the payment method and transaction ID, "Refund of payment", or the credit note's reason. |
| **Debit** | Amounts that increase the balance: invoices and refunds. |
| **Credit** | Amounts that reduce the balance: payments and credit notes. |
| **Balance** | The running balance after each line. |

The table starts with the **Opening balance** (everything before the period) and ends with **Totals**
and the **Closing balance**. A period with no items shows "No transactions in this period", with the
opening and closing balance.

### Periods

| Period | Dates |
|---|---|
| **This month** | The 1st of this month to today. |
| **Last month** | The whole of last month. |
| **Last 90 days** | The 90 days up to and including today. |
| **This year** | 1 January to today. |
| **Custom** | Your own **From** and **To** dates. The end date must be the same as, or after, the start date. |

## Open Items Statement

An Open Items Statement lists the invoices that are not fully paid, as at a date (today, unless you choose
another **As at** date).

| Column | What it shows |
|---|---|
| **Invoice** | The invoice number. |
| **Date** | The invoice date. |
| **Due Date** | When the invoice was due. |
| **Days Overdue** | How many days past the due date it is, as at the statement date. 0 if it is not due yet. |
| **Amount** | The invoice total. |
| **Paid & Credited** | Payments (less refunds) and credit notes applied to the invoice. |
| **Balance** | What is still owed on the invoice. |

Overpaid invoices are listed too, with a negative balance. When credit notes have not been applied to an
invoice yet, they are shown as **Unapplied Credit** and taken off the **Balance Due**. A client with
nothing unpaid sees "There are no unpaid invoices".

## Balance and aging

Every statement has a balance box at the top:

- **Balance Due**: what the client owes at the end of the statement.
- **In Credit**: shown instead when the client has paid or been credited more than they owe.

Below the table, the aging summary splits the balance by how late it is:

| Column | Includes |
|---|---|
| **Current** | Unpaid amounts that are not due yet. |
| **1-30 days**, **31-60 days**, **61-90 days**, **90+ days** | Unpaid amounts that many days past their due date. |
| **Credit** (**Unapplied Credit** when the Credit Notes module is enabled) | Overpayments and credit notes not yet applied to an invoice, taken off the total. |
| **Balance Due** | The total, which is the same as the statement's balance. |

Aging is worked out as at the statement's end date (Activity) or as at date (Open Items).
