# Architecture et limites

[Accueil](https://github.com/tcrouzet/orelius/wiki/Home)

Le panneau Obsidian pilote Codex app-server. Un serveur MCP local expose les outils éditoriaux : contexte paginé, préparation, méthodes, écriture archivée, état narratif, revue par lots et consultation du suivi. Le modèle lit le contexte et prépare le chapitre avant de proposer son écriture. Le plugin vérifie les chemins, la version des sources et les contraintes de publication.

Le suivi automatique est une seconde étape bornée dans la même session, après une écriture. Il ne constitue pas une équipe de modèles autonomes. Les données persistantes restent en Markdown dans le projet, sans base vectorielle ni nouvelle dépendance.

## Garanties et limites

- Vérifiable par le code : empreintes, chemins, citations exactes, ordre des lots, archivage, refus d’écriture libre pendant le suivi, exclusion des tours internes du journal.
- Guidé par les prompts : pertinence de la préparation, interprétation des remarques, voix, humour, précision et cohérence des intentions.
- Non garanti : qualité littéraire, extraction exhaustive, bonne attribution d’un savoir, choix d’une action romanesque intéressante. Une citation valide peut accompagner une mauvaise interprétation.

Les retours et acceptations alimentent les prochaines consignes ; ils ne réentraînent pas le modèle. Les versions refusées ne doivent pas remplacer le texte conservé. La configuration explicite et les sources visibles permettent de diagnostiquer une dérive sans demander à l’auteur de lire les raisonnements intermédiaires.

## Ce qui reste à interpréter

L’analyse sémantique des contradictions et l’évaluation littéraire indépendante ne sont pas automatisées par un contrôleur séparé. Le modèle doit comprendre les sources et vos retours. Les archives, citations et états visibles permettent de vérifier sur quelles données il s’appuie et de corriger une mauvaise interprétation.

Protocole : [documentation officielle OpenAI App Server](https://learn.chatgpt.com/docs/app-server). Les sessions persistantes utilisent l’historique paginé. Les scénarios sans génération simulent les tours et leur historique ; les échanges MCP restent testés avec Codex local.
