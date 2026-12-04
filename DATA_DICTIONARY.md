# Data dictionary

IDs are stable IDs from The Insider Index database and link the datasets together (UUIDs, except `trade_id`, which is a UUID and a hash joined by a colon). `member_id` links `congress_trades` to `congress_members`, `filing_id` links holdings to filings, and `entity_id` links filings and holdings to `entities`. Dates are ISO 8601. In the CSV files an empty field means no value. Text fields are copied as they appear in the source filing, with one exception: any 9-character token in a text field that has the shape and check digit of a CUSIP is replaced with `[CUSIP removed]`. That can also catch a few other identifiers of the same shape. XML character codes left in names by our parser (such as `&amp;`) are decoded to the characters they stand for. Timestamps are UTC in ISO 8601 form, for example `2026-01-29T05:58:54.525Z`. Each dataset ships as `.csv.gz` and `.parquet` with the same rows and columns.

## congress_trades
One row per transaction line in a House periodic transaction report (PTR) that we parsed ourselves: 482 lines from 49 reports, with trade dates from 2024-10-23 to 2026-01-20. Lines where our parser ran several report lines together into one were left out. `issuer_name` is the asset text as printed, and can include the report's own description note (lines starting `D:`).

| Column | Meaning |
|---|---|
| trade_id | Our ID for the transaction line |
| member_id | The filer, in `congress_members` |
| member_name | The filer's name as we recorded it |
| chamber, state, party | The filer's chamber, state and party |
| ticker_as_printed | The ticker printed on the report, where there was one. Not checked against any reference |
| issuer_name | The asset as printed on the report, sometimes followed by the report's description note |
| transaction_type | `PURCHASE`, `SALE`, `SALE_PARTIAL` or `EXCHANGE` |
| owner | Whose account: `SELF`, `SPOUSE`, `JOINT` or `DEPENDENT_CHILD` |
| amount_min, amount_max | The disclosed amount range in whole US dollars, for example 1001 and 15000 for "$1,001 - $15,000". Reports give a range, not an exact amount. Empty where we could not read the amount |
| trade_date | The transaction date as reported |
| filed_date | The date the report was filed with the Clerk |
| clerk_document_id | The House Clerk's document ID: the number in the PDF's file name |
| row_in_document | The transaction's row in that report as we parsed it, counting from 0 |
| source_url | The official PDF at disclosures-clerk.house.gov |
| out_of_scope | A flag our pipeline stored on the line (242 true, 240 false). The rule that set it is no longer documented, so treat it as a note, not a filter. Every line is published either way |
| quality_flags | Notes our parser attached, written as a list in braces, for example `{AMOUNT_RANGE_ONLY,LATE_FILING}`. The notes are `AMOUNT_RANGE_ONLY`, `LATE_FILING` and `TICKER_MISSING` |
| parse_warnings | Problems our parser hit on the line, in the same list form (`{}` when there were none), for example `{AMOUNT_PARSE_FAILED}` |

## congress_members
Members of Congress from the congressional roster: `member_id`, `slug`, `first_name`, `last_name`, `state`, `district`, `party`, `chamber`, `role`, `bioguide_id` (the Biographical Directory ID), `is_active` (in office when the roster was last read), `retrieved_at` (when it was read).

## congress_member_aliases
Other spellings of members' names that we used to match reports to members: `alias_id`, `member_id`, `alias_name`, and `source` (`CONGRESS_GOV` from the roster, `MANUAL_ALIAS` added by us).

## 13f_filings and nport_filings
One row per SEC filing we collected: `filing_id`, `entity_id` (the filer, in `entities`), `cik` (the filer's SEC Central Index Key), `accession_number` (the SEC's ID for the filing), `filing_type` (`13F-HR`, `13F-HR/A` or `NPORT-P`), `filing_date`, `report_period` (the period the filing covers), `is_amendment` (as we recorded it; `filing_type` is the authoritative marker of an amendment), `source_url` (the EDGAR document or filing folder we read), `primary_doc` (the primary document's file name where we recorded it; often empty). Report periods run from 2016-12-31 to 2026-06-30 for 13F filings and from 2025-06-30 to 2026-07-31 for N-PORT filings.
Every filing we collected is listed, including filings with no rows in the holdings files (see below). Amendments (13F-HR/A) are published as filed. Some restate a whole report and some add to it, so read both before combining an amendment with the original for the same period.

## entities
The filers of the published SEC filings: `entity_id`, `entity_type` (`hedge_fund` or `index_fund`, our label), `legal_name`, `cik`, `source_url` (where we recorded one: 17 of 62 entities).

## 13f_holdings
One row per information-table entry we parsed: 324,205 rows from 108 filings, report periods 2016-12-31 to 2026-06-30. `position_source` says where each row's position in the filing comes from. 215,779 rows: stored when we parsed the filing (`filing`). For rows from filings we parsed before we stored positions, we read each filing again from EDGAR for this release and matched the row to its entry on issuer, class title, amount, put/call and investment discretion: 108,415 rows matched exactly one entry (`rebuilt`), 4 matched several entries that all carry the same security and were assigned one to one, a row whose value equals an entry's value taking that entry first (`rebuilt_tie`), and 7 could not be matched to one entry, so their `position_in_filing` is empty (`unmatched`). We read every one of the 108 filings again from EDGAR: 5 are incomplete, because our parser stored fewer rows than the filing lists (55,354 entries in all are not here). Every row with a position has `value_as_filed` byte-for-byte equal to the filing's `value`.

| Column | Meaning |
|---|---|
| holding_id | Our ID for the row |
| filing_id, entity_id, cik | The filing, its filer, and the filer's CIK |
| accession_number | The SEC accession number of the filing this row came from |
| filing_type, report_period | From the filing |
| position_in_filing | Where the entry sits: `infoTable[n]` is the n-th `<infoTable>` element in the filing's information table, counting from 0. Empty where `position_source` is `unmatched` |
| position_source | Where the position comes from: `filing`, `rebuilt`, `rebuilt_tie` or `unmatched` (above) |
| issuer_name, class_title | `nameOfIssuer` and `titleOfClass` as filed |
| shares | `sshPrnamt` as filed: a number of shares or a principal amount. We never stored the filing's `sshPrnamtType` (SH or PRN), so this column does not tell shares from principal: check the filing, by `accession_number` and `position_in_filing` |
| put_call | `PUT`, `CALL`, or `NONE` when the entry is not an option |
| investment_discretion | `investmentDiscretion` as filed |
| voting_auth_sole, voting_auth_shared, voting_auth_none | `votingAuthority` as filed, where we recorded it. In practice almost always empty: `sole` has values on 5,040 rows, and `shared` and `none` on none |
| value_as_filed | The entry's `value` exactly as filed. Read "Value units" below |
| value_unit | Our reading of the filing's unit for `value_as_filed`: `USD` (whole US dollars) or `USD_thousands` (thousands of US dollars). Same on every row of a filing. Read "Value units" below |
| source_url | The information table on EDGAR |

### Value units (measured per filing, not assumed)
The SEC's instructions call for whole US dollars in filings made since January 2023. We did not assume that. For each filing we measured the median of `value_as_filed ÷ shares` over its non-option entries, which gives an implied price per unit. We did not record whether an entry is shares or a principal amount, so bond-heavy filings can sit lower.
- 96 of 108 filings: median 6.18 or more, consistent with **whole US dollars**.
- 1 filing(s): median between 1 and 5, **inconclusive**. Check the filing.
- 6 filings (0001086364-17-000003 and 0000950123-17-007477 and 0001172661-20-000286 and 0001536411-25-000017 and 0001536411-26-000004 and 0001536411-26-000006, CIK 0001086364, 0001536411, 0001541996, 0001569391): median about 0.09, consistent with **thousands of US dollars**.
- 5 filings: no non-option entries with a quantity, so their units can't be measured this way.

The values are published exactly as filed and never converted. `value_unit` gives our reading per filing: `USD_thousands` for the 7 filings whose median is below 1, or that can't be measured and were filed before 3 January 2023 (when the SEC switched to whole dollars); `USD` for the other 101. We checked every filing read as thousands, and the one in between, against the filing itself. One filer (CIK 0001536411) still reports thousands in filings made after 2023. Multiply `value_as_filed` by 1,000 where `value_unit` is `USD_thousands` before adding values across filings.

| report_period | accession_number | cik | entries measured | median value ÷ shares | reading |
|---|---|---|---:|---:|---|
| 2016-12-31 | 0001086364-17-000003 | 0001086364 | 4,428 | 0.0312 | consistent with thousands of US dollars |
| 2017-06-30 | 0000950123-17-007477 | 0001569391 | 2,808 | 0.0266 | consistent with thousands of US dollars |
| 2019-09-30 | 0001172661-20-000286 | 0001541996 | 1 | 0.0015 | consistent with thousands of US dollars |
| 2020-09-30 | 0001567619-20-019906 | 0001048445 | 0 | — | not measurable (no non-option entries with a quantity) |
| 2023-06-30 | 0000902664-23-004419 | 0001159159 | 9 | 65.44 | consistent with whole US dollars |
| 2023-06-30 | 0001104659-23-108468 | 0001163165 | 0 | — | not measurable (no non-option entries with a quantity) |
| 2023-12-31 | 0001172661-24-001512 | 0001079114 | 116 | 24.47 | consistent with whole US dollars |
| 2024-06-30 | 0001086364-24-008417 | 0001364742 | 4,841 | 28.38 | consistent with whole US dollars |
| 2025-03-31 | 0000950123-25-008361 | 0001067983 | 4 | 117.56 | consistent with whole US dollars |
| 2025-06-30 | 0000950123-25-008343 | 0001067983 | 82 | 93.42 | consistent with whole US dollars |
| 2025-09-30 | 0000019617-25-001093 | 0000019617 | 28,292 | 57.27 | consistent with whole US dollars |
| 2025-09-30 | 0000102909-26-000031 | 0000102909 | 17,685 | 30.44 | consistent with whole US dollars |
| 2025-09-30 | 0000354204-25-001337 | 0000354204 | 13,709 | 37.21 | consistent with whole US dollars |
| 2025-09-30 | 0000902664-25-004988 | 0001061165 | 25 | 219.57 | consistent with whole US dollars |
| 2025-09-30 | 0000902664-25-005042 | 0001603466 | 1,367 | 33.66 | consistent with whole US dollars |
| 2025-09-30 | 0000902664-25-005044 | 0001029160 | 173 | 40.26 | consistent with whole US dollars |
| 2025-09-30 | 0000919574-25-006907 | 0001389507 | 86 | 39.55 | consistent with whole US dollars |
| 2025-09-30 | 0000919574-25-006931 | 0001167483 | 56 | 118.52 | consistent with whole US dollars |
| 2025-09-30 | 0001037389-25-000064 | 0001037389 | 3,457 | 22.61 | consistent with whole US dollars |
| 2025-09-30 | 0001040273-25-000003 | 0001040273 | 44 | 111.53 | consistent with whole US dollars |
| 2025-09-30 | 0001103804-25-000010 | 0001103804 | 78 | 99.50 | consistent with whole US dollars |
| 2025-09-30 | 0001104659-25-112505 | 0001009207 | 4,329 | 31.68 | consistent with whole US dollars |
| 2025-09-30 | 0001104659-25-112514 | 0001423053 | 8,184 | 29.93 | consistent with whole US dollars |
| 2025-09-30 | 0001107310-25-000003 | 0001107310 | 43 | 88.84 | consistent with whole US dollars |
| 2025-09-30 | 0001167557-25-000065 | 0001167557 | 5,994 | 43.17 | consistent with whole US dollars |
| 2025-09-30 | 0001172661-25-004764 | 0001410830 | 3 | 6.18 | consistent with whole US dollars |
| 2025-09-30 | 0001172661-25-004777 | 0001350694 | 1,014 | 80.79 | consistent with whole US dollars |
| 2025-09-30 | 0001172661-25-004806 | 0001535392 | 178 | 15.09 | consistent with whole US dollars |
| 2025-09-30 | 0001172661-25-004963 | 0001747057 | 38 | 93.96 | consistent with whole US dollars |
| 2025-09-30 | 0001172661-25-005025 | 0001387322 | 36 | 179.74 | consistent with whole US dollars |
| 2025-09-30 | 0001172661-25-005039 | 0001336528 | 11 | 82.17 | consistent with whole US dollars |
| 2025-09-30 | 0001193125-25-282901 | 0001067983 | 88 | 96.97 | consistent with whole US dollars |
| 2025-09-30 | 0001353316-25-000010 | 0001353316 | 30 | 112.17 | consistent with whole US dollars |
| 2025-09-30 | 0001437749-26-001178 | 0000783412 | 4 | 74.10 | consistent with whole US dollars |
| 2025-09-30 | 0001443689-25-000020 | 0001443689 | 62 | 101.48 | consistent with whole US dollars |
| 2025-09-30 | 0001536411-25-000017 | 0001536411 | 62 | 0.0882 | consistent with thousands of US dollars |
| 2025-09-30 | 0001541617-25-000013 | 0001541617 | 23 | 143.18 | consistent with whole US dollars |
| 2025-09-30 | 0001656456-25-000007 | 0001656456 | 45 | 128.92 | consistent with whole US dollars |
| 2025-09-30 | 0001798849-25-000015 | 0001798849 | 48 | 133.90 | consistent with whole US dollars |
| 2025-09-30 | 0001962552-25-000005 | 0001962552 | 22 | 216.07 | consistent with whole US dollars |
| 2025-12-31 | 0000905148-26-000846 | 0001138995 | 54 | 78.38 | consistent with whole US dollars |
| 2025-12-31 | 0001013594-26-000257 | 0001035674 | 9 | 24.21 | consistent with whole US dollars |
| 2025-12-31 | 0001013594-26-000272 | 0001791786 | 21 | 36.54 | consistent with whole US dollars |
| 2026-03-31 | 0000019617-26-000212 | 0000019617 | 361 | 1.03 | inconclusive: check the filing |
| 2026-03-31 | 0000019617-26-000225 | 0000019617 | 31,894 | 56.57 | consistent with whole US dollars |
| 2026-03-31 | 0000354204-26-000581 | 0000354204 | 13,635 | 38.01 | consistent with whole US dollars |
| 2026-03-31 | 0000902664-26-002529 | 0001029160 | 250 | 49.69 | consistent with whole US dollars |
| 2026-03-31 | 0000905148-26-002354 | 0001138995 | 41 | 67.30 | consistent with whole US dollars |
| 2026-03-31 | 0000919574-26-003353 | 0001389507 | 77 | 46.42 | consistent with whole US dollars |
| 2026-03-31 | 0000919574-26-003362 | 0001167483 | 54 | 66.06 | consistent with whole US dollars |
| 2026-03-31 | 0000919574-26-003439 | 0001061165 | 36 | 292.01 | consistent with whole US dollars |
| 2026-03-31 | 0000919574-26-003476 | 0001603466 | 1,983 | 27.70 | consistent with whole US dollars |
| 2026-03-31 | 0001013594-26-000611 | 0001035674 | 9 | 14.46 | consistent with whole US dollars |
| 2026-03-31 | 0001013594-26-000613 | 0001791786 | 19 | 37.21 | consistent with whole US dollars |
| 2026-03-31 | 0001037389-26-000033 | 0001037389 | 3,213 | 20.57 | consistent with whole US dollars |
| 2026-03-31 | 0001040273-26-000002 | 0001040273 | 33 | 182.43 | consistent with whole US dollars |
| 2026-03-31 | 0001103804-26-000004 | 0001103804 | 77 | 122.12 | consistent with whole US dollars |
| 2026-03-31 | 0001104659-26-062472 | 0001009207 | 4,525 | 32.18 | consistent with whole US dollars |
| 2026-03-31 | 0001104659-26-062477 | 0001423053 | 8,285 | 30.57 | consistent with whole US dollars |
| 2026-03-31 | 0001107310-26-000002 | 0001107310 | 33 | 85.02 | consistent with whole US dollars |
| 2026-03-31 | 0001167557-26-000115 | 0001167557 | 20,830 | 40.82 | consistent with whole US dollars |
| 2026-03-31 | 0001172661-26-001967 | 0001410830 | 1 | 6.69 | consistent with whole US dollars |
| 2026-03-31 | 0001172661-26-002101 | 0001535392 | 427 | 21.07 | consistent with whole US dollars |
| 2026-03-31 | 0001172661-26-002159 | 0001387322 | 35 | 229.81 | consistent with whole US dollars |
| 2026-03-31 | 0001172661-26-002178 | 0001747057 | 44 | 178.41 | consistent with whole US dollars |
| 2026-03-31 | 0001172661-26-002336 | 0001336528 | 11 | 73.90 | consistent with whole US dollars |
| 2026-03-31 | 0001193125-26-226661 | 0001067983 | 90 | 91.64 | consistent with whole US dollars |
| 2026-03-31 | 0001350694-26-000002 | 0001350694 | 993 | 77.40 | consistent with whole US dollars |
| 2026-03-31 | 0001353316-26-000003 | 0001353316 | 34 | 87.22 | consistent with whole US dollars |
| 2026-03-31 | 0001437749-26-012379 | 0000783412 | 4 | 65.81 | consistent with whole US dollars |
| 2026-03-31 | 0001443689-26-000006 | 0001443689 | 65 | 113.40 | consistent with whole US dollars |
| 2026-03-31 | 0001536411-26-000004 | 0001536411 | 65 | 0.0921 | consistent with thousands of US dollars |
| 2026-03-31 | 0001541617-26-000006 | 0001541617 | 13 | 174.40 | consistent with whole US dollars |
| 2026-03-31 | 0001656456-26-000002 | 0001656456 | 31 | 146.14 | consistent with whole US dollars |
| 2026-03-31 | 0001798849-26-000006 | 0001798849 | 37 | 90.07 | consistent with whole US dollars |
| 2026-03-31 | 0001962552-26-000005 | 0001962552 | 20 | 158.54 | consistent with whole US dollars |
| 2026-06-30 | 0000019617-26-000325 | 0000019617 | 33,002 | 60.67 | consistent with whole US dollars |
| 2026-06-30 | 0000354204-26-000866 | 0000354204 | 13,716 | 42.34 | consistent with whole US dollars |
| 2026-06-30 | 0000902664-26-003015 | 0001107310 | 0 | — | not measurable (no non-option entries with a quantity) |
| 2026-06-30 | 0000902664-26-003507 | 0001029160 | 254 | 64.85 | consistent with whole US dollars |
| 2026-06-30 | 0000905148-26-003712 | 0001138995 | 42 | 125.15 | consistent with whole US dollars |
| 2026-06-30 | 0000919574-26-005426 | 0001389507 | 113 | 82.13 | consistent with whole US dollars |
| 2026-06-30 | 0000919574-26-005427 | 0001167483 | 46 | 172.22 | consistent with whole US dollars |
| 2026-06-30 | 0000919574-26-005485 | 0001061165 | 34 | 278.92 | consistent with whole US dollars |
| 2026-06-30 | 0000919574-26-005520 | 0001603466 | 1,978 | 31.66 | consistent with whole US dollars |
| 2026-06-30 | 0001013594-26-000913 | 0001035674 | 8 | 13.36 | consistent with whole US dollars |
| 2026-06-30 | 0001013594-26-000915 | 0001791786 | 17 | 45.11 | consistent with whole US dollars |
| 2026-06-30 | 0001037389-26-000059 | 0001037389 | 3,140 | 24.43 | consistent with whole US dollars |
| 2026-06-30 | 0001040273-26-000003 | 0001040273 | 42 | 80.71 | consistent with whole US dollars |
| 2026-06-30 | 0001103804-26-000006 | 0001103804 | 90 | 97.96 | consistent with whole US dollars |
| 2026-06-30 | 0001104659-26-097200 | 0001423053 | 8,500 | 30.71 | consistent with whole US dollars |
| 2026-06-30 | 0001104659-26-097217 | 0001009207 | 4,922 | 35.42 | consistent with whole US dollars |
| 2026-06-30 | 0001104659-26-104387 | 0001423053 | 8,495 | 30.73 | consistent with whole US dollars |
| 2026-06-30 | 0001167557-26-000226 | 0001167557 | 21,074 | 44.99 | consistent with whole US dollars |
| 2026-06-30 | 0001172661-26-003407 | 0001410830 | 0 | — | not measurable (no non-option entries with a quantity) |
| 2026-06-30 | 0001172661-26-003546 | 0001535392 | 426 | 19.13 | consistent with whole US dollars |
| 2026-06-30 | 0001172661-26-003662 | 0001747057 | 55 | 163.31 | consistent with whole US dollars |
| 2026-06-30 | 0001172661-26-003733 | 0001387322 | 35 | 335.90 | consistent with whole US dollars |
| 2026-06-30 | 0001193125-26-350234 | 0001962552 | 0 | — | not measurable (no non-option entries with a quantity) |
| 2026-06-30 | 0001193125-26-352200 | 0001067983 | 89 | 101.26 | consistent with whole US dollars |
| 2026-06-30 | 0001350694-26-000003 | 0001350694 | 997 | 85.75 | consistent with whole US dollars |
| 2026-06-30 | 0001353316-26-000004 | 0001353316 | 32 | 104.13 | consistent with whole US dollars |
| 2026-06-30 | 0001437749-26-023711 | 0000783412 | 4 | 71.52 | consistent with whole US dollars |
| 2026-06-30 | 0001443689-26-000009 | 0001443689 | 61 | 103.96 | consistent with whole US dollars |
| 2026-06-30 | 0001536411-26-000006 | 0001536411 | 86 | 0.0884 | consistent with thousands of US dollars |
| 2026-06-30 | 0001541617-26-000008 | 0001541617 | 20 | 278.10 | consistent with whole US dollars |
| 2026-06-30 | 0001656456-26-000003 | 0001656456 | 25 | 184.79 | consistent with whole US dollars |
| 2026-06-30 | 0001798849-26-000010 | 0001798849 | 36 | 89.04 | consistent with whole US dollars |

## nport_holdings
One row per investment (`<invstOrSec>`) we parsed from N-PORT-P filings: 104,641 rows from 156 filings, report periods 2025-06-30 to 2026-07-31. `position_source` works as in `13f_holdings` (matched on issuer, title and balance): 98,083 `filing`, 6,291 `rebuilt`, 28 `rebuilt_tie`, 239 `unmatched`. We read every one of the 156 filings again from EDGAR: 71 are incomplete, because our parser stored fewer rows than the filing lists (15,275 investments in all are not here, most of them equities). 693 of the 849 filings in `nport_filings` have no rows here: 692 are index records whose holdings we never parsed, and 1 is a filing we parsed without storing any holdings.

| Column | Meaning |
|---|---|
| holding_id, filing_id, entity_id, cik, accession_number, report_period | As in `13f_holdings` |
| position_in_filing | `invstOrSec[n]` is the n-th `<invstOrSec>` element in the filing, counting from 0. Empty where `position_source` is `unmatched` |
| position_source | Where the position comes from: `filing`, `rebuilt`, `rebuilt_tie` or `unmatched` (as in `13f_holdings`) |
| issuer_name, class_title | The investment's name as filed, and its title as filed. Where a filing gave no title, our parser stored the asset category, or `EQUITY` if there was none |
| shares | The investment's quantity: `balance` as filed, stored as a whole number (fractional amounts are rounded). Use `balance_as_filed` for the exact filed value where it is present |
| balance_as_filed | `balance` exactly as filed: the quantity held, in the unit given by `units_as_filed` (23,333 rows; empty where we did not keep the filed value) |
| units_as_filed | `units` as filed, where we recorded it: `NS` number of shares, `PA` principal amount, `NC` number of contracts, `OU` other units. Empty on 81,308 rows. Our parser wrote `NS` if a filing gave no units; the form requires units, so this should not happen, but we cannot rule it out |
| lei | The issuer's Legal Entity Identifier as filed |
| asset_type, country, maturity_date | Asset category, country and maturity date as filed, where recorded |
| val_usd_as_filed | `valUSD` as filed: the investment's value in **US dollars** (the field's unit under the N-PORT form), so it needs no unit column. Numerically equal to the filing on every row we compared, without trailing zeros (`19019327.60000000` is stored as `19019327.6`), except one filing (0001193125-26-182055) where the filer wrote binary noise past the cent (`1185881904.900000095367`), which we stored rounded (`1185881904.9`); the difference is under one cent. Empty on 6,558 rows from filings parsed before we kept the filed value: read it from the filing at the row's position. Never stored in thousands |
| source_url | The filing on EDGAR |

The N-PORT `isin` field is not included, because a U.S. ISIN contains the security's CUSIP. You can read it from the filing at the same position.

## Column reference
For every column: its type, its source class (P1 = taken from the official filing or roster; P2 = added or normalised by The Insider Index, CC BY 4.0), and an example value from the data.


### congress_trades
| Column | Type | Class | Example |
|---|---|---|---|
| trade_id | VARCHAR | P2 | `65435188-ec59-41db-a331-138b644381e5:dbf36b4ea01e89f49de0…` |
| member_id | VARCHAR | P2 | `1df270b2-31fd-4dbf-92ee-77f979f94261` |
| member_name | VARCHAR | P1 | `Donald S. Beyer` |
| chamber | VARCHAR | P1 | `HOUSE` |
| state | VARCHAR | P1 | `VA` |
| party | VARCHAR | P1 | `D` |
| ticker_as_printed | VARCHAR | P1 | `STT` |
| issuer_name | VARCHAR | P1 | `Dallas Tex Area Rapid 5.00% 12/01/25 [GS]` |
| transaction_type | VARCHAR | P2 | `EXCHANGE` |
| owner | VARCHAR | P2 | `JOINT` |
| amount_min | BIGINT | P1 | `1001` |
| amount_max | BIGINT | P1 | `15000` |
| trade_date | DATE | P1 | `2024-12-02` |
| filed_date | DATE | P1 | `2025-01-06` |
| clerk_document_id | VARCHAR | P2 | `20026517` |
| row_in_document | INTEGER | P2 | `0` |
| source_url | VARCHAR | P1 | `https://disclosures-clerk.house.gov/public_disc/ptr-pdfs/…` |
| out_of_scope | BOOLEAN | P2 | `true` |
| quality_flags | VARCHAR | P2 | `{TICKER_MISSING}` |
| parse_warnings | VARCHAR | P2 | `{AMOUNT_PARSE_FAILED}` |

### congress_members
| Column | Type | Class | Example |
|---|---|---|---|
| member_id | VARCHAR | P2 | `2dbe77e9-ee0f-4ea4-9e2e-a25db0838c23` |
| slug | VARCHAR | P2 | `almas-adams` |
| first_name | VARCHAR | P1 | `Alma S.` |
| last_name | VARCHAR | P1 | `Adams` |
| state | VARCHAR | P1 | `NC` |
| district | VARCHAR | P1 | `12` |
| party | VARCHAR | P1 | `D` |
| chamber | VARCHAR | P1 | `HOUSE` |
| role | VARCHAR | P1 | `Representative` |
| bioguide_id | VARCHAR | P1 | `A000370` |
| is_active | BOOLEAN | P1 | `true` |
| retrieved_at | VARCHAR | P1 | `2026-01-29T05:58:54.525Z` |

### congress_member_aliases
| Column | Type | Class | Example |
|---|---|---|---|
| alias_id | VARCHAR | P2 | `0a2361fd-1a01-45cf-a2cc-8015e5a30cd1` |
| member_id | VARCHAR | P2 | `002345b3-2641-452f-b36c-f40f7f34e1d9` |
| alias_name | VARCHAR | P1 | `Michael K. Simpson` |
| source | VARCHAR | P1 | `CONGRESS_GOV` |

### 13f_filings
| Column | Type | Class | Example |
|---|---|---|---|
| filing_id | VARCHAR | P2 | `65c78fb8-f9c3-4d10-bd13-c3084977c197` |
| entity_id | VARCHAR | P2 | `49bfa400-ac0c-4899-93eb-53d6e8bb961e` |
| cik | VARCHAR | P1 | `0001086364` |
| accession_number | VARCHAR | P1 | `0001086364-17-000003` |
| filing_type | VARCHAR | P1 | `13F-HR` |
| filing_date | DATE | P1 | `2017-02-10` |
| report_period | DATE | P1 | `2016-12-31` |
| is_amendment | BOOLEAN | P1 | `false` |
| source_url | VARCHAR | P1 | `https://www.sec.gov/Archives/edgar/data/1086364/000108636…` |
| primary_doc | VARCHAR | P1 | `xslForm13F_X02/primary_doc.xml` |

### 13f_holdings
| Column | Type | Class | Example |
|---|---|---|---|
| holding_id | VARCHAR | P2 | `002ff8e3-737d-470d-8fed-2c7831fb2158` |
| filing_id | VARCHAR | P2 | `65c78fb8-f9c3-4d10-bd13-c3084977c197` |
| entity_id | VARCHAR | P2 | `49bfa400-ac0c-4899-93eb-53d6e8bb961e` |
| cik | VARCHAR | P1 | `0001086364` |
| accession_number | VARCHAR | P1 | `0001086364-17-000003` |
| filing_type | VARCHAR | P1 | `13F-HR` |
| report_period | DATE | P1 | `2016-12-31` |
| position_in_filing | VARCHAR | P2 | `infoTable[1140]` |
| position_source | VARCHAR | P2 | `rebuilt` |
| issuer_name | VARCHAR | P1 | `CVR ENERGY INC` |
| class_title | VARCHAR | P1 | `COM` |
| shares | BIGINT | P1 | `7847` |
| put_call | VARCHAR | P1 | `NONE` |
| investment_discretion | VARCHAR | P1 | `SOLE` |
| voting_auth_sole | BIGINT | P1 | `560475` |
| voting_auth_shared | BIGINT | P1 | `0` |
| voting_auth_none | BIGINT | P1 | `56644` |
| value_as_filed | VARCHAR | P1 | `199` |
| value_unit | VARCHAR | P2 | `USD_thousands` |
| source_url | VARCHAR | P1 | `https://www.sec.gov/Archives/edgar/data/1086364/000108636…` |

### nport_filings
| Column | Type | Class | Example |
|---|---|---|---|
| filing_id | VARCHAR | P2 | `7d3ca001-fd5d-484c-9f5a-80c7af58f4d5` |
| entity_id | VARCHAR | P2 | `12b083cc-9624-445e-bb24-c535aa4717b4` |
| cik | VARCHAR | P1 | `0000884394` |
| accession_number | VARCHAR | P1 | `0001752724-25-211156` |
| filing_type | VARCHAR | P1 | `NPORT-P` |
| filing_date | DATE | P1 | `2025-08-28` |
| report_period | DATE | P1 | `2025-06-30` |
| is_amendment | BOOLEAN | P1 | `false` |
| source_url | VARCHAR | P1 | `https://www.sec.gov/Archives/edgar/data/884394/0001752724…` |
| primary_doc | VARCHAR | P1 | (empty) |

### nport_holdings
| Column | Type | Class | Example |
|---|---|---|---|
| holding_id | VARCHAR | P2 | `00218593-ecdb-47b8-adc8-f652e8c5252e` |
| filing_id | VARCHAR | P2 | `7d3ca001-fd5d-484c-9f5a-80c7af58f4d5` |
| entity_id | VARCHAR | P2 | `12b083cc-9624-445e-bb24-c535aa4717b4` |
| cik | VARCHAR | P1 | `0000884394` |
| accession_number | VARCHAR | P1 | `0001752724-25-211156` |
| report_period | DATE | P1 | `2025-06-30` |
| position_in_filing | VARCHAR | P2 | `invstOrSec[102]` |
| position_source | VARCHAR | P2 | `filing` |
| issuer_name | VARCHAR | P1 | `General Dynamics Corp` |
| class_title | VARCHAR | P1 | `General Dynamics Corp` |
| shares | BIGINT | P1 | `3055086` |
| balance_as_filed | VARCHAR | P1 | `3055086` |
| units_as_filed | VARCHAR | P1 | `NS` |
| lei | VARCHAR | P1 | `9C1X8XOOTYY2FNYTVH06` |
| asset_type | VARCHAR | P1 | `EC` |
| country | VARCHAR | P1 | `US` |
| maturity_date | DATE | P1 | `2049-04-01` |
| val_usd_as_filed | VARCHAR | P1 | `891046382.76` |
| source_url | VARCHAR | P1 | `https://www.sec.gov/Archives/edgar/data/884394/0001752724…` |

### entities
| Column | Type | Class | Example |
|---|---|---|---|
| entity_id | VARCHAR | P2 | `49bfa400-ac0c-4899-93eb-53d6e8bb961e` |
| entity_type | VARCHAR | P2 | `hedge_fund` |
| legal_name | VARCHAR | P1 | `ADAGE CAPITAL MANAGEMENT LP` |
| cik | VARCHAR | P1 | `0001086364` |
| source_url | VARCHAR | P1 | `https://data.sec.gov/submissions/CIK0001159159.json` |
