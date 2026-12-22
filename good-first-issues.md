# Good first issues

Seeded issues for new contributors. File each one on GitHub with
the `good first issue` and `help wanted` labels.

## 1. Add a second-file diff mode

Title: Add a diff mode comparing two activity downloads

Description: Add a `--diff OLD.csv` flag that compares
two activity downloads by transaction id and reports
rows added, rows removed, and transactions whose
status or net changed between downloads. A seller who
downloads the same period twice, or compares
consecutive months, then answers "what moved and by how
much" without a spreadsheet join. The normal audit of
the new file still runs.

Difficulty: Medium

Acceptance criteria: diffing the messy sample against
the clean file lists added and removed transaction ids;
a changed net on a shared id is reported with old and
new values; JSON gains a `diff` block; running without
`--diff` is byte-identical to today; tests cover added,
removed, changed and unchanged.

## 2. Break fees down by counterparty

Title: Report per-counterparty sales, fees, refunds and net

Description: The summary ranks counterparties by risk
and flags a single sale whose fee passes the expected
schedule, but it never shows the full per-counterparty
money table, so the buyer whose cross border fees eat
the margin on every order hides behind a healthy store
total. Report per counterparty: sales, gross, fees,
refunds, net, and fee share, in the text and JSON
reports, ranked by fee share descending so the most
expensive counterparty prints first.

Difficulty: Easy

Acceptance criteria: a fixture with two counterparties
reports the exact per-counterparty numbers; the three
bundled examples report their tables with numbers
matching a hand sum; JSON gains the fee share on the
existing `per_counterparty` block; tests cover the
two-counterparty fixture and a counterparty with
refunds only.

## 3. Accept the PayPal monthly statement summary

Title: Audit the monthly statement summary against the activity file

Description: Many sellers download the PayPal monthly
statement summary PDF or CSV alongside the activity
file. It carries beginning balance, payments received,
payments sent, withdrawals, fees, and ending balance
per currency. Accept that summary with a
`--statement SUMMARY.csv` flag and check it against the
activity rows: the activity net per currency should
explain the balance movement, and the stated fees
should match the fee total. No new dependencies and no
network.

Difficulty: Medium

Acceptance criteria: a statement fixture whose ending
balance disagrees with the activity net flags the
difference per currency; a matching statement stays
quiet; running without `--statement` is byte-identical
to today; tests cover the mismatch, the match, and a
statement currency with no activity rows.

## 4. Warn on sales that net negative after fees and refunds

Title: Flag sales whose fee and refunds exceed the gross

Description: The audit flags a fee larger than the
gross on one row and refunds larger than the original
sale, but not the sale that quietly lost money in
combination: a gross whose fee plus a partial refund
together exceed what came in. Add a warning when one
original sale nets below zero across its own row and
the refunds referencing it, naming the transaction, the
gross, and the combined net, so a seller can see which
orders paid PayPal for the privilege of shipping.

Difficulty: Easy

Acceptance criteria: a fixture with one money-losing
sale warns once with the exact gross and combined net;
a sale netting exactly zero stays quiet; the three
bundled examples report exactly as before unless an
example crosses the line, in which case README numbers
are updated in the same change; tests cover the
boundary and a refund-driven negative sale.
