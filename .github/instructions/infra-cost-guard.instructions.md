---
description: "Use when proposing or implementing infrastructure changes in infra/. Requires explicit cost-impact notes, assumptions, and monthly estimate deltas for Azure resources."
applyTo: "infra/**"
---

# Infrastructure Cost Guard

- For any proposed or implemented change in infra files, include a Cost Impact section in the response.
- Cost Impact must be present even when the estimated impact is zero or unknown.
- If exact pricing is unavailable, provide an approximation and clearly label assumptions.

## Required Cost Impact Format

Use this structure:

- Scope: resources affected by the change
- Pricing basis: Azure Pricing Calculator entry or assumption
- Estimated monthly delta: increase, decrease, or no change
- Confidence: high, medium, or low
- Risk notes: what could materially change the estimate

## Minimum Quality Rules

- List each changed or newly introduced billable resource.
- State region and environment count used for estimation.
- Separate one-time deployment effort from recurring monthly cost.
- If optional flags are involved, note whether they are enabled.
- If data is missing, explicitly say what is missing and provide a bounded estimate.

## Completion Check

Before finalizing any infra-related response, verify:

- Cost Impact section exists.
- Monthly delta is stated.
- Assumptions and uncertainty are explicit.
