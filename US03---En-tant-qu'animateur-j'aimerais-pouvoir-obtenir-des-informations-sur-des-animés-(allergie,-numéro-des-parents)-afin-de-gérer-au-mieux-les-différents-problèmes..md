# Description, intérêt et objectif

Cette fonctionnalité permet aux animateurs d’avoir accès à des informations sur les enfants via une pages annexes. La page sera accessible grâce à un menu qui permettra de se diriger dans le site. Une fois sur la page l’animateur pourra trier les informations des animés en fonction du groupe dans lequel ils se trouvent. Les information sont affichées sous forme de liste.

# Critères d'acceptation

* L’animateur a accès à la page.
* L’animateur peut filtrer la page selon les groupes d’animés.
* Il n’y a que les animateurs et les modérateurs qui peuvent avoir accès à la page.

## Validations fonctionnelles spécifiques à la US

Scénario 1 : 

* Étant donné que je suis un animateur

* Lorsque je me rend sur le site j’ai accès à un menu avec la case groupe 

* Alors je peux avoir accès aux informations importantes sur les animés

* Trier les informations par rapport à un groupe d’animés



Scénario 2 :

* Étant que je suis un visiteur 

* Lorsque me rend sur le site

* Alors je n’ai pas accès aux informations importantes sur les animés



Scénario 3:

* Étant donné que je suis un administrateur

* Lorsque je me rend sur le site j’ai accès à un menu avec la case groupe 

* Alors je peux avoir accès aux informations importantes sur les animés

* Trier les informations par rapport à un groupe d’animés



## Validations génériques



* La US est couverte par plusieurs tests unitaires, et tous les tests passent
* Le taux de couverture de test de la US est de min 95 %
* Le client a pris connaissance du résultat final et l'a validé
* Au moins un autre développeur a fait une "review de code"
* Le code de la US est déployé sur la branche production
* La documentation de la US est réalisée


# Apparence / Layout

## Emplacement

L'animateur, une fois connecté, a accès à une page en plus lui permettant d'afficher les fiches médicales de son groupe, sur cette page sera située des filtres lui permettant de trier les fiches médicales en fonction de critères choisis.

## Maquettes

![image](https://user-images.githubusercontent.com/75644069/158068517-84dfc58a-7b72-47c6-82b3-d35cad5f6cbb.png)
# Dépendances techniques

## Prérequis

Les User Stories 1 et 2 doivent être réalisées.
## Utilisation de l'API

[Liste des endpoints de l'API utilisés]

## Librairies

[Librairies nécessaires pour l'implémentation de la US]

## Impact sur la DB

La DB est utilisée en lecture car les fiches médicales des enfants sont stockées dessus. Le choix de l'utilisation d'une base de données relationnelle a été largement appuyé par cette User Story.

# Découpage en tâches

- Tâche 1
- Tâche 2
... 

Le temps estimé pour la réalisation de cette User Story est de 1h30.
***
