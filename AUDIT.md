# Audit du depot inventaire-legacy

Voila ce qu'on a trouve dans le depot apres avoir lance `creer-depot.sh` (avant de toucher au code).

## Liste des problemes trouves

| Ce qui va pas | Ou ca se trouve | Pourquoi c'est un probleme | Ce qu'on va faire |
|---|---|---|---|
| Fichier `.env` commite avec une cle API (`PAIEMENT_API_KEY`) | A la racine, commit `fix` (`f073d05`) | Un secret dans Git reste visible dans tout l'historique pour n'importe qui qui clone le depot | Purger `.env` de tout l'historique avec `git filter-repo`, l'ajouter dans `.gitignore` et mettre un `.env.example` vide |
| Fichier compile et copie de secours commites | `target/Panier.class` et `src/Panier.java.bak` (commit `fix 2`) | Les `.class` se regenerent a la compilation et les `.bak` polluent le depot | Ignorer `target/`, `*.class`, `*.bak` dans `.gitignore`, puis les retirer du suivi dans une PR |
| Fichier de taches en vrac | `notes.txt` a la racine (commit `final VRAI`) | Une liste a faire dans un fichier texte ne permet pas de suivre qui fait quoi | Creer des issues GitHub dans le milestone `v1.0.0` et supprimer `notes.txt` via PR |
| Messages de commit pas clairs | Sur tout l'historique (`init`, `modifs`, `fix`, `fix 2`, `final`, `final VRAI`, `wip`, `taux`, `ça marche ???`) | On comprend pas ce que chaque commit modifie sans ouvrir le diff | On laisse les anciens commits mais on fixe le format Conventional Commits dans `CONTRIBUTING.md` pour tous les nouveaux commits |
| Deux identites pour la meme personne | `Marc Durand <marc.durand@perso.example>` et `m.durand <m.durand@ecole.example>` | Dans `git shortlog`, Marc apparait comme deux personnes differentes | Ajouter un fichier `.mailmap` dans une PR pour regrouper les deux adresses |
| Branche morte oubliee | Branche `test-marc` (commit `wip` qui rajoute juste `// essai` dans `src/Stock.java`) | Ca encombre la liste des branches pour rien | Verifier avec `git log main..test-marc` qu'il y a rien d'utile puis supprimer la branche en local et sur GitHub |
| Conflit sur `src/Panier.java` | Branches `nouvelle-tva` (TVA a 5,5 %) et `arrondi` (arrondi a 20 %) modifient la meme ligne de `totalTtc()` | Les deux branches modifient la meme ligne differemment, donc ca va faire un conflit au merge | Fusionner d'abord `nouvelle-tva` puis resoudre le conflit sur `arrondi` par PR en justifiant le choix metier |
| Fichiers de base manquants | Racine du depot | Il manque `README.md`, `CONTRIBUTING.md`, `LICENSE`, `.gitignore`, `.env.example`, `CHANGELOG.md` et aucun tag/release existe | Ajouter les fichiers de base au J1 avant de pousser, puis `CHANGELOG.md` et la release `v1.0.0` au J4 |

Note : on garde le fichier `.depot` tel quel, c'est lui qui porte l'identifiant du depot pour notre binome.

## Si le depot avait deja ete public avant le nettoyage

Si le secret `.env` avait deja ete pousse sur un depot public sur GitHub, le supprimer avec `git filter-repo` tout seul n'aurait pas suffi (des bots peuvent copier les cles en quelques minutes). Il aurait fallu faire ces 4 etapes dans l'ordre :
1. **Revoquer tout de suite la cle API** sur le service concerne avant meme de toucher a Git.
2. **Creer une nouvelle cle** en remplacement et la garder hors du depot (dans un `.env` ignore).
3. **Purger l'historique** avec `git filter-repo --invert-paths --path .env --force` puis pousser l'historique nettoye (un simple `git rm --cached` ou passer le depot en prive ne suffit pas).
4. **Prevenir l'equipe** pour que tout le monde supprime son clone et re-clone le depot propre.
