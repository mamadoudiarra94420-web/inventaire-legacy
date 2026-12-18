# Retour d'experience - Mamadou

## 1. Ce que j'ai fait (avec mes traces)

- **J1 (audit et remise en etat en local)** :
  - J'ai lance `creer-depot.sh` (hash racine `0a0396089896409402fdf4a360e6536e4bd06b18`) et purge `.env` de tout l'historique avec `git filter-repo --invert-paths --path .env --force`.
  - J'ai redige et commite sur `main` avant publication : `.gitignore` et `.env.example` (`93ee217`), `AUDIT.md` (`09d2616`), `README.md` (`79adf95`), `CONTRIBUTING.md` (`6fffd64`), `LICENSE` (`3ad36bb`) et `journal.md` (`45b88e6`).
- **J2 (mise en ligne, organisation et nettoyage)** :
  - J'ai publie toutes les branches (`git push -u origin --all`), invite Fred (`@luckyboyz-cyber`), active la protection sur `main` (PR + 1 approbation), cree le milestone `v1.0.0`, le board (`A faire`, `En cours`, `Fait`) et mes issues `#1` a `#4`.
  - PR `#5` (`Closes #1`, commit `f2e3891`) : retrait de `target/Panier.class`, `src/Panier.java.bak` et `notes.txt` du suivi Git.
  - PR `#11` (`Closes #2`, commit `8fca291`) : verification et suppression de la branche morte `test-marc` en local et sur GitHub, plus test `git filter-repo` sur la copie jetable `essai`.
- **J3 (conflit sur `src/Panier.java`)** :
  - Apres que Fred a fusionne `nouvelle-tva` (PR `#12`), j'ai mis a jour `arrondi`, note ma prediction datee (`12h24`), et resolu le conflit sur `totalTtc()` (commit `33cc33e`) en combinant la TVA a 5,5 % et l'arrondi au centime (`Math.round(total * 1.055 * 100) / 100.0`).
  - PR `#13` (`Closes #3`) ouverte avec justification et verifiee (`javac src/*.java` OK, `java -cp src Panier` affiche `16.35`), puis fusionnee sur `main` (`ed9cfc6`).
- **Revues de code faites sur les PR de Fred** :
  - PR `#10` (`chore/config-equipe`) : approuvee avec Conventional Comments en citant `.mailmap`, `.github/pull_request_template.md` et `.github/CODEOWNERS`.
  - PR `#12` (`nouvelle-tva`) : approuvee en citant `src/Panier.java` ligne 9 et la valeur `16.3525`.

Mes traces Git / GitHub :
```
$ git log --author="Mamadou" --oneline
c3b104f docs: ajoute la prediction et la resolution du conflit J3 dans journal.md
33cc33e fix: resout le conflit entre nouvelle-tva et arrondi sur Panier.java
8fca291 docs: ajoute les verifs test-marc, mailmap et essai filter-repo
f2e3891 chore: retire target/Panier.class, Panier.java.bak et notes.txt du suivi
45b88e6 docs: initialise le journal du TP 06
3ad36bb chore: ajoute la licence MIT
6fffd64 docs: ajoute le guide de contribution
79adf95 docs: ajoute le README
09d2616 docs: ajoute l'audit initial du depot
93ee217 chore: ajoute .gitignore et .env.example sans secret
```
```
$ gh pr list --author "@me" --state merged
13	fix: resout le conflit entre nouvelle-tva et arrondi sur Panier	arrondi	MERGED	2026-12-18T11:25:18Z
11	docs: nettoie test-marc et documente l'approfondissement	chore/nettoyage-branche-morte	MERGED	2026-12-18T10:58:00Z
5	chore: retire les fichiers en trop du depot	chore/nettoyage-fichiers	MERGED	2026-12-18T10:30:55Z

$ gh pr list --search "reviewed-by:@me" --state all
12	feat: applique la nouvelle TVA a 5,5 % dans Panier	nouvelle-tva	MERGED	2026-12-18T11:15:16Z
10	chore: ajoute la config equipe (.mailmap, template PR et CODEOWNERS)	chore/config-equipe	MERGED	2026-12-18T10:47:02Z
```

## 2. Ce qui a coince
- Au depart il me manquait `git-filter-repo` et `gh` sur mon PC, et le `javac` du `javapath` bloquait dans le terminal alors que celui du JDK 27 marchait.
- Deux `git pull` sur `main` ont bloque a cause de modifs locales restantes sur `journal.md` entre deux branches.
- Le conflit sur `src/Panier.java` ligne 9 entre `nouvelle-tva` (5,5 % sans arrondi) et `arrondi` (arrondi mais ancien taux a 20 %).
- Au debut du J2, le board GitHub Projects n'etait pas encore lie ni passe en public.

## 3. Comment je l'ai resolu
- J'ai installe `git-filter-repo` avec `pip` et `gh` avec `winget`, puis utilise directement le `javac` du JDK 27 pour tester la compilation.
- Avant de pull, j'ai verifie avec `git diff origin/main -- journal.md` que mes changements etaient deja merges sur `origin/main`, puis fait `git restore journal.md` et `git merge --ff-only origin/main`.
- Pour le conflit, j'ai garde la formule qui reunit le taux a 5,5 % et l'arrondi (`Math.round(total * 1.055 * 100) / 100.0`) et verifie que le programme compile et affiche `16.35`.
- On s'est coordonne regulierement avec Fred pour les revues croisees et pour lier le board avec les issues `#1` a `#9`.

## 4. Ce que je referais autrement
- J'aurais aussi retire `target/Panier.class` et `src/Panier.java.bak` de tout l'historique avec `git filter-repo` des le J1 (en meme temps que `.env`), avant de publier sur GitHub, comme on l'a teste ensuite sur la copie `essai`.
- J'aurais mis exactement le meme nom en local (`Mamadou`) et sur GitHub (`Mams`) ou ajoute une ligne dans `.mailmap` pour ne pas couper mes commits en deux entre `Mamadou` et `Mams` dans `git shortlog -sn`.
- J'aurais lie le board GitHub Projects en public tout de suite apres la creation du milestone `v1.0.0`.
