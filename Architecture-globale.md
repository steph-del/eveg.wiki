L'application se compose de 5 bundles. Chacun traite une thématique différente (application, utilisateurs, CMS, etc.). Le choix d'avoir créé un bundle plutôt que d'intégrer ses fonctionnalités dans le bundle principal (AppBundle) est subjectif. Au fur et à mesure du développement, le bundle principal devenait trop gros pour s'y retrouver facilement, c'est pourquoi certaines fonctionnalités développées au début du projet sont intégrées dans le bundle principal alors qu'elles auraient peut-être mérité un bundle à part.

# AppBundle
C'est le bundle principal de l'application.

Liste des dossiers et revue des fonctionnalités

## Command
Liste des commandes utilisables depuis la ligne de commande.

### addFileCommand.php
Cette commande a été utilisée pour l'import des données (tableaux excels, fichiers pdf, photos) de la première version d'eVeg.
### whatsUpEmailCommand.php
Cette commande permet l'envoi automatisé de mails aux utilisateurs ayant souscrit à la newsletter.
ex : `php app/console eveg:newsletter:last-uploads --month --users` envoie un mails avec la liste des fichiers ajoutés sur le site depuis un mois.

## Controller
L'application a été découpée en une série de contrôleurs. Chaque contrôleur traite plusieurs actions liées ou ayant une thématique commune (affichage des pages, interface d'administration, API, etc.)

### AdminController.php
(aurait mérité un bundle à part)

Liste des fonctions et utilité :

**dashboardAction** Retourne la vue du Dashboard.

**usersAction** Retourne la vue listant les utilisateurs.

**editUserAction** Editer un utilisateur.

**deleteUserAction** Supprimer un utilisateur.

**devCatCodeAction** Function utilisée pour réaliser des tests. N'est plus utilisée.

**generateAllSlugAction** Génère les slugs pour chaque fiche végétation. Abandonné pour l'instant au vu des ressources nécessaires (à optimiser).

**getAllRoutesAction** Retourne toutes les routes qui contiennent la chaîne de caractère $prefix. Utilisé pour générere la liste des routes fournissant une API.

**getDocumentsInfosAction** Retourne une vue partielle (fragment) donnant les principales informations sur les documents en ligne (les plus téléchargés par exemple). Cette fonction est appelée depuis la vue principale du dashboard.

**listDocumentsAction** Retourne la vue listant les documents en ligne.

**infosAction** Retourne la vue permettant de mettre à jour les différentes versions de l'appli et des bases. Gère le formulaire.

### AlgoliaController.php
### CompareController.php
### DefaultController.php
### FeedbackController.php
### ImportController.php
### RepartitionFilterController.php
### RepartitionImageCacheController.php
### SitemapController.php
### SynsystemController.php
### SyntaxonCoreController.php
### SyntaxonFileController.php
### SyntaxonHttpLinkController.php
### SyntaxonPhotoController.php
### SyntaxonSearchController.php
### SyntaxonTbRestController.php
### SyntaxonTreeRestController.php
### VersioningController.php

## DataFixtures
Permet de remplir la bdd avec des données tests (créer des utilisateurs par ex.)

## Entity
Contient toutes les entités du bundle.
...

## EventListener
...

## Form
...

## Menu
...

## Resources
...

## Tests
...

## Twig
...

## Utils
...

# BiblioBundle
Il y a deux modes de gestions des documents sur eVeg : via AppBundle, les utilisateurs peuvent ajouter des documents (notamment pdf) pour chaque fiche végétation.
Le BiblioBundle est indépendant des fiches eVeg. Il s'agit de constituer une bdd de référence proposant des documents complets.

# PagesBundle
The mini CMS pour la rédaction du contenu.

# UserBundle
Ce bundle permet l'implémentation de FOSUserBundle. Sa principale caractéristique est d'étendre la classe User de FOSUser.

# UserRepartitionBundle
En cours...