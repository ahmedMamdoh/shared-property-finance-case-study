# Shared property finance — case study

An anonymized case study of a private web application for tracking shared property finances. The production application, its database, and its source repository remain private. All people, properties, dates, and amounts in this page are fictional.

## The problem

When several people share property costs and income, a spreadsheet can make it hard to answer simple questions: Who paid an expense? Which property did it belong to? What is due next? How much does each person owe after income, expenses, and settlements?

## What the application does

- Records expenses and rental income against a property and date.
- Tracks upcoming installments and whether a payment has been recorded.
- Calculates each participant's share and current balance.
- Records settlements separately from the underlying transactions.
- Filters statistics by date, property, participant, and transaction type.
- Restricts access to registered participants.

The application records bookkeeping events; it does not move money.

## My work

I worked on the Ruby on Rails application and its financial workflows, including transaction management, balance calculations, participant access, and deployment preparation. This case study describes the product at a high level; it is not a copy of the private implementation.

## Illustrative example

Suppose three fictional participants share a property equally. One participant pays a **900-unit** maintenance bill. Each person's share is **300 units**. Before any settlement, the payer has covered **600 units** on behalf of the other two, who each owe **300 units**. A recorded settlement reduces the corresponding balances without changing the original expense.

These figures demonstrate the bookkeeping concept only. They are not from the application database.

## Design decisions

| Decision | Reason |
| --- | --- |
| Keep the original transaction and its settlements separate | Preserve an understandable record of what happened and how participants reimbursed one another. |
| Show each property's activity alongside overall balances | Let participants trace a total back to its source transactions. |
| Require explicit setup for participant access | Avoid creating usable accounts or passwords as a side effect of deployment. |
| Treat historical imports as deliberate operations | Prevent routine deployments from recreating or changing financial records. |

## Stack

Ruby on Rails, server-rendered views, Hotwire, SQLite for local development, and PostgreSQL for the private deployment.

## What this public repository contains

This case study contains documentation only. It contains no production code, account details, credentials, database export, or screenshots of real financial records.

## Next public artifact

A separate, fictional demo could illustrate the ledger and balance workflow with generated participants and transactions. It would use its own database and would have no connection to the private application.
