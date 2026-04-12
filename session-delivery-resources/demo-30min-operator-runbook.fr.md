# Runbook Operateur 30 Minutes

## Audience and Duration

- Audience: presentateurs, proctors, animateurs atelier
- Duree: 30 minutes

## Session Goals

- Montrer la boucle complete: deployer, operer, ameliorer
- Demontrer Azure Copilot pour l'analyse operationnelle AKS
- Demontrer GitHub Copilot pour accelerer les ameliorations
- Finir avec validations et plans de repli clairs

## Prerequisites

- Acces a un abonnement Azure avec permissions suffisantes
- Sessions shell authentifiees pour `azd` et `az`
- Environnement deja deploye, ou temps disponible pour `azd up`
- Depot ouvert dans VS Code
- Details de preparation dans:
  - [docs/azd.md](../docs/azd.md)
  - [lab/LAB_GUIDE.md](../lab/LAB_GUIDE.md)

## Timeboxed Delivery Plan

- 0:00-2:00: Cadrage et architecture
- 2:00-8:00: Verification deploiement et endpoints
- 8:00-17:00: Segment operations avec Azure Copilot
- 17:00-26:00: Segment delivery avec GitHub Copilot
- 26:00-30:00: Recap, validations, Q&A

## Talk Track (By Segment)

### 0:00-2:00 | Cadrage

- "Cette session montre une boucle pratique: deployer, operer, ameliorer."
- "On utilise AKS Store comme workload realiste."

### 2:00-8:00 | Verification deploiement

- "On confirme que l'application est vivante avant l'analyse operations."
- "On fixe une baseline claire pour le reste de la demo."

### 8:00-17:00 | Azure Copilot pour les operations

- "On passe du symptome a l'action avec des prompts cibles."
- "On verifie sante, alertes, changements, et workloads."

### 17:00-26:00 | GitHub Copilot pour la delivery

- "On transforme les constats operations en ameliorations techniques."
- "Objectif: changements plus rapides, plus clairs, plus fiables."

### 26:00-30:00 | Recap

- "Azure Copilot accelere la comprehension; GitHub Copilot accelere l'implementation."
- "La valeur finale est la repetabilite entre ops et engineering."

## Operator Cues and Commands

### Preparation shell

```bash
azd auth login
az login
```

### Enregistrement providers si necessaire

```powershell
./scripts/Register-AzureProvider.ps1
```

### Deploiement ou verification

```bash
azd up
azd env get-values
```

### Verifications minimales

- Ouvrir `SERVICE_STORE_FRONT_ENDPOINT_URL`
- Ouvrir `SERVICE_STORE_ADMIN_ENDPOINT_URL`
- Verifier que les deux applications repondent

### Prompts Azure Copilot recommandes

- "Write a query that finds all changes for last 7 days."
- "Are there any service alerts impacting this resource group?"
- "What is the current health status of my AKS cluster?"
- "What workloads are running in this cluster?"
- "Generate a query to identify failed requests or unhealthy components."

## Validation Checks

- Les endpoints applicatifs repondent correctement
- Le cluster AKS remonte un etat exploitable
- Les reponses Copilot sont actionnables et dans le bon scope
- Au moins une amelioration engineering est identifiee

## Fallback Paths

- Si le deploiement est lent: basculer sur un environnement deja deploye
- Si les reponses Copilot sont faibles: reduire le scope au cluster AKS et raffiner les prompts
- Si un endpoint ne repond pas: continuer avec diagnostics portail et logs
- Si le temps est court: terminer avec une liste priorisee d'ameliorations

## References

- [README.MD](../README.MD)
- [README_AKS_STORE_DEMO.md](../README_AKS_STORE_DEMO.md)
- [docs/azd.md](../docs/azd.md)
- [lab/LAB_GUIDE.md](../lab/LAB_GUIDE.md)
- [session-delivery-resources/readme.md](./readme.md)
- [.github/instructions/demo-delivery.instructions.md](../.github/instructions/demo-delivery.instructions.md)
