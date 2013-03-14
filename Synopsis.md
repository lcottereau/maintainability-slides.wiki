Voir [les proposition d'exercices](Exercices) avec les élèves.

1. PRÉSENTATION
1. INTRODUCTION A LA MAINTENABILITE
1. 5 BONNES PRATIQUES
    1. #WTF (incompréhension)
    1. Less is More
    1. Your code is your documentation)
    1. Remaniement et nettoyage permanent
    1. Utiliser toutes les informations disponibles
1. [USINE LOGICIELLE](http://blog.octo.com/vers-une-usine-de-developpement-2-0/)
    1. Suivi des tickets
        * à ajuster mais a priori tout car pas de doc énorme
        * workflow : qui saisit, administre, voit les tickets
        * problèmatiques d'efficacité, de conservation de l'historique, de compréhension _téléphone arabe_
        * en agile, la saisie est un peu différente (user stories)
        * suggestions
            * bugzilla (compliqué mais complet et pérenne)
            * mantis (plus apprécié des utilisateurs et grosse communauté)
            * suivi des tickets intégrés (en général très simples) : github, gitlab, trac, jira
    1. Poste utilisateur
        1. Editeur de code source
            * suggestions :
                * Eclipse (très lourd mais versatile),
                * IntelliJ (excellent mais non open source et payant),
                * NetBeans (moche mais maintenant semble intéressant, pour J2EE en particulier)
                * mais pourquoi pas vi ou emacs avec les bons plugins
                * un projet pérenne ne devrait pas être lié à un IDE ou à une version : pas commit des fichiers de configuration spécifiques (genre .project)
        1. [Maven](https://maven.apache.org/guides/getting-started/index.html) : bonnes pratiques de gestion de projet
            * incontournable aujourd'hui : à la fois très pratique et tous les plugins sont développés pour.
    1. Site web du code source : échange avec les autres développeurs ou membres projet
    1. Gestion des sources
        * sauvegarde, historique, partage
        * TODO décrire git-flow avec une capture d'écran : utiliser branches et tags participe à la documentation
        * suggestions
            * a priori, garder ce qui est en place (pas le premier truc à faire évoluer)
            * CVS est dépassé
            * Subversion mieux que CVS (support, changements atomiques) mais pas distribué
            * Les gestionnaires distribués sont à privilégier
            * histoire rapide de git : pas mal de support aujourd'hui, github (svn est dessus TODO), pérennité
        * TODO parler des hookups git (sur la slide générale)
    1. Revue de code
        * a priori par ex à Google, avec un nombre de validations dépendant de la criticité du projet
        * a posteriori par ex suivi à moindre coût d'un développeur junior ou d'un stagiaire par un senior
        * objectifs assez similaire au pair programming mais plus facile à mettre en place avec moins de communication et de partage
    1. Documentation
        * Sonar fournit facilement javadoc et TODO via doxygen
    1. Intégration continue : vérifier et réaliser en permanence et automatiquement
    1. Suivi de la qualité de l'ensemble du patrimoine applicatif
        * différentes stratégies de lancement (par le push, scruter régulièrement, systématique cron)
        * maximum de tests en local : "casser le build" doit être une exception (TODO lien vers plugin jenkins de gamification)
        * suggestions TODO
            * hudson/jenkins : opensource, largement utilisé, nombreux plugins et langages mais pas très user-friendly
            * cruise control
            * closed source : atlassian bamboo, jetbrains teamcity, microsoft Team Foundation Servre
    1. Dépôt de binaires
        * mirroir pour économiser la bande passante externe
        * mise à disposition des drivers oracle par exemple
        * pas besoin d'avoir les sources pour installer sur les environnements
        * suggestions
            * TODO apache nexus : open source, grosse communauté, simple
            * un autre TODO ?
    1. Tests d'intégration et mise en production
        * intégration/[déploiement](http://blog.octo.com/continuous-deployment/)/... continu : TODO
        * Après tests qui sont du code, partie système/exploitation suit : DevOps (avec par exemple Chef ou Puppet TODO liens)
        * Les préceptes décrits ici : automatisation, indépendance aux environnements, ... sont presque un pré-requis
* RETOUR SUR LE SCENARIO CATASTROPHE.
* MISE EN PRATIQUE (différentes possibilités)
* INDICATEURS QUALITE
* CONCLUSION TODO

A caser :
* règles partagées de formattage et imports (peut être automatisé par IDE ou hooks git)
* la métaphore de l'écologie
* où parler de l'intérêt des liens URL entre les différents contenus de l'usine de dev ?
* mode de fonctionnement flickr avec activation des fonctionnalités ou non

Ne sera probablement pas décrit (ou alors si on a du temps en plus):
* parler de la gestion des postes clients (IE 6 par exemple quand dev sous Linux) : dans la section sur les environnements de dev ?
* note sur les choix de carrière, exigez un ordinateur puissant, cela coûte beaucoup moins cher que votre temps perdu. Faut-il forcément travailler à un endroit où une usine de développement est en place ?
* les différences entre outils par projet et outils centralisés pour l'usine de développement
* la maintenance est souvent mal considérée
    * par les développeurs
        * Code _legacy_ peut être vraiment ancien, compliqué et lourd
        * une forme d'arrogance et de paresse fait que de nombreux développeurs n'aiment pas _rentrer_ dans du code produit par quelqu'un d'autre
        * manque d'implication des développeurs projet qui savent qu'ils ne maintiendront pas
        * MAIS il y a systématiquement des améliorations à apporter, un intérêt à trouver, beaucoup à apprendre (attention à l'empathie)
        * l'adrénaline et la complexité de la résolution des bugs de production apporte autre chose
    * par les manageurs
        * Politiquement, pour les managers, un projet est plus porteur que la maintenance
    * par l'organisation
* Parler de la problématique du pollueur-payeur (rarement maintenu par celui qui a développé).
    * Indiquer qu'il est important pour bien développer de maintenir aussi du code.
    * appliquer ces techniques en début de récupération de maintenance est positif (meilleure maintenabilité et montée en connaissance)
    * le karma : il faut bien commencer quelque part dans la situation difficile actuelle
    * c'est utile aussi pour soi (oubli car nombreuses maintenances et projets en parallèle)
* La gestion financière (largement répandue en entreprise) sépare schématiquement
    * budget d'investissements - projet - BON
    * budget d'exploitation - maintenance - MOYEN
    * masse salariale - développeurs en interne - MAUVAIS
