---
icon: 🦶
banner: "radial-gradient(ellipse at 77% 12%, #f8c072 0%, #cb820b 100%)"
tags:
  - gamedesign
---
**Description courte** : <span style="color:#f76707">Le GroundPound</span> est une attaque de l'avatar. Elle arrête tout Momentum latéral et provoque plongeon vertical.

**!! IMPORTANT !!** **Note sur les frames et variables proposées :** Les valeurs sont indicatives, j'aurais besoin de jouer beaucoup avec pour trouver le paramétrage "parfait", donc elles doivent être facilement changeables dans l'inspecteur.

**Anticipation :** 5 frames ;
	Cancel : 
		avec une attaque, envois vers la state [[3_Divekick]] ;
		avec la collision d'un sol, envois vers la state <span style="color:#f76707">LandedGroundPound</span>.
	Description :
		Pendant l'anticipation, le Momentum latéral et vertical sont arrêté.
**Exécution :** INFINIE ;
	Cancel :
		avec une attaque, envois vers la state [[3_Divekick]] ;
		avec la collision d'un sol, envois vers la state <span style="color:#f76707">LandedGroundPound</span>.
	Description :
		Au start de l'exécution, l'avatar est brusquement propulsé vers le bas à une vitesse <span style="color:#1c7ed6">groundPoundSpeed</span>.


**Description courte** : <span style="color:#f76707">Le LandedGroundPound</span> est une attaque de l'avatar. Le joueur ne peut pas déplacer l'avatar dans cet état.

**Anticipation :** 10 frames ;
	Cancel : [[2_Uppercut]]
	Description : Déclenchement des effets d'atterrissage et animations
**Exécution :** 30 frames ;
	Cancel : [[2_Uppercut]]
	Description : Assis sur le sol
**Relâchement :** 10 frames.
	Cancel : [[2_Uppercut]]
	Description : Se relève pour repasser en <span style="color:#f76707">Idle</span>
