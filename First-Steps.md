**Pour commencer de coder avec _simplePy_, installez déjà la librairie dans la section [releases](https://github.com/JojoLeCodeur/simplePy/releases)**

Puis, importez la classe principale
```Python
#coding: utf-8
import simplePy.simplePy
simple_py = simplePy.simplePy.simplePy() # nom du module (simplePy.simplePy) + nom de la classe (simplePy)
```
Vous pouvez aussi écrire légerement plus court :
```Python
#coding: utf-8
import simplePy.simplePy as simplePy # renommage du module
simple_py = simplePy.simplePy() # module renommé (simplePy) + nom de la classe (simplePy)
```
Je vous déconseille l'utilisation de `from ... import ...`<br>
<br>
Pour l'utilisation des autres classes de la librairie,
```Python
#coding: utf-8
import <souslibrairie> as renommee
simObj = renommee.<classe>(simple_py)
# Il faudra toujours utiliser un objet de la classe simplePy (simplePy.simplePy)
# en 1er paramètre pour que l'objet "simObj" soit correctement instancié
```