---
name: "Cost Estimate Report"
description: "Produce a polished Azure cost estimation report with executive summary and markdown cost table from infra assumptions and Pricing Calculator inputs. Use for budget planning, pre-deployment review, and stakeholder-ready cost communication."
argument-hint: "Provide region, environment count, enabled feature flags, and usage assumptions (always-on or workshop-only)."
agent: "agent"
---

Create a polished cost estimation report for this repository's Azure infrastructure.

Primary objective:

- Return an executive summary plus a clear monthly cost table for decision makers.

Use this workflow:

1. Identify expected Azure resources from repository context and deployment flags.
2. If available, use outputs from the skill at [azure-infra-cost-estimator](../skills/azure-infra-cost-estimator/SKILL.md).
3. If skill output is not already available, derive estimates directly using Azure Pricing Calculator assumptions and clearly label approximations.
4. Present costs by category and include total monthly estimate.

Required output format:

## Executive Summary

- Scope in one short paragraph
- Top cost drivers (max 3 bullets)
- Confidence level and key caveats (max 3 bullets)

## Assumptions

- Region
- Number of environments
- Usage model (always-on or workshop-only)
- Enabled optional services
- Unknowns

## Cost Table (Monthly)

| Category | Resource | SKU or Assumption | Quantity | Estimated Monthly Cost | Notes |
| -------- | -------- | ----------------- | -------: | ---------------------: | ----- |

## Totals

- Core subtotal
- Optional features subtotal
- Total per environment
- Total across all environments

## Cost Risk and Optimization Notes

- List up to 5 items that can materially change cost

Style requirements:

- Keep the report concise, executive-friendly, and numeric where possible.
- Show currency values in USD unless the user requests another currency.
- Never hide uncertainty; explicitly mark estimated values.
