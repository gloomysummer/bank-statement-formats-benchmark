# OFX field guide (OFX 1.02 / SGML)

A line-by-line explanation of [`sample.ofx`](sample.ofx), because most import failures come from five fields, not from the whole file.

All values below are fictional.

## The header block

```
OFXHEADER:100
DATA:OFXSGML
VERSION:102
SECURITY:NONE
ENCODING:USASCII
CHARSET:1252
COMPRESSION:NONE
OLDFILEUID:NONE
NEWFILEUID:NONE
```

These nine lines are not XML — OFX 1.x is SGML, so they sit above the document and the tags below are never explicitly closed. `VERSION:102` is what QuickBooks Desktop, Quicken, Xero and most older importers expect. OFX 2.x is XML with closing tags; do not mix the two.

## The body, top to bottom

| Element | What it does | What goes wrong |
| --- | --- | --- |
| `SONRS` / `STATUS` `CODE` | Sign-on acknowledgement. `0` means success. | Anything other than `0` makes the importer stop before reading transactions. |
| `STMTRS` | One statement response — one account, one period. | Stuffing two accounts into one file; the second is ignored or the import aborts. |
| `CURDEF` | ISO 4217 currency for the whole statement. | Must match the account you import into. `EUR` into a `GBP` account imports silently and wrecks every balance after it. |
| `BANKACCTFROM` (`BANKID`, `ACCTID`, `ACCTTYPE`) | Which account the rows belong to. | Placeholder IDs are fine; missing `ACCTID` is not — some importers refuse the file outright. |
| `DTSTART` / `DTEND` | The period the transactions cover. | Overlaps with a previous import are the usual source of duplicates. |
| `STMTTRN` | One transaction. Repeat per row. | See the field table below. |
| `LEDGERBAL` (`BALAMT`, `DTASOF`) | Closing balance and its as-of date. | Omitted, the software cannot offer a balance check; wrong, a clean import still leaves the ledger off. |

## The five fields that decide whether the import works

| Field | Format | Rule |
| --- | --- | --- |
| `TRNTYPE` | `DEBIT` / `CREDIT` / `XFER` / `FEE` / `INT` … | A debit is a **negative** `TRNAMT`. Note the spelling: `TRNTYPE`, not `TRNTYP` — a single missing letter is silently ignored by some parsers and rejects the file in others. |
| `DTPOSTED` | `YYYYMMDD` or `YYYYMMDDHHMMSS` | Posting date, not authorisation date. No separators. |
| `TRNAMT` | Signed decimal | `-4.75` for a purchase, `1200.00` for a deposit. Positive amounts for debits are the most common cause of "all my expenses imported as income". |
| `FITID` | Any unique string | The only thing most importers use to detect duplicates. Reused or missing FITIDs are why a re-import doubles your transactions. |
| `NAME` / `MEMO` | Free text | `NAME` is the counterparty; `MEMO` carries extra detail. Keep the statement's own wording so a human can match rows. |

## Worked check

The sample statement contains three rows:

```
opening 1000.00
-  4.75  COFFEE SHOP 14
+1200.00  PAYROLL EXAMPLE INC
-850.00  RENT PAYMENT
= 1345.25  <- must equal LEDGERBAL/BALAMT
```

If the three rows do not sum to `BALAMT`, a row is missing or mis-signed; treat the file as unverified rather than importing it.

## Extension vs content mistakes

- **`.qbo`** is an OFX body with an Intuit-specific header, used by QuickBooks Desktop Web Connect. If an import dialog only accepts `.qbo`, renaming an `.ofx` file usually is not enough — the importer checks the header too.
- **`.qfx`** is Quicken's variant of the same idea. Xero and Wave accept plain `.ofx`.

## Common failures this guide catches

1. `TRNTYP` instead of `TRNTYPE`.
2. Positive `TRNAMT` values on debit rows.
3. The same `FITID` on several rows.
4. `CURDEF` that does not match the target account.
5. No `LEDGERBAL`, so nobody notices a dropped row.
