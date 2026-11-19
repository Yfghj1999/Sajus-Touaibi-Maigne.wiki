# Découverte de notre pipeline GIT
## 1. Les branches

Nous travaillons sur des branches différentes qui partent de main.

Une branche doit être nommée ainsi, 

`(frontend/backend)(id. de l'élément travaillé)(le travaille)`

Exemple : 

`frontend_9.2_pages`

## 2. Les commits

Nous recommandons des commits qui traite au maximum 2 fichiers (même si des exceptions existes), ainsi nous facilitons les codes review.

Pour la nomenclature de nos commits nous appliquerons : [Cette convention](https://www.conventionalcommits.org/en/v1.0.0/)

Principe

`TYPE(scope): description`

Exemple

`FEAT(search):  préparation du systeme de recherche avec des samples de test`

## 3. Le système

1. Je dev en local sur ma branche qui part du version à jour de main !
2. Je dev sur ma branche avec mes commits
3. Je suis satisfait donc je push
* 1er push avec `git push -u origin frontend_9.2_pages`, sinon lors du push le code sera push sur main, sans cette commande GIT considère que notre branche local est une branche de main seulement rename, sauf que nous souhaitons que notre branche soit bien distincte
* Maintenant que l'origin est modifiée les prochains push seront sur notre branche sur le repo
4. Depuis l'interface GitHub je fais une demande de pull request
* Je vérifie bien la branche source et destintion
* J'explique à mes camarades les changements apportés
* J'assigne mes camarades en reviewer + éventuel TAG
* J'applique des corrections éventuelles que l'on me demande
* Lorsque tout le monde est ok, on peut merge et supprimer l'ancienne branche
* Enfin je préviens mon équipe que main a évolué, et toute l'équipe doit :
1. Pull le nouveau main
2. Rebase la branche de travail actuelle sur le nouveau main (pour éviter les conflits lors des merges)


