# Les exercices de participation

1. PRÉSENTATION
    1. Questions préliminaires. _3 minutes_
    1. Définitions de maintenabilité. _3 minutes_
1. INTRODUCTION A LA MAINTENABILITE
    1. Enjeux de maintenance pour 3 types de projets. _5 minutes_
1. 5 BONNES PRATIQUES
    1. Exemple de compréhension des sessions web. _3 minutes_
    1. Différence entre framework et bibliothèques. _3 minutes_
    1. après Lombok : chacun prend une classe du modèle et la refond. Utiliser toutes les remarques de l'exemple. _20-30 minutes_
    1. A la fin de Less Is More : chacun propose un truc à nettoyer sur son projet. 10 minutes de réflexion puis chacun propose un truc nouveau à son tour. La dernière équipe à proposer un truc gagne. _20 minutes_
    1. après les tests unitaires : choix en groupe projet de la méthode à tester (idéalement une nouvelle fonctionnalité). Ils créent les tests (leur rappeler le "erreur avant"). _20 minutes_
1. ENVIRONNEMENTS
    1. Identifier ce qui nécessiterait d'être externalisé sur chacun des 2 projets pendant 10 minutes. Puis à nouveau tour de table. _20 minutes_
1. USINE DE DEV
    1. Travail avec sonar
        1. Donner l'URL de Sonar (IP?) en leur parlant des "points chauds"
        1. Chaque binôme a 20 minutes pour décider les 5 trucs à améliorer en priorité (expliciter criticité/coûts, ne pas oublier la documentation, la couverture des tests, ...). Chacun présente (3 minutes max)
        1. Sur chaque projet, je propose 2-3 classes ou règles sonar que chaque binôme va travailler. _30 minutes_
1. STRATEGIE DE REPRISE
    1. chaque groupe essaie d'installer le projet sur lequel il n'a pas travaillé et établit une stratégie. _20 minutes_
1. CONCLUSION
    1. Indiquer qu'ils ont tous modifié du code et qu'il faut le commiter et que ça marche encore à la fin. Propositions de stratégie ? Bien penser à git gui.

## Suggestions de corrections

### Nettoyages
* Lombok (déjà vu)
* nettoyage des fichiers IDE ou locaux (ANAF/anaf.iml, AA/hsqldb.log, AA/*.launch)
* nettoyage des fichiers vides/inutiles (AA/test/import.sql, AA/test/data.yml, AA/Readme.md)
* commentaires inutiles ou code commenté (par exemple conf spring)
* imports inutiles
* utilisation de Joda Time (AA/seleniumITCase)
* homogénéiser les formats des tests selenium
* duplication de code : (AA/LoginManager/getLogin, Entreprise et CFA)
* meilleur HTML (ANAF) et utilisation CSS
* factorisation (pages d'erreurs ANAF)
* répertoires liés à subversion à la racine
* fichiers de configuration spring de test avec mêmes noms que main pour éviter reconfiguration

A discuter
* Trop de plomberie ? AA/SeleniumTestHelper
* La configuration de Transactional sur chaque DAO est peut-être centralisable ?
* Des requestMapping en convention sur le nom de la méthode ?
* Shiro (ou Spring Security) plutôt que annuaire.security?
* catchall sur ANAF/controllers/Application ? (risque de sécurité). Sinon présentation différente ?
* fichier test ? ANAF/app/views/listeApprentis.html

### Environnements
* ANAF
    * tout ce qui contient `amine` : `grep -R "amine" *`
    * dans `application.conf` : le type d'environnement, secret.key (github public!).
* Annuraire des Anciens
    * `applicationContext-security.xml` avec des hash de mots de passe
    * `resources/spring/*properties`
    * `log4j.properties` sauf si c'est le log par défaut et qu'il est 
    * dans `test/selenium/add-job.html`, URL en dur -> problématique ?

# D'autres idées
* travail Sonar à long terme : même travail que celui sur Sonar mais avec plus de points. Le livrable est le code mis à jour avec l'explication de la démarche et des choix