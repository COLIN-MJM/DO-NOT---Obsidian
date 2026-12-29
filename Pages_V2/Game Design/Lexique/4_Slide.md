---
icon: ⏩
banner: "radial-gradient(ellipse at 77% 12%, #f8c072 0%, #cb820b 100%)"
tags:
  - gamedesign
---
Description : <span style="color:#f76707">Le Slide</span> est une attaque de l'avatar. Il se declenche lorsque l'avatar entre en collision avec le sol lors d'un divekick. Le slide permets de conserver de transformer le momentum au moment de la collision en un momentum forward. **Il est impossible de changer d'orientation pendant le slide.** (pas prio, mais je souhaite qu'utiliser l'input de mouvement inverse à la direction du slide permette de ralentir plus vite son slide). 
<span style="color:#2f9e44">Pendant le slide, la hitbox de l'avatar réduit de taille ce qui lui permet de passer sous des obstacles normalement infranchissables. La taille qu'il fait pendant le slide est configurable dans l'inspecteur (Ex. : slideHeight = 0.3). Retrouver sa taille d'origine sous un obstacle (sous lequel il ne devrait pas avoir la place de se relever) provoque la mort du joueur, il réapparait quasi instantanément (après le feedback de mort).</span> 
<span style="font-weight:bold">IMPORTANT : Le slide n'a pas de "frame" limite, le slide s'arrête lorsque le joueur cancel le slide avec un move ou lorsque sa vitesse atteint 0 (ou très proche de 0).</span>

**!! IMPORTANT !!** **Note sur les frames et variables proposées :** Les valeurs sont indicatives, j'aurais besoin de jouer beaucoup avec pour trouver le paramétrage "parfait", donc elles doivent être facilement changeables dans l'inspecteur.

**Anticipation :** 5 frames ;
	Cancel : 
		avec une attaque, envois vers la state [[2_Uppercut]] ; *(à terme je pense avoir un uppercut différent, qui envois plus haut spécifiquement si c'est cancel pendant l'anticipation ptet ?)*
		avec la collision d'un mur ou le joueur atteint le 0 de vitesse -> Active la phase de Relâchement. *(peut être rajouter un Wallbonk plus tard ?)*
	Description :
		Le vecteur du joueur au moment de la collision est convertie en vecteur en avant. 
		-<span style="color:#2f9e44">C'est dès l'anticipation que la hitbox change de taille. Cette même hitbox revient à sa taille d'origine dès que l'avatar n'est plus en slide.</span>
**Exécution :** PAS LIMITÉE PAR LE NOMBRE DE FRAMES ;
	Cancel :
		avec une attaque, envois vers la state [[2_Uppercut]] ;
		avec la collision d'un mur ou le joueur atteint le 0 de vitesse -> Active la phase de Relâchement. *(peut être rajouter un Wallbonk plus tard ?)*
	Description :
		La vitesse est conservé jusqu'à <span style="color:#1c7ed6">frameT</span> définit dans l'inspecteur à partir de laquelle je décide d'une valeur me permettant de diviser la vitesse actuellement à chaque frame. Je peux décider d'une frame à laquelle rajouter une nouvelle <span style="color:#1c7ed6">frameT</span> qui me permettraient de, par exemple, mettre une division encore plus violente pour la suite etc 
		*(Plus tard, il faudra probablement coder un calcul plus élégant mais ça devrait quand même faire le café comme ça)*
		
**Relâchement :** 3 frames.
	Cancel :
		avec une attaque, envois vers la state [[2_Uppercut]] ;
		CAS SPECIAL -> Utiliser l'input de mouvement pendant cette phase -> Cancel la phase de rêlachement (animation etc) et transitionne directement dans [[1_Idle_FreeFall]] ce qui permettrait au joueur de se déplacer directement (sans avoir à attendre à 0 de vitesse pendant 3 frames)
	Description :
		Animation de transition vers l'Idle, se déclanche lorsque le joueur 