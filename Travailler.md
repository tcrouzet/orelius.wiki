# Travailler avec Orelius

[Accueil](https://github.com/tcrouzet/orelius/wiki/Home)

## 1. Préparer le projet

Dans les réglages d’Orelius, vérifiez la détection de Codex puis utilisez **Parcourir…** pour choisir le dossier de travail dans votre coffre. Les réglages sont enregistrés immédiatement. Le projet retrouve sa propre session lorsque vous y revenez.

Définissez les noms de vos dossiers avant de commencer. Avec les valeurs par défaut, placez le texte actuel dans `Manuscript/Chapitres/`, vos intentions dans `Manuscript/Plan/`, les fiches générales dans `Bible/Personnages/`, et les règles de narration dans `Bible/Style/Narration.md`. Une version antérieure ou un texte à adapter va dans `Model/`, qui reprend la structure du manuscrit.

Écrivez des consignes concrètes dans la Bible : qui raconte, ce que ce personnage sait, ce qu’il cherche à obtenir, comment il parle, quels effets vous voulez produire. Un extrait que vous jugez réussi donne une référence plus précise qu’un adjectif comme « vivant » ou « drôle ». Distinguez les faits déjà présents dans le roman des événements seulement envisagés dans le plan.

Le [guide du contexte](https://github.com/tcrouzet/orelius/wiki/Contexte) explique comment définir l’ordre des chapitres, leur point de vue et leurs références. Vous pouvez commencer sans configuration avancée.

## 2. Demander un passage

Ouvrez la note concernée, puis indiquez votre intention dans le chat. Exemple :

> Écris cette scène à partir du plan de 002. Jonas veut pousser Louise à publier pour lui nuire. Le lecteur doit comprendre cette intention à travers ses actes. Garde la voix du passage accepté dans 001.

Une intention romanesque précise aide à choisir les actions. Orelius prépare les sources et exige une préparation avant l’écriture d’un chapitre. Vous n’avez pas à lire ni à valider les brouillons internes. La réponse finale doit indiquer ce qui a réellement été enregistré.

Une proposition refusée par les protections n’est pas publiée dans la note. Le message d’erreur doit être traité avant de considérer le travail comme effectué. La conversation peut évoquer des idées abandonnées : seul le fichier conservé fait référence pour le texte.

## 3. Relire et réviser

Corrigez directement le chapitre : coupez, réécrivez, barrez ou ajoutez un commentaire `(((destiné à Codex)))`. Vous pouvez aussi donner votre retour uniquement dans le chat, sans modifier le texte.

Cliquez sur **Réviser** pour reprendre le chapitre ouvert. Le message éventuellement saisi précise votre attente. Exemple :

> Jonas cherche à la faire souffrir, pas à la protéger. Corrige toutes les actions qui contredisent cette intention dans ce chapitre. Conserve les passages qui fonctionnent déjà.

La remarque peut porter sur tout le chapitre même si vous l’avez formulée à un seul endroit. Le bouton autorise les raccords nécessaires dans le chapitre entier. Le modèle doit préserver ce qui fonctionne ; le plugin ne sait pas juger automatiquement si une phrase est bonne. Les envois ordinaires dans le chat peuvent conserver des protections plus étroites : utilisez **Réviser** pour cette reprise.

Pendant le travail, les notes concernées sont verrouillées contre l’édition concurrente. Vous pouvez continuer à préparer un message. **Envoyer à la tâche** transmet une précision quand une tâche éditoriale est en cours. **Arrêter** interrompt le travail ; cela n’annule pas un fichier déjà enregistré.

## 4. Lire le résultat et l’accepter

Les ajouts et remplacements apparaissent sur fond jaune dans l’éditeur, sans ajouter de balise au Markdown. Les suppressions disposent de repères. Une nouvelle lecture reste nécessaire pour juger le résultat, même lorsque les contrôles techniques passent.

Si le passage vous convient, cliquez sur **Accepter**. Le texte éventuellement saisi accompagne l’acceptation : « Enfin, voilà ce que je voulais : une action précise, sans commentaire explicatif » fournit une indication exploitable pour la suite. L’acceptation retire les marques et conserve le résultat comme exemple positif. Elle ne lance pas de génération.

**Effacer le surlignage**, après les réactions, sert seulement à retrouver une lecture confortable : ce n’est pas une acceptation du texte. Les réactions cœur, pouce levé et pouce baissé évaluent l’échange. Un avis expliqué est plus précis qu’une réaction seule.

## 5. Comprendre ce qui est retenu

Les corrections, acceptations et réactions alimentent les fichiers de suivi dans `Bible/Suivi/`. Les consignes éditoriales actives sont conservées dans `Connaissances.md`. La conversation conserve les demandes de l’auteur et les réponses finales, sans les détails des outils.

Après une écriture, une passe supplémentaire peut actualiser l’état narratif : résumé, faits, personnages qui les connaissent et moments. Cette passe utilise le modèle et ne peut pas réécrire librement le manuscrit. Le suivi n’est pas un réentraînement du modèle ; il lui remet des informations utiles lors des échanges suivants.

Pour vérifier une dérive, consultez `Manuscript/Context/<chapitre>/sources.md` : le bon chapitre précédent, les bonnes règles et vos retours y figurent-ils ? `etat.md` décrit le texte analysé. `suivi-etats.md` indique les analyses absentes ou périmées. Le [guide du suivi](https://github.com/tcrouzet/orelius/wiki/Suivi) explique comment les actualiser.

## 6. Reprendre plus tard

Quitter le dossier masque le chat et restaure l’état antérieur de la barre latérale. Une tâche déjà lancée continue en arrière-plan. Revenir au projet retrouve sa conversation. **Nouvelle conversation** change la session associée ; les fichiers du projet, leur suivi et leurs archives restent présents.

Les versions sont conservées dans `Archives/` suivant l’arborescence du projet. Une version générée est elle aussi archivée, afin de pouvoir comparer vos corrections ultérieures. En cas d’erreur, consultez ces versions avant toute restauration et conservez vos corrections récentes.
