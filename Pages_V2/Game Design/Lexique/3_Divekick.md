---
icon: 🦶
banner: "radial-gradient(ellipse at 77% 12%, #f8c072 0%, #cb820b 100%)"
tags:
  - gamedesign
---
**Description courte** : <span style="color:#f76707">Le Divekick</span> est une attaque de l'avatar. Elle provoque un plongeon diagonal dans la direction de l'input (gauche ou droite).

**!! IMPORTANT !!** **Note sur les frames et variables proposées :** Les valeurs sont indicatives, j'aurais besoin de jouer beaucoup avec pour trouver le paramétrage "parfait", donc elles doivent être facilement changeables dans l'inspecteur.

**Anticipation :** 5 frames ;
	Cancel : 
		avec une attaque, envois vers la state [[6_GroundPound et LandedGroundPound]] ;
		avec la collision d'un mur, envois vers la state [[5_Wallkick]] ;
		avec la collision d'un sol, envois vers la state [[4_Slide]].
	Description :
		Pendant l'anticipation, le Momentum latéral et vertical est momentanément arrêté et seulement le Momentum latéral est gardé en mémoire (<span style="color:#1c7ed6">savedLateralSpeed</span>). Un très léger déplacement vers le haut se produit (comme une sorte de rebond avant l'exécution).
**Exécution :** 10 frames ;
	Cancel :
		avec une attaque, envois vers la state [[6_GroundPound et LandedGroundPound]] ;
		avec la collision d'un mur, envois vers la state [[5_Wallkick]] ;
		avec la collision d'un sol, envois vers la state [[4_Slide]].
	Description :
		Au start de l'exécution, l'avatar est brusquement propulsé vers le bas + <span style="color:#1c7ed6">savedLateralSpeed</span>. **Important** : Si le <span style="color:#1c7ed6">savedLateralSpeed</span> est plus bas que <span style="color:#1c7ed6">minimumLateralSpeed</span>, <span style="color:#1c7ed6">minimumLateralSpeed</span> est appliqué à la place. Si le joueur provoque un Divekick dans le sens opposé au <span style="color:#1c7ed6">savedLateralSpeed</span>, elle n'est pas prise en compte et <span style="color:#1c7ed6">minimumLateralSpeed</span> est appliqué à la place.
		La propulsion vers le bas est une valeur en mètre fixe nommée <span style="color:#1c7ed6">lostHeightDuringActive</span> = 4 mètres. (le Momentum vers le bas est ensuite conservé). 
		
**Relâchement :** 3 frames.
	Cancel :
		avec une attaque, envois vers la state [[6_GroundPound et LandedGroundPound]] ;
		avec la collision d'un mur, envois vers la state [[5_Wallkick]] ;
		avec la collision d'un sol, envois vers la state [[4_Slide]].
	Description :
		Animation de transition vers le FreeFall;


**La courbe ADSR du mouvement :** Donnez moi une animation curve, modifiable dans l'inspecteur. En Y, la valeur représentant l'offset de hauteur de l'avatar par rapport à la hauteur Y du monde où il a lancé le Divekick *(le max Y serait définit par <span style="color:#1c7ed6">lostHeightDuringActive</span>)*, et en X le temps total (en frame) de l'exécution + du relâchement (si vous estimez que l'anticipation doit aussi y figurer, faites).