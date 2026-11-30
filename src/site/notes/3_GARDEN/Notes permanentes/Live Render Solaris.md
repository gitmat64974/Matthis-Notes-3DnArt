---
{"dg-publish":true,"permalink":"/3_GARDEN/Notes permanentes/Live Render Solaris/","tags":["note_permanente"],"ctime":"2026-03-22T12:15:22.889+01:00","mtime":"2026-11-30T08:31:37.510+01:00","dg-note-properties":{"MOC":["[[3_GARDEN/MOCs/HOUDINI]]","[[3_GARDEN/MOCs/LIGHTING]]","[[3_GARDEN/MOCs/SOLARIS]]"],"source":["https://youtu.be/5ooU5NQyS5A"],"Projets":null,"tags":["note_permanente"],"creation date":"2026-01-29","aliases":null}}
---

## La note 

Le Live render LOP permet de faire du lookdev interatif dans la fenetre de la render gallery (*l'équivalent d'un IPR dans IP avec Renderman*)

Pour l'utiliser : 
- Mettre le Live Render LOP après un rendersettings dans le network
- Paramètres du node : 
	- Setup les render settings (lien vers la primitive de render settings précédente)
	- Setup le render delegate (Karma CPU ou XPU)
- Cliquer sur Start Render
- Ensuite aller dans la render gallery et là on peut voir le live render

Une utilisation assez cool du node : 
On peut rentrer dans le node et venir ajouter des lights, des cameras etc. 
Ainsi on peut créer plusieurs Live Render LOP avec plusieurs setups à l'intérieur et voir leur résultat en même temps en mettant plusieurs fenêtres de render gallery

*Shift + clic drag : render region*
*Shift + clic en dehors zone de rendu : clear render region*


## Références

#### Ressources

[Houdini 21 Live Render: The Lookdev Workflow You’ve Been Missing - YouTube](https://youtu.be/5ooU5NQyS5A)


> [!example]- Flashcards
> ...

                                                                                                        
																										


## Liens 




