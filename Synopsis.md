Voir [les proposition d'exercices](Exercices) avec les élèves.

# PRÉSENTATION
# INTRODUCTION A LA MAINTENABILITE
# 5 BONNES PRATIQUES
## #WTF (incompréhension)
## Less is More
## Your code is your documentation)
## Remaniement et nettoyage permanent
## Utiliser toutes les informations disponibles
* [USINE LOGICIELLE](http://blog.octo.com/vers-une-usine-de-developpement-2-0/)
    1. Suivi des tickets
        * à la fois pour les bugs et les évolutions
        * pas de documentation énorme donc nécessité de tout suivre, même petits bugs rapides à corriger
        * réfléchir à qui saisit, administre et voit les tickets (problèmatiques d'efficacité, de conservation de l'historique, de compréhension _téléphone arabe_)
        * en agile, la saisie est un peu différente (user stories)
        * suggestions
            * bugzilla (compliqué mais complet et pérenne)
            * mantis (plus apprécié des utilisateurs et grosse communauté)
            * suivi des tickets intégrés (en général très simples) : github, gitlab, trac, jira
    1. Poste utilisateur
        1. Editeur de code source
            * ce que vous pouvez rechercher
                * compilation automatique
                * des tests et vérifications intégrées et lancées en tâche de fond
                * des raccourcis pour le refactoring et les tests unitaires sont utiles
                * automatisation des règles de codage
            * suggestions :
                * Eclipse (très lourd mais versatile),
                * IntelliJ (excellent mais non open source et payant),
                * NetBeans (moche mais maintenant semble intéressant, pour J2EE en particulier)
                * mais pourquoi pas vi ou emacs avec les bons plugins
                * un projet pérenne ne devrait pas être lié à un IDE ou à une version (donc pas commit des fichiers de configuration spécifiques, genre .project)
            * ne sera jamais plus utile que la maîtrise que le développeur en a. il est nécessaire d'apprendre à bien s'en servir
                * capacités
                * raccourcis clavier
        1. [Maven](https://maven.apache.org/guides/getting-started/index.html) : bonnes pratiques de gestion de projet
            * gestionnaire de dépendances
            * ensemble de bonnes pratiques _gratuites_ : convention over configuration
                * organisation des répertoires
                * TODO
            * gestionnaire de construction
                * prépackagé pour jar et war et extensible
                * différenciation entre les version SNAPSHOT et finales
            * nombreux plugins
    1. Site web du code source
        * Echange avec les autres développeurs ou membres projet
        * pas d'authentification ou alors facile pour tous (SSO d'entreprise par exemple)
        * suggestions : webgit inclus avec git
    1. Gestion des sources
        * sauvegarde, historique, partage
        * TODO parler des branches et des tags
        * TODO parler des hookups git
        * suggestions
            * ce qui est en place par défaut (pas le premier truc à faire évoluer)
            * CVS était chouette mais maintenant complètement dépassé
            * Subversion mieux que CVS (support, changements atomiques) mais pas terrible
            * Les gestionnaires distribués sont à privilégier, git en particulier (svn est sur github !)
            * histoire rapide de git : pas mal de support aujourd'hui, github, pérennité
    1. Revue de code
        * parfois a priori (par exemple Google, avec un nombre de validations dépendant de la criticité du projet)
        * parfois a posteriori (suivi d'un développeur junior ou d'un stagiaire par un senior à moindre coût)
        * objectifs assez similaire au pair programming mais plus facile à mettre en place et différemment efficace
            * moins de communication et de partage
            * meilleure validation effective de la maintenabilité long terme
    1. Documentation
        * Pour documenter ce qui n'est pas documentable dans le code
        * suggestions :
            * wiki autonome : le wiki d'entreprise (habitude pour les utilisateurs)
            * wiki intégré : github, trac, gitlab
    1. Intégration continue
        * Vérifier en permanence la compilation et l'ensemble des tests
        * différentes stratégies de lancement (au commit, régulier)
            * en fonction du besoin de réactivité, du nombre de commits, des durées de compilation et de tests
            * stratégies mixtes possibles si build trop long
                * tests de montée en charge une fois par semaine
                * packaging des binaires que sur les versions non SNAPSHOT
        * penser à exécuter le maximum de tests en local (unitaires au minimum)
        * suggestions
            * hudson/jenkins : opensource, largement utilisé, nombreux plugins et langages mais pas très user-friendly
            * cruise control
            * closed source : atlassian bamboo, jetbrains teamcity, microsoft Team Foundation Servre
    1. Dépôt de binaires
        * pour rendre disponible des packages binaires projet à tous
            * pas besoin d'avoir les sources pour installer en production
            * partage des bibliothèques utilitaires développées de manière centralisée
        * mirroir pour économiser la bande passante externe
        * pour les dépendances qui ne sont pas disponibles publiquement (Drivers Oracle par exemple)
        * suggestions
            * apache nexus : open source, grosse communauté, simple
            * un autre TODO ?
    1. Tests d'intégration et mise en production
        * intégration/[déploiement](http://blog.octo.com/continuous-deployment/)/... continu : TODO
        * évoquer le mouvement DevOps, récent mais appelé à un grand avenir
        * profite grandement des préceptes décrits ici : automatisation, indépendance aux environnements
    1. Suivi de la qualité de l'ensemble du patrimoine applicatif
    * stratégie de mise en place
        * peut-être lourd à gérer et à maintenir.
            * Bien savoir ce qu'on en attend et le partager avec la direction.
            * utile uniquement si c'est vraiment utilisé
        * sauf si stratégie d'entreprise, mieux vaut y aller graduellement
        * certaines applications tout compris ou dans le nuage peuvent aider
            * avantage : moins de maintenance, intégration entre briques plus poussée (et plus facile)
            * désavantages : utilisation partielle compliquée, interopérabilité souvent plus complexe
            * quelques exemples d'[usines en ligne](http://deors.wordpress.com/2012/10/03/developer-day/) : github, jira studio, trac
            * attention à la localisation du code source et à la sécurité
* RETOUR SUR LE SCENARIO CATASTROPHE
    * un code plus clair et compréhensible
    * documentation plus à jour (wiki, tests)
    * pas de crainte de modifier et outils : pas de code mort
    * tests unitaires limitent les risques de régression fonctionnelle
    * n'empêche pas de faire n'importe quoi, mais aide grandement le développeur.
* MISE EN PRATIQUE (différentes possibilités)
* INDICATEURS QUALITE
    * suivi d'un certain nombre d'indicateurs qualité (capture d'écran sonar)
        * complexité (cyclomatique?) : utile globalement mais il peut être normal d'avoir du code complexe
        * taux de couverture des tests
            * peut-être acceptable de ne pas être à 100% si c'est le code métier important qui est testé
            * la tendance en ce moment est plutôt de considérer qu'il est intéressant de couvrir le code à 100% (si du code n'a pas besoin d'être testé, pas de valeur ajoutée, peut-être faut-il le supprimer, cf Lombok)
        * couverture javadoc sur les API publiques (attention, cela ne vérifie pas la pertinence)
        * ...
    * pour le développeur, pour l'équipe, pour le management
    * attention à ne l'utiliser que comme aide à contextualiser. 100% cache un projet extrêmement simple ou alors des mauvais choix
        * commentaire _ceci est un commentaire_ (cela arrive dans le cadre d'externalisations)
        * pas d'accesseurs lorsque l'on utilise lombok : normal
        * lorsque l'on étend des classes de bibliothèques, des erreurs sur les signatures originelles ne peuvent pas être corrigées.
        * désactiver les règles peut parfois être utiles, mais seulement si jamais nécessaire
    * un point plus utile que la note instantanée est l'évolution.
        * Certaines entreprises comme la RATP contractualisent parfois cette évolution pour la maintenance.
    * dette technique contractualisée (TODO)
    * expliquer les premières étapes de reprise en maintenance
        1. lister et récupérer l'ensemble des contenus : code source, documentation, URLs, ...
        1. lire la documentation de démarrage si elle existe
        1. lire ou parcourir l'ensemble de la documentation
        1. installation d'un environnement de dev complet (compiltation, packaging, infrastructure, ne pas oublier les données)
            * Tout devrait être disponible
        1. Effectuer toutes les corrections ou oublis nécessaires pour que l'installation soit effectivement possible pour un nouvel arrivant
        1. Prévoir un plan d'action à plus ou moins long terme pour suivre l'ensemble des bonnes pratiques évoquées
            * intégration plus ou moins poussée à une usine de développement
                * penser aux coûts globaux (si l'on veut sonar, il faut probablement utiliser maven par exemple)
            * rationalisation des environnements
            * packaging indépendant de l'environnement
            * mise en place d'un processus d'amélioration continue de la qualité
        1. Point d'étape avec le management et les utilisateurs
            * Formalisation orale ou contractuelle du mode de fonctionnement
        1. Prise en charge du premier ticket
        * Lors de l'ensemble de ces étapes, il faut noter toutes les questions qui viennent à l'esprit
            * cette étape est très utile car c'est un tests grandeur nature. Elle doit être répétée à chaque arrivée dans l'équipe
    * faire utiliser Sonar aux élèves sur une plateforme en ligne sur un projet précedent.
        * le livrable est le code mis à jour avec l'explication des choix des points améliorés ou non
        * cinq point sonar doivent être améliorés
        * la note tiendra compte de la criticité de la correction, du coût de la correction : une meilleure note pour les corrections utiles et pas chères
    * récupération d'un projet précédent (plutôt en groupe)
        * je le passe dans Sonar
        * je fais un compte-rendu du résultat
        * je propose des améliorations et expliquant comment choisir les plus efficaces et les moins chères
    * Il faut trouver sur quoi les faire bosser côté pratique (sur le code du projet qui est repris)
        * leur faire proposer des améliorations sur un bout de code donné avec analyse sonar. Comparer les différentes solutions (leur montrer qu'il n'y a pas UNE solution)
        * leur faire coder un test unitaire
        * TODO
* CONCLUSION TODO
    * Rappel sur les points les plus importants
        * Less is More : pour cela, comprendre toujours dans le détail le code écrit ou maintenu
            * normalement, devriez avoir peur de la quantité de choses à connaître à fond
            * bien de savoir ce qui est attendu de vous
            * c'est cette diversité qui fait que le boulot reste intéressant après de nombreuses années
        * Remettre en cause sans craindre mais sans ignorer ou minimiser les impacts.
            * le code source
            * l'architecture technique et les choix de bibliothèques
            * les outils de développement
        * Ne pas se baser sur les modes mais plutôt sur des besoins précis que l'on peut exprimer
    * Ce qui commencê à être généralisé
        * bonnes pratiques de dev
        * le concept d'usine de développement, outillage qualité
    * Les axes qui doivent encore être améliorés en entreprise
        * le concept de patrimoine de code
        * du coup, l'intérêt d'investir sur la qualité du code, que ce soit en investissement ou en exploitation
        * l'utilisation formelle, voire contractualisée, de la dette techniques
        * le développement de la culture des [artisans codeur](http://training.xebia.fr/formations-java-jee/formation-tdd-software-craftsmanship.html)

A caser :
* règles partagées de formattage et imports (peut être automatisé par IDE ou hooks git)
* l'objectif de la présentation (évoquer sans trop de détails, donner des pistes de réflexion et de travail, ...)
* la métaphore de l'écologie
* des petits sondages (qu'est-ce que la maintenabilité, qui a fait de la maintenance en stage/apprentissage, ...) avec idéalement des statistiques réelles pour les résultats
* [clean code](http://blog.octo.com/les-artisans-codeurs-chez-octo/).
* où parler de l'intérêt des liens URL entre les différents contenus de l'usine de dev ?
* mode de fonctionnement flickr avec activation des fonctionnalités ou non
* penser aux crédits logiciels et photo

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
