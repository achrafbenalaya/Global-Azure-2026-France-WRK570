# Kit Demo 30 Minutes (Version Francaise enrichie avec Agents et Skills)

Ce document condense l'atelier en une session live de 30 minutes et integre les derniers assets Copilot personnalises ajoutes dans ce depot.

## Introduction en Une Minute

Aujourd'hui, je veux montrer une boucle de valeur complete: deployer, exploiter et ameliorer. Nous utilisons une application microservices type retail sur AKS, puis nous analysons la sante et la resilience avec Azure Copilot, et enfin nous implementons les ameliorations avec GitHub Copilot dans VS Code. La nouveaute de cette version est la demonstration d'extensions Copilot specifiques au depot: un agent de securite et un skill de generation de diagrammes pour accelerer et standardiser le travail des equipes.

## Ce Qui a Ete Ajoute (Agents et Skills)

- Agent personnalise: [SE-Security](../.github/agents/SE-Security.agent.md)
- Skill personnalise: [Excalidraw Diagram Generator](../.github/skills/excalidraw-diagram-generator/SKILL.md)
- Artefact architecture: [Diagramme d'architecture AKS Store](../aks-store-architecture.excalidraw)

## Script Demo 30 Minutes

### Objectif de la Demo

Montrer que ce depot est une plateforme complete pour:

- deployer une application basee sur AKS
- exploiter et depanner avec Azure Copilot
- ameliorer les workflows de delivery avec GitHub Copilot
- accelerer la revue securite et la communication architecture avec les assets agent/skill

### Timing Recommande

| Temps         | Segment                             | Resultat attendu                                             |
| ------------- | ----------------------------------- | ------------------------------------------------------------ |
| 0:00 - 2:00   | Ouverture                           | Poser le contexte et la valeur du depot                      |
| 2:00 - 8:00   | Vue environnement et architecture   | Montrer la topologie, les services deployes, le composant IA |
| 8:00 - 17:00  | Azure Copilot pour les operations   | Montrer investigation, sante, logs, resilience               |
| 17:00 - 26:00 | GitHub Copilot + agent/skill custom | Montrer delivery, revue securite, artefact architecture      |
| 26:00 - 30:00 | Recap et Q&A                        | Renforcer les 4 messages cles                                |

### Segment 1: Ouverture et Cadrage (0:00 - 2:00)

Dire:

"Ce depot est plus qu'un simple exemple de code. C'est un environnement de demo de bout en bout pour montrer comment les equipes deploient, operent et ameliorent un systeme cloud-native avec assistance IA. Il inclut des microservices AKS, de l'infrastructure-as-code, des workflows operationnels, et maintenant des assets Copilot personnalises pour la securite et la communication architecture."

Montrer:

- racine du depot
- [src/](../src/) pour les services applicatifs
- [infra/bicep/](../infra/bicep/) et [infra/terraform/](../infra/terraform/) pour les options IaC
- [session-delivery-resources/](./) et [lab/](../lab/) pour le caractere reproductible de la session

Transition:

"L'histoire est simple: deployer, operer, ameliorer, puis standardiser avec des capacites Copilot personnalisees."

### Segment 2: Vue Environnement et Architecture (2:00 - 8:00)

Dire:

"L'application est deployee sur AKS via Azure Developer CLI et Helm. Le diagramme d'architecture permet d'expliquer rapidement le systeme, puis de le rattacher aux services reels du depot."

Montrer:

- [azure.yaml](../azure.yaml) pour expliquer l'orchestration azd
- [charts/aks-store-demo/](../charts/aks-store-demo/) ou la section Helm dans azure.yaml
- [src/ai-service/README.md](../src/ai-service/README.md) pour le role du service IA
- [Diagramme d'architecture AKS Store](../aks-store-architecture.excalidraw)

Talk track:

- "Ici, c'est le point de controle du deploiement."
- "Ici, ce sont les services Kubernetes derriere store-front et store-admin."
- "Et ici, l'augmentation IA entre en jeu avec AI service et Azure OpenAI."

Option live:

- afficher l'URL du store front deploye
- montrer l'interface store admin
- mentionner rapidement le flux IA de description produit

Transition:

"Une fois l'application en production, les operations ont besoin de reponses rapides sur la sante et la resilience."

### Segment 3: Azure Copilot pour les Operations (8:00 - 17:00)

Dire:

"Azure Copilot aide les operateurs a poser des questions utiles en langage naturel et a passer rapidement du symptome a l'action."

Montrer dans le portail Azure:

- resource group
- panneau Azure Copilot
- cluster AKS

Prompts suggeres:

- "Write a query that finds all changes for last 7 days."
- "Are there any service alerts impacting this resource group?"
- "Summarize the health of this AKS cluster."
- "What workloads are running in this cluster?"
- "Generate a query to identify failed requests or unhealthy components."
- "How can I improve the resilience of this AKS deployment?"

A souligner:

- reduction du temps d'investigation
- aide a la formulation de meilleures questions
- lien direct entre signaux de monitoring et actions de resilience

Phrase cle:

"La valeur, ce ne sont pas seulement les reponses: c'est une meilleure vitesse de decision operationnelle."

Transition:

"Ensuite, on implemente ces ameliorations dans les workflows engineering avec GitHub Copilot et les assets personnalises du depot."

### Segment 4: GitHub Copilot + Agent/Skill Personnalises (17:00 - 26:00)

Dire:

"Nous transformons maintenant les insights operations en changements engineering. C'est la que GitHub Copilot, combine aux agents/skills personnalises, prend toute sa valeur."

Montrer dans VS Code:

- [Definition de l'agent SE-Security](../.github/agents/SE-Security.agent.md)
- [Definition du skill Excalidraw](../.github/skills/excalidraw-diagram-generator/SKILL.md)
- [Diagramme d'architecture AKS Store](../aks-store-architecture.excalidraw)
- une cible de changement (workflow, Dockerfile, manifest)

Narratif demo:

1. Demander a Copilot d'ameliorer un pipeline ou un parametre container selon les findings operations.
2. Lancer la logique de revue securite via SE-Security pour verifier les risques OWASP/Zero Trust.
3. Utiliser le skill Excalidraw pour maintenir les artefacts d'architecture a jour quand la topologie evolue.

Exemples de prompts:

- "Review this workflow for container hardening and least-privilege fixes."
- "Use SE-Security to identify priority security issues in this change."
- "Generate or update an architecture diagram for these AKS service interactions."

Phrase cle:

"Azure Copilot accelere la comprehension. GitHub Copilot accelere l'implementation. Les agents et skills personnalises accelerent la coherence."

Transition:

"On boucle ainsi la chaine complete: deployer, observer, ameliorer, standardiser."

### Segment 5: Recap et Q&A (26:00 - 30:00)

Dire:

"Quatre messages a retenir. Un, ce depot offre un environnement AKS microservices realiste. Deux, Azure Copilot reduit la friction de depannage. Trois, GitHub Copilot accelere la mise en oeuvre des corrections. Quatre, les agents et skills personnalises rendent la pratique reproductible pour la securite et l'architecture."

Conclusion:

"Ce depot fonctionne tres bien en 30 minutes car il relie deploiement plateforme, insights operationnels, action engineering et pratiques IA reproductibles dans une seule histoire."

## Talk Track 3 Slides

### Slide 1: Ce qu'est ce Depot

Titre:

`Un environnement cloud-native complet pour la demo`

Points orateur:

- application microservices retail sur AKS
- code applicatif, IaC, automatisation de deploiement et tests
- assets prets pour presenter et animer un atelier

Phrase cle:

"Ce depot est la plateforme de demo, pas juste le code de demo."

### Slide 2: Pourquoi Azure Copilot est cle ici

Titre:

`Du deploiement aux operations Day-2`

Points orateur:

- investigation en langage naturel sur sante, changements et risques
- acceleration du depannage AKS et de l'analyse de resilience
- confiance operationnelle renforcee

Phrase cle:

"Azure Copilot raccourcit le chemin entre detection d'un probleme et prochaine action."

### Slide 3: Pourquoi GitHub Copilot + assets custom font la difference

Titre:

`De l'insight a une delivery securisee et reproductible`

Points orateur:

- GitHub Copilot aide a implementer plus vite les changements pipeline/config/code
- l'agent SE-Security renforce la posture de revue securite
- le skill Excalidraw facilite la mise a jour des diagrammes d'architecture

Phrase cle:

"Comprendre plus vite, corriger plus vite, communiquer plus vite."

## Resume Court (oral)

1. Ce depot est une demo AKS microservices complete avec integration IA.
2. Azure Copilot accelere l'analyse operationnelle et les decisions de resilience.
3. GitHub Copilot accelere les modifications techniques dans le repo.
4. Les assets agent/skill renforcent la securite et la communication architecture.
