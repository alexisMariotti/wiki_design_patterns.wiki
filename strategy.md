# Strategy

Strategy est un patron de conception qui permet de développer selon des familles d'algorithmes et d'interchanger des solutions similaires facilement. Ce patron permet également de rendre le code de ces familles plus compréhensible et plus efficace.

## Problème

Certains algorithmes sont **trop lourds et  peu modulables**. En effet, quand un programme devient trop long, le modifier peut s'avérer très complexe et a plus de chance d’apporter des bugs, qui peuvent prendre énormément de temps à corriger.

Par exemple, si je code un GPS qui fonctionne sur différents moyens de transport, tel que la voiture, la marche, les transports en commun, etc… Je vais créer un algorithme d’abord pour la voiture, puis je vais l’étoffer pour qu’il puisse convenir aussi pour la marche. Ce qui va l’alourdir mais il sera fonctionnel et pour 2 responsabilités. Ensuite je vais continuer de développer mon application en adaptant l’algorithme pour les transports en commun.
Mais à force d'**agrandir** mon programme, il va devenir **très lent et peu lisible**, donc peu transmuable. Et il viole le principe de responsabilité unique (_le S de SOLID_).

## Solution

Pour résoudre ce problème, nous pouvons utiliser le modèle de **conception de stratégie**. Ce dernier est un patron de comportement.

Definition :
Un patron de comportement a pour objectif de répartir, entre chaque objet, une responsabilité.


Stratégie propose de créer une interface “Stratégie” dans laquelle plusieurs **méthodes** sont déclarées. Ces méthodes sont implémentées différemment dans des **classes concrètes**.

Afin de faire appel à une des méthodes, on utilise une classe "Context". Celle-ci prend en entrée une classe concrète et permet l'exécution de la méthode Stratégie.
De ce fait, à chaque fois, une méthode sera liée à une instance d’une classe Contexte.

Ainsi, la modification d’une méthode (comportement) est rapide et les bugs sont limités.
