# Qu'est-ce-que les annotations en `python` ?

=> C'est un décorateur commençant par `@` et modifiant le comportement d'une fonction.
Par ex,
```Python
#coding: utf-8
@retourne_None
def fonction():
    return True
```
En appelant la fonction (ici, _fonction_):
```Python
#coding: utf-8
print(fonction())
# Output : None (@retourne_None ayant modifié fonction() et lui a fait retourner None)
```
Dans _simplePy_, il existe des annotations, en important `annots.<nom_annotation>`