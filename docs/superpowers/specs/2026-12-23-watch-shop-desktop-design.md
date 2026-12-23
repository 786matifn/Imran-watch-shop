# Watch shop software: design

Status: awaiting approval.

## Intent
Software for one watch shop to run stock, buying, selling and accounts from one
Windows computer. It works without internet; data stays on the local drive with
backups. It may go online later (including selling watches).

## Goals
- Stock, with serial numbers for individual expensive watches and quantities for
  straps, batteries and boxes; low-stock notice; opening stock import from Excel.
- Suppliers, purchases and amounts owed.
- Sales by barcode scan: discount, cash/bank/card/credit, receipt, returns and
  exchange, customer credit ledger, profit per sale.
- Barcode label printing.
- Warranty lookup and repair job slips with status.
- Expenses, utility bills with due-date reminders, staff salary, advances,
  deductions and attendance.
- Optional tax on receipts and a monthly tax summary.
- Daily cash closing; daily/monthly sales, profit and loss, best and slow
  sellers, receivables and payables.
- Owner and salesman logins; salesman cannot see cost, profit or salaries.
- Automatic daily backup to a second drive and USB, with restore.
- WhatsApp: optional. The app prepares the text and opens WhatsApp; the user
  presses Send. Receipt summary, repair ready, credit reminder, new arrivals.

## Non-goals for now
Online store, direct FBR integration, automatic WhatsApp API, second branch.

## Anti-goals
- A sale that cannot be made because the internet is down.
- Losing records when the computer fails.

## Constraints
One shop, one computer (assumed), Windows.

## Approaches
1. Native desktop app: simple and offline, but much is rewritten to go online.
2. **Chosen:** desktop app built with web technology and a local database.
   Offline now; a second counter or online use can reuse most of it.
3. Online from the start: early online store, but needs internet and hosting.

## Builder's choices
Libraries, database, screen layout, installer. Prices and quantities must stay
consistent if power fails mid-sale.

## Open questions for the shopkeeper
FBR registration; language of screens and receipts (default: English screens and
receipts); Windows version; printer and scanner models.
