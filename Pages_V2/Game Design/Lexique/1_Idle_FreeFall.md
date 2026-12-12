---
icon: 🗯️
tags:
  - gamedesign
banner: "radial-gradient(circle at 2% 79%, #5d0788 0%, #290b79 100%)"
---
[[Références]] 

<span style="font-weight:bold">NOTE POUR SOIS MEME (Bart) =</span> Designer la <span style="color:#1c7ed6">walkinSpeed</span> pour qu'au début elle garde la vitesse latérale au moment de la collision avec le sol MAIS qu'elle lerp rapidement vers une <span style="color:#1c7ed6">maxWalkingSpeed</span>. Les joueurs pourront donc aller plus vite que la maxWalkingSpeed pendant un instant puis serait ramené à la <span style="color:#1c7ed6">maxWalkingSpeed</span> ce qui devrait donner un effet plus smooth lorsqu'on atterrit.

**Description Idle :** L'idle est l'état que l'avatar adopte lorsqu'il n'est pas dans une state d'action tel que : "Uppercut", "Divekick"...

* **<span style="color:#e0313a; text-decoration:underline">Idle</span>** : L'avatar peut se déplacer vers la gauche et la droite à une vitesse fixe <span style="color:#1c7ed6">walkingSpeed</span> à la réponse de l'input de mouvement. Sans input, l'avatar s'arrête instantanément. Le mouvement n'est pas influencé par la moindre inertie.

**Description Freefall :** Le Freefall est l'état que l'avatar adopte lorsqu'il n'est pas dans une state d'action tel que : "Uppercut", "Divekick" et qu'il n'est pas grounded, (qu'il touche un mur ou pas).

* **<span style="color:#9c36b5; text-decoration:underline">Freefall</span>** : L'avatar peut se déplacer vers la gauche et la droite. Au contraire de l'état **<span style="color:#e0313a">Idle</span>**, l'inertie a une importance sur le mouvement. Plus précisément, appuyer sur gauche (ou droite) va ajouter de la vitesse progressivement jusqu'à un certains seuil de vitesse <span style="color:#1c7ed6">speedLimitBeforeNotAdding</span> (la vitesse maximum à laquelle l'input de direction arrête d'ajouter de la vitesse/force), une fois cette limite dépassé, l'input de mouvement ne peut pas ajouter de vitesse dans cette direction jusqu'à ce qu'il redescende en dessous de <span style="color:#1c7ed6">speedLimitBeforeNotAdding</span>. L'effet voulu est que, s'il a par X moyen une vitesse latérale dans les airs supérieure à la <span style="color:#1c7ed6">speedLimitBeforeNotAdding</span>, il ne puisse pas ajouter d'avantage de vitesse avec l'input de mouvement. Il est important de noter que si le joueur appuis sur l'input de mouvement inverse à son vecteur latéral actuel, puisqu'il y a de l'inertie, il mettra un certain temps à ralentir/avancer vers ce côté. Il peut appuyer sur l'input inverse même si sa vitesse dépasse <span style="color:#1c7ed6">speedLimitBeforeNotAdding</span>. Cela lui permet donc de ralentir dans les airs, s'arrêter, changer de direction **de manière progressive**. 
  Important : Plus le joueur va vite dans une direction plus l'input de direction inverse a du poids dans la force ajoutée, cela permet de ralentir/s'arrêter/changer de direction en environ le même laps de temps à toutes vitesses initiales.

En **<span style="color:#e0313a; text-decoration:underline">Idle</span>**/**<span style="color:#9c36b5; text-decoration:underline">Freefall</span>**, l'avatar a accès à deux states d'attaques différentes en appuyant sur l'input "Attaque".

**<span style="color:#e0313a">Idle</span>** + Attaque = [[2_Uppercut]].

<span style="color:#9c36b5">Freefall</span> + Attaque = [[3_Divekick]].

![[Pasted image 20261201161801.png]]