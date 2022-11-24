# Strategie

Strategie est un patron de conception qui permet de développer selon des familles d'algorithmes et d'interchanger des solutions similaires facilement. Ce patron permet également de rendre le code de ces familles plus compréhensible et plus efficace.

## Problème

Certains algorithmes sont **trop lourds et  peu modulables**. En effet, quand un programme devient trop long, le modifier peut s'avérer très complexe et a plus de chance d’apporter des bugs, qui peuvent prendre énormément de temps à corriger. 

Par exemple, si je code un GPS qui fonctionne sur différents moyens de transport, tel que la voiture, la marche, les transports en commun, etc… Je vais créer un algorithme d’abord pour la voiture, puis je vais l’étoffer pour qu’il puisse convenir aussi pour la marche. Ce qui va l’alourdir mais il sera fonctionnel et pour 2 responsabilités. Ensuite je vais continuer de développer mon application en adaptant l’algorithme pour les transports en commun.
Mais à force d'**agrandir** mon programme, il va devenir **très lent et peu lisible**, donc peu transmuable. 
De plus, cette manière de coder **viole le principe de responsabilité** unique (_le S de SOLID_). Ce principe stipule qu'une classe doit faire une seule chose à la fois, et bien la faire. 

## Solution

![Uml strategie](./Images/strategy_pattern_uml_diagram.jpg)