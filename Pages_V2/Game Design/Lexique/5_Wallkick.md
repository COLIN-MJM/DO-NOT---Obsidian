---
icon: 🧱
banner: "radial-gradient(ellipse at 77% 12%, #f8c072 0%, #cb820b 100%)"
tags:
  - gamedesign
---
Description : <span style="color:#f76707">Le Wallkick</span> se produit lorsque l'avatar entre en collision avec un mur lorsqu'il est en [[3_Divekick]]. Il se caractérise par un rebond propulsant l'avatar dans une direction RELATIVEMENT opposée au mur avec lequel il a collisionné. L'arc de mouvement a la forme d'une cloche. (Cf. exemple graphique). <span style="font-weight:bold">Dès la première frame, l'avatar est retourné pour faire face à la direction opposée au mur.</span>

**!! IMPORTANT !!** **Note sur les frames et variables proposées :** Les valeurs sont indicatives, j'aurais besoin de jouer beaucoup avec pour trouver le paramétrage "parfait", donc elles doivent être facilement changeables dans l'inspecteur.

**Anticipation :** 3 frame ;
	Cancel : 
		<span style="color:#f76707">Groundpound</span>.
	Description : 
		Aucun mouvement, le joueur est figé pendant ces 3 frames.
**Exécution :** 15 frames ;
	Cancel : 
		Appuyer sur le bouton d'attaque cancel vers un [[3_Divekick]]
	Description : 
		A la première frame de l'exécution (la dernière frame de l'anticipation), en fonction de la direction actuellement input par le joueur. 
		- L'avatar rebondis selon une des 3 courbes et 3 vitesses toutes les 6 paramétrables dans l'inspecteur (3 courbes )  : 
		    - Direction opposée au rebond : <span style="color:#1c7ed6">Courbe de hauteur haute</span> + **vitesse en X** initialisée à <span style="color:#1c7ed6">vitesseXFaible</span> ;
		    - Direction dans le sens du rebond : <span style="color:#1c7ed6">Courbe de hauteur faible</span> + **vitesse en X** initialisée à <span style="color:#1c7ed6">vitesseXForte</span> ;
		    - Aucun input : <span style="color:#1c7ed6">Courbe de hauteur moyenne</span> + **vitesse en X** initialisée à <span style="color:#1c7ed6">vitesseXMoyenne</span>.
		Après la prise initiale du rebond, il reste possible d'influencer sur sa vitesse en X comme lors d'un Freefall avec des valeurs séparées du freefall (même système mais pas les mêmes valeurs).
**Relâchement :** 3 frames.
	Cancel : Appuyer sur le bouton d'attaque cancel vers un [[3_Divekick]]
	Description :
		Animation de transition vers le Freefall se déclenche.