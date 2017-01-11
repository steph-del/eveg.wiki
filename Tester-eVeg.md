Marche à suivre pour lancer les tests sur l'application.

# Avant de commencer

* Installer PHPUnit (>=5.7.4)
* Désactiver Xdebug
* Ajouter les [fixtures utilisateurs](https://github.com/steph-del/eveg/blob/master/src/eveg/AppBundle/DataFixtures/ORM/LoadUserData.php) : `php app/console doctrine:fixtures:load --append`

# Lancer les tests
`phpunit --stderr -c app/ src/eveg/AppBundle/Tests/Functionals/DefaultControllerTest.php`
L'option --stderr est utilisée pour éviter une erreur d'initialisation du header

