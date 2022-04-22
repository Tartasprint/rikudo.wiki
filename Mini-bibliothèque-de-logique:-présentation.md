Cette petite bibliothèque comprend 5 modules:

* `premier_ordre.py`: Fonctions pour exprimer une formule du premier ordre et passer au propositionnel

* `propositionnelle.py`: Fonctions  pour exprimer une formule propositionnelle (avec <=> et =>) et la simplifier

* `propositionnelle_simple.py`: Fonctions pour exprimer une formule propositionnelle (sans <=> et =>) et passer en forme normale

* `fnc.py`: Une représentation de la forme normale conjonctive

* `dimacs.py`: Gère la communication avec un SAT solveur avec des fichiers DIMACS et des tables de correspondance entre les noms de variables qu'on utilise et les nombre entiers qu'utilise le SAT solveur.

# Cas général d'utilisation

1. On a une formule du premier ordre.

2. On applique `.build()` et on passe à la logique propositionnelle

3. En appliquant `.simplif()`, on élimine les équivalences et les implications.
On regroupe aussi les et/ou binaires imbriqués en `Produit` et `Somme`. On travaille maintenant dans la logique propositionnelle simplifiée.

4. On déplace les négations sur les littéraux uniquement en faisant `.deplacer_negation()`.

5. On transforme l'expression en forme normale conjonctive avec `.conjonc()`. On obtient une `fnc.Clause`.

6. À l'aide de la classe `Dimacs` on demande au SAT Solveur de résoudre le problème et on récupère la solution.