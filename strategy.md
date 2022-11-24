# Strategie

Strategie est un patron de conception qui permet de développer selon des familles d'algorithmes et d'interchanger des solutions similaires facilement. Ce patron permet également de rendre le code de ces familles plus compréhensible et plus efficace.

## Problème

Certains algorithmes sont **trop lourds et  peu modulables**. En effet, quand un programme devient trop long, le modifier peut s'avérer très complexe et a plus de chance d’apporter des bugs, qui peuvent prendre énormément de temps à corriger.

Par exemple, si je code un GPS qui fonctionne sur différents moyens de transport, tel que la voiture, la marche, les transports en commun, etc… Je vais créer un algorithme d’abord pour la voiture, puis je vais l’étoffer pour qu’il puisse convenir aussi pour la marche. Ce qui va l’alourdir mais il sera fonctionnel et pour 2 responsabilités. Ensuite je vais continuer de développer mon application en adaptant l’algorithme pour les transports en commun.
Mais à force d'**agrandir** mon programme, il va devenir **très lent et peu lisible**, donc peu transmuable. 
De plus, cette manière de coder **viole le principe de responsabilité** unique (_le S de SOLID_). Ce principe stipule qu'une classe doit faire une seule chose à la fois, et bien la faire. 

## Solution

<span style='text-align: justify;'>

Pour résoudre ce problème, nous pouvons utiliser le modèle de **conception de stratégie**. Ce dernier est un patron de conception de type comportement.

<u>Definition</u> :
Un **patron comportemental** a pour objectif de répartir, entre chaque objet, une responsabilité.

Stratégie propose de créer une interface “Stratégie” dans laquelle plusieurs **méthodes** sont déclarées. Ces méthodes sont implémentées différemment dans des **classes concrètes**.

Afin de faire appel à une des méthodes, on utilise une classe "Context". Celle-ci fait appel à une classe concrète et permet l'exécution de la méthode Stratégie.
De ce fait, à chaque fois, une méthode sera liée à une instance d’une classe Contexte.

Ainsi, la modification d’une méthode est **rapide** et les bugs sont **limités**.

![Uml strategie](./Images/strategy_pattern_uml_diagram.jpg)

Pour revenir sur **l’exemple du GPS**, pour répondre au problème du programme trop grand et trop complexe, on peut utiliser le modèle de conception stratégie. On va donc séparer chaque moyen de transport, ainsi chaque moyen de transport correspondra à un algorithme. Quand l'utilisateur choisira par exemple le vélo, alors la stratégie du vélo sera appelée et exécutée. Cela évite donc tous les problèmes de complexité, puisqu’il y aura juste plusieurs moyennement complexes, au lieu d’un gros algorithme très complexe qui peut faire des choses qu’on ne lui demande même pas.  
</span>
