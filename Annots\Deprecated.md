# Annotations
## Deprecated
Importer avec : `import annots.deprecated`<br>
L'annotation deprecated s'utilise comme ceci:
```Python
#coding: utf-8
@deprecated(<version>)
def ecrire(phrase):
    print phrase
```
A l'appel ( `ecrire(<phrase>)` ), vous aurez un message d'erreur du type :
> `[DeprecationWarning/WARNING] : Deprecated since v<version>`

Cette annotation peut être très utile dans le cas d'une fonction qui deviendrai obsolète ou temporairement supprimée.<br>
Attention cependant, ce décorateur peut faire planter/crasher votre programme.