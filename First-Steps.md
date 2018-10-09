**Pour commencer de coder avec _moi_, installez déjà la librairie dans la section code > releases**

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
Je vous déconseille l'utilisation de `from ... import ...`