# Strategy

## Problème

## Solution

Pour résoudre ce problème, nous pouvons utiliser le modèle de **conception de stratégie**. Ce dernier est un patron de comportement.

Definition :
Un patron de comportement a pour objectif de répartir, entre chaque objet, une responsabilité.


Stratégie propose de créer une interface “Stratégie” dans laquelle plusieurs **méthodes** sont déclarées. Ces méthodes sont implémentées différemment dans des **classes concrètes**.

Afin de faire appel à une des méthodes, on utilise une classe "Context". Celle-ci prend en entrée une classe concrète et permet l'exécution de la méthode Stratégie.
De ce fait, à chaque fois, une méthode sera liée à une instance d’une classe Contexte.

Ainsi, la modification d’une méthode (comportement) est rapide et les bugs sont limités.
