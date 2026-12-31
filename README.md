# Bank Statement Format Benchmark (Synthetic Data)

A small, fully synthetic reference set for people building or auditing bank-statement-to-spreadsheet converters. It documents how common statement layouts map to one canonical schema, how to verify a conversion with a balance check, and what QuickBooks / Xero / OFX exports typically expect.

**All names, account numbers, merchants, dates and amounts below are invented. No real bank statement or personal data is included.**

Maintained by the maker of [StatementDrop](https://statementdrop.com/) — a browser-local PDF statement converter. The examples here are format documentation, not a product pitch.

## Canonical schema

Every row is normalized to these fields before export:

| Canonical field | Meaning | Example |
| --- | --- | --- |
| `date` | Posting date, `YYYY-MM-DD` | `2026-01-04` |
| `description` | Counterparty / memo text | `COFFEE SHOP 14` |
| `debit` | Money out, positive number, empty when credit | `4.75` |
| `credit` | Money in, positive number, empty when debit | `1200.00` |
| `balance` | Running balance after the row | `1195.25` |
| `currency` | ISO 4217 code | `USD` |

`amount` in raw exports is converted to `debit` or `credit` by sign; a negative amount becomes a debit, a positive amount becomes a credit.

## Source format mapping

| Source / layout | Raw date | Raw description | Raw amount | Raw balance | Notes |
| --- | --- | --- | --- | --- | --- |
| Checking (Chase-style CSV) | `MM/DD/YYYY` | `Description` | `Amount` (signed) | `Balance` | Debits are negative; first row is the opening balance |
| PayPal activity CSV | `MM/DD/YYYY` | `Name` + `Note` | `Amount` (signed) | `Balance` | `Type` column distinguishes `Payment` / `Deposit` |
| Revolut CSV | `YYYY-MM-DD` | `Description` | `Amount` (signed) | `Balance` | Includes `Currency` and `Fee` columns |
| Credit card CSV | `MM/DD/YYYY` | `Description` | `Amount` (signed) | blank | Statement closing balance used instead of per-row balance |

See [schema/field-mapping.csv](schema/field-mapping.csv) for the machine-readable version.


## Per-layout notes (synthetic)

The same canonical schema comes out of four very different layouts. These are the differences that break naive converters:

| Layout | Date format on the PDF | Running balance | Notable traps |
| --- | --- | --- | --- |
| Bank checking (Chase-style) | `MM/DD` or `MM/DD/YYYY` | Yes, one column | Page headers repeat the table header mid-page; footer legal text can look like a transaction row |
| Credit card | `MM/DD` | **No** | Charges and payments use a different sign convention; reconciliation must use the statement's closing figure |
| PayPal activity | `MM/DD/YYYY` | No | Gross / fee / net columns; the net column is the only one that reconciles to the account balance |
| Revolut (multi-currency) | `DD MMM YYYY` | Yes, per currency pocket | One account has separate EUR / GBP / USD pockets; a single "balance" column is meaningless without the currency |

A machine-readable schema for the canonical row lives in [`schema/schema.json`](schema/schema.json).

## Modern fintech & corporate bank mapping to QuickBooks CSV

Startups and international businesses frequently export PDF or CSV statements from **Brex**, **Mercury**, **Wise**, and **Revolut** before importing into QuickBooks Online (3-column `Date,Description,Amount` or 4-column `Date,Description,Credit,Debit`) or QuickBooks Desktop Web Connect (`.qbo`). Each provider uses different date formats, sign conventions, and multi-currency layouts:

| Provider | Raw Date | QuickBooks CSV Mapping (`Date,Description,Amount`) | Key Sign / Import Trap | Format Reference |
| --- | --- | --- | --- | --- |
| **Brex** (Card & Cash) | `YYYY-MM-DD` (`Posted Date`) | `Posted Date` → `Date`, `Statement Descriptor` → `Description`, inverted card `Amount` → `Amount` | Brex corporate card statements print purchases as **positive** and payments as **negative**; invert signs for QuickBooks Credit Card CSV/QBO and separate Card vs Cash accounts. | [Brex statement format & export guide](https://statementdrop.com/brex-statement) |
| **Mercury** (Checking / Treasury) | `MM-DD-YYYY` (`Date (UTC)`) | `Date (UTC)` → `Date`, `Description` (or `Bank Description`) → `Description`, signed `Amount` → `Amount` | Hyphenated `MM-DD-YYYY` UTC dates can misparse in locale-sensitive Excel/QuickBooks imports; filter `Status = Failed/Cancelled` rows before reconciling against PDF closing balance. | [Mercury bank statement export guide](https://statementdrop.com/mercury-bank-statement) |
| **Wise** (Multi-currency) | `DD-MM-YYYY` (`Date`) | `Date` → `Date`, `Description` + `Payment Reference` → `Description`, signed `Amount` → `Amount` | Day-first `DD-MM-YYYY` dates swap month/day under US QuickBooks settings; split exports **per currency pocket** (`USD`, `EUR`, `GBP`) and account for `Total fees` / FX conversion pairs. | [Wise bank statement export guide](https://statementdrop.com/wise-bank-statement) |
| **Revolut** (Personal / Business) | `YYYY-MM-DD` or `DD MMM YYYY` | `Completed Date` → `Date`, `Description` → `Description`, signed `Amount` (minus separate `Fee` if un-netted) → `Amount` | Multi-currency pockets share one ledger export; internal pocket transfers create mirror rows that must be matched rather than double-counted as income/expense. | [Revolut bank statement export guide](https://statementdrop.com/revolut-statement) |

For QuickBooks Desktop `.qbo` Web Connect imports (including `<INTU.BID>`, `<BANKACCTFROM>` vs `<CCACCTFROM>`, deterministic `<FITID>`, and fixing OL-221 / OL-222 errors), see [examples/qbo-web-connect-guide.md](examples/qbo-web-connect-guide.md).

## Balance verification (the important part)

For any page or statement you convert, the rows must satisfy:

```
Opening balance + Credits - Debits = Closing balance
```

Where `Credits` is the sum of all `credit` values and `Debits` is the sum of all `debit` values. If the two sides disagree, the converter should flag the affected page instead of exporting a wrong number. This catches skipped rows, OCR errors and mis-signed amounts.

A longer walkthrough with worked examples lives at [How to verify a bank statement conversion](https://statementdrop.com/how-to-verify-bank-statement-conversion).

## Export format notes

- **CSV / Excel:** one row per transaction; use `MM/DD/YYYY` or ISO dates consistently; keep debit and credit in separate columns.
- **QuickBooks:** import wants a date, a payee/description, and a signed amount column; debit/credit split columns also work.
- **Xero:** date, description, and a unit-amount column; bank imports tolerate a running-balance column if present.
- **OFX / QFX:** uses `<STMTTRN>` blocks with `<DTPOSTED>`, `<TRNAMT>`, `<NAME>`, `<MEMO>` and a `<BALAMT>` closing balance. A line-by-line breakdown, including the five fields that decide whether an import lands, is in [examples/ofx-field-guide.md](examples/ofx-field-guide.md).

Sample files live under [`data/`](data/) and [`examples/`](examples/).

## Try the converter

[StatementDrop](https://statementdrop.com/) runs this kind of parsing entirely in the browser — the PDF is never uploaded — and applies the balance check above before exporting to Excel, CSV, QuickBooks, Xero or [OFX/QBO](https://statementdrop.com/ofx-converter) (free tier: 5-row preview without sign-up, plus **10 free pages on sign-up and 10 free pages/day** with Google sign-in).

## License

Documentation and synthetic samples are released under MIT. Replace the fictional data with your own only if you have the right to do so.
