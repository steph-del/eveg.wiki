## Mise à jour de baseveg
### Contexte
baseveg se présente sous forme d'un tableau Excel avec, pour chaque ligne, une référence syntaxonomique et de nombreuses données liées (bibliographie, écologie, répartition en France et en Europe).

La base contient donc des informations sur plusieurs "thématiques". Chaque "thématique" est reprise, en base de données, sous forme de table séparée afin de pouvoir traiter les informations par thématique (et de ne pas mélanger les données bibliographiques et chorologiques par exemple). Ci-dessous la liste des thématiques, entre crochets le nom de la table dans eVeg.

- les données synsystématiques (le coeur de la base) = le synsystème [`eveg_baseveg_core`]
- les données bibliographiques [`eveg_baseveg_biblio`]
- les données écologiques [`eveg_baseveg_ecology`]
- les données chorologiques pour la France [`eveg_baseveg_repartitionDepFr`]
- les données chorologiques pour l'Europe [`eveg_baseveg_repartitionEurope`]

Par conséquent, l'import et/ou la mise à jour de baseveg ne se fait pas via un seul fichier mais via 5 fichiers (un par thématique).

### Exemple
Télécharger un exemple de la version initiale de baseveg (classeur Excel) et les 5 fichiers à importer une fois les procédures réalisées.
LIEN VERS LE FICHIER

### Nettoyer baseveg
Avant de commencer à séparer les thématiques, un nettoyage s'impose.
- supprimer les dernières lignes et les dernière colonnes de baseveg (celles ne comprenant pas de données syntaxonomiques / écologiques / bibliographiques et chorologiques),
- supprimer les graphiques,
- vérifier que toutes les végétations aient un id et un code CATMINAT,
- vérifier que les codes CATMINAT correspondent aux niveaux des syntaxons (ex : une alliance ayant un code CATMINAT du niveau de l'association XX/X.X.X.X.X/XX),

### Séparer les noms de végétations des auteurs
Dans `eveg_baseveg_core`, les noms de végétations sont séparés des autorités (respectivement les champs `syntaxonName` et `syntaxonAuthor`).

Depuis le champ "Syntaxon" de baseveg, faire la séparation en deux colonnes distinctes.

Une fois la séparation effectuée, nettoyer les données des deux colonnes en utilisant les formules Excel
- "EPURAGE" (supprime les retours à la ligne dans les cellules,
- "SUPPRESPACES" (supprime les espaces inutiles en début et fin de cellules).

Supprimer les doubles espaces.

Ajouter 'HAB' pour le niveau des grands types d'habitats.

### Codification chorologie
La codification pour la chorologie est différente entre baseveg et eVeg (homogénéisation et pas de valeur nulle) :

| baseveg | eVeg | Description          | Commentaire |
| ------- | ---- | -------------------- | -----------
| null    | 0    | Pas de donnée        | 
| 1       | 1    | Présent              | 
| 1?      | 1?   | Présence à confirmer | 
| ?       | 2    | Douteux              | Pas encore utilisé dans baseveg |
| -\|-    | 3    | Disparu              |
| ?       | 4    | Erreur               | Pas encore utilisé dans baseveg |
| ?       | 4?   | Erreur à confirmer   | Pas encore utilisé dans baseveg |
| 0       | 5    | Absent               |
| 0?      | 5?   | Absence à confirmer  |

### Découpage de baseveg en 5 fichiers
Les colonnes suivantes sont inutiles pour l'importation : 
- "Tableau en ligne"
- "CODE NATURA 2000"
- "SYNTAXON" (on a maintenant deux colonnes pour le nom et l'autorité des syntaxons)
- "nom original"
- "nom simplifié"
- "référence tableau princeps"
- "référence page proposition nouvelle"

Ces colonnes peuvent être supprimées.

Les en-têtes de colonnes du fichier baseveg doit être modifiées (voir les fichiers d'exemple).

Chaque fichier thématique commence par une colonne indiquant l'identifiant unique. Celui-ci correspond à la colonne "code de ligne" de baseveg. C'est en fait un code nomenclatural.

A noter : les identifiants unique (`id`) de la table `eveg_baseveg_core` sont strictement identiques aux identifiants uniques de la colonne "numéro de ligne") de baseveg. Lors de l'importation d'une nouvelle donnée dans `eveg_baseveg_core`, l'id est forcé par eVeg. Cela évite d'avoir un `id` différent du "numéro de ligne". Voir le code [ici](https://github.com/steph-del/eveg/blob/master/src/eveg/AppBundle/Controller/ImportController.php#L385).

Enregistrer chaque fichier au format csv avec le `;` comme séparateur, le `"` comme séparateur de texte (optionnel), encodé en UTF8 avec les retours à la ligne en système UNIX (LF).

### Importation des données
#### Test d'importation
eVeg propose des modules d'importation dans son backend.

Commencez par mettre à jour la base de données depuis la version de production vers la version de développement en local pour les tests.

Sur le serveur de prod, ne pas hésiter à augmenter la mémoire (2Go) et le temps d'opérations (`set_time_limit`).

Un fois connecté avec un compte Super-admin dans un environnement de développement et en local, lancer l'importation de la partie syntaxonomique du référentiel (core). Ne pas décocher l'option "Ne pas importer les données, simuler l'importation et afficher le log", cela permet de ne pas impacter les données mais d'obtenir des logs des opérations qui seront réalisées.

Une fois le traitement terminé, vérifier les logs : 
- "données à mettre à jour". Il s'agit des données ayant déjà un code nomenclatural mais qui ont été modifiées. Vérifier que les modifications soient bien d'ordre nomenclatural ou d'un changement de niveau. Toute modification taxinomique (changement de sens) ne devrait pas apparaître dans ce log.
- "données à créer". Il s'agit évidemment des nouvelles données par rapport à la version en base de données.
- "données à supprimer". Dans un monde parfait, on ne supprime pas de données !

Dans le cas d'un changement taxinomique dans le contexte d'un même code nomenclatural (ce qui ne devrait pas arriver), il reste néanmoins possible de faire la mise à jour (bien que cela implique le référencement). Il faudra toutefois vérifier que chaque données écrasées ne soit pas liée à un document uploadé par un utilisateur (fichier, photo ou lien). Il faudra également vérifier qu'aucune donnée chorologique (en dehors de baseveg) ne soit liée.

Pour les données à supprimer, les vérifications sont les mêmes avant de supprimer les occurrences (directement dans la base de données).

Une fois toutes les vérifications réalisées, lancer les importations pour les autres fichiers et vérifier les logs au besoin.

#### Importation
Travailler en local pour ne pas surcharger le serveur de production (les importations étant assez lourdes --bien que nous ayons essayé d'optimiser le processus-- les serveurs en mutualisé ne supportent pas toujours la charge).

1. Mettre le site en maintenance (`php app/console lexik:maintenance:lock`)
2. Sauvegarder la base de données
3. Importer la base de données sur l'environnement local
4. Faire les importations
5. Vérifier le bon fonctionnement du site, de l'arborescence notamment. Lancer les tests (`phpunit --stderr -c app/ src/eveg/AppBundle/Tests/Functionals/DefaultControllerTest.php`)
6. Supprimer les données indiquées dans le log et faire la migration des documents liés le cas échéant (à la main).
7. Exporter la base de données locale et l'importer sur le serveur de prod.
8. `php app/console lexik:maintenance:unlock`

### Consolider les données chorologiques
Les données chorologiques pour les grands types d'habitats ne sont pas renseignées dans baseveg. De même, il y a souvent des problèmes de cohérence entre la répartition d'un syntaxon et la répartition de ses unités supérieures. 

Cela pose de réels problèmes dans eVeg, notamment via l'utilisation des filtres de répartition.

Un exemple pour mieux comprendre : une association peut être mentionnée dans un département donné alors que l'alliance à laquelle elle appartient n'est pas présente dans ce même département.

Deuxième exemple : un syntaxon est cité dans un ou plusieurs départements en France mais, dans la répartition européenne, la France n'est pas mentionnée.

Les outils de fusion des données chorologiques ont été créés pour pallier à ces manques. 
Le premier outil est à utiliser de façon récursive (en partant de l'association jusqu'au grand type d'habitat) afin de faire "remonter" les présence (ou présence à conrfimer) à l'unité supérieure si celle-ci ne mentionne aucune donnée de répartition.

Le second outil de fusion permet de vérifier, niveau par niveau (afin de ne pas surcharger le serveur, qu'un syntaxon cité présent dans au moins un département de France ait une carte de répartition européenne mentionnant la France.