# Metric Thresholds And Economics

Use this reference when interpreting Amazon US Sponsored Products metrics. Treat all thresholds as diagnostic heuristics, not universal rules. Category, price, review count, seasonality, and launch stage can change the standard.

## Core Formulas

- CTR = clicks / impressions
- CPC = spend / clicks
- CVR = orders / clicks
- ACOS = spend / sales
- ROAS = sales / spend
- CPA = spend / orders
- Target CPA = selling price x target ACOS
- Break-even ACOS is approximately gross margin percentage before ad spend

Avoid ratio claims when the denominator is zero.

## Diagnostic Direction

| Symptom | Primary bottleneck | First investigation |
| --- | --- | --- |
| Low impressions | Delivery or auction access | Eligibility, status, bid, targets, budget |
| Low CTR | Ad appeal or relevance | Main image, price, reviews, coupon, query relevance |
| High CPC | Auction cost or bid structure | Bid, placement multiplier, match type, competitor intensity |
| Low CVR | Listing or traffic intent | Price, reviews, offer, delivery, Search Term intent |
| High ACOS | CPC/CVR/economics mismatch | Target ACOS, CPA, converting terms, wasted spend |

## Practical Thresholds

Use these as starting points:

- CTR below 0.2%: usually weak relevance or weak ad-facing offer.
- CTR 0.2%-0.5%: needs query-level review; may be acceptable in broad discovery.
- CTR above 0.5%: usually enough interest to inspect CVR and CPC.
- CVR below 3%: likely conversion or traffic intent issue unless product is high-consideration.
- CVR 3%-8%: normal diagnostic zone for many new listings.
- CVR above 8%: conversion is workable; focus on CPC, bid, and scaling.
- CPC above gross profit per order is structurally dangerous unless intentionally launching.

Do not overfit tiny samples. One click or one order is not enough for hard conclusions.

## Launch Stage Logic

For new products:

- Expect ACOS to be higher than target during data collection.
- Separate discovery from exact winner campaigns.
- Do not kill relevant targets too early.
- Use spend thresholds tied to target CPA rather than emotion.
- If listing has no reviews, prioritize conversion signals: price, coupon, Prime/FBA, images, offer clarity.

## Spend Thresholds

When target ACOS is known:

- If a target has zero orders and spend is below 0.5 x target CPA, keep observing.
- If zero orders and spend is around 1 x target CPA, reduce bid or isolate if relevance is questionable.
- If zero orders and spend exceeds 1.5-2 x target CPA, pause or negative unless strategically important.
- If orders exist but ACOS is above target, reduce bid 10%-30% rather than immediately pausing.
- If ACOS is below target with adequate clicks/orders, consider raising bid 5%-15% or increasing budget.

When target ACOS is unknown, ask for product price and gross margin before profitability guidance.

