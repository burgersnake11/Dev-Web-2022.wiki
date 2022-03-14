[Objectif de cette description complète : Avoir suffisamment de détails pour que quelqu'un qui débarque dans le projet puisse implémenter la US. 

Conseil pour la rédaction : Sur base de votre description, deux développeurs travaillant indépendamment doivent arriver au même résultat ]

# Description, intérêt et objectif
## Contexte 
Le trésorier veut pouvoir valider manuellement l'affiliation d'un enfant. Au moment de l'inscription, le parent complète une fiche médicale et fait un virement bancaire pour valider son appartenance au patro.
## Description
Le trésorier souhaite avoir accès à une liste des enfants qui sont en attente de finalisation de leur inscription. Cette liste sera présente sur une page uniquement accessible par le trésorier.

A côté de chaque nom, se trouvera une case qu'il pourra cocher une fois qu'il aura vérifié que le virement pour l'affiliation est juste (la somme correct) et visible sur le compte du patro. Après avoir coché les noms, un bouton de "validation" sera disponible en bas de page et permettra d'enregistrer les enfants qui sont en ordre de paiement et les supprimer de cette liste.


# Critères d'acceptation

* Le trésorier à un onglet "En attente" sur son workboard
* Le trésorier à accès aux noms des enfants (dont l'inscription est en attente)
* Le trésorier peut cocher chaque "étiquette" (cfr image plus bas)
* Le trésorier peut valider à l'aide d'un bouton en bas de page pour retirer les noms de ceux qui sont en ordre

## Validations fonctionnelles spécifiques à la US

[Par exemple : 
* Lorsque l'utilisateur non connecté clique sur le bouton "s'enregistrer" sur l'en-tête de n'importe quel page, il est redirigé vers un formulaire de création de compte/profil.  

* Lorsque l'utilisateur encode les informations de son profil et soumet le formulaire : 
    - Si les informations respectent le format demandé et ne constituent pas un doublon avec la DB : Le profil est créé et l'utilisateur est redirigé vers la page reprenant les informations du profil
    - Si les informations ne sont pas conformes, un popup d'erreur s'affiche et invite l'utilisateur à corriger les informations en mettant en rouge les informations concernées.  
]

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
Cette page sera disponible sur le workboard du trésorier. En haut de celui-ci sera présent une suite d'onglet (Accueil, staff, En Attente, ...). Il n'aura qu'a cliquer sur l'onglet une fois sur son workboard (donc après connexion).

## Maquettes
![mockup_us](https://user-images.githubusercontent.com/64152057/158151550-5f20cc62-a88b-4a30-880a-58d88b0af9b9.png)


# Dépendances techniques

## Prérequis

Cette US nécessite l'enregistrement des enfants en base de donnée afin de déterminer qui est en ordre et qui ne l'est pas. Elle nécessite donc un accès à la base de donnée.

## Utilisation de l'API

Cette liste n'est pas encore disponible. Nous savons d'ores et déjà qu'il nous faudra 2 endpoints : un pour aller chercher le nom des enfants dont le statut est "non validé", un autre pour changer le statut des enfants (cochés) après avoir cliqué sur le bouton de validation.

## Librairies

[Librairies nécessaires pour l'implémentation de la US]

## Impact sur la DB

On devra lire et écrire sur la DB. Lire le statut des enfants dans la table "Enfants" et on devra le modifier sur cette même table pour le passer de "non-validé" à "validé".

# Découpage en tâches

- Tâche 1
- Tâche 2
... 

+ Estimation du temps de réalisation

Je pense que 2H00 seront nécessaire pour quelqu'un qui découvre l'utilisation de react. Cette US est parmi les premières, je prend donc en compte le temps d'adaptation.