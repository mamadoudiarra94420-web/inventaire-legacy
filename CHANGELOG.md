# Changelog

Toutes les nouveautes notables de `inventaire-legacy` sont listees dans ce fichier.

## [1.0.0] - 2026-12-18

Premiere version stable de l'application Java de gestion de panier et de stock (`Panier` et `Stock`), apres reprise et nettoyage du depot en binome.

### Nouveautes
- Passage du taux de TVA de 20 % a 5,5 % dans `Panier.totalTtc()` (PR #12).
- Calcul du total TTC arrondi au centime (`16.35` pour un panier de `15.50` HT) dans `src/Panier.java` (PR #13).
- Controle de stock sur les sorties : `Stock.sortir(int)` refuse les retraits superieurs a la quantite disponible.

### Corrections et nettoyage
- Suppression des secrets `.env` de l'historique Git et remplacement par un modele `.env.example` sans valeur sensible.
- Retrait du fichier compile `target/Panier.class`, de la copie `src/Panier.java.bak` et de `notes.txt` du suivi Git (PR #5).
- Suppression de la branche morte `test-marc` (PR #11).
- Unification des identites Git de Marc Durand via `.mailmap` (PR #10).

### Documentation et organisation
- Ajout de `README.md`, `CONTRIBUTING.md`, `LICENSE` (MIT), `.gitignore` et `AUDIT.md`.
- Ajout d'un modele de Pull Request (`.github/pull_request_template.md`) et de `.github/CODEOWNERS` (PR #10).
- Suivi de la livraison avec les issues #1 a #9, le milestone `v1.0.0` et les journaux de bord (`journal.md`, `rex-fred.md`, `rex-mamadou.md`).
