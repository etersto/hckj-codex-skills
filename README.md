# Cross-Border Codex Skills

This repository manages reusable Codex skills for cross-border ecommerce operations.

## Skills

- `amazon-ads-diagnosis`: Diagnose Amazon US Sponsored Products advertising issues from screenshots, exports, and campaign metrics.

## Current Skill Structure

```text
skills/
  amazon-ads-diagnosis/
    SKILL.md
    agents/
      openai.yaml
    references/
      metric-thresholds.md
      report-playbooks.md
      listing-conversion-check.md
```

## Amazon Ads Diagnosis Scope

The first version focuses on Amazon US Sponsored Products diagnosis:

- Ads do not spend
- Low impressions
- Impressions but low clicks
- Clicks but no orders
- High ACOS / low ROAS
- Expensive CPC
- Search Term waste
- New listing launch diagnosis
- Paused profitable campaigns

## GitHub Installation Pattern

After publishing this folder to GitHub, install a skill with:

```text
$skill-installer install from https://github.com/<user>/<repo>/tree/main/skills/amazon-ads-diagnosis
```

Restart Codex after installation.

## Local Testing Pattern

After the skill is discoverable by Codex, invoke it with:

```text
$amazon-ads-diagnosis This is my Amazon Ads screenshot. Diagnose why the ads are not spending, step by step.
```

Or:

```text
$amazon-ads-diagnosis Analyze this Sponsored Products Search Term report and tell me which targets to raise, lower, pause, or negative.
```

## Roadmap

Suggested next versions:

1. Add a CSV/Excel analysis script for Search Term and Targeting reports.
2. Add a structured output template for bid changes, negatives, exact extraction, and budget allocation.
3. Add a listing audit checklist specialized for low CTR and low CVR products.
4. Add support for Sponsored Brands and Sponsored Display after SP workflow is stable.

