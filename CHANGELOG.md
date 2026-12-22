# Changelog

## 1.0.0 - 2026-12-21

Initial release.

* Offline audit of one PayPal activity download CSV, in
  either layout PayPal has shipped (Name, Type and
  Status, or Description), delimiter auto-detected from
  the header (comma, tab, semicolon or pipe). The gross
  column plus one of net, transaction id, date or type
  is required; a file without them is rejected with
  exit 2. Header matching is case-insensitive and folds
  underscores, hyphens and parentheses to spaces, with
  aliases for transaction id, reference id and invoice
  number. Absent optional columns switch their checks
  off.
* Money is Decimal end to end. Amounts accept thousands
  commas, currency symbols and codes, trailing minus,
  accounting parentheses and the European decimal comma
  form. Dates accept ISO 8601, PayPal US slash dates
  read month first, the separate Date and Time columns
  combined, and common export forms.
* Fee sign conventions: PayPal writes the fee negative
  on a sale and spreadsheet copies often write it
  positive; both are accepted, with the expected net
  fixed by the gross sign (gross minus the absolute fee
  on money in, gross plus the signed fee on a refund).
* Errors: gross and fee not adding up to net, duplicate
  transaction ids, exact duplicate rows under different
  ids, refunds over the original sale, a fee larger
  than the gross, status contradictions (a dead status
  carrying money, a completed zero gross row with a
  fee), a running balance below zero, a running balance
  that does not move by the row net, a numeric balance
  impact that does not equal net, missing transaction
  id on a money row, self references, future dates,
  missing or invalid dates, invalid or missing amounts,
  malformed rows.
* Warnings: refunds, reversals and chargebacks whose
  original is not in the file, refunds with no
  reference, fee rate outliers against the expected
  percentage plus fixed fee, unresolved pending and
  held rows with their age, reversed transactions,
  currency conversion implied rates away from the day
  median for the pair, sales missing an invoice number
  where most sales carry one, duplicate invoice
  numbers, repeat chargebacks grouped by counterparty,
  large round withdrawals, completed rows netting zero
  on a nonzero fee, balance impact kind contradicting
  the net sign, and data quality gaps (missing fee,
  status, type, currency or counterparty, invalid
  currency, unknown status, zero amount rows).
* Report: row, transaction, counterparty and currency
  counts, gross in on sales, fees net of refund fee
  credits, refunds, net, fee share and refund rate,
  date range, currency mixing summary with per-currency
  totals, status and type breakdowns, monthly summary
  per month and currency (gross, fees, refunds, net,
  fee share), per-counterparty health table ranked
  riskiest first, findings by code, findings grouped by
  code. JSON money totals are exact two place strings.
* Flags: `--format text|json|csv`, `--json`, `--check`,
  `--strict`, `--fail-on error|warning|never`,
  `--tolerance`, `--fee-rate`, `--fee-fixed`,
  `--fx-tolerance`, `--large-transfer`, `--stale-days`,
  `--as-of`, `--verbose`, `--max-examples`, `--out`.
  Exit codes 0 clean at the fail level, 1 findings at
  or above it, 2 file or usage error.
* Examples: `examples/clean.csv` (6 rows, health 100,
  exit 0), `examples/warnings-only.csv` (9 rows, 0
  errors, 6 warnings, health 87, exit 0 by default and
  1 with `--strict`), `examples/sample.csv` (29 data
  rows, one malformed, 28 rows, 12 errors, 10 warnings,
  health 50, exit 1), all run with `--as-of 2026-12-20`.
* Judgment calls: a refund with no original in the file
  is a warning because the sale may sit in an earlier
  download; both fee sign conventions are accepted with
  the reading fixed by the gross sign; the fee outlier
  check flags only the high side on completed sales;
  currency mixing is summarised per currency rather
  than flagged; the running balance is judged in the
  dominant currency on settled rows, with the download
  direction read from the dated rows; a missing invoice
  number is judged only when most sales carry one;
  thresholds are strict, exactly at the limit is not
  flagged.
* Zero dependencies, Python 3.9 or newer. 170 tests.
