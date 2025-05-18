Le module `pyflix.datasource` propose plusieurs fonctions pour les exercices.

Pour l'utiliser, vous pouvez avoir :
```python
import pyflix.datasource as ds
```

## La fonction `get_season`
La fonction `ds.get_season()` retourne une liste d'épisodes où chaque épisode est représenté par une liste. La structure est :


`get_shows_names()` retourne une liste des séries connues par le module

`load_season(show_name=None, season_number=None)` retourne une liste des épisodes pour la série en paramètre. En cas d'absence de nom de série, la liste retournée est la liste des épisodes de la 12ème saison de Big Bang Theory. Le paramètre numéro de saison n'est pas pris en compte car les données en cours n'ont qu'une saison.

