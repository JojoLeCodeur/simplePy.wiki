### Dans les _[first steps](https://github.com/JojoLeCodeur/simplePy/wiki/First-Steps)_, j'avais dit la chose suivante :
> Pour l'utilisation des autres classes de la librairie,
> ```Python
> [...]
> # Il faudra toujours utiliser un objet de la classe simplePy (simplePy.simplePy)
> # en 1er paramètre pour que l'objet "simObj" soit correctement instancié
> ```
### Mais, c'est quoi cette classe _simplePy_ ?
Cette classe permet d'instancier toutes les autres classes, sans exceptions.

# _SimplePy_
Importer avec : `import simplePy.simplePy`<br>
vars :<br>
-> simplePyActivated:_bool_ - getter - setter<br>
méthodes :<br>
-> \_\_init\_\_() _(Constructeur):void_ ex:
```Python
#coding: utf-8
simple_py = simplePy()
```
`@override` méthodes : `==`