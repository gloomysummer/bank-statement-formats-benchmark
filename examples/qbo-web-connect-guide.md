# QBO Web Connect (`INTU.BID`) Field & Validation Guide

QuickBooks Desktop and QuickBooks Online accept `.qbo` Web Connect files, which are **OFX 1.02 SGML** documents carrying Intuit-specific bank metadata. Renaming a plain `.ofx` file to `.qbo` without validating these headers is the primary cause of QuickBooks import rejections.

All identifiers and figures below are synthetic examples for format documentation.

## Required Intuit-specific fields inside `<SONRS>` and `<STMTRS>`

```sgml
OFXHEADER:100
DATA:OFXSGML
VERSION:102
SECURITY:NONE
ENCODING:USASCII
CHARSET:1252
COMPRESSION:NONE
OLDFILEUID:NONE
NEWFILEUID:NONE

<OFX>
<SIGNONMSGSRSV1>
<SONRS>
<STATUS>
<CODE>0
<SEVERITY>INFO
</STATUS>
<DTSERVER>20260228120000
<LANGUAGE>ENG
<FI>
<ORG>EXAMPLE BANK
<FID>10898
</FI>
<INTU.BID>2430
</SONRS>
</SIGNONMSGSRSV1>
<BANKMSGSRSV1>
<STMTTRNRS>
<TRNUID>1
<STATUS>
<CODE>0
<SEVERITY>INFO
</STATUS>
<STMTRS>
<CURDEF>USD
<BANKACCTFROM>
<BANKID>021000021
<ACCTID>0000123456
<ACCTTYPE>CHECKING
</BANKACCTFROM>
<BANKTRANLIST>
<DTSTART>20260201
<DTEND>20260228
<STMTTRN>
<TRNTYPE>DEBIT
<DTPOSTED>20260203
<TRNAMT>-312.40
<FITID>20260203-31240-001
<NAME>AWS CLOUD EXAMPLE
<MEMO>REF-88491
</STMTTRN>
</BANKTRANLIST>
<LEDGERBAL>
<BALAMT>1837.60
<DTASOF>20260228
</LEDGERBAL>
</STMTRS>
</STMTTRNRS>
</BANKMSGSRSV1>
</OFX>
```

## Critical QBO validation rules

| Tag / Field | Requirement | Common failure mode |
| --- | --- | --- |
| `<INTU.BID>` | Must be a valid numeric Intuit Bank ID present in QuickBooks' active `fidir.txt` directory (and permitted for Web Connect on the target account type: Bank vs Credit Card). | Missing `<INTU.BID>` or inactive BID triggers **QuickBooks error OL-221 / OL-222** ("QuickBooks is unable to verify the Financial Institution information"). |
| `<BANKMSGSRSV1>` vs `<CREDITCARDMSGSRSV1>` | Checking/Savings use `<BANKMSGSRSV1>` + `<BANKACCTFROM>` (`CHECKING`/`SAVINGS`). Corporate & credit cards (e.g., Brex Card) must use `<CREDITCARDMSGSRSV1>` + `<CCACCTFROM>`. | Sending credit card charges inside `<BANKACCTFROM>` flips signs or blocks matching against a QuickBooks Credit Card register. |
| `<CURDEF>` | ISO 4217 currency code matching the target QuickBooks account (`USD`, `EUR`, `GBP`, etc.). | Mixing multi-currency Wise or Revolut pockets into a single `.qbo` file causes silent FX mismatches. Export one `.qbo` per currency pocket. |
| `<FITID>` | Deterministic, globally unique per transaction within the account (`<= 255` chars, ASCII only, no spaces). | Non-deterministic random UUIDs cause duplicate transactions on re-import; identical `FITID` values cause QuickBooks to drop legitimate same-day purchases. |
| `<NAME>` / `<MEMO>` | `<NAME>` max 32 chars in legacy QuickBooks Desktop; put overflow into `<MEMO>` and escape `&`, `<`, `>`. | Unescaped `&` (e.g., `AT&T`) breaks SGML/XML parsing and raises **OL-222**. |
| `<TRNAMT>` sign | Outflows/expenses are **negative** (`-312.40`); inflows/deposits are **positive** (`4250.00`), including on credit card statements where purchases are negative and payments are positive. | Brex and many card PDFs print purchases as positive numbers — invert signs before writing `<TRNAMT>`. |

## QuickBooks 3-Column & 4-Column CSV Fallback

When a bank (such as a regional institution, neobank, or multi-currency pocket) does not publish an active Web Connect `INTU.BID`, QuickBooks Online accepts clean CSV uploads in either format:

- **3-Column CSV**: `Date,Description,Amount` (`MM/DD/YYYY` or `DD/MM/YYYY`, single signed decimal — negative for money out, positive for money in, no currency symbols or thousands separators).
- **4-Column CSV**: `Date,Description,Credit,Debit` (both columns positive numbers; leave the unused column blank).

See also the general [OFX 1.02 field guide](ofx-field-guide.md) and [StatementDrop OFX/QBO Converter](https://statementdrop.com/ofx-converter) (runs 100% locally in the browser with zero file uploads).
