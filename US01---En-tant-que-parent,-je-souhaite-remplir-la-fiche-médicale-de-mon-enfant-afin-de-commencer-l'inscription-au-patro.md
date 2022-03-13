US01 - En tant que parent, je souhaite remplir la fiche médicale de mon enfant afin de commencer l'inscription au patro

# Description, intérêt et objectif

La fiche médicale regroupe toutes les informations médicales de l'enfant, allant des simples allergies à son médecin traitant, avec évidement un moyen de contacter les parents en cas de problème.
Cette fonctionnalité est importante afin d'inscrire son enfant au mouvement de jeunesse. Grâce à cette dernière, l'enfant sera protégé durant toute la durée de l'animation, rassurant ainsi les parents et les animateurs l'ayant à leur charge.


# Critères d'acceptation

- La fiche médicale est disponible sur le site, une fois un compte "parent" créé.
- La fiche médicale est envoyée sur la base de données et chaque champ est bien enregistré dedans.
- La fiche médicale est bien accessible par les animateurs


## Validations fonctionnelles spécifiques à la US

* Lorsque le parent clique sur le bouton "inscrire mon enfant", la fiche médicale est proposée au parent afin d'initialiser l'inscription
* Lorsque le parent encode les informations concernant son enfant, il est informé des champs obligatoires à compléter pour finaliser l'inscription de son enfant
* Lorsque le parent appuie sur "confirmer l'inscription de mon enfant", on vérifie que tous les champs obligatoires soient bien complétés avant d'envoyer la fiche médicale à la base de données
* Lorsque des informations ne sont pas valides (adresse email impossible,...), le parent reçoit un pop up d'erreur l'informant du soucis rencontré
* Lorsque le parent valide l'inscription de son enfant, il est renvoyé sur sa page de compte où il peut gérer ses enfants inscrits au mouvement de jeunesse.


## Validations génériques

[Les critères choisis par votre équipe et applicables à toutes vos US. 

Par ex :

* La US est couverte par plusieurs tests unitaires, et tous les tests passent
* Le taux de couverture de test de la US est de min XX %
* Le client a testé lui-même la US et l'a validée
* Au moins un autre développeur a fait une "review de code"
* Le code de la US est déployé sur la branche production
* La documentation de la US est réalisée
* ... ]


# Apparence / Layout

## Emplacement
Le fiche médicale sera un formulaire disponible par toutes personnes ayant créé un compte afin d'inscrire son enfant. Elle lui sera proposée dans sa partie gestion de compte où il aura le choix d'inscrire son enfant. Une fois l'enfant inscrit, il apparaîtra sur l'interface de gestion de compte et le parent pourra inscrire ses autres enfants s'il le souhaite. Le parent verra donc tous ses enfants inscrits au mouvement de jeunesse depuis son interface parent

## Maquettes

[Lien vers la code html du formulaire](https://github.com/burgersnake11/Dev-Web-2022/blob/MVP/formulaire.html)

# Dépendances techniques

## Prérequis

* Création du formulaire en html
* Création de la base de données
* Liaison de la base de données avec le code FastAPI
* Envoi de la fiche médicale à la base de données

## Utilisation de l'API


* [starlette]
(https://www.starlette.io/requests/)

* fastapi

## Librairies

* fastapi
* database
* sqalchemy
* starlette

## Impact sur la DB

L'utilisation sur la DB sera en écriture, sur toutes les tables couvertes par le formulaire:



# Découpage en tâches

- Tâche 1 : réalisation du formulaire
- Tâche 2 : réalisation de la base de données
- Tâche 3 : réalisation des tables de données
- Tâche 4 : liaison du backend vers la base de données
- Tâche 5 : liaison du frontend avec le backend, pour l'envoi des données vers la DB
- Tâche 6 : lors de l'envoi des informations, inscription de ces dernières dans les bonnes tables de la base de données

+ Estimation du temps de réalisation

8h