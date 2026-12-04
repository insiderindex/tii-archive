# How the Insider Index convergence score worked

This is the full method behind the convergence score, written out from the code that computed it (algorithm versions `1.0.0-entity-first` and the pairwise "intersection-weighted" method). The scores themselves were built on licensed data, so they are not in this archive. With the method and the public filings in this archive, you can rebuild the same kind of score from official data.

Licence: CC BY 4.0. Credit "The Insider Index".

## The idea
A convergence score measures how strongly different kinds of holders point at the same security at the same time: members of Congress who disclosed purchases, hedge funds that reported positions in their 13F filings, and funds that reported positions in their N-PORT filings. A security held or bought by several of these holders scores higher than one held by only one of them.

## Step 1 · Weight each piece of evidence (0.1 to 1.0)

**A reported fund or hedge fund position.** The weight comes from the position's value in US dollars, on a log scale:

    weight = clamp((log10(value_usd) − 4) / 6, 0.1, 1.0)

So a $10,000 position or smaller weighs 0.1. A $1,000,000 position weighs about 0.33, and a $10,000,000,000 position weighs 1.0. A position with no value weighs 0.1.

**A congressional trade.** Only purchases count. The weight comes from the midpoint of the disclosed amount range, on a log scale between $1,000 and $50,000,000:

    midpoint = (amount_min + amount_max) / 2
    weight = clamp((log10(midpoint) − 3) / (log10(50,000,000) − 3), 0.1, 1.0)

If the amount is missing, the trade still counts, at the minimum weight.

## Step 2 · Choose the evidence window
- **Funds and hedge funds:** the holder's most recent reported positions, up to 500 rows per holder. 13F positions are reported up to 45 days after quarter end, and N-PORT positions come from the most recent filing.
- **Congress:** disclosures from the last 90 days. Members report trades up to 30–45 days after the trade.

## Step 3 · Combine the evidence per security
Group the evidence by security. Within each holder type, keep the **largest** single weight, so a security bought several times counts once, at its strongest.

## Step 4a · Score one security across all holder types (0–100)

    raw = congress_weight × m_congress + hedge_fund_weight × m_hedge_fund + fund_weight × m_fund
    score = round(raw / 3.4 × 100), clamped to 0–100

3.4 is the largest possible raw score under any mode. The mode multipliers `m` were:

| Mode | Congress | Hedge funds | Funds |
|---|---:|---:|---:|
| balanced | 1.0 | 1.0 | 1.0 |
| congress_heavy | 1.5 | 0.8 | 0.7 |
| institutional | 0.7 | 1.3 | 1.0 |
| conviction | 1.2 | 1.4 | 0.8 |

Bands: 80 and above "high", 60–79 "elevated", 40–59 "normal", below 40 "low".

## Step 4b · Score the overlap between two holders (0–1)
For two holders A and B, take every security both hold or bought. For each one:

    score = clamp((weight_A × s_A + weight_B × s_B) / 2.0, 0, 1)

The source multiplier `s` is 1.0 for a reported position and 0.7 for a congressional trade. Results are sorted by score (highest first), then by security, so the same inputs always give the same order.

## Properties
- **Deterministic.** The same inputs always produce the same score.
- **Breadth beats size.** Weights are on a log scale and capped at 1.0, so agreement between holder types moves the score more than one very large position does.
- **Lags are built in.** Every input is a public disclosure, and each arrives weeks after the fact.

## Rebuilding it from this archive
Use `13f_holdings` and `nport_holdings` for positions and `congress_trades` for purchases. To match securities across datasets you need a common identifier. You can look up each holding's CUSIP in its SEC filing (see the README); congressional reports give a ticker or issuer name as printed. Before computing position values, read the DATA_DICTIONARY on how each filing states its values.
