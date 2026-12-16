---
{"dg-publish":true,"permalink":"/3_GARDEN/Notes permanentes/Overide - USD/","tags":["note_permanente"],"ctime":"2026-12-16T12:27:22.263+01:00","mtime":"2026-12-16T12:27:43.391+01:00","dg-note-properties":{"MOC":null,"source":null,"Projets":null,"tags":["note_permanente"],"creation date":"2026-12-16","aliases":null}}
---

## La note 

Voir d'abord les [[3_GARDEN/Notes permanentes/USD Layers\|USD Layers]]

Si on remplace un élément dans Solaris par un autre exactement au même endroit et d'exactement le même type, on peut overide cet élément.

**C'est comme cela qu'on va faire l'équivalent de l'[[3_GARDEN/Notes permanentes/Alembic Merge\|Alembic Merge]] en USD**. ***L'avantage est que ce n'est pas limité à de la géométrie, on peut le faire avec absolument tout et n'importe quoi. En plus, c'est totalement non destructif et procédural.***

Exemple : 
1. On a un asset usd complet avec matériaux etc
2. On crée ensuite un matériau dans un material library
3. Ce matériau on le place (chemin du destination primitive) exactement à la place du matériau de l'asset

###### Exemple du cas "alembic merge" : 

| ![Capture d'écran 2026-11-08 221141.png](/img/user/Pi%C3%A8ces%20jointes/Capture%20d'%C3%A9cran%202026-11-08%20221141.png) | ![Capture d'écran 2026-11-08 221208.png](/img/user/Pi%C3%A8ces%20jointes/Capture%20d'%C3%A9cran%202026-11-08%20221208.png) |
| ------------------------------------------ | ------------------------------------------ |
| l'Asset USD avec shaders et textures       | L'anim de la géo uniquement                |

le scene graph de la géo animée : 
```text
- Pig_anim
	- PigEyes
	- PigFace
	- PigNeck
	- PigThroat
```

Le setup : 

![Capture d'écran 2026-11-08 221709.png](/img/user/Pi%C3%A8ces%20jointes/Capture%20d'%C3%A9cran%202026-11-08%20221709.png)



## Références


> [!example]- Flashcards
> ...




## Liens 




