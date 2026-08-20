# EstateBooks — Case Study

This is a write-up, not the actual codebase — EstateBooks is a commercial product still in active development, so the code and database stay private. What's below is how the system actually works, including a few problems I ran into and how I ended up solving them.

## Why it exists

Most small construction/real-estate businesses here run their books on spreadsheets or literal paper registers — inventory, payroll, equipment, project money, all tracked separately by hand. Numbers drift, nobody can say for sure what happened to a payment from three weeks ago, and there's no single place that shows what's actually going on. EstateBooks is meant to fix that.

## Balances aren't stored — they're calculated

The obvious way to build this is a `balance` column on every account that gets updated every time money moves. Problem is, the moment two updates happen close together, that number can quietly drift away from reality, and nobody notices until a report doesn't add up.

So there's no stored balance at all. Every account's balance gets computed on the fly by summing what flowed in and subtracting what flowed out, straight from the transactions table. Nothing to fall out of sync, because there's nothing separate to sync. The obvious downside is speed — recalculating one account at a time gets slow once a business has a few dozen accounts — so balances for a batch of accounts get pulled in a single query instead of looping per account.

## Two people spending the same money at once

Say a site manager approves a payment, and at almost the same second an accountant approves a different one from the same account. Checked naively, both look fine on their own, both go through, and the account ends up negative — money that doesn't exist getting spent twice.

The fix is a row lock (`lockForUpdate()`) on the account inside a DB transaction before the balance check runs. Whichever request gets there second has to wait, sees the already-reduced balance, and gets rejected properly instead of both silently succeeding.

## A bug that made deposits look like withdrawals

This one took a while to notice because it didn't throw any errors — it just made numbers wrong over time. Bank/wallet transactions were always being treated as money *leaving* the account, even on deposits. Every online payment coming in was getting recorded backwards, so bank balances kept drifting negative for no reason anyone could immediately explain.

Turned out the logic always forced the bank account into the "source" slot regardless of whether the transaction was a debit or a credit. Fixed it so which side the account lands on depends on the transaction type — debit means the bank is the source (money leaves), credit means it's the destination (money lands there). Cash-only transactions never touched this code path, which is probably why it went unnoticed for a while.

## One payment, split across categories

A single withdrawal often covers more than one thing — part of it goes to site material, part to a staff advance. Recording that as two separate unrelated transactions loses the fact that it was really one payment. So transactions can be split: the first line becomes the parent, the rest link back to it as children, keeping them tied together as one real-world event even though they hit different account heads.

## Knowing who changed what

For financial software, "who changed this and what did it look like before" comes up constantly. Rather than adding logging code to every controller by hand, key models (transactions, project units, employees, materials, account heads) log their own changes automatically through a shared trait hooked into model events. Transactions go a step further and store a full before/after snapshot whenever one gets edited or voided.

## The rest of it

- **Multi-tenancy** — every business's data is scoped by a `builder_id` through a shared trait, so one codebase serves many businesses with no risk of one seeing another's data
- **Inventory** — stock movements (in, out, wastage) are tied back to the transaction and supplier that caused them, so shrinkage has a traceable reason attached, not just a number
- **Property structure** — a project breaks down into blocks, floors, and units, each carrying its own attributes (bedrooms, maintenance status), because that's actually how buildings are organized, not one flat table pretending otherwise
- **Payroll** — salary history and advances per employee, so an advance actually gets subtracted from what's owed next payday instead of tracked separately and forgotten

## How it's structured

Business logic lives in dedicated service classes (`TransactionService`, `InventoryService`, `PayrollService`, and others) rather than in controllers — controllers stay thin and just handle the request/response. Around 5,000 lines of service-layer code total.

## UI

Built a glassmorphism design system from scratch and standardized it into reusable Blade components (`x-stat-card`, `x-page-header`, `x-flash-message`) instead of copy-pasting markup across pages.

## Stack

Laravel · MySQL · Blade · Tailwind CSS · Bootstrap · Alpine.js

## Status

Actively developed. Accounting, inventory, payroll, and equipment modules are functional; current work is production hardening ahead of a paid beta.
