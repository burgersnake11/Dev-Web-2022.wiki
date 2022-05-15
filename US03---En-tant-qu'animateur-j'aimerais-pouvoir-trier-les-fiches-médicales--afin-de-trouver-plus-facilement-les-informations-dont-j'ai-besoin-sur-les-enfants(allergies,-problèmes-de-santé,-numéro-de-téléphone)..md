# Description, intérêt et objectif

Cette fonctionnalité permet aux animateurs de trier les informations des fiches médicales des enfants via une pages annexes. La page sera accessible grâce à un menu qui permettra de se diriger dans le site. Une fois sur la page l’animateur pourra trier les informations des animés en fonction de critères disponibles comme le groupe dans lequel l'enfant se trouve, par allergie, etc. Il y aura aussi la possibilité de rechercher une fiche médicale en particulier via une barre de recherche dans laquelle l'utilisateur pourra rentrer des informations sur l'enfant qu'il recherche telle que son nom ou son prénom. Les informations sont affichées sous forme de liste. Les filtres vont être utilisés lors de la préparation des camps et pendant les camps, lorsque de la cuisine doit être faite et lors de la préparation à des excursions. 

Les filtres seront sous formes de listes déroulantes et par catégories: 
* Nourriture : toutes les allergies et autres contraintes lié à la nourriture.
* Problèmes relatifs aux camps : besoins spéciaux nuit, appareil dentaire et auditif
* Limites physique (sait nager, vertige, asthme)
* Maladie avec traitement (diabète, allergie insecte)

Il sera aussi possible de rechercher un enfant précis via son nom ou son prénom.

Les clients trouvent que cette User Story est importante, en effet nous lui avons demandé si ça leur serait utile de pouvoir trier la liste de fiches médicales et ils nous ont répondu que ce serait vraiment intéressants étant donné qu'ils mettent actuellement parfois beaucoup de temps lorsqu'ils ont besoin d'une information d'une fiche médicale d'un animé.

Cette User Story est classé d'importance 2 (importante). En effet, ne pas avoir cette User story d'implémentée enlèverait une fonctionnalité très importante du site. Le site pourrait être utilisé sans cette fonctionnalité mais serait beaucoup moins pratique pour les animateurs qui recherchent des informations sur les animés étant donné qu'ils sont près de 150.
# Critères d'acceptation

* L’animateur a accès à la page.
* L'animateur a accès à une liste de fiches médicales quand il se rend sur la page.
* L’animateur peut filtrer la page grâce à différents critères de tri accessible en haut de la page.
* L'animateur peut rechercher la fiche médicale d'un enfant en  particulier grâce à des informations sur lui (nom, prénom).
* Il n’y a que les animateurs et les modérateurs qui peuvent avoir accès à la page.

## Validations fonctionnelles spécifiques à la US

Scénario 1 : 

* Étant donné que je suis un animateur

* Lorsque je me rend sur le site j'ai accès à un menu qui contient les différentes pages du site dont une case qui me permet d'accéder aux fiches médicales.

* Alors je peux avoir accès aux informations importantes sur les animés grâce à leur fiches médicales.
* Alors je peux trier les fiches médicales en fonction de critères proposés en haut de la page.
* Je peux aussi rechercher une fiche médicale en particulier via le nom et/ou le prénom de l'enfant.


Scénario 2 :

* Étant donné que je suis un visiteur 

* Lorsque me rend sur le site 

* Alors j'ai accès à un menu me permettant de voyager entre les différentes pages du site qui ne contient pas une case me permettant d'avoir accès aux fiches médicales.


Scénario 3:

* Étant donné que je suis un administrateur

* Lorsque je me rend sur le site j'ai accès à un menu qui contient les différentes pages du site dont une case qui me permet d'accéder aux fiches médicales.

* Alors je peux avoir accès aux informations importantes sur les animés grâce à leur fiches médicales.
* Alors je peux trier les fiches médicales en fonction de critères proposés en haut de la page.
* Je peux aussi rechercher une fiche médicale en particulier via le nom et/ou le prénom de l'enfant.



## Validations génériques



* Le taux de couverture de test de la US est supérieur à 80%
* Les autres membres du groupe ont validé l'US
* Le client a pris connaissance du résultat final et l'a validée
* Push de la US dans la branche production


# Apparence / Layout

## Emplacement

L'animateur et l'administrateur, une fois connecté, ont accès à une page en plus leur permettant d'afficher les fiches médicales de son groupe, sur cette page sera située des filtres leur permettant de trier les fiches médicales en fonction de critères choisis.

## Maquettes

Page d'accueil des animateurs connectés : un bouton vers les fiches médicales est ajouté.
![image](https://user-images.githubusercontent.com/75644069/160298784-7127b840-fb37-4b4a-a9bc-81745efafea7.png)Affichage animateur et administrateur de la page permettant l'affichage et le tri des fiches médicales.
![image](https://user-images.githubusercontent.com/75644069/163678765-f45b9790-c3d6-4879-90be-c80322f3c33b.png)
# Dépendances techniques

## Prérequis

Les User Stories 1 et 2 doivent être réalisées. Une connexion à la base de données doit être opérationnel. 
## Utilisation de l'API

* /api/staff/fiches : Affiche toutes les fiches présentes sur la DB

* /api/staff/fiches/:id : Affiche (sur une nouvelle page) la fiche médicale spécifique d'un enfant

* /api/staff/fiches?(nom_allergie)=true  : Filtre les fiches sur base d'une allergie donnée

* /api/staff/fiches?(nom_maladie)=true : Filtre les fiches sur base d'une maladie donnée

* /api/staff/fiches?recherche=(texte) : Filtre les fiches sur base d'un champ de texte donné

* /api/staff/fiches?recherche=(texte)&(nom_allergie)=true : Filtre les fiches sur base d'un champ de texte donné et d'une allergie donnée

* /api/staff/fiches?recherche=(texte)&(nom_maladie)=true : Filtre les fiches sur base d'un champ de texte donné et d'une maladie donnée

## Librairies

Il n'y a pas de librairie requise en plus de celles déjà installées auparavant.
## Impact sur la DB

La DB est utilisée en lecture car les fiches médicales des enfants sont stockées dessus. Le choix de l'utilisation d'une base de données relationnelle a été largement appuyé par cette User Story. 

# Découpage en tâches

- Création de fonction permettant l'affichage de données selon des critères choisis.
- Assigner les fonctions à des boutons HTML.
- Réafficher les données des fiches médicales pour quelles soient en accord avec le tri.
- Réaliser un frontend adapté.


Le temps estimé pour la réalisation de cette User Story est de 8 heures.
***
