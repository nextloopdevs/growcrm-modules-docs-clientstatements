---
title: Viewing statements
---

Each client has a statement page in the CRM. This page explains how to open it, change what it shows,
download a PDF, and see the statements already sent.

> New to Client Statements? Start with **[Getting started](/getting-started)** (what the module does,
> where to find it, permissions). Those concepts apply to everything below and are not repeated here.

## Opening a statement

There are two ways to open a client's statement:

- On the client's page, open the **Financial** menu and choose **Statement**. The statement opens in the
  client page.
- On the **[Statements list](/statements-list)**, use the row's actions menu and choose **View Statement**.

Both show the same statement. It opens with the **Default Statement Type** and **Default Period** from
the **[Settings](/settings)**.

## Statement options

The options bar at the top of the statement changes what it shows:

| Option | Applies to | Values |
|---|---|---|
| **Type** | Both | **Activity Statement** or **Open Items Statement**. |
| **Period** | Activity Statement | **This month**, **Last month**, **Last 90 days**, **This year** or **Custom**. |
| **From** and **To** | Activity Statement, Custom period | The start and end date. |
| **As at** | Open Items Statement | The date the open items are worked out on. Today by default. |

Click **Update** to show the statement with the new options. The **Download PDF** and **Email Statement**
buttons then use the same options. See **[Statement types](/statement-types)** for what each type shows.

## The statement

The statement has the same layout on screen, in the PDF and on the client's link:

- **Statement of Account**, the type and period (for example "Activity: 01-11-2026 - 30-11-2026" or
  "Open items as at: 17-12-2026") and the **Statement date** (today)
- the balance box: **Balance Due** or **In Credit**
- your company's address and the client's billing address
- the activity or open items table
- the aging summary
- your **Statement Notes**, if you have set any

The statement is worked out when it is opened, from the current data. A payment added today appears
straight away.

## Download PDF

Click **Download PDF** to download the statement with the current options. The file is named
`STATEMENT-` followed by the client ID and the statement's end date.

## Email Statement

Team members with the `Manage` permission see an **Email Statement** button. See
**[Emailing statements](/emailing-statements)**.

## Sent Statements

Below the statement, **Sent Statements** lists the last 10 statements emailed to this client, newest
first:

| Column | What it shows |
|---|---|
| **Sent** | The date it was sent. |
| **Type** | Activity Statement or Open Items Statement. |
| **Period** | The statement's dates. |
| **Balance** | The balance due or in credit when it was sent. |
| **Sent To** | The email address it was sent to. |
| **By** | The team member who sent it, or **Auto** for **[Auto-send](/auto-send)**. |
| **Link** | **Active until** a date, or **Expired**. Also **Viewed** and the date, once the client has opened it. |

A client with no sent statements shows "No statements have been sent to this client". See
**[Statement links](/statement-links)** for how links and views work.
