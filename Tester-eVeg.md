Marche à suivre pour lancer les tests sur l'application.

# Avant de commencer

* Installer PHPUnit (>=5.7.4)
* Désactiver Xdebug
* Ajouter les [fixtures utilisateurs](https://github.com/steph-del/eveg/blob/master/src/eveg/AppBundle/DataFixtures/ORM/LoadUserData.php) : `php app/console doctrine:fixtures:load --append`

# Qui test quoi ?
* [pagesAuthorizationsTest.php](https://github.com/steph-del/eveg/blob/master/src/eveg/AppBundle/Tests/Functionals/pagesAuthorizationsTest.php) test l'accès aux différentes pages du site avec différents profils utilisateurs (rôles)
* [evegCatCodeTest.php](https://github.com/steph-del/eveg/blob/master/src/eveg/AppBundle/Tests/Utils/CatCode/evegCatCodeTest.php) test l'utilitaire 'catCode' qui traite tout ce qui concerne les codes CATMINAT et leur utilisation (code valide, trouver le niveau du code, obtenir les codes parents, enfants, transformer un code CATMINAT en objet...)
* [SyntaxonSearchControllerTest.php](https://github.com/steph-del/eveg/blob/master/src/eveg/AppBundle/Tests/Controller/SyntaxonSearchControllerTest.php) test l'API de recherche
* [SyntaxonTreeRestControllerTest.php](https://github.com/steph-del/eveg/blob/master/src/eveg/AppBundle/Tests/Controller/SyntaxonTreeRestControllerTest.php) test l'API exposant l'arborescence des végétations

# Lancer les tests
`phpunit --stderr -c app/ src/eveg/AppBundle/Tests/Functionals/DefaultControllerTest.php`
L'option --stderr est utilisée pour éviter une erreur d'initialisation du header

