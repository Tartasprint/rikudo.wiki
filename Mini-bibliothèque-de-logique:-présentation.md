Cette petite bibliothèque comprend 5 modules:

* `premier_ordre.py`: Fonctions pour exprimer une formule du premier ordre et passer au propositionnel

* `propositionnelle.py`: Fonctions  pour exprimer une formule propositionnelle (avec <=> et =>) et la simplifier

* `propositionnelle_simple.py`: Fonctions pour exprimer une formule propositionnelle (sans <=> et =>) et passer en forme normale

* `fnc.py`: Une représentation de la forme normale conjonctive

* `dimacs.py`: Gère la communication avec un SAT solveur avec des fichiers DIMACS et des tables de correspondance entre les noms de variables qu'on utilise et les nombre entiers qu'utilise le SAT solveur.

# Cas général d'utilisation

```mermaid
graph TD
    A[Formule du premier ordre] -->|".build()"| B[Formule propositionelle]
    B -->|".simplif()"| C[Formule propositionnelle simplifiée]
    C -->|".deplacer_negations()"| D["Formule propositionnelle simplifiée<br>avec les négations seulement sur les littéraux"]
    D -->|".conjonc()"| E[Forme normale conjonctive]
    E-->|"Dimacs+Sat Solveur"| F[Solution]
```

