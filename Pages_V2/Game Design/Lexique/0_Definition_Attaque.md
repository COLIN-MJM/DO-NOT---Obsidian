---
icon: 📖
banner: "radial-gradient(ellipse at 77% 12%, #f8c072 0%, #cb820b 100%)"
tags:
  - gamedesign
---
Chaque attaque est découpée en trois parties distinctes, chaque partie dure un certain nombre de frame, il y a 60 frames dans une secondes. Donc 1 frame = un soixantième de seconde.

* <span style="text-decoration:underline">L'anticipation</span> : x frames | L'avant exécution, permet d'"anticiper" l'exécution. Pour un coup de poings, cela représenterait le moment où le poing recule pour prendre de l'élan.

* <span style="text-decoration:underline">L'exécution</span> : x frames | La partie active de l'attaque, l'animation est en plein mouvement et le mouvement y est de manière générale le plus fort. Dans les jeux de combat, cela représenterait le moment où la hitbox de l'attaque peut toucher un ennemi. 

* **<span style="text-decoration:underline">Le relâchement</span>** : x frames | L'après exécution, permet de représenter la fin de l'attaque, dans un jeu de combat c'est typiquement un moment de vulnérabilité où l'avatar ne peut rien faire.

Dans notre cas, le joueur a la possibilité de "cancel" une attaque à n'importe quel partie de l'attaque. Ces parties restent importantes malgré tout pour plusieurs raisons :
Premièrement, elles permettent de rythmer une attaque, une anticipation plus longue va généralement impliquer une exécution plus puissante, rapide...
Deuxièmement, elle permettent de manière plus globale rythmer les actions possibles. Cancel une attaque peut avoir différent résultats (states) en fonction du timing. Par exemple, imaginez un divekick qui se transforme en slide au contact du sol, cancel le slide pendant l'anticipation pourrait donner un uppercut traversant plus d'hauteur, comme si l'avatar utilisait le sol pour rebondir et se propulser (dans le cas où on ne trouve pas ça utile, garder cette architecture ne change rien au fonctionnement).