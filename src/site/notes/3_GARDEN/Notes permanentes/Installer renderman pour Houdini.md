---
{"dg-publish":true,"permalink":"/3_GARDEN/Notes permanentes/Installer renderman pour Houdini/","tags":["note_permanente"],"ctime":"2026-12-11T21:11:24.926+01:00","mtime":"2026-12-11T21:13:23.430+01:00","dg-note-properties":{"MOC":["[[3_GARDEN/MOCs/HOUDINI]]","[[3_GARDEN/MOCs/SOLARIS]]"],"source":null,"Projets":null,"tags":["note_permanente"],"creation date":"2026-12-11","aliases":null}}
---

## La note 

- Ouvrez le dossier d'installation de **RenderManForHoudini-28.0** (dans `C:\Program Files\Pixar\`, `/opt/pixar/` ou `/Applications/Pixar/`).
- Repérez le fichier JSON d'exemple fourni par Pixar (généralement nommé `renderman_for_houdini.json` ou situé dans un sous-dossier `packages` du répertoire RfH).
- Copiez ce fichier `.json` dans le dossier `packages` de vos préférences utilisateur Houdini :
    - **Windows :** `Documents\houdini22.0\packages\` (ou `houdini22.5\packages\` selon votre dossier de préférences)
    - **Linux :** `$HOME/houdini22.0/packages/`
    - **macOS :** `$HOME/Library/Preferences/houdini/22.0/packages/`
        _(Créez le dossier `packages` s'il n'existe pas encore)._
        
- Si besoin, Ouvrez ce fichier `.json` avec un éditeur de texte et vérifiez que les chemins (`RMANTREE` et `RFHTREE`) pointent bien vers vos dossiers `RenderManProServer-28.0` et `RenderManForHoudini-28.0` ainsi que vers la bonne sous-version de Houdini.


## Références


> [!example]- Flashcards
> ...




## Liens 




