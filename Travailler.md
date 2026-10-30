# Votre travail, étape par étape

[Accueil](https://github.com/tcrouzet/orelius/wiki/Home)

Les exemples utilisent `Manuscript`, `Model` et `Bible`. Remplacez ces noms par ceux choisis dans les réglages. Tout se passe dans le dossier de votre projet.

## Vous avez déjà commencé le roman

### 1. Placer les textes

Rangez les chapitres actuels dans `Manuscript/Chapitres/`, par exemple `001.md`, `002.md`. Placez les versions antérieures ou le texte à adapter dans `Model/Chapitres/`. Ne mettez pas une ancienne version dans les chapitres actuels : Codex doit savoir laquelle fait référence.

Dans `Bible/Style/Narration.md`, précisez qui raconte, à quel temps, avec quelle voix et quelles intentions. Dans `Bible/Personnages/`, conservez ce qui est établi sur les personnages. Vous pouvez laisser certains points inconnus : il vaut mieux écrire « à déterminer » qu’inventer pour remplir une fiche.

### 2. Organiser ce qui existe avec Peupler

Ouvrez le chat Orelius puis cliquez sur **Peupler**. Il n’est pas nécessaire d’ouvrir un chapitre. Le bouton lance une tâche qui utilise votre modèle actif. Il ne soumet pas le brouillon que vous êtes en train de saisir dans le champ de message.

Codex lit les sources et complète les index et fiches dans `Seeds`, `Synopsis`, `Scenes`, `Arcs`, `Intrigues`, `Variantes` et `Verification`, sous `Manuscript`. Les notes de `Plan`, `Resume` et `Personnages` peuvent aussi être complétées. Les chapitres, Model et Bible sont protégés contre l’écriture pendant cette action.

À la fin, commencez par `Manuscript/Verification/index.md` : vous y trouverez les contradictions, inconnues ou écarts repérés. Ouvrez ensuite les fiches utiles à la scène que vous voulez travailler. Vous n’avez pas à valider chaque document avant de continuer.

Si Peupler s’arrête ou signale un atelier incomplet, les fichiers déjà enregistrés restent présents. Cliquez de nouveau sur **Peupler** pour poursuivre à partir de l’état actuel.

### 3. Corriger la compréhension du projet

Supposons que la fiche de Jonas dise qu’il veut protéger Louise, alors que votre intention est de la faire souffrir. Ouvrez la fiche correspondante dans `Manuscript/Arcs/` et corrigez-la directement. Par exemple :

> Intention retenue : Jonas veut que Louise publie le message pour aggraver son humiliation. Il ne cherche pas à la protéger. Cette motivation concerne aussi ses interventions suivantes.

En revenant au chat, un bouton indique les fichiers à signaler au prochain envoi. Il ouvre `Manuscript/Context/Modifications.md`. Orelius joindra les changements à la prochaine demande ; vous n’avez pas à recopier la fiche.

### 4. Reprendre le chapitre

Ouvrez `Manuscript/Chapitres/002.md`. Dans le chat, écrivez par exemple :

> Reprends cette scène selon l’intention corrigée dans l’arc de Jonas. Ses décisions doivent pousser Louise à publier. Conserve les passages qui fonctionnent déjà ; ne rajoute pas une plainte ou un événement absent des sources.

Cliquez sur **Réviser**. Les fiches d’atelier sont incluses dans le dossier de contexte comme intentions ou analyses, distinctes des faits déjà écrits. La demande peut concerner le chapitre entier même si vous avez signalé le problème à un seul endroit.

### 5. Relire et décider

Lisez le chapitre enregistré. Les changements sont surlignés sans balises ajoutées au Markdown. Si quelque chose ne fonctionne pas, corrigez directement la phrase ou ajoutez `(((ce que vous attendez ici)))`. Vous pouvez aussi donner seulement un retour dans le chat, puis cliquer sur **Réviser**.

Lorsque le résultat vous convient, saisissez éventuellement « Voilà la perversité que je cherchais, sans explication abstraite » puis cliquez sur **Accepter**. Ce message accompagne l’acceptation et devient un exemple pour les prochains échanges. **Effacer le surlignage** améliore seulement la lisibilité ; cela n’accepte pas le texte.

## Vous partez de quelques idées

### 1. Écrire une graine

Créez `Manuscript/Seeds/depart.md`. Une fiche peut commencer très simplement :

```markdown
# Le message effacé

## Statut
Proposé.

## Idée
Un homme découvre que sa fille efface des messages avant qu’il les lise.

## Ce que je veux explorer
Le besoin de contrôle du père et ce qu’il refuse de voir.

## À décider
Qui envoie les messages ? Que sait déjà la fille ?
```

Ajoutez vos consignes de voix dans `Bible/Style/Narration.md`. Cliquez sur **Peupler** pour organiser les éléments disponibles. Les dossiers sans matériau doivent indiquer ce qui reste inconnu ; Peupler ne doit pas décider arbitrairement du roman.

### 2. Choisir une direction

Dans le chat, utilisez **Envoyer** avec une demande comme :

> À partir de Seeds/depart.md, propose trois directions dans Manuscript/Variantes. Pour chacune, indique le conflit, la décision du père et sa conséquence. Ne rédige pas encore de chapitre.

Lisez les variantes et indiquez votre choix dans les notes ou dans le chat :

> Je retiens la deuxième direction. Mets à jour la graine et le synopsis, puis prépare les scènes du premier chapitre. Les autres variantes restent abandonnées, pas des faits du récit.

Ces demandes ordinaires peuvent modifier les fiches via l’archivage. Une proposition devient une intention retenue quand vous la choisissez ; le texte du chapitre reste la référence pour les faits effectivement écrits.

### 3. Rédiger la première scène

Créez ou ouvrez `Manuscript/Chapitres/001.md`. Envoyez :

> Rédige la première scène à partir du synopsis retenu et de sa fiche dans Scenes. Le père cherche à obtenir le téléphone ; la fille doit prendre une décision qui change leur rapport. Respecte Narration.md. Arrête-toi à la conséquence de cette décision.

Le plugin exige une préparation avant l’écriture. Vous retrouvez le résultat dans la note du chapitre et les versions dans `Archives/`. Continuez ensuite avec le même cycle : relire, corriger, Réviser, Accepter.

## Quand relancer Peupler ?

Après l’import d’un texte, un changement important du plan ou plusieurs chapitres nouveaux, Peupler permet de remettre les fiches en cohérence avec les matériaux actuels. Une simple correction de fiche n’exige pas de le relancer : elle est signalée avec la prochaine demande et relue dans le contexte.

Le suivi automatique des chapitres et Peupler ont des rôles différents : le premier extrait l’état du texte conservé ; le second organise l’ensemble des intentions, personnages, scènes et fils narratifs. Aucun des deux ne garantit que le modèle a bien compris votre roman.
