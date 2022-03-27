US02 - En tant qu'animateur identifié, j'aimerais pouvoir avoir accès à toutes les fiches médicales des enfants inscrits afin de pouvoir réagir en cas de problème d'un enfant

# Description, intérêt et objectif

L'animateur identifié par les administrateurs peut, grâce à un bouton nommé "Fiches médicales" redirigeant sur une autre page dans le menu affiché uniquement au staff du patro, prendre connaissance des fiches médicales. Sur cette page, le nom des enfants inscrits y figurent sous forme de liste de noms cliquable pour accéder aux fiches médicales de cet enfant. Cette fonctionnalité est très importantes car il est primordial de suivre les directives données par le médecin pour ne pas mettre la vie d'un enfant en danger. Grâce à cette fonctionnalité, les animateurs sauront suivre les régimes spécifiques des différents animés. 

# Valeur pour le client

Cette US est relativement importante pour notre client. Ce projet est avant tout un outil pour gérer l'inscription et les fiches médicales. Sur notre échelle de 1 - 4 (présentée en page d'accueil du wiki : [ici](https://github.com/burgersnake11/Dev-Web-2022/wiki#gestionnaire-de-t%C3%A2ches)), on considère cette US comme "essentiel" (la valeur 1 lui est attribuée). 

# Critères d'acceptation

* Affichage du bouton dans le menu uniquement pour le staff
* Page créée avec le nom et prénom des différents enfants en tant que lien cliquable
* Nom et prénom cliquable qui renvoie la fiche médicale de l'enfant

## Validations fonctionnelles spécifiques à la US

* Lorsqu'un visiteur accède au site, le bouton "Fiches médicales" n'apparaît pas  

* Lorsqu'un membre du staff du patro accède au site, le bouton "Fiches médicales" apparaît et il peut cliquer dessus

* Lorsqu'un membre du staff clique sur le bouton, une page s'affiche avec les noms de tous les enfants sous forme de lien cliquable

* Lorsqu'un membre du staff clique sur le nom d'un enfant, la fiche médicale s'affiche

## Validations génériques

* La US est couverte par plusieurs tests unitaires, et tous les tests passent
* Le taux de couverture de test de la US est de min 95 %
* Le client a pris connaissance du résultat final et l'a validée
* Au moins un autre développeur a fait une "review de code"
* Le code de la US est déployé sur la branche production
* La documentation de la US est réalisée


# Apparence / Layout

## Emplacement
Un bouton nommé "Fiches médicales" sera présent uniquement pour les membres du staff du patro dans le menu de navigation.

## Maquettes

Vision du site en tant que visiteur :
![image](https://user-images.githubusercontent.com/71380249/159656038-c31689ba-488d-48d7-ab77-4337143947bd.png)

Vision du site en tant que membre du staff :
![image](https://user-images.githubusercontent.com/71380249/158070568-dd375331-0443-4e9f-b00b-99167fca8b16.png)

Page regroupant les enfants et leur fiche médicale : 
![image](https://user-images.githubusercontent.com/71380249/158070587-cec41ae8-774d-4dc9-bc51-88307341535c.png)

Page des fiches médicale :
![image](https://user-images.githubusercontent.com/71380249/158070624-07b4f05e-97cc-47af-9aa5-9b98dd715d47.png)

Schéma d'une fiche médicale :

![image](https://user-images.githubusercontent.com/71380249/159657826-4aba8728-5311-4355-a897-39957c872267.png)
![image](https://user-images.githubusercontent.com/71380249/159658275-0abb612c-1c5d-4aae-b784-1a3cf700f216.png)

# Dépendances techniques

## Prérequis

* Création de la base de données
* Création du formulaire
* Liaison de la base de données avec le code FastAPI
* Création d'une fiche médicale
* Envoi des fiches médicales à la base de données

## Utilisation de l'API

[Liste des endpoints de l'API utilisés]

## Librairies

[Librairies nécessaires pour l'implémentation de la US]

## Impact sur la DB

Utilisation de la DB uniquement en lecture sur les tables d'informations concernant les enfants

# Découpage en tâches

- Création du bouton
- Création de la page des fiches médicales
- Affichage des enfants grâce à la DB
- Création des boutons concernant les enfants pour accéder aux fiches médicales
- Affichage de la fiche médicale d'un enfant spécifique
... 

+ Estimation du temps de réalisation

7h