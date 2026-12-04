# The Insider Index archive

The finance and political side of The Insider Index has closed. This archive holds what we are allowed to share: congressional trades we parsed ourselves from House Clerk filings, hedge fund and fund holdings parsed from SEC filings, and the method behind our convergence score. It is free to download. No account. No catch.

## What's here

| Dataset | Rows | What it is |
|---|---:|---|
| `congress_trades` | 482 | Transactions from House periodic transaction reports, parsed by us from the Clerk's filings |
| `congress_members` | 537 | Members of Congress |
| `congress_member_aliases` | 547 | Other spellings of members' names we matched on |
| `13f_filings` | 108 | Hedge fund 13F-HR and 13F-HR/A filings |
| `13f_holdings` | 324,205 | Positions reported in those 13F filings |
| `nport_filings` | 849 | Fund N-PORT-P filings |
| `nport_holdings` | 104,641 | Investments reported in those N-PORT filings |
| `entities` | 62 | The funds and managers that filed them |
| `METHODOLOGY.md` | — | How the convergence score worked: the full method |

Each dataset ships twice, as `.csv.gz` and as `.parquet`, with the same rows and columns. Every column is described in `DATA_DICTIONARY.md`. `MANIFEST.json` gives each dataset's row count, coverage, source and licence, and each data and document file's size and SHA-256. `SHA256SUMS` lets you check your download (`shasum -a 256 -c SHA256SUMS`). `tii-archive-all.zip` bundles the files above into one download; its own SHA-256 is in `tii-archive-all.zip.sha256`, published next to it.

## Where it came from
- **Congressional trades:** periodic transaction reports filed with the Clerk of the U.S. House of Representatives, which we parsed ourselves. Each trade carries the Clerk's document ID, its row in that document, and the URL of the official PDF, so you can check it against the original filing.
- **Hedge fund holdings:** Form 13F-HR and 13F-HR/A filings on SEC EDGAR.
- **Fund holdings:** Form N-PORT-P filings on SEC EDGAR.
- **Members of Congress:** the congressional roster.

Every filing row carries its SEC accession number and its EDGAR URL. Every holding row carries the accession number of the filing it came from, and its position in that filing unless we could not match it.

## Positions in the filing
Each holding's `position_source` says where its position comes from. For filings we parsed before we stored positions, we read the filing again from EDGAR for this release and matched each row to its entry. 13F holdings: 215,779 `filing`, 108,415 `rebuilt`, 4 `rebuilt_tie`, 7 `unmatched`. N-PORT holdings: 98,083 `filing`, 6,291 `rebuilt`, 28 `rebuilt_tie`, 239 `unmatched` (`position_in_filing` empty; find the entry in the filing by issuer and amount). `DATA_DICTIONARY.md` explains each value.

692 of the 849 N-PORT filings are index records only, with no holdings rows. We read every holdings filing again from SEC EDGAR: 5 of the 108 13F filings and 71 of the 156 N-PORT filings are incomplete, because our parser stored fewer rows than the filing lists.

## Values
13F `value_as_filed` is exactly as filed, and filers report it in whole dollars or in thousands of dollars: `value_unit` says which (`USD` or `USD_thousands`, 7 filings in thousands). Multiply by 1,000 where it says `USD_thousands` before adding values across filings. N-PORT `val_usd_as_filed` is always US dollars, or empty where we did not keep the filed value. The 13F `shares` column does not tell shares from principal amount, because we never stored the filing's SH/PRN type: check the filing, by accession number and position.

## Getting the CUSIP for a holding
This archive does not include CUSIPs. You can still get the CUSIP of any holding from its SEC filing, which is public:
1. Open the filing's folder on EDGAR: `https://www.sec.gov/Archives/edgar/data/<cik>/<accession_number without dashes>/`. Open the information table (13F) or `primary_doc.xml` (N-PORT) as raw XML. If the holding's `source_url` ends in a formatted page (its path contains `xsl`), open the `.xml` file of the same name in that folder instead.
2. Go to the entry at the holding's `position_in_filing`. For example, `infoTable[12]` is the 13th `<infoTable>` element in a 13F information table (counting from 0), and `invstOrSec[12]` is the 13th `<invstOrSec>` element in an N-PORT filing.
3. Read the `<cusip>` element of that entry.

## What's not here, and why
We only publish what we're allowed to give away. Most of our congressional trade data, our convergence scores, ticker lookups, news articles and market prices came from licensed providers or were built on them, so they stay out. So do security CUSIPs, which you can still look up in each SEC filing, and anything about the people who used the app.

## How to use it
U.S. government records, including the congressional and SEC filings these datasets are parsed from, are in the public domain. Our methodology and our own normalised fields are licensed CC BY 4.0. Please credit "The Insider Index". The data is provided as is, without warranty. It reflects the filings as we parsed them.

### Restriction on congressional disclosure reports
Congressional financial disclosure reports are subject to the following restriction under 5 U.S.C. § 13107(c)(1):

> "It shall be unlawful for any person to obtain or use a report—
> (A) for any unlawful purpose;
> (B) for any commercial purpose, other than by news and communications media for dissemination to the general public;
> (C) for determining or establishing the credit rating of any individual; or
> (D) for use, directly or indirectly, in the solicitation of money for any political, charitable, or other purpose."
