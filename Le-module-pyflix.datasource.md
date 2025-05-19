Le module `pyflix.datasource` propose plusieurs fonctions pour les exercices.

Pour l'utiliser, vous pouvez avoir :
```python
import pyflix.datasource as ds
```

## La fonction `get_season`
La fonction `ds.get_season()` retourne une liste d'épisodes où chaque épisode est représenté par une chaîne de caratères (son titre).

Si on passe à la fonction un paramètre `user` sous la forme `ds.get_season(user="user name")`, les épisodes sont représentés par des dictionnaires avec la structure :
```python
{'title': 'Episode Title', 'duration': 20, 'viewed': False},
```
La clef `viewed` peut être absente.

La signature complète de la fonction est :
```python
get_season(show_name: str = None, user: str = None)
```
Si le paramètre `show_name` est fourni, la fonction retourne les épisodes pour cette série. Une liste vide est retournée si la série n'existe pas ou si elle n'a pas d'épisodes. En absence de ce paramètres, c'est la liste des épisodes de la 12ème saison de Big Bang Theory qui est retournée.

## La fonction `get_shows_names`
La fonction `get_shows_names()` retourne une liste des titres des séries connues par le module.
