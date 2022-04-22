# Cadre
Ce projet est fait dans le cadre de l'INF4O2 enseignée par Benjamin Wack à l'UGA.
L'objectif est de résoudre le problème du Rikudo (voir [Theorie.pdf](../blob/master/Theorie.pdf)) en utilisant la logique du premier ordre / propositionnelle.

# Approche utilisée

Nous avons commencé par formaliser les règles du Rikudo (voir [Theorie.pdf](../blob/master/Theorie.pdf)). Après quoi le projet se décompose dans les parties suivantes:
1. Construire et représenter un problème
2. Exprimer les règles en instructions ([regles.py](../blob/master/regles.py))
3. Les transformer en forme normale conjonctive
4. Traduire le problème au format DIMACS et demander au SAT-Solveur de le résoudre
5. Interpréter la réponse.

Pour les étapes 2 et 3 nous avons créer une petite bibliothèque nous permettant de travailler avec le premier ordre et de passer en forme normale conjonctive. Pour cela voir [[Mini-bibliothèque-de-logique:-premier-ordre]].