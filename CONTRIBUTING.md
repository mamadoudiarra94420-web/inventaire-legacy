# Guide de contribution

Ce fichier explique les regles que notre binome (Mamadou et Fred) suit sur ce depot.

## 1. Nommage des branches
On cree toujours une branche depuis `main` a jour (`git switch main && git pull`) :
- `feat/<sujet>` : nouvelle fonctionnalite
- `fix/<sujet>` : correction de bug
- `chore/<sujet>` : nettoyage, outillage, config (ex: `.mailmap`, `.gitignore`)
- `docs/<sujet>` : documentation (`README`, `CHANGELOG`, `journal`, `rex`)

Exception : les deux branches deja la au depart (`nouvelle-tva` et `arrondi`) gardent leur nom.

## 2. Format des messages de commit
On utilise les Conventional Commits, courts et a l'imperatif, en francais :
- `feat: ...`
- `fix: ...`
- `chore: ...`
- `docs: ...`

Un seul changement par commit. On ne met jamais de secret (`.env`) ni de fichiers compiles (`target/`, `*.class`).

## 3. Regles des Pull Requests (PR) et revues
- Jamais de commit ou de push direct sur `main` une fois le depot publie (la branche `main` est protegee).
- Jamais de `git push --force` sur le depot partage.
- Chaque chantier a une **issue** dans le milestone `v1.0.0`, et sa PR doit contenir `Closes #<numero>` dans sa description.
- Pour fusionner une PR, il faut **au moins 1 approbation de l'autre membre du binome**.
- Pendant la revue, on utilise les Conventional Comments (`praise:`, `suggestion (non-blocking):`, `question:`, `nitpick (non-blocking):`, `issue (blocking):`) et on cite un endroit precis du diff avant d'approuver.
- Avant d'ouvrir ou de fusionner une PR qui touche au Java, on verifie que `javac src/*.java` compile sans erreur.
