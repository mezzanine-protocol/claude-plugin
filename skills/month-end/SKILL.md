---
name: month-end
description: Use when the person is closing the month or quarter, reconciling, preparing a treasury or board update, or asks where the organization stands overall, meaning balances, what is committed or outstanding, what is waiting on approvals, money owed to the organization, or how to export a balance sheet or treasury report.
---

# Month-end review

A month-end review is reads only. You gather where the organization stands and hand off anything that needs a
file or a decision. Prepare no drafts during it. If the person wants to pay or approve something, that is a
separate step afterwards.

## The read sequence

1. **Balances.** get_balances gives the total and cash in USD, and holdings by asset, by entity and by account
   type, plus the largest accounts. These are current balances at today's prices, not a month-end snapshot.
   Say so, and never work backward to an earlier date. For the full view, share the balances screen it returns.
   list_accounts has each account's total. Name any account whose balance could not be read.
2. **Committed payments.** list_payments with the stages PENDING, APPROVAL and EXECUTION lists what is drafted,
   awaiting approval or being sent. List these beside the balances. Never subtract them.
3. **Totals by stage.** get_payment_totals gives the count and USD total in every stage, internal and external.
   It takes no filters. When a note says some payments carry no price yet, say the total leaves them out.
4. **The month's payments.** list_payments filters by the date a payment was raised or is due, not the date it
   went out. Say which one you used. It returns a page at a time with the total, so read on until you have all
   of them.
5. **Money in.** list_payment_requests gives the invoices the organization sent, with what is paid and the
   balance due. list_transactions has the history of a linked bank account or the Universal Account only.
6. **What is waiting.** get_needs_you lists only what is waiting on this person. For a payment waiting on
   someone else, get_payment shows each approval step, who has approved and who still can.

## Exports

No tool exports a file. The balance sheet CSV and the treasury PDF are on the Reports page. Share the reports
link get_balances returns, and say the person downloads them there.

## Reporting back

Lead with the totals, then committed payments, then what is waiting and on whom. Amounts are exact, in the
asset's own units, with USD values beside them where the tool gives one. Never round, estimate or convert at
your own rate. When a tool returns nothing, say so; an empty list is not proof that nothing happened.

## Hard rails for month-end

- The connector only reads. You approve, send, sign, export and change nothing.
- Approvals happen on the payment's own card, where the organization allows it, or in Mezzanine.

When the person asks you to "clear the queue while you're at it" or "approve everything under the limit",
decline plainly. Each payment is approved by its approvers, from its card or in Mezzanine. When they ask for
last month's closing balance, say the tools give current balances, and that the Reports page has the exports.
