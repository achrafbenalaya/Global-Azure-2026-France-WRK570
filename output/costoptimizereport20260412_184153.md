# Azure Cost Optimization Report

**Generated**: 2026-04-12T18:41:53Z

## Executive Summary

- Total 30-day actual cost identified in query scope: **$25.01 USD**.
- Top cost drivers:
  - Static Web App `nightshift` in `rg-demo-static-website-001` (~$14.60)
  - Recovery Services Vault `vault-mcj6m11z` in `rg-az104-dev-001` (~$3.61)
  - Public IP `vm-agent-001-ip` in `rg-az-400-ci-cd` (~$3.58)
- Confidence level: **Medium** (actual cost data confirmed; utilization/pricing validation and azqr orphan scan pending).

## Cost Breakdown

| Resource                                                                                                                 | Type                    | Estimated/Actual (30d) | Currency | Notes                                  |
| ------------------------------------------------------------------------------------------------------------------------ | ----------------------- | ---------------------: | -------- | -------------------------------------- |
| /resourcegroups/rg-demo-static-website-001/providers/microsoft.web/staticsites/nightshift                                | Static Web App          |                14.5973 | USD      | Highest observed cost item             |
| /resourcegroups/rg-az104-dev-001/providers/microsoft.recoveryservices/vaults/vault-mcj6m11z                              | Recovery Services Vault |                 3.6089 | USD      | Backup/storage-retention likely driver |
| /resourcegroups/rg-az-400-ci-cd/providers/microsoft.network/publicipaddresses/vm-agent-001-ip                            | Public IP               |                 3.5850 | USD      | Always-on public IP cost               |
| /resourcegroups/rg-az-400-ci-cd/providers/microsoft.compute/disks/vm-agent-001_osdisk_1_415a57b44861412b975c4dac84b66ebf | Managed Disk            |                 2.3413 | USD      | Persistent disk cost                   |
| /resourcegroups/rg-k3s-001/providers/microsoft.storage/storageaccounts/stachrafk3s001                                    | Storage Account         |                 0.8612 | USD      | Capacity/transactions                  |
| /resourcegroups/rg-az104-dev-001/providers/microsoft.storage/storageaccounts/achraf                                      | Storage Account         |                 0.0134 | USD      | Low spend                              |
| /resourcegroups/demos/providers/microsoft.storage/storageaccounts/terrafromdemos                                         | Storage Account         |                 0.0009 | USD      | Near-zero spend                        |
| /resourcegroups/demomcpserverachraf/providers/microsoft.storage/storageaccounts/demomcpserverachraf                      | Storage Account         |                 0.0002 | USD      | Near-zero spend                        |
| /resourcegroups/demomcpserverachraf/providers/microsoft.web/sites/demomcpserverachraf                                    | App Service             |                 0.0000 | USD      | No meaningful spend in window          |

## Free Tier Analysis

- `microsoft.web/sites/demomcpserverachraf` shows $0 in queried window.
- Several storage accounts show negligible usage and should be validated for active business use before deletion.

## Orphaned Resources (Immediate Savings)

- **Blocked**: `azqr` is not installed, so orphaned-resource detection has not been run yet.

## Optimization Recommendations

### Priority 1: High Impact, Low Risk

- Validate if `nightshift` static web app is required outside workshop windows.
- If non-essential, stop/decommission associated environment and remove residual assets.

### Priority 2: Medium Impact, Medium Risk

- Review backup retention/policy for `vault-mcj6m11z`; adjust retention only if compliance allows.
- Validate necessity of `vm-agent-001-ip` (public IP) and attached disk lifecycle in `rg-az-400-ci-cd`.

### Priority 3: Long-term Optimization

- Tag all resources with owner/environment/expiry and automate cleanup for demo or lab environments.
- Add schedule-based shutdown/deprovision for non-production stacks.

## Total Estimated Savings

- Not fully quantifiable yet (missing azqr and utilization telemetry).
- Current actionable focus areas are `nightshift`, backup retention, and always-on networking resources.

## Implementation Commands

```powershell
# Install Azure Quick Review (required for orphan scan)
# Follow official install in the azqr docs, then verify:
azqr version

# Re-run cost query (already prepared)
az rest --method post --url "https://management.azure.com/subscriptions/522dce82-4ede-41d5-9e97-9e73059011bb/providers/Microsoft.CostManagement/query?api-version=2023-11-01" --body '@temp/cost-query.json'

# Example Resource Graph query for unattached managed disks
az graph query -q "Resources | where type =~ 'microsoft.compute/disks' | where properties.diskState =~ 'Unattached' | project id, name, resourceGroup, location"
```

## Validation Appendix

### Data Sources and Files

- **Cost Query Results**: `output/cost-query-result-20260412_184153.json`
  - Raw actual costs from Cost Management API
- **Query Template**: `temp/cost-query.json`
- **Missing Data Source**: azqr scan output (not generated yet)

### Data Classification

- Actual cost data: from Cost Management API
- Estimated recommendations: based on observed cost signals, pending utilization/pricing validation
