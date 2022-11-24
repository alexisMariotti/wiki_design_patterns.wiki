# Modèle vue contrôleur

<img src="https://perso.telecom-paristech.fr/hudry/coursJava/interSwing/MVC.jpg" width="550"/>

## Problème

On cherche à synchroniser les données stockées avec ce que l'utilisateur voit en fonction des requêtes qu'il déclenche à la suite de ses ses actions.
On essaie donc de produire quelque chose de rapide, avec une vitesse de communication optimale entre le [Modèle](https://github.com/alexisMariotti/wiki_design_patterns/wiki/Mod%C3%A8le-Vue-Contr%C3%B4leur#le-mod%C3%A8le), la [Vue](https://github.com/alexisMariotti/wiki_design_patterns/wiki/Mod%C3%A8le-Vue-Contr%C3%B4leur#la-vue), et le [Contrôleur](https://github.com/alexisMariotti/wiki_design_patterns/wiki/Mod%C3%A8le-Vue-Contr%C3%B4leur#le-contr%C3%B4leur), pour que l'utilisateur ne se heurte pas a des problèmes de latence et autre.


## Solution

On va diviser l’application finale en 3 parties:

- Le modèle de données (Modèle)

- L’interface utilisateur (Vue)

- La logique de contrôle (Contrôleur)

### Le Modèle 

Il contient les données, et les fonctionnalités associées aux données(les récupérer, en ajouter, en sélectionner).

Il a donc un rôle de stockage de données et de fonctions.


### La Vue

La vue va servir "d'interface" pour l'utilisateur afin de lui permettre d'afficher les données du modèle et de recevoir les instructions de l'utilisateur qui seront ensuite transmises au contrôleur.

### Le Contrôleur

Le contrôleur est une sorte d’écouteur événements souhaités par l’utilisateur, il va donc servir de passerelle entre la vue et le modèle.

Il va entraîner des fonctions dans le modèle qui va évoluer, il prévient alors la vue de se mettre à jour.

Il donne donc les ordres au modèle ou à la vue, c'est lui qui dirige dans l'Application.

### Explication d'un Code en Modèle Vue Contrôleur

On crée une classe MesureLongueur qui a pour attribut un entier longueur en cm; et des fonctions getLongueurEnPouce(), getLongueurEnMiles(),c'est notre modèle.

On crée une vue sur une page HTML qui comprend un champ de saisie, différents boutons auxquels on associe une méthode post qui déclenche elle même une méthode java qui va convertir la valeur à l'aide des fonctions du modèle, en fonction du libellé du bouton cliqué(taille en Pouce, taille en miles).

Le déclencheur est donc la méthode doPost() ou doGet() et applique selon les cas une fonction du modèle.

Le déclencheur va permettre de changer la vue, le navigateur va charger une nouvelle page avec la vue modifiée.


