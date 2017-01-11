L'application se compose de 5 bundles :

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