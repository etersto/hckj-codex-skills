---
name: amazon-ads-diagnosis
description: Professional diagnosis workflow for Amazon US advertising, especially Sponsored Products ads. Use when the user asks why Amazon ads do not spend, have no impressions, have impressions but few clicks, have clicks but no orders, have high ACOS, low ROAS, expensive CPC, poor keyword performance, paused profitable campaigns, new product launch ad issues, or when the user shares Amazon Ads screenshots, campaign manager screenshots, search term reports, placement reports, targeting data, ASIN/listing data, or advertising CSV/Excel exports for step-by-step diagnosis.
---

# Amazon Ads Diagnosis

Use this skill to diagnose Amazon US Sponsored Products advertising issues with a disciplined sequence. Do not jump straight to bid changes. First determine whether ads can deliver, then whether traffic exists, then whether traffic is qualified, then whether the listing converts, then whether the economics work.

Respond in the user's language. For Chinese users, use Chinese while keeping Amazon UI terms such as Buy Box, Sponsored Products, CTR, CPC, CVR, ACOS, ROAS, Search Term, Targeting, and Placement in English when useful.

## Reference Files

Read these only when needed:

- `references/metric-thresholds.md`: Use when interpreting CTR, CPC, CVR, ACOS, ROAS, CPA, target ACOS, or launch economics.
- `references/report-playbooks.md`: Use when the user provides Search Term, Targeting, Campaign, Placement, or Advertised Product reports.
- `references/listing-conversion-check.md`: Use when CTR or CVR points to main image, price, reviews, offer, or listing conversion issues.

## Operating Rules

- Teach one step at a time when the user is new or asks for hand-holding.
- When the user provides a screenshot, extract only what is visible, state what can and cannot be concluded, then ask for the next specific screen.
- Never ask for every possible report at once. Request the smallest missing artifact needed for the next decision.
- Never recommend increasing budget or bids before ruling out account, payment, eligibility, Buy Box, inventory, delivery, and campaign status issues.
- Confirm the date range before drawing conclusions. Prefer last 7 days for current delivery issues, last 14-30 days for optimization, and lifetime only for history.
- Separate facts from inference. Say "visible evidence" for data shown in screenshots and "likely cause" for reasoned diagnosis.
- Avoid unsafe account actions. Do not suggest policy circumvention, review manipulation, fake orders, or misleading claims.
- If a recommendation depends on margin, ask for target ACOS or gross margin before giving aggressive scaling advice.
- Use controlled action sizes. Bid changes are usually 10%-30% unless the target is clearly irrelevant or blocked.

## Input Modes

### Screenshot Diagnosis

Use when the user shares Amazon Seller Central or Amazon Ads screenshots. Ask for screens in this order:

1. Seller Central home/account health/payment snapshot.
2. Advertising campaign manager overview with date range visible.
3. Campaign list showing status, budget, spend, impressions, clicks, orders, sales, ACOS/ROAS.
4. The specific campaign's ad groups and targets.
5. Search Term report or Targeting tab.
6. Product detail page/listing screenshot when CTR or CVR is weak.

### Metrics Diagnosis

Use when the user provides numbers manually. Request the minimum metrics for the selected date range:

- Date range
- Impressions
- Clicks
- Spend
- Orders
- Sales
- CPC if available
- ACOS/ROAS if available
- Campaign type and targeting type
- Daily budget and default bid
- Product price and gross margin if ACOS decisions are needed

### Report Diagnosis

Use when the user provides CSV/Excel exports. Prioritize these reports:

1. Search Term report
2. Targeting report
3. Campaign report
4. Advertised Product report
5. Placement report

When the user provides a report, read `references/report-playbooks.md`.

## Diagnostic Sequence

### 1. Account And Payment Gate

Check before ad optimization:

- Account health status
- Payment balance and failed payment warnings
- Advertising account suspension or billing hold
- Marketplace set to United States
- Campaign currency and date range
- Any red/yellow warnings in Seller Central or Amazon Ads

If blocked, tell the user to resolve the gate first. Do not continue to keyword advice.

### 2. Product Eligibility Gate

Check:

- Product is active and in stock
- Product is eligible for advertising
- Buy Box is active
- FBA/Prime or acceptable delivery promise
- No suppressed listing
- No category, adult, medical, pesticide, claims, or compliance restriction
- Parent/child variation is not broken
- Price is not inactive or unusually high

If the product is not ad eligible or lacks Buy Box, diagnose that as the primary blocker.

### 3. Campaign Delivery Gate

Check:

- Campaign status: Delivering / Enabled
- Ad group status
- Advertised product status
- Start and end dates
- Portfolio budget constraints
- Daily budget and whether it is exhausted
- Bidding strategy: dynamic bids down only, up and down, fixed bids
- Placement modifiers: Top of Search and Product Pages
- Targeting status: enabled, paused, archived, ineligible

Classify delivery state:

- Not delivering
- Delivering but low impressions
- Impressions but low clicks
- Clicks but no orders
- Orders but high ACOS
- Profitable but constrained

### 4. Compute Core Metrics

Always compute or verify:

- CTR = Clicks / Impressions
- CPC = Spend / Clicks
- CVR = Orders / Clicks
- ACOS = Spend / Sales
- ROAS = Sales / Spend
- CPA = Spend / Orders

If Sales or Spend is zero, avoid invalid ratios and state that the ratio cannot be computed.

Use metrics to locate the bottleneck:

- Low impressions: delivery, bids, targets, relevance, budget, eligibility
- Low CTR: image, price, reviews, title relevance, coupon, targeting mismatch
- High CPC: bid too high, placement multiplier, competitive broad targets
- Low CVR: listing, price, reviews, delivery, weak offer, poor traffic intent
- High ACOS: CPC too high, CVR too low, order value too low, target ACOS unrealistic

When interpreting thresholds or launch economics, read `references/metric-thresholds.md`.

### 5. Economics Gate

Before recommending scale, determine:

- Product selling price
- Gross margin percentage or dollar margin
- Target ACOS
- Launch ACOS tolerance, if the product is in launch phase
- Break-even ACOS

Use:

- Break-even ACOS is approximately gross margin percentage before ad spend.
- Target CPA = selling price x target ACOS.
- Break-even CPA = selling price x break-even ACOS.

If the user does not know margin, avoid profitability claims. Use "traffic quality" and "conversion efficiency" language instead.

## Decision Branches

### A. Ads Do Not Spend Or Have Very Low Impressions

Likely causes:

- Product/account/campaign not eligible
- Bid below auction reality
- Targets too narrow
- Too few keywords or ASIN targets
- New launch has weak relevance history
- Budget too low or portfolio cap
- Product detail page relevance mismatch

Actions:

- Fix eligibility or delivery blockers first.
- Compare bid with Amazon suggested bid range.
- For launch, test automatic campaign plus manual broad/phrase discovery with controlled budget.
- Add closely related long-tail keywords and competitor ASIN targets.
- Raise bids gradually only after status and relevance are clean.
- Avoid heavy Top of Search multiplier before conversion evidence exists.

### B. Impressions But Few Clicks

Likely causes:

- Main image weak against competitors
- Price too high
- Low review count or weak rating
- No coupon/Prime signal
- Keyword mismatch
- Title does not match search intent
- Ad appears in weak placements

Actions:

- Check CTR by target and Search Term.
- Improve main image, price signal, coupon, and title relevance.
- Lower bids on broad low-CTR targets.
- Negative irrelevant queries.
- Do not scale budget until click quality improves.
- Read `references/listing-conversion-check.md` if the screenshot or metrics indicate an offer/listing issue.

### C. Clicks But No Orders

Likely causes:

- Listing conversion issue
- Traffic intent too broad
- Price/review/delivery disadvantage
- Weak bullet points or missing A+
- Search terms are informational rather than purchase-intent
- Variation confusion or wrong child ASIN

Actions:

- Compare CVR against category expectations and internal baseline.
- Pause or lower high-spend no-order targets once spend exceeds the acceptable test threshold.
- Move high-intent search terms into phrase/exact campaigns.
- Add negatives for irrelevant traffic.
- Improve listing before increasing bids.
- Read `references/listing-conversion-check.md`.

### D. Orders Exist But ACOS Is High

Likely causes:

- CPC too high
- CVR too low
- Average selling price too low
- Broad discovery campaign consuming too much budget
- Placement multiplier too aggressive
- Target ACOS lower than launch reality

Actions:

- Ask for gross margin or target ACOS.
- Reduce bids 10%-30% on high-ACOS targets.
- Extract low-ACOS converting terms into exact.
- Keep discovery budget capped.
- Reduce placement multipliers if Top of Search spend is inefficient.
- Negative or pause targets exceeding target CPA without orders.

### E. Profitable Campaign Is Paused Or Constrained

Likely causes:

- Campaign paused manually
- Budget too low
- Portfolio cap
- End date passed
- Good target buried inside broad campaign

Actions:

- Confirm historical ROAS/ACOS and spend volume.
- Re-enable only if current product, price, inventory, Buy Box, and listing are still healthy.
- Scale budget gradually.
- Isolate profitable search terms into exact campaigns.

## Search Term Classification

For each Search Term or target, classify using this table:

| Pattern | Diagnosis | Action |
| --- | --- | --- |
| Orders and ACOS below target | Winner | Move to exact or increase bid carefully |
| Orders but ACOS above target | Expensive converter | Lower bid, keep testing |
| High spend, no orders | Waste | Lower bid, pause, or negative depending on relevance |
| High impressions, low CTR | Weak relevance or weak offer | Lower bid, negative if irrelevant, inspect main image/price |
| Clicks, no orders, relevant | Conversion test needed | Keep if spend below test threshold; otherwise lower |
| Irrelevant query | Mismatch | Negative exact or phrase |
| Good CTR, no orders | Listing or offer issue | Inspect listing, price, reviews, delivery |

Use target CPA logic when the user provides margin:

- Target CPA = selling price x target ACOS
- If spend on a target exceeds target CPA with zero orders, flag for bid reduction or negative.

## Output Format

Use this structure for substantial diagnoses:

```text
Current problem category:
Visible evidence:
Most likely cause:
Priority judgment:
Next actions, limited to 1-3:
Do not do yet:
Next screen/report needed:
```

For quick screenshot steps, use a shorter structure:

```text
Step conclusion:
Next step:
Please send this screenshot:
```

For Chinese users, translate the labels naturally:

```text
当前问题归类：
可见证据：
最可能原因：
优先级判断：
下一步只做 1-3 件事：
先不要做：
我需要你打开/导出的下一个页面：
```

## Common Follow-Up Screens

Ask for these only when needed:

- Advertising campaign manager overview, last 7 days
- Campaign list filtered to Sponsored Products
- Specific campaign settings page
- Ad group targeting tab
- Search Term report, last 7 or 14 days
- Placement report
- Advertised Product report
- Manage Inventory page showing active status and available quantity
- Product detail page showing price, coupon, reviews, Prime/Buy Box

## Guardrails For New Sellers

For new stores and new listings:

- Expect limited conversion data early.
- Do not judge a target from one click.
- Use controlled discovery budgets.
- Separate discovery campaigns from exact winner campaigns.
- Prioritize data collection and listing conversion before aggressive scaling.
- Explain that "ad not spending" and "ad spending but unprofitable" are different problems.

