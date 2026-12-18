# inventaire-legacy

## C'est quoi ?
Petit projet Java (sans Maven) pour gerer un panier d'achats et un stock d'articles (`src/Panier.java` et `src/Stock.java`).
On le reprend en binome (Mamadou et Fred) pour le remettre au propre et livrer la version `v1.0.0`.

## Comment compiler et lancer
Il faut un JDK 17 ou plus recent (`javac -version`).

1. Copier `.env.example` en `.env` si besoin et mettre ses propres variables en local (ne jamais commiter `.env`).
2. Compiler les sources Java :
```bash
javac src/*.java
```
3. Lancer le programme :
```bash
java -cp src Panier
```

## Comment contribuer
Toutes les regles (nom des branches, format des commits, Pull Requests et revues a deux) sont expliquees dans [CONTRIBUTING.md](CONTRIBUTING.md).
