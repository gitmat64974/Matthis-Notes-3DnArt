---
{"dg-publish":true,"permalink":"/3_GARDEN/Notes permanentes/USD Pipeline - L'essentiel du process/","tags":["note_permanente"],"ctime":"2026-11-29T22:49:35.416+01:00","mtime":"2026-11-29T23:10:04.020+01:00","dg-note-properties":{"MOC":["[[3_GARDEN/MOCs/USD]]"],"source":null,"Projets":["[[1_PROJETS/FFE/Projet FFE - Le Sitariste]]"],"tags":["note_permanente"],"creation date":"2026-11-29","aliases":null}}
---

# 1. Création d'un asset USD


![Capture d'écran 2026-11-29 175636.png](/img/user/Pi%C3%A8ces%20jointes/Capture%20d'%C3%A9cran%202026-11-29%20175636.png)

#### Le component builder

On va utiliser le component builder : un ensemble de 4 nodes qui permettent de facilement créer un asset USD. 
Les 4 nodes se structurent ainsi : 
1. **Component geometry** : Créer la géometrie de l'asset
2. **Material library** : Créer les shaders de l'asset
3. **Component material** : Assigner les shaders à différentes parties de l'asset
4. **Component output** : Exporter l'asset. 

*Tab -> component builder*

Pour plus de détails : [[3_GARDEN/Notes permanentes/Component Builder\|Component Builder]]

#### Le node TAAL LOOKDEV

Vous avez simplement à l'ajouter après votre component builder, il crée une scène de lookdev entière qui vous permettra de construire efficacement les shaders de votre asset

#### Le component geometry

Dans le premier node du component builder, le component geometry, on va venir importer notre géometrie modélisée dans MAYA
Pour simplifier les choses, vous pouvez utiliser le node ``Asset Geo Preparation`` et le connecter comme montré ci dessous

![](https://i.imgur.com/WtzIwYx.png)


> [!warning]+ CHEMIN D'EXPORT DE CETTE ETAPE
> TAAL/02_PROD/02_USD/ASSETS/

# 2. Création du Layout

A cette étape, on vient assembler plusieurs assets (que ce soit des objets, du mobilier ou de l'architecture) pour créer un décor complet

#### Le node primitive

![](https://i.imgur.com/2UNUTHo.png)
