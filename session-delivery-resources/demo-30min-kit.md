# 30-Minute Demo Kit (Enhanced with Agents and Skills)

This file condenses the workshop into a live 30-minute session and includes the latest custom Copilot assets added in this repository.

## One-Minute Opening Statement

Today I want to show a practical end-to-end loop: deploy, operate, and improve. We use a retail-style microservices app on AKS, then investigate health and resilience with Azure Copilot, and finally implement improvements with GitHub Copilot in VS Code. What is new in this version is that we also showcase repository-specific Copilot extensibility: a custom security agent and a diagram-generation skill that make the workflow faster and more repeatable for teams.

## What Was Added (Agents and Skills)

- Custom agent: [SE-Security](../.github/agents/SE-Security.agent.md)
- Custom skill: [Excalidraw Diagram Generator](../.github/skills/excalidraw-diagram-generator/SKILL.md)
- Architecture artifact: [AKS Store Architecture Diagram](../aks-store-architecture.excalidraw)

## 30-Minute Demo Script

### Demo Goal

Show that this repository is a complete platform demo for:

- deploying an AKS-based application
- operating and troubleshooting it with Azure Copilot
- improving delivery workflows with GitHub Copilot
- accelerating security review and architecture communication with custom agent/skill assets

### Suggested Timing

| Time          | Segment                               | Outcome                                                        |
| ------------- | ------------------------------------- | -------------------------------------------------------------- |
| 0:00 - 2:00   | Opening                               | Set context and explain repo value                             |
| 2:00 - 8:00   | Environment and architecture overview | Show topology, deployed services, AI component                 |
| 8:00 - 17:00  | Azure Copilot for operations          | Show investigation, health, logs, resilience                   |
| 17:00 - 26:00 | GitHub Copilot + custom agent/skill   | Show delivery enhancement, security review, architecture asset |
| 26:00 - 30:00 | Recap and Q&A                         | Reinforce the four takeaways                                   |

### Segment 1: Opening and Framing (0:00 - 2:00)

Say:

"This repository is more than sample code. It is an end-to-end demo environment showing how teams deploy, operate, and improve a cloud-native system with AI assistance. It includes AKS microservices, infrastructure-as-code, operational workflows, and now custom Copilot assets for security and architecture communication."

Show:

- repository root
- [src/](../src/) for application services
- [infra/bicep/](../infra/bicep/) and [infra/terraform/](../infra/terraform/) for IaC options
- [session-delivery-resources/](./) and [lab/](../lab/) for reproducible workshop delivery

Transition:

"The story is deploy, then operate, then improve, and now standardize with custom Copilot capabilities."

### Segment 2: Environment and Architecture Overview (2:00 - 8:00)

Say:

"The app is deployed to AKS with Azure Developer CLI and Helm. We can quickly explain the system through the architecture diagram and then map that to real services in the repo."

Show:

- [azure.yaml](../azure.yaml) to explain azd orchestration
- [charts/aks-store-demo/](../charts/aks-store-demo/) or Helm release section in azure.yaml
- [src/ai-service/README.md](../src/ai-service/README.md) for AI service role
- [AKS Store Architecture Diagram](../aks-store-architecture.excalidraw)

Talk track:

- "This is the deployment control point."
- "These are the Kubernetes services behind store front and admin experiences."
- "This is where AI augmentation enters via the AI service and Azure OpenAI."

Optional live action:

- show deployed store front URL
- show store admin experience
- briefly mention AI-assisted product description workflow

Transition:

"Once the app is running, operators need fast answers for health and resilience."

### Segment 3: Azure Copilot for Operations (8:00 - 17:00)

Say:

"Azure Copilot helps operators ask high-value questions in natural language and move quickly from symptom to action."

Show in Azure portal:

- resource group
- Azure Copilot panel
- AKS cluster

Suggested prompts:

- "Write a query that finds all changes for last 7 days."
- "Are there any service alerts impacting this resource group?"
- "Summarize the health of this AKS cluster."
- "What workloads are running in this cluster?"
- "Generate a query to identify failed requests or unhealthy components."
- "How can I improve the resilience of this AKS deployment?"

What to emphasize:

- reduced investigation time
- better question quality for less-experienced operators
- direct bridge from monitoring signals to resilience actions

Suggested line:

"The value is not only answers. The value is faster operational decision-making."

Transition:

"Next, we implement improvements in engineering workflows with GitHub Copilot and repo-specific assets."

### Segment 4: GitHub Copilot + Custom Agent/Skill (17:00 - 26:00)

Say:

"Now we translate operations insight into engineering change. This is where GitHub Copilot plus custom agent/skill assets become powerful."

Show in VS Code:

- [SE-Security agent definition](../.github/agents/SE-Security.agent.md)
- [Excalidraw skill definition](../.github/skills/excalidraw-diagram-generator/SKILL.md)
- [AKS Store Architecture Diagram](../aks-store-architecture.excalidraw)
- one code target (workflow, Dockerfile, or manifest)

Demo narrative:

1. Ask Copilot to improve a pipeline or container setting based on ops findings.
2. Invoke the security review flow with the SE-Security agent to check OWASP/Zero Trust concerns.
3. Use the Excalidraw skill to refresh architecture communication artifacts when topology changes.

Suggested prompt examples:

- "Review this workflow for container hardening and least-privilege fixes."
- "Use SE-Security to identify priority security issues in this change."
- "Generate or update an architecture diagram for these AKS service interactions."

Suggested line:

"Azure Copilot accelerates understanding. GitHub Copilot accelerates implementation. Custom agents and skills accelerate consistency."

Transition:

"That closes the loop: deploy, observe, improve, and standardize."

### Segment 5: Recap and Q&A (26:00 - 30:00)

Say:

"There are four takeaways. First, this repo gives a realistic AKS microservices environment. Second, Azure Copilot reduces troubleshooting friction. Third, GitHub Copilot speeds up engineering fixes. Fourth, custom agents and skills make the workflow repeatable for security and architecture communication."

Close with:

"This is why this repository works in 30 minutes: it links platform deployment, operational insight, engineering action, and repeatable AI-assisted practices in one story."

## 3-Slide Talk Track

### Slide 1: What This Repo Is

Title:

`A Complete Cloud-Native Demo Environment`

Speaker points:

- retail-style AKS microservices app
- application code, IaC, deployment automation, and tests
- presenter-ready and workshop-ready assets

Key phrase:

"This repo is the demo platform, not just demo code."

### Slide 2: Why Azure Copilot Matters

Title:

`From Deployment to Day-2 Operations`

Speaker points:

- natural language investigation for health, changes, and risk
- faster AKS troubleshooting and resilience analysis
- stronger operator confidence and clarity

Key phrase:

"Azure Copilot shortens the path from issue detection to next action."

### Slide 3: Why GitHub Copilot + Custom Assets Matter

Title:

`From Insight to Secure, Repeatable Delivery`

Speaker points:

- GitHub Copilot helps implement pipeline, config, and code changes
- SE-Security agent adds a focused security review posture
- Excalidraw skill keeps architecture diagrams fast and current

Key phrase:

"Understand faster, fix faster, communicate faster."

## Short Repo Summary for Verbal Use

1. This repo is a complete AKS-based retail microservices demo with AI integration.
2. Azure Copilot helps reduce operational analysis time and improve resilience decisions.
3. GitHub Copilot helps turn findings into code and pipeline improvements quickly.
4. Custom agent/skill assets improve security rigor and architecture communication.
