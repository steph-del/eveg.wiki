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