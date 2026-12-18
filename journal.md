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
