# 30-Minute Operator Runbook

## Audience and Duration

- Audience: presenters, proctors, and workshop facilitators
- Duration: 30 minutes

## Session Goals

- Show the end-to-end flow: deploy, operate, improve
- Demonstrate Azure Copilot for operational insight on AKS
- Demonstrate GitHub Copilot for rapid delivery improvements
- Finish with clear validation and fallback actions

## Prerequisites

- Access to an Azure subscription with sufficient permissions
- Authenticated shells for `azd` and `az`
- A deployed environment, or enough time to run `azd up`
- Repo opened in VS Code
- Reference setup details in:
  - [docs/azd.md](../docs/azd.md)
  - [lab/LAB_GUIDE.md](../lab/LAB_GUIDE.md)

## Timeboxed Delivery Plan

- 0:00-2:00: Context and architecture framing
- 2:00-8:00: Deployment status and app surface check
- 8:00-17:00: Azure Copilot operations segment
- 17:00-26:00: GitHub Copilot delivery segment
- 26:00-30:00: Recap, validation summary, Q&A

## Talk Track (By Segment)

### 0:00-2:00 | Framing

- "This session shows one practical loop: deploy, operate, and improve."
- "We use the AKS Store microservices app as a realistic workload."

### 2:00-8:00 | Deployment and Surface Check

- "We confirm the app is live and identify key endpoints before analysis."
- "This gives us a stable baseline for the operations segment."

### 8:00-17:00 | Azure Copilot for Operations

- "We move from symptoms to action by asking targeted natural-language questions."
- "We verify service health, cluster health, and recent changes."

### 17:00-26:00 | GitHub Copilot for Delivery Improvements

- "Now we convert findings into implementation improvements in VS Code."
- "The goal is faster, safer changes with clear review intent."

### 26:00-30:00 | Recap

- "Takeaway: Azure Copilot accelerates understanding, GitHub Copilot accelerates implementation."
- "The strongest result is repeatability across operators and engineering teams."

## Operator Cues and Commands

### Shell Preparation

```bash
azd auth login
az login
```

### Optional provider registration

Use the script from the repository when needed:

```powershell
./scripts/Register-AzureProvider.ps1
```

### Deploy or verify environment

```bash
azd up
azd env get-values
```

### Minimum live checks

- Open `SERVICE_STORE_FRONT_ENDPOINT_URL`
- Open `SERVICE_STORE_ADMIN_ENDPOINT_URL`
- Confirm both apps respond

### Azure Copilot prompts to run in portal

- "Write a query that finds all changes for last 7 days."
- "Are there any service alerts impacting this resource group?"
- "What is the current health status of my AKS cluster?"
- "What workloads are running in this cluster?"
- "Generate a query to identify failed requests or unhealthy components."

## Validation Checks

- App endpoints are reachable and render correctly
- AKS cluster reports healthy or known status with clear next steps
- Copilot responses are actionable and tied to current scope
- At least one engineering improvement is identified for follow-up

## Fallback Paths

- If deployment is slow: use existing deployed environment and continue with ops analysis
- If Azure Copilot response quality is weak: narrow scope to AKS resource context and ask more specific prompts
- If app endpoint fails: continue with portal-based diagnostics and logs walkthrough
- If time is tight: skip deep implementation and finish with a prioritized improvement list

## References

- [README.MD](../README.MD)
- [README_AKS_STORE_DEMO.md](../README_AKS_STORE_DEMO.md)
- [docs/azd.md](../docs/azd.md)
- [lab/LAB_GUIDE.md](../lab/LAB_GUIDE.md)
- [session-delivery-resources/readme.md](./readme.md)
- [.github/instructions/demo-delivery.instructions.md](../.github/instructions/demo-delivery.instructions.md)
