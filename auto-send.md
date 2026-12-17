---
title: Auto-send
---

Auto-send emails a statement to every active client with a balance, on the same day each month. This page
covers the settings and exactly what is sent.

> New to Client Statements? Start with **[Getting started](/getting-started)** (what the module does,
> where to find it, permissions). Those concepts apply to everything below and are not repeated here.

## Settings

Go to **Settings → Client Statements → Auto-Send**. Changes take effect as soon as you click **Save
Changes**.

| Setting | Default | Allowed values | What it does |
|---|---|---|---|
| **Send statements automatically every month** | Off | On / Off | Turns auto-send on. |
| **Day of the Month** | 1 | 1–28 | The day the statements are sent. Days 29–31 are not offered, so every month has the day. |
| **Statement Type** | Activity Statement | Activity Statement, Open Items Statement | The type of statement sent. |
| **Minimum Balance** | 0.01 | 0.01 or more | Only clients who owe at least this much are sent a statement. |

## Who is sent a statement

On the send day, a statement is emailed to the account owner of every client that:

- is **active**, and
- has a balance due of at least the **Minimum Balance**.

Clients who are in credit, or who owe less than the minimum, are not sent anything. A client whose account
owner has no email address is skipped.

## What is sent

| Statement Type | Statement sent |
|---|---|
| **Activity Statement** | From the 1st of the previous month up to the send day. For example, with day 5, the statement sent on 5 March covers 1 February to 5 March. The closing balance is the client's balance on the send day. |
| **Open Items Statement** | The unpaid invoices as at the send day. |

Each statement is sent with the PDF attached and a view link, in the same way as a statement emailed by
hand. See **[Emailing statements](/emailing-statements#what-the-client-receives)**.

Auto-sent statements appear in each client's **Sent Statements** with **Auto** in the **By** column.

## When it runs

Auto-send checks once an hour. It sends on the first check of the send day, and only once a month. Turning
auto-send off and on again, or saving the settings, does not cause a second send in the same month.

If you turn auto-send on, or change the day, after the send day has passed this month, the first statements
go out on the send day next month.

While the CRM's **Disable all client emails** setting is on, auto-send does not send anything.
