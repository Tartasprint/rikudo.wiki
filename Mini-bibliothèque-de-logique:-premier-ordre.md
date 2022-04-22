# Utilisation
Le module `premier_ordre.py` permet de faire de la logique du premier ordre (les quantificateurs agissant sur un domaine spécifié).

On peut créer un index (ou indice ou variable entière) avec la classe `Index`:

```python
import premier_ordre as por
x=por.Index("x")
y=por.Index("y")
```

Un indice possède un nom et une valeur. Lors de sa création l'indice n'a pas de valeur. Pour l'instant le nom ne sert à rien.

Pour faire de la logique on a besoin de relations. Dans notre bibliothèque une relation est appelée variable, et on la crée avec la classe `VariableIndexable`. On définit ici une variable qui représente si deux cases sont voisines ou non:


```python
N_CASES = 5
valeurs_connues={(i,j): None for i in range(N) for i in range(N)}
v=por.VariableIndexable("voisin",2,valeurs_connues)
```

Le premier argument correspond au nom de la variable, le second au nombre d'indices de cette variable, et le troisième aux valeurs sur lesquelles est définie la variable. Ici on met `None` de partout en voulant dire que l'on ne connaît pas la valeur de la relation. Si par exemple on sait que les cases `0` et `1` sont voisines et que les cases `3` et `4` ne sont pas voisines on aurait pu faire:

```python
valeurs_connues={(i,j): None for i in range(N) for i in range(N)}
valeurs_connues[0,1]=True
valeurs_connues[1,0]=True
valeurs_connues[3,4]=False
valeurs_connues[4,3]=False
```

Cela permet lorsqu'on connaît certaines informations par la suite d'éliminer des clauses (par exemple si on a un `False` dans un `a et b` on peut remplacer le tout par `False`).

On peut ensuite utiliser des quantificateurs, `Pourtout` et `Ilexiste`. Les quantificateurs on besoin de trois arguments, l'indice qu'ils lient, le domaine que va parcourir l'indice, et l'expression concernée. Par exemple pour dire que toutes les case ont une voisine:


```python
R0 = por.Pourtout(i, range(N), por.Ilexiste(j, range(N), v._(i,j)))
```

On remarque que lorsqu'on fait `v._(i,j)` on transforme `v` qui était une `VariableIndexable` en `VariableIndexee` indexée par `i` et `j`.

`R0` est une formule du premier ordre, on peut la transformer en formule propositionnelle en utilisant la méthode `build`:

```python
R0_prop = R0.build()
```

Pour faire cela les quantificateurs vont faire parcourir les indices sur les domaines, en instanciant les expressions avec les valeurs prises par les indices, puis en les liant par des ou (`Ilexiste`) ou des et (`Pourtout`).

# Combinaison d'expressions

On peut combiner deux expression `a` et `b` comme suit:

| Logique | Python    |
| ------- | --------- |
|  a ou b | `a.ou(b)` |
|  a et b | `a.et(b)` |
|   a=>b  | `a.implique(b)` |
|   a<=>b  | `a.equiv(b)` |

Pour la négation on utilise directement la classe `premier_ordre.Non` (par ex: non(a) est `premier_ordre.Non(a)`).

# Manipulation des indices

On peut avoir besoin d'une constante entière, on pourra alors utiliser `Index.const`:

```python
ma_constante=Index.const(5)
```

Il est parfois nécessaire d'effectuer des opérations sur les indices, on peut pour l'instant créer un nouvel indice `c` correspondant à l'addition d'un indice `a` avec `b` un entier ou un autre indice:

```python
x_plus_y = x+y
x_plus_x = x+x
```

Dans le cadre du projet nous n'avions besoin que de `+`, mais les autres opérations pourraient facilement être construites.

On peut aussi vouloir construire une relation à partir d'indices; alors nous avons défini `x!=y`, qui agit un peu comme une `VariableIndexee` dont la valeur sera déterminée lors du passage à la forme propositionnelle:

```python
Pourtout(x, range(N),
    Pourtout(y, range(N),
        (x!=y).implique((x+y)!=(x+x))
))
```
