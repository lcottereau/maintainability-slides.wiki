# Release Process

Les étapes à suivre pourprésenter via `gh-pages` la présentation en cours (branche `master`)

1. S'assurer qu'il n'y a rien en cours : `git status`
1. Supprimer le répertoire reveal : `rm -rf reveal`
1. Passer sur la branche gh-pages : `git checkout gh-pages`
1. Supprimer le contenu du répertoire reveal : `rm -rf reveal/*`
1. Le remplacer par la [distribution mise à jour](https://github.com/hakimel/reveal.js/archive/master.zip)
1. Commiter la mise à jour de reveal : `git add --all; git commit -m "mise à jour de reveal pour gh-pages"`
1. Merge du `master`: `git merge master`
1. *(facultatif)* : passer tous les textes en chemin sur svg/usine-dev.svg
1. Création d'un tag : `git tag -a <date_presentation>`
1. Pousser tout sur le dépôt github : `git push origin gh-pages`
