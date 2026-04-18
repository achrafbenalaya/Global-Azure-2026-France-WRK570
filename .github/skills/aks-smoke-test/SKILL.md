---
name: aks-smoke-test
description: Use when the user asks to verify an AKS deployment is healthy after a rollout. Runs a standard sequence of smoke tests including pod readiness, ingress response, and basic API contract checks.
---

# AKS Post-Deployment Smoke Test

When invoked, execute the following sequence and report results.

## Step 1 — Pod readiness

```bash
kubectl get pods -n $NAMESPACE \
  --field-selector=status.phase!=Running \
  -o json | jq '.items | length'
```
