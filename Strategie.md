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

<u>Définition</u> :
Un **patron comportemental** a pour objectif de répartir, entre chaque objet, une responsabilité.

Stratégie propose de créer une interface “Stratégie” dans laquelle plusieurs **méthodes** sont déclarées. Ces méthodes sont implémentées différemment dans des **classes concrètes**.

Afin de faire appel à une des méthodes, on utilise une classe "Context". Celle-ci fait appel à une classe concrète et permet l'exécution de la méthode Stratégie.
De ce fait, à chaque fois, une méthode sera liée à une instance d’une classe Contexte.

Ainsi, la modification d’une méthode est **rapide** et les bugs sont **limités**.

![Uml strategie](./Images/Strategy_pattern_uml_diagram.png)

Pour revenir sur **l’exemple du GPS**, pour répondre au problème du programme trop grand et trop complexe, on peut utiliser le modèle de conception stratégie. On va donc séparer chaque moyen de transport, ainsi chaque moyen de transport correspondra à un algorithme. Quand l'utilisateur choisira par exemple le vélo, alors la stratégie du vélo sera appelée et exécutée. Cela évite donc tous les problèmes de complexité, puisqu’il y aura juste plusieurs moyennement complexes, au lieu d’un gros algorithme très complexe qui peut faire des choses qu’on ne lui demande même pas.  
</span>

## Exemple

Pour mieux illustrer, voici un exemple de code, ici on à 2 méthodes de paiement pour acheter un produit :

L'interface PaiementStrategy qui fixe l'entête de la méthode pour payer.

```java
package strategy_demo;

public interface PaiementStrategy {
    public abstract void pay(int amount);
}

```

Les classes PayByCrediCard et PayInCash qui sont toutes deux des méthodes de paiement différentes mais qui implémentent l'interface PaiementStrategy.

```java
package strategy_demo;

public class PayByCreditCard implements PaiementStrategy{
    private String cardNumber;
    private int cardCode;

    public PayByCreditCard(String cardNumber, int cardCode) {
        this.cardNumber = cardNumber;
        this.cardCode = cardCode;
    }

    @Override
    public void pay(int amount) {
        System.out.println("You just paid an amount of " + amount + " euros with a credit card");
    }

}
```

```java
package strategy_demo;

public class PayInCash implements PaiementStrategy{
    @Override
    public void pay(int amount) {
        System.out.println("You just paid an amount of " + amount + " euros in cash");
    }
}
```

La classe Product qui représente le produit à vendre.

```java
package strategy_demo;

public class Product {
    private String name;
    private int price;

    public Product(String name, int price) {
        this.name = name;
        this.price = price;
    }

    public String getName() {
        return name;
    }

    public int getPrice() {
        return price;
    }

    @Override
    public String toString() {
        return "Product{" +
                "name='" + name + '\'' +
                ", price=" + price +
                '}';
    }
}
```

La classe Context qui à pour attribut une PaiementStrategy et qui possède une méthode pour l'exécuter.

```java
package strategy_demo;

public class Context {
    PaiementStrategy paiementStrategy;

    public void setPaiementStrategy(PaiementStrategy paiementStrategy) {
        this.paiementStrategy = paiementStrategy;
    }

    public void pay(int amount) {
        paiementStrategy.pay(amount);
    }
}
```

La classe Main qui crée un contexte, et utilise les 2 méthodes de paiement.

```java
package strategy_demo;

public class Main {
    public static void main(String[] args) {
        Product awesome_keyboard = new Product("Awesome keyboard", 30);
        Context context = new Context();

        context.setPaiementStrategy(new PayInCash());
        context.pay(awesome_keyboard.getPrice());
        context.setPaiementStrategy(new PayByCreditCard("54656516876", 1234));
        context.pay(awesome_keyboard.getPrice());
    }
}
```

Vous trouverez le projet InteliJ de cet exemple dans le code du dépôt git.