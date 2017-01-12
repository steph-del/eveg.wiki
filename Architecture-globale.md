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
ex : `php app/console eveg:newsletter:last-uploads --month --users` envoie un mail avec la liste des fichiers ajoutés sur le site depuis un mois.

## Controller
L'application a été découpée en une série de contrôleurs. Chaque contrôleur traite plusieurs actions liées ou ayant une thématique commune (affichage des pages, interface d'administration, API, etc.)

### AdminController.php
(aurait mérité un bundle à part)

Liste des fonctions et utilité :  
**dashboardAction** : retourne la vue du Dashboard.  
**usersAction** : retourne la vue listant les utilisateurs. (à déplacer dans UserBundle)  
**editUserAction** : éditer un utilisateur. (à déplacer dans UserBundle)  
**deleteUserAction** : supprimer un utilisateur. (à déplacer dans UserBundle)  
**devCatCodeAction** : function utilisée pour réaliser des tests. N'est plus utilisée.  
**generateAllSlugAction** : génère les slugs pour chaque fiche végétation. Abandonné pour l'instant au vu des ressources nécessaires (à optimiser).  
**getAllRoutesAction** : retourne toutes les routes qui contiennent la chaîne de caractère $prefix. Utilisé pour générere la liste des routes fournissant une API.  
**getDocumentsInfosAction** : retourne une vue partielle (fragment) donnant les principales informations sur les documents en ligne (les plus téléchargés par exemple). Cette fonction est appelée depuis la vue principale du dashboard.  
**listDocumentsAction** : retourne la vue listant les documents en ligne.  
**infosAction** : retourne la vue permettant de mettre à jour les différentes versions de l'appli et des bases. Gère le formulaire.  

### AlgoliaController.php
Contrôleur avec fonction unique dédiée à l'affichage de la page 'Algolia' dans le dashboard ainsi qu'à la gestion du formulaire permettant la mise à jour des données vers l'index d'Algolia de Tela botanica.
Les clefs sont à placer dans les paramètres généraux de l'application. [Voir la doc](https://github.com/algolia/AlgoliaSearchBundle).

### CompareController.php
Contrôleur gérant les fonctionnalités de comparaison entre deux fiches végétation.  
La gestion des fiches à comparer se fait en utilisant une variable de session 'eveg_compare' qui est un tableau contenant les id des fiches à comparer.

Liste des fonctions et utilité :  
**getNbItemsAction** : retourne le nombre d'items dans la variable de session 'eveg_compare' (2 items max).  
**getItemsAction** : récupère les items.  
**addItemAction** : ajoute un item dans la variable de session (si celle-ci n'est pas pleine et si l'item n'y est pas déjà listé).  
**removeItemAction** : supprime un item de la variable globale.  
**emptyAction** : vide la variable globale.  
**compareAction** : lance la comparaison et retourne la vue appropriée.  

### DefaultController.php
**v1RedirectionAction** : permet de gérer les redirections depuis eveg.fr (v1). Les pages eveg.fr?catminat=XX sont redirigées vers la route /app/YY. (XX = code CATMINAT, YY = id)  
**indexAction** : retourne la vue 'accueil' du site.  
**activityAction** : retourne la vue 'activités' du site.  
**participateAction** : retourne la vue 'participer' du site.  
**aboutAction** : retourne la vue 'à propos' du site.  
**contactAction** : retourne la vue 'contact' du site.  
**legalNoticeAction** : retourne la vue 'mentions légales' du site.  
**downloadPdfAction** : incrémente le nombre de téléchargement du fichier pdf et retourne le fichier. (à déplacer dans SyntaxonFileController.php)  
**simpleViewAction** : à supprimer.  
**startAction** : retourne la vue '/app'.  
**showOneAction** : récupère les filtres de répartition, le syntaxon demandé et, selon que celui-ci est un synonyme, un pro-parte ou un syntaxon simple et retenu, retourne la vue appropriée (dans ce cas, on récupère également un bon nombre d'autres infos). C'est la fonction **principale** du site.  
**setLanguageAction** : redirige vers la page d'accueil avec la locale demandée.  
**panelOptionsAction** : retourne la vue partielle contenant les boutons des options disponibles dans l'en-tête de chaque fiche (faire un commentaire, comparer deux fiches).  
**panelParticipateAction** : retourne la vue partielle 'Participer'.  
**footerInfosAction** : retourne la vue partielle utilisée dans le footer.  
**versionsAction** : retourne la vue 'Versions'.  

### FeedbackController.php
Contrôleur à fonction unique qui génère les formulaires de feedback, leur soumissions et l'envoi de mails.

### ImportController.php
Voir la page [mettre à jour les données](https://github.com/steph-del/eveg/wiki/M%C3%A0j-des-donn%C3%A9es-(baseveg,-baseflor))

### RepartitionFilterController.php
Voir la page [Les filtres de répartition](https://github.com/steph-del/eveg/wiki/Les-filtres-de-r%C3%A9partition)

### RepartitionImageCacheController.php
Lors du chargement d'une fiche végétation, [un script js](https://github.com/steph-del/eveg/blob/master/src/eveg/AppBundle/Resources/public/js/maps/cacheMap.js) permet de générer automatiquement un export des cartes de répartition sous forme d'image.  
La qualité des cartes n'est pas suffisante actuellement pour qu'elles soient exploitées.  
**imageExistsAction** : permet, via un appel Ajax, de vérifier qu'une carte donnée n'a pas déjà été générée  
**saveRepartitionMapAction** : enregistre l'image générée  

### SitemapController.php
Génère le sitemap dynamique (accessible via /sitemap.xml).  

### SynsystemController.php
...  

### SyntaxonCoreController.php
Abandonné.  

### SyntaxonFileController.php
Tout ce qui concerne la gestion des fichiers pour l'utilisateur.  
**addFileAction** : génère le formulaire, sa soumission et retourne la vue.  
**editFileAction**  
**downloadFileAction** : incrémente le compteur des téléchargement pour le fichier et retourne le fichier.  
**deleteFileAction**  
**addFileLinkAction** : permet de lier un syntaxon à un fichier déjà uploadé.  

### SyntaxonHttpLinkController.php
Idem que le SyntaxonFileController mais pour les liens http.  

### SyntaxonPhotoController.php
Idem que le SyntaxonFileController mais pour les liens photos.  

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