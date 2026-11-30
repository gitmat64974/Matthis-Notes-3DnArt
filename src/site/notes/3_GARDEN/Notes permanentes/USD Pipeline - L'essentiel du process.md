---
{"dg-publish":true,"permalink":"/3_GARDEN/Notes permanentes/USD Pipeline - L'essentiel du process/","tags":["note_permanente"],"ctime":"2026-11-30T08:25:05.928+01:00","mtime":"2026-11-30T09:18:29.072+01:00","dg-note-properties":{"MOC":["[[3_GARDEN/MOCs/USD]]"],"source":null,"Projets":["[[1_PROJETS/FFE/Projet FFE - Le Sitariste]]"],"tags":["note_permanente"],"creation date":"2026-11-29","aliases":null,"banner":"https://images.unsplash.com/photo-1597423244036-ef5020e83f3c?q=80&w=1974&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D"}}
---

# 1. Création d'un asset USD


![Capture d'écran 2026-11-29 175636.png](/img/user/Pi%C3%A8ces%20jointes/Capture%20d'%C3%A9cran%202026-11-29%20175636.png)

#### 1. Le component builder

On va utiliser le component builder : un ensemble de 4 nodes qui permettent de facilement créer un asset USD. 
Les 4 nodes se structurent ainsi : 
1. **Component geometry** : Créer la géometrie de l'asset
2. **Material library** : Créer les shaders de l'asset
3. **Component material** : Assigner les shaders à différentes parties de l'asset
4. **Component output** : Exporter l'asset. 

*Tab -> component builder*

Pour plus de détails : [[3_GARDEN/Notes permanentes/Component Builder\|Component Builder]]

#### 2. Le node TAAL LOOKDEV

Vous avez simplement à l'ajouter après votre component builder, il crée une scène de lookdev entière qui vous permettra de construire efficacement les shaders de votre asset

#### 3. Le component geometry

Dans le premier node du component builder, le component geometry, on va venir importer notre géometrie modélisée dans MAYA
Pour simplifier les choses, vous pouvez utiliser le node ``Asset Geo Preparation`` et le connecter comme montré ci dessous

![](https://i.imgur.com/WtzIwYx.png)

---

> [!warning]+ CHEMIN D'EXPORT DE CETTE ETAPE
> TAAL/02_PROD/02_USD/assets/

---

# 2. Création du Layout

A cette étape, on vient assembler plusieurs assets (que ce soit des objets, du mobilier ou de l'architecture) pour créer un décor complet

#### Le node primitive

![](https://i.imgur.com/2UNUTHo.png)

On commence avec ce node pour venir préstructurer notre hiérarchie usd. 
C'est comme si on créée des groupes vides dans MAYA pour anticiper comment on va structurer les choses
*Tout n'a pas besoin d'être défini à cette étape, mais c'est une bonne pratique de le faire au maximum en amont*

#### Référencer des assets

![Capture d'écran 2026-11-29 223013.png](/img/user/Pi%C3%A8ces%20jointes/Capture%20d'%C3%A9cran%202026-11-29%20223013.png)

Le principe est très simple : 
On **importe** un asset (`assetReference`), on le **duplique** autant de fois qu'on veut (`duplicate`) et on **edit** le placement de chaque duplication (`edit`)
Ensuite on vient "**merger**" ça au reste de la scène (`graftBranches`)

#### Exporter le layout


![](https://i.imgur.com/p80K3Cs.png)

On vient simplement exporter en usd le layout. Rien de particulier à faire sur les paramètres d'export, juste à bien setup le chemin

> [!warning]+ CHEMIN D'EXPORT DE CETTE ETAPE
> TAAL/02_PROD/02_USD/sets/


Attention : si des caméras, des personnages ou des animations ont été importées dans le layout pour des soucis de visualisation, il faut bien penser à les retirer ou à utiliser le layerbreak pour qu'ils ne soient pas pris en compte à l'export

---
# 3. Lighting du Layout

On l'appelle aussi le master lighting : le lighting général qui fonctionne dans toute la séquence où ce layout est utilisé. Il sert de base et sera finalisé au shot plus tard

![Capture d'écran 2026-11-29 223907.png](/img/user/Pi%C3%A8ces%20jointes/Capture%20d'%C3%A9cran%202026-11-29%20223907.png)

1. On référence le layout avec le node sublayer
2. Layer break : Permet de dire à l'usd ROP de ne pas prendre ce qu'il y a au dessus du layer break. Sinon, le layout sera automatiquement référencé dans le fichier de lighting, ce que nous ne voulons pas pour garder la portabilité et la flexibilité du master lighting.
3. On créée nos lights puis on les export comme précédemment


> [!warning]+ CHEMIN D'EXPORT DE CETTE ETAPE
> TAAL/02_PROD/02_USD/sets/

# 4. Construction des shots

*Cette section sert à montrer le principe de la construction des shots. Elle n'est pas à prendre dans l'absolue car nous utiliserons plutôt le shot builder*


![Capture d'écran 2026-11-29 224648.png](/img/user/Pi%C3%A8ces%20jointes/Capture%20d'%C3%A9cran%202026-11-29%20224648.png)

> [!example]+ La construction d'un shot comporte les phases suivantes : 
> 1. On référence le layout et le master lighting avec des nodes `Sublayer`. 
> 2. On import tous les éléments externes nécessaires au shot (les FX, CFX, les anims, les persos etc) *Voir plus de détails plus bas*
> 3. On modifie le layout si besoin (`edit`), et le lighting (ajout de lights, light edit etc)
> 4. Ensuite on setup la caméra du shot. *Pour importer une caméra externe, comme une caméra usd depuis MAYA : [[3_GARDEN/Notes permanentes/Importer une caméra - Houdini\|Importer une caméra - Houdini]]*
> 5. Enfin on setup les rendersettings et on sort le shot avec le node `usdrender_rop`

#### Equivalent de l'alembic merge en USD

Imaginons que pour le shot 2, on ait besoin de voir ce personnage marcher : 

![](https://i.imgur.com/RDxYSwl.png)

Je vais d'abord importer l'asset usd du personnage, puis son animation sortie en USD depuis maya : 

*Prérequis très important : il faut que la géométrie de l'asset et la géométrie animée soient exactement les mêmes, avec le même naming etc*

![](https://i.imgur.com/lr8ZpBI.png)

Dans le viewport, les deux se superposent pour l'instant et c'est normal

> [!info]+ Le principe
> Ce qu'il va falloir faire, c'est overrider la géométrie de l'asset usd avec celle de l'animation. Pour faire cela, il faut mettre la géo animée exactement au même endroit que la géo de l'asset dans la hiérarchie. Comme les deux ont exactement le même name, la géo animée va écraser (Procéduralement !) la géo statique

Concrètement comment faire : 
Primitive path du node reference : donner exactement le même path que l'asset, ici par exemple c'est `/crag/geo`

![](https://i.imgur.com/Vx50Rgf.png)

On a bien donc notre asset animé dans notre shot






