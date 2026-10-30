# Fonctions présentes et manquantes

[Accueil](https://github.com/tcrouzet/orelius/wiki/Home)

Cette page distingue les fonctions réellement prises en charge des instructions que le modèle peut consulter. Un fichier de prompt nommé « synopsis » ne suffit pas à constituer un gestionnaire de synopsis. Les éléments manquants ci-dessous ne sont pas des fonctions annoncées comme disponibles.

## Graines d’histoire (« seeds »)

Une graine d’histoire est une idée initiale : situation, personnage, conflit, image, dialogue ou question susceptible de devenir un récit. Une prise en charge complète permettrait de conserver plusieurs pistes, de les relier à leurs développements et de distinguer celles qui sont proposées, retenues, abandonnées ou intégrées au texte.

Orelius dispose d’une méthode `idees` consultable par le modèle et des notes libres d’Obsidian. Il ne dispose pas encore d’un registre de graines avec ces états, ces liens et leur sélection automatique dans le contexte. Créer manuellement un dossier `Seeds` ne suffirait pas à rendre ce mécanisme actif.

Les amorces narratives sont un besoin distinct : un indice, une promesse ou un détail introduit dans le récit doit parfois recevoir une résolution plus tard. Les faits extraits peuvent mentionner un indice, mais Orelius ne contrôle pas encore systématiquement la chaîne introduction, rappels et résolution.

## État des fonctions

| Besoin de l’auteur | Disponible | Limite actuelle |
| --- | --- | --- |
| Partir de notes et explorer des idées | Chat et méthode idées | Pas de registre de graines ni de sélection persistante des variantes |
| Définir la promesse du roman | Notes de Bible et consignes | Pas de fiche structurée dédiée à la prémisse, aux enjeux et au résultat recherché |
| Passer de l’idée au synopsis puis au plan | Prompts distincts et notes de plan | Pas de parcours orchestré avec état de chaque étape et suivi des décisions |
| Découper en actes, chapitres et scènes | Ordre configurable, actes, préparation et méthode de découpage | Pas de gestionnaire de scènes avec identifiants stables, déplacements et dépendances actualisées |
| Faire évoluer un personnage | Fiches, faits positionnés et détenteurs de connaissance | Pas de suivi structuré du désir, de la peur, des choix et de leurs transformations |
| Suivre intrigues et révélations | Références d’intrigues, plans, faits et moments | Pas de registre des fils ouverts, amorces, rappels et résolutions |
| Proposer plusieurs versions | Demandes dans le chat et archives | Pas d’espace de variantes comparables avec choix explicite avant intégration |
| Préparer une scène avant rédaction | Préparation obligatoire et sources visibles | Vérification de présence et de fraîcheur, pas de validation automatique de l’intérêt dramatique |
| Réviser et retenir les retours | Différences, annotations, acceptations, réactions et connaissances | La compréhension de l’intention reste dépendante du modèle |
| Vérifier la continuité | Empreintes, citations, états, connaissances et contraintes temporelles | Pas de contrôle sémantique indépendant de toutes les contradictions |
| Revoir un long texte | Lots reprenables et remarques citées | Parcours piloté par le modèle, sans tableau éditorial global des problèmes à résoudre |
| Réutiliser un univers entre romans | Fiches copiables ou références locales | Pas de gestion de série ni de synchronisation inter-projets |

## Priorités de développement

Le besoin central est de relier l’intention de l’auteur, les décisions narratives, les scènes prévues et le texte effectivement conservé. Pour cela, les prochains modules devraient couvrir :

1. Des graines et variantes avec une provenance, un état et une décision de l’auteur.
2. Une structure de scènes qui relie objectif, obstacle, choix, conséquence et chapitre.
3. Des arcs de personnages et fils d’intrigue, avec amorces et résolutions attendues.
4. Une vérification entre intention retenue, plan et texte conservé, dont les écarts soient visibles.

Ces objets devraient rester dans des notes Markdown visibles et être archivés. Ils ne doivent pas imposer une validation manuelle à chaque micro-étape ni ajouter les rouages internes au chat. Cette liste décrit les manques identifiés ; leur implémentation n’est pas encore faite.
