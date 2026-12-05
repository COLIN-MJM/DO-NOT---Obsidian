---
icon: ✊
banner: "radial-gradient(ellipse at 77% 12%, #f8c072 0%, #cb820b 100%)"
tags:
  - gamedesign
---
**Description courte** : <span style="color:#f76707">L'Uppercut</span> est une attaque de l'avatar. Elle est similaire à un saut dans le sens qu'elle permet à l'avatar de s'élever du sol.

**!! IMPORTANT !!** **Note sur les frames et variables proposées :** Les valeurs sont indicatives, j'aurais besoin de jouer beaucoup avec pour trouver le paramétrage "parfait", donc elles doivent être facilement changeables dans l'inspecteur.

**Anticipation :** 2 frames ; -> Cancel avec une attaque ici envois vers la state [[3_Divekick]]
**Exécution :** 10 frames ; -> Cancel avec une attaque ici envois vers la state [[3_Divekick]]
**Relâchement :** 3 frames. -> Cancel avec une attaque ici envois vers la state [[3_Divekick]]

**Hauteur de saut :** 5 mètres.

**Vitesse verticale :** Naturellement 0 mais "transporte" le momentum de l'avatar à l'activation de l'attaque. 
*Par exemple si je vais à 5 mètres par seconde vers la droite, en activant <span style="color:#f76707">l'Uppercut</span>, l'avatar irait vers le haut (jusqu'au 5 mètres de hauteur) tout en se déplaçant vers la droite à 5 mètres par seconde.*

**La courbe ADSR du mouvement :** Donnez moi une animation curve, modifiable dans l'inspecteur. En Y, la valeur représentant l'offset de hauteur de l'avatar par rapport à la hauteur Y du monde où il a lancé l'Uppercut *(le max Y serait définit par la Hauteur de saut)*, et en X le temps total (en frame) de l'exécution + du relâchement (si vous estimez que l'anticipation doit aussi y figurer, faites).


