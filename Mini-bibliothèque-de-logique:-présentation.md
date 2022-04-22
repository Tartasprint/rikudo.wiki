Cette petite bibliothèque comprend 5 modules:

* `premier_ordre.py`: Fonctions pour exprimer une formule du premier ordre et passer au propositionnel

* `propositionnelle.py`: Fonctions  pour exprimer une formule propositionnelle (avec <=> et =>) et la simplifier

* `propositionnelle_simple.py`: Fonctions pour exprimer une formule propositionnelle (sans <=> et =>) et passer en forme normale

* `fnc.py`: Une représentation de la forme normale conjonctive

* `dimacs.py`: Gère la communication avec un SAT solveur avec des fichiers DIMACS et des tables de correspondance entre les noms de variables qu'on utilise et les nombre entiers qu'utilise le SAT solveur.

# Cas général d'utilisation


Here is a simple flow chart:

```mermaid
graph TD;
    A-->B;
    A-->C;
    B-->D;
    C-->D;
```


