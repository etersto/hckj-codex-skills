# Report Playbooks

Use this reference when the user provides Amazon Ads CSV/Excel reports or screenshots of report tables.

## Search Term Report

Primary purpose: identify real customer queries that generated impressions, clicks, spend, orders, and sales.

Recommended columns:

- Customer Search Term
- Campaign Name
- Ad Group Name
- Match Type
- Impressions
- Clicks
- Spend
- 7 Day Total Orders
- 7 Day Total Sales
- ACOS
- CPC

Actions:

| Pattern | Action |
| --- | --- |
| Relevant, orders, ACOS below target | Add as exact keyword; consider higher bid |
| Relevant, orders, ACOS above target | Keep but lower bid; test listing/CVR |
| Irrelevant, any spend | Negative exact or negative phrase |
| Relevant, clicks, no orders, spend below target CPA | Keep observing |
| Relevant, clicks, no orders, spend above target CPA | Lower bid or pause; do not necessarily negative |
| High impressions, low CTR | Lower bid or negative if mismatch; inspect main image/price |

## Targeting Report

Primary purpose: evaluate keyword/ASIN targets chosen by the seller.

Segment by:

- Automatic targeting groups: close match, loose match, substitutes, complements
- Manual keyword match: broad, phrase, exact
- Product targeting: ASIN, category, brand, price/rating refinements

Actions:

- Move converting broad/auto Search Terms into exact campaigns.
- Keep discovery targets budget-capped.
- Reduce broad targets that spend without producing useful Search Terms.
- Separate branded, generic, competitor, and ASIN targeting when volume allows.

## Campaign Report

Primary purpose: find structural budget and campaign-level problems.

Check:

- Campaign status
- Daily budget
- Budget usage
- Impressions and spend distribution
- Sales and ACOS by campaign type
- Naming clarity

Actions:

- Do not let discovery campaigns consume all budget if exact winners are constrained.
- Re-enable historically profitable campaigns only after checking current eligibility, Buy Box, inventory, and price.
- Split campaigns when one campaign mixes discovery and proven exact targets.

## Placement Report

Primary purpose: determine whether Top of Search, Rest of Search, or Product Pages is driving spend and sales.

Actions:

- If Top of Search has strong CVR and acceptable ACOS, modestly increase placement multiplier.
- If Top of Search spends with high ACOS, reduce placement multiplier before cutting all bids.
- If Product Pages converts cheaply, consider ASIN targeting expansion.
- If Rest of Search has volume but poor CVR, refine keywords and bids.

## Advertised Product Report

Primary purpose: compare advertised ASINs and child variations.

Actions:

- Check if spend is going to the wrong variation.
- Prefer advertising the strongest child ASIN by price, review count, image, and availability.
- Pause ASINs with broken inventory, weak price, or low conversion unless testing intentionally.

