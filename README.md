# GTA London 1961 Checklist

Checklist de **Grand Theft Auto: London 1961** (extension gratuite de London 1969, version Windows), avec la carte de Londres.

**[⬇ Télécharger GTA1961_Checklist.exe](https://github.com/Lakio/GTA1961-Checklist/releases/latest/download/GTA1961_Checklist.exe)**. C'est un fichier unique qui fonctionne sans Python. Toutes les versions sont sur la [page des releases](https://github.com/Lakio/GTA1961-Checklist/releases). Le launcher [GTA Checklist](https://github.com/Lakio/GTA-Checklist-Launcher) peut aussi la télécharger et la mettre à jour.

## Ce qu'elle suit

London 1961 n'a qu'un chapitre. La checklist suit :

- les 7 missions, une par une, dans l'ordre du jeu, avec leur briefing (en anglais, London 1961 n'existe qu'en anglais) :
  - les missions 1 à 5 sont données par Harold aux cabines du sud-ouest de la ville ;
  - les missions 6 et 7 commencent en montant dans deux voitures piégées garées pendant la mission 5 ;
- les 7 kill frenzies (dont un en Tiger Tank) ;
- le score à atteindre (100 000 points) ;
- si le chapitre est terminé ;
- les lieux de départ des missions et les kill frenzies, sur la carte.

Le détail des missions et la carte viennent de tes propres fichiers (`MISSUKE.INI`, `UKE.CMP`, `STYLE001.GRY`, `ENGUKE.FXT`).

## Lecture du jeu

- **Partie en cours** (`GTA_London_1961.exe`, par exemple celui du pack Ready2Play) : l'appli lit en direct le score, le multiplicateur, les vies, les missions et kill frenzies réussis et ta position sur la carte.
  - Elle lit seulement, elle n'écrit jamais dans le jeu.
  - Elle garde le meilleur résultat vu.
- **Sauvegarde `GTADATA\UK\PLAYER_E.DAT`** : chapitre terminé et meilleur score de chaque joueur.

Tu peux aussi cocher ou décocher une ligne à la main.

## Utilisation

Lance `GTA1961_Checklist.exe`. Au premier lancement, indique le dossier du jeu si l'appli ne le trouve pas seule (celui qui contient `GTADATA\UK`, ou `Game\gtadata\uk` pour le pack Ready2Play).

Depuis les sources : `pip install -r requirements.txt` puis `python main.py`. Pour construire l'exe, lance `build_exe.bat`.

Les réglages et la progression sont enregistrés dans `%APPDATA%\GTA1961_Checklist`.
