# Journal - TP 06 : Reprendre un depot (inventaire-legacy)

Binome : Mamadou et Fred

## J1 - Auditer

### Etape 1 : creation du depot
- Hash du premier commit (`git rev-list --max-parents=0 HEAD`) : `0a0396089896409402fdf4a360e6536e4bd06b18`
- Les 4 branches presentes au depart : `main`, `arrondi`, `nouvelle-tva`, `test-marc`.

### Etape 2 : audit
- J'ai liste tous les problemes dans `AUDIT.md` (secret `.env`, `target/Panier.class`, `src/Panier.java.bak`, `notes.txt`, messages pas clairs, double identite de Marc, branche morte `test-marc`, conflit entre `nouvelle-tva` et `arrondi`, fichiers de doc manquants).

### Etape 3 : purge du secret `.env`
- Commande lancee : `git filter-repo --invert-paths --path .env --force`
- Verification `git log --all -- .env` : aucune sortie (le fichier `.env` a bien disparu de tout l'historique et de toutes les branches).
- Le hash du premier commit est reste le meme : `0a0396089896409402fdf4a360e6536e4bd06b18`.
- Ajout de `.gitignore` et `.env.example` sans valeur.

### Etape 4 : fichiers de base et compilation
- Ajout de `README.md`, `CONTRIBUTING.md` et `LICENSE` (MIT) sur `main`.
- Test de compilation avec `javac 27` (`javac src/*.java`) : compile OK, et `java -cp src Panier` affiche `18.599999999999998` (avec l'ancien taux a 20 %).

## J2 - Organiser et Approfondissement

### Etape 5 a 7 : mise en ligne, issues et premieres PR
- Depot publie sur GitHub (`git push -u origin --all`), Fred (`@luckyboyz-cyber`) ajoute en collaborateur, et branche `main` protegee par ruleset (PR obligatoire + 1 approbation).
- PR #5 (Issue #1) : retrait de `target/Panier.class`, `src/Panier.java.bak` et `notes.txt`, approuvee par Fred et fusionnee sur `main`.
- PR #10 de Fred (Issue #6) : ajout de `.mailmap`, `.github/pull_request_template.md` et `.github/CODEOWNERS`, relue, approuvee et fusionnee sur `main`.

### Etape 12 : verifier `.mailmap`
Sortie de `git shortlog -sne --all` apres la fusion de `.mailmap` :
```
     7	Mamadou <mamadou.diarra.94420@gmail.com>
     5	Marc Durand <marc.durand@ecole.example>
     3	Léa Martin <lea.martin@ecole.example>
     2	Mams <mamadou.diarra.94420@gmail.com>
     2	luckyboyz_cyber <takoufreg1@gmail.com>
```
- Les deux adresses de Marc Durand sont bien regroupees en une seule ligne (5 commits).

### Etape 13 : suppression de la branche morte `test-marc`
Sortie de `git log main..test-marc --oneline` :
```
4497f15 wip
```
- `git show test-marc` montre que ce commit ajoute juste `// essai` dans `src/Stock.java`, donc rien d'utile a garder.
- Branche supprimee en local (`git branch -D test-marc`) et sur GitHub (`git push origin --delete test-marc`).

### Etape 14 : template de PR et CODEOWNERS
- `.github/pull_request_template.md` pre-remplit bien la description de cette PR avec les cases a cocher.
- `.github/CODEOWNERS` demande automatiquement la revue des deux membres des qu'une PR est ouverte.

### Etape 15 : test `git filter-repo` sur une copie jetable `essai`
- Copie jetable creee avec `git clone --no-local inventaire-legacy essai` (jamais poussee).
- Avant (`git log --all --oneline -- target`) :
```
f2e3891 chore: retire target/Panier.class, Panier.java.bak et notes.txt du suivi
891fd4c fix 2
```
- Meme resultat pour `git log --all --oneline -- src/Panier.java.bak` (`f2e3891` et `891fd4c`).
- Apres `git filter-repo --invert-paths --path target --path src/Panier.java.bak --force` : `git log --all --oneline -- target` et `git log --all --oneline -- src/Panier.java.bak` ne renvoient plus rien.
- **A quel moment ca aurait ete sans danger :** il aurait fallu faire cette reecriture **au J1, avant le `git push --all` de l'etape 5** (en meme temps que la purge de `.env`), quand personne d'autre n'avait encore clone le depot. Une fois publie et clone par Fred, reecrire l'historique casserait son clone local.

## J3 - Trancher un conflit

### Etape 8 et 9 : conflit entre `arrondi` et `nouvelle-tva`
- **Ma prediction (avant `git merge main`), heure : 12h24** : je m'attends a un conflit dans `src/Panier.java` a la ligne 9 (`totalTtc()`), parce que `nouvelle-tva` (deja sur `main`) met `return total * 1.055;` alors que `arrondi` met `return Math.round(total * 1.20 * 100) / 100.0;`. Aucune des deux ne doit ecraser l'autre completement : il faut garder le nouveau taux a 5,5 % ET l'arrondi au centime.
- Sortie de `git merge main` :
```
Auto-merging src/Panier.java
CONFLICT (content): Merge conflict in src/Panier.java
Automatic merge failed; fix conflicts and then commit the result.
```
- Lignes en conflit dans `src/Panier.java` :
```java
<<<<<<< HEAD
        return Math.round(total * 1.20 * 100) / 100.0;
=======
        return total * 1.055;
>>>>>>> main
```
- **Resolution choisie et justification :** j'ai garde `return Math.round(total * 1.055 * 100) / 100.0;` (commit `33cc33e`).
  - `nouvelle-tva` change la regle metier (passage de la TVA de 20 % a 5,5 %, ce qui donne `16.3525` pour 15,50 HT).
  - `arrondi` corrige l'affichage en arrondissant aux centimes pour eviter les decimales en trop sur les calculs en `double`.
  - Combiner les deux repond aux deux besoins en meme temps (avec `1.055` a jour et arrondi propre).
- **Verification :** `javac src/*.java` compile sans erreur et `java -cp src Panier` affiche `16.35`.
