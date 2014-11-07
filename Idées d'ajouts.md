* Parler du _software crafmanship_ dans la partie sur la responsabilité ?
  * lien vers le [xebia tech trends](http://techtrends.xebia.fr/#tabs-4)
  * lien avec le compagnonage des artisans : apprentissage (humilité), mentoring, discipline, passion (implication). Artisanat = pragmatisme et bon sens. La qualité est importante mais il faut avant tout répondre au besoin de l'utilisateur
  * la veille technologique est un devoir
  * intérêt du TDD : design émergent, documentation par les tests (les fonctions telles qu'elles sont prévues pour être utilisées), non régression construit au fur et à mesure
  * parler du domain driven design (en même temps que la métaphore): proposer un langage universel entre dev, exploitants et utilisateurs.
  * Collective Code ownership
  * Evolution des coûts de changement en fonction de l'entretien (remaniement)
* Evoquer le [Kaizen](https://en.wikipedia.org/wiki/Kaizen) dans le remaniement permanent et/ou la stratégie de reprise
* Dupliquer le _Comprenez ce que vous faîtes_ dans _Prenez vos responsabilités_ ?
* [Étapes de résolution d'un problème](http://blog.8thlight.com/doug-bradbury/2013/10/08/stuck-in-the-muck.html)
* On peut vouloir factoriser du code entre plusieurs projets (plusieurs dev). bibliothèque partagée.
* On lit du code 9 fois plus souvent que l'on n'en écrit (source ?)
* exemple plus expliqué pour les tests unitaires : étape sans Mock ? Indiquer clairement qu'il y a une classe de test qui utilise la classe à tester.
* [How to be a programmer](http://samizdat.mines.edu/howto/HowToBeAProgrammer.html)
* Parler de [katas](http://cyber-dojo.com/) (sur comment s'améliorer). On peut en utiliser un si pas possible d'inclure le projet. Mettre [des liens](http://blog.8thlight.com/micah-martin/2013/05/28/performing-code-katas.html)
* Petite astuce pour [écrire du javadoc](http://www.adam-bien.com/roller/abien/entry/how_to_comment_with_javadoc)
* mini-retrospective agile à la fin ?
* Image Red-Green-Refactor (Rouge-Vert-Bleu) un peu plus jolie, cf journées agiles BDD
* ajouter les tests d'acceptations sur le schéma sur les sémantiques de tests
* Image sur le product owner tiré de la présentation de Romain Couturier ?
* Parler de la [Upstream University](http://upstream-university.org/) ?
* lien vers [un article de Pepperdine](https://weblogs.java.net/blog/kcpeppe/archive/2013/12/11/case-study-jvm-hotspot-flags) pour montrer qu'il n'est pas forcément nécessaire de surjouer les optimisations de performance dans le code.
* Parler d'[Optional de guava](https://code.google.com/p/guava-libraries/wiki/UsingAndAvoidingNullExplained) dans la partie sur l'expressivité du code
* Insister sur les interfaces fluides "qui se lisent" (par exemple `ImmutableSet.of("a", "b", "c")` de Guava)
* [Versionnage Sémantique](http://semver.org/) pour les numéros de version
* [Non Qualité : l'entente cordiale](http://thierrycros.net/?post/2014/01/25/Non-qualit%C3%A9-%3A-l-entente-cordiale)
* [Canary tests](http://cyrille.martraire.com/2014/02/canary-tests/) dans les types de tests
* [évoquer Gatling en alternative à Jmeter](http://blog.xebia.fr/2013/07/11/gatling-ou-comment-ecrouler-un-serveur-alternative-a-jmeter/)
* Un bon article sur [la dette technique](http://blog.octo.com/maitriser-sa-dette-technique/)
* Pour les performances, citer une exception avec [twitter](http://highscalability.com/blog/2013/7/8/the-architecture-twitter-uses-to-deal-with-150m-active-users.html) ou alors citer [l'article plus généraliste de OCTO](http://blog.octo.com/la-mort-prochaine-du-ramasse-miettes/)
* Est-ce que [ce Dilbert](http://zeroturnaround.com/wp-content/uploads/2014/02/1438.strip_.gif) est mieux que l'autre pour parler de legacy ?
* [The Escher cube of contraints](https://twitter.com/mattndan/statuses/443021214857310208) (dans le livre [Management 3.0](http://my.safaribooksonline.com/book/software-engineering-and-development/agile-development/9780321719027/how-to-develop-competence/ch11lev1sec3))
* [Workflows of Refactoring](http://martinfowler.com/articles/workflowsOfRefactoring/) de Martin Fowler
* [Clean Code Cheat Sheet](http://thierrycros.net/public/docs/Clean-Code-V2.pdf) via [Thierry Cros](http://thierrycros.net/?post/2014/03/27/Cours-%C3%A0-l-Universit%C3%A9-Paul-Sabatier-Toulouse)
* _Always code as if the guy who ends up maintaining your code will be a violent psychopath who knows where you live. Code for readability._ [John F Woods](http://stackoverflow.com/questions/876089/who-wrote-this-programing-saying-always-code-as-if-the-guy-who-ends-up-maintai)
* [5 apprentissages pour le débutant](http://blog.ninja-squad.com/2014/05/02/mix-it-lightning-talk/) à insérer dans la partie sur "savoir ce que l'on fait"
* Les tests automatisés font de la documentation
* [_You build it, you run it_](https://queue.acm.org/detail.cfm?id=1142065) chez Amazon, pour l'organisation (dont on ne parlera pas) : les développeurs font la maintenance pour plus de contact avec les utilisateurs, une connaissance du fonctionnement en production et une meilleure prise de responsabilité.
* [Bien utiliser merge et rebase](http://www.git-attitude.fr/2014/05/04/bien-utiliser-git-merge-et-rebase/) à ajouter lorsque l'on parle de l'historique via le gestionnaire de versions
* [Single Responsability Principle](http://blog.8thlight.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)
* [What every developer should know](http://javarevisited.blogspot.fr/2014/05/10-articles-every-programmer-must-read.html)
* [Development Values](http://codeincomplete.com/posts/2014/5/14/development_values/)
* parler des règles de formattage et de codage
* [parler d'éthique ?](http://www.scu.edu/ethics/practicing/focusareas/technology/resources/Students.pdf)
* Est-ce qu'on peut insérer une [dualité de sémantique entre soi et les autres](https://twitter.com/asya999/status/473021997983604736) ?
* gif animé : [Quand je reprends le projet d'un collègue](http://lesjoiesducode.fr/post/87677151625/quand-je-reprends-le-projet-dun-collegue)
* [4 commandements du code simple](http://www.c2.com/cgi/wiki?XpSimplicityRules)
* [The solution to technical debt](http://blog.crisp.se/2013/07/12/henrikkniberg/the-solution-to-technical-debt) et [Good and bad technical code](http://blog.crisp.se/2013/10/11/henrikkniberg/good-and-bad-technical-debt) (avec une jolie image de cycle TDD?)
* le DRY ne concerne pas que le copier-coller de lignes de codes, mais aussi les principes (par exemple, extraction d'un annuaire inversé à partir d'un annuaire, ...)
* _If all you have is a hammer, everything looks like a nail_ : connaître les outils et utiliser celui qui est adapté au besoin
* Il faut respecter le futur relecteur du code ([bien choisir le chapitre 29 ou 30](http://www.parleys.com/play/536770f0e4b04bb59f502713/)) et être fier de son code
* Pour les performances
  1. pas trop tôt
  1. a priori, plutôt côté JVM
  1. choisir les bonnes structures
* [vidéo sur la maintenabilité des tests](http://www.parleys.com/play/535fa85be4b03397a8eee8e8/) (avec un article de martin fowler pour la différence entre mock et stub)
* un lien vers [Google Auto](https://github.com/google/auto) lorsque l'on parle de Lombok
* [Être fier de son code](http://blog.8thlight.com/ginny-hendry/2014/07/11/take-pride-in-your-legacy-code.html)
* [Qu'est-ce qui fait un bon développeur](http://fierdetredeveloppeur.org/2014/07/quest-ce-qui-fait-un-bon-dveloppeur/)
* [Un bon exemple de métaphore : le conteneur de Docker](https://www.youtube.com/watch?v=ZzQfxoMFH0U#t=210) : à la fois plus simple d'expliquer à quoi ça sert, comment ça fonctionne mais permet de documenter le code
* [Des idées d'outils à utiliser](https://speakerdeck.com/tombujok/33-things-you-want-to-do-better-3)
* [Pas trop de commentaires dans du code](http://blog.8thlight.com/dariusz-pasciak/2014/08/13/an-appeal-to-cs-teachers.html)
* [Formation usine logiciells par Ippon](http://www.slideshare.net/ippontech/usine-logicielle-java)
* [Métaphore agricole pour le remaniement](http://xprogramming.com/articles/refactoring-not-on-the-backlog/)
* [Code review avec git](http://alistapart.com/article/running-code-reviews-with-confidence)
* [Code is not like litterature](http://onehundredacorns.wordpress.com/2014/09/10/extreme-programmers-paris-xpropa-second-meetup/) dans la partie sur la lisibilité
* [Tech Trends sur le craftmanship](http://techtrends.xebia.fr/techtrends-xebia-craft.pdf)
* [XKCD se parler à son futur soi-même](https://xkcd.com/1421/)
* [Eléments de langage sur qui a écrit du code](http://imgur.com/M5wl14r)
* Remercier à la fin les producteurs des bouts de code utilisés (c'est en discutant de ses erreurs que l'on progresse le plus, en informatique comme dans tous les sujets)
* [Un exemple d'intégration JIRA/Gitlab/Jenkins](https://blog.logentries.com/2014/10/our-favorite-continuous-delivery-tools/) : si aucune user story n'est mentionnée, le commit est rejeté.
* [Writing maintainable code](https://secure.phabricator.com/book/phabflavor/article/writing_reviewable_code/)