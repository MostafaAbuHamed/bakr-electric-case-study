# Matjari mini («متجري mini»): case study

An offline Arabic desktop app for small retail stores. It started as custom software for an Egyptian electrical goods store (that deal ended and it was never installed there), and is now a general store product. It replaces the paper notebooks for products, stock, client credit accounts and sales invoices, on one Windows PC with no internet.

> **The source code is private.** This repo shows what I built and how. A code walkthrough is available on request.

<p align="center">
  <img src="images/invoice-demo.gif" alt="Creating a sales invoice: products sold by roll and by metre, with a partial payment" width="720">
</p>
<p align="center">
  <a href="videos/demo.mp4">Full demo video (8:24, Arabic narration)</a>
</p>

## The problem

The store owner tracked everything on paper: what was in stock, what each client owed, and every sale. Balances were added up by hand, invoices were written by hand, and nothing was backed up. The owner wanted software that followed the same routine, numbered invoices and "cancel, don't erase", but did the arithmetic and never lost a record.

## What I built

- **Sales invoices:** cash, credit or partial payment, printed on an 80 mm receipt printer or A4, or saved as PDF. The F2 key opens a new invoice from any screen.
- **Products and stock in more than one unit:** for example, a cable sold as a full roll (100 m) or by the metre, with stock tracked across both.
- **Client accounts:** opening balances, payments, and a statement for any date range that can be printed or exported to PDF.
- **Returns and cancellations:** returns are made against the original invoice, and cancelling needs a reason. Nothing is ever deleted.
- **Quotations** that become a sale in one step.
- **Dashboard:** today's sales and cash, low stock, and the clients who owe the most.
- **Automatic backups** on startup, on close and every 2 hours, kept for 30 days, plus a one-click restore.
- **Offline licensing:** each PC is activated with a signed code (Ed25519), so the app can be sold per store without a server.
- **An illustrated Arabic user guide (PDF),** generated from screenshots of the real app so it never goes out of date.

<p align="center">
  <img src="images/dashboard.webp" alt="Dashboard" width="720">
</p>
<p align="center">
  <img src="images/statement.webp" alt="Client account statement" width="360">
  <img src="images/printed-invoice.webp" alt="Printed invoice" width="360">
</p>

## Engineering decisions

- **Balances and stock you can trust.** Stock and client balances are never edited directly. They are recomputed from append-only movement and ledger rows, and every write runs in one database transaction. Cancelling adds a reversing row instead of deleting.
- **No floating-point money.** Prices are stored as integer piasters and quantities as integer thousandths, so 12.5 metres of cable at 14.50 EGP always adds up exactly.
- **Truly offline.** The app blocks every network request and loads no remote fonts or scripts, so it works the same with or without internet.
- **One typed channel between the UI and the database.** Every action the interface can call is declared once with its input and output types. Write actions are refused automatically when the licence is not active.
- **Safe upgrades.** Database migrations are versioned, and a test runs each new version against a real database from the first release to prove that no records are lost.

<p align="center">
  <img src="images/return.webp" alt="Return against an original invoice" width="360">
  <img src="images/quotation.webp" alt="Quotation" width="360">
</p>

## How it was delivered

- **Spec-driven:** each feature went through spec → plan → tasks before any code was written (GitHub Spec Kit). There are 5 specs: core sales and accounts, returns and cancellation, quotations and dashboard, licensing, and the user guide.
- **Tested:** 350+ automated tests: business-rule tests against a real temporary database, property-based tests (fast-check), upgrade tests, and Playwright end-to-end tests that drive the real Electron app.
- **CI on Windows:** GitHub Actions runs the type checks and every test suite on Windows, then builds the Windows installer.

**Status:** v1 is feature-complete and passes CI on Windows. The engagement ended before installation at the store.

## Stack

Electron · React · TypeScript · SQLite (better-sqlite3) · Tailwind CSS · Vitest · fast-check · Playwright · electron-builder · GitHub Actions

---

Screenshots and the video use demo data. No real client data is shown.
Built by [Mostafa Abu-Hamed](https://github.com/MostafaAbuHamed). Open to freelance work: [Mostaql](https://mostaql.com/u/Mostafa_0_Ahmed) · [LinkedIn](https://linkedin.com/in/mostafa-abuhamed).
