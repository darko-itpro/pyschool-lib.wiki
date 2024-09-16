Pour les exercices, il vous sera demandé d’utiliser le module `pyflix.datasource`. Celui-ci est conçu pour être utilisé dans différentes formations (avec des niveau de compétences différents) et si nécessaire, pour vous donner un peu plus de challenge sur les données à traiter.

Pour cela, ce module peut est paramétrable. Après son import, vous pouvez faire appel à la fonction `datasource.set_level(level)` qui définira le niveau du module.

Le paramètre attendu est une instance de `datasource.Level` qui est un enum. Les valeurs possibles sont :
- `Level.NOOBS` pour un usage débutant.
- `Level.STANDARD` est destiné aux formations Python _standard_.
- `Level.XPERT` est un niveau que vous pouvez activer pour obtenir des données plus complexes.
- `Level.HACKER` est le niveau destiné au vrai challenge. Ce niveau est en cours de développement.

Pour activer un niveau, il vous suffit d’avoir ce type d’instructions dans cotre code :
```python
import pyflix.datasource as ds

ds.set_level(ds.Level.XPERT)
```

De manière générale, écrivez ces lignes au début de vos sources pour éviter toute surprise.

## Quels comportements ?
### Fonction `get_start_time()`
La fonction `get_start_time() -> str` aura des comportements différents en fonction du niveau activé.
- En `Level.NOOBS`, son retour sera toujours `"20h42"`.
- En `Level.STANDARD`, son retour sera une valeur comprise entre `"19h00"` et `"21h38"`.
- En `Level.XPERT`, le comportement est celui du `Level.STANDARD` mais le séparateur de la chaine sera soit `"h"` soit `":"`.
### Fonction `get_season(user)`
La probabilité standard (`Level.NOOBS` et `Level.STANDARD`) pour qu’un épisode soit vu est de 8/10. Lorsqu’un épisode n’est pas vu, tous les suivants ne sont pas vu.  Un épisode non vu a 4 chances sur 10 de ne pas avoir la clef `‘viewed’`.

En `Level.XPERT`, il y a 1 chance sur 20 que la fonction retourne une liste vide. Sinon, la probabilité qu’un épisode ne soit pas vu tombe également à 1 sur 20.