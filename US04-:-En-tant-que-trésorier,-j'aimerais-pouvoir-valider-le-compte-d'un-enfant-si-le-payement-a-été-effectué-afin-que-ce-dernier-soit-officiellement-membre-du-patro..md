# Description, intérêt et objectif
## Contexte 
Le trésorier veut pouvoir valider manuellement l'affiliation d'un enfant. Au moment de l'inscription, le parent complète une fiche médicale et fait un virement bancaire pour valider l'appartenance de son enfant au patro.
## Description
Le trésorier souhaite avoir accès à une liste des enfants qui sont en attente de finalisation de leur inscription. Cette liste sera présente sur une page uniquement accessible par le trésorier.

A côté de chaque nom, se trouvera une case qu'il pourra cocher une fois qu'il aura vérifié que le virement pour l'affiliation est juste (la somme correct) et visible sur le compte du patro. Après avoir coché les noms, un bouton de "validation" sera disponible en bas de page et permettra d'enregistrer les enfants qui sont en ordre de paiement et les supprimer de cette liste.

# Valeur pour le client

Cette US est relativement importante pour notre client. Ce projet est avant tout un outil pour gérer l'inscription et les fiches médicales. Sur notre échelle de 1 - 4 (présentée en page d'accueil du wiki : [ici](https://github.com/burgersnake11/Dev-Web-2022/wiki#gestionnaire-de-t%C3%A2ches)), on considère cette US comme "**essentiel**" (la valeur 1 lui est attribuée). 

Cette US donne un outil au trésorier pour contrôler les demandes d'affiliation au patro, cela rejoint directement le but même du projet et doit être une des première fonctionnalité implémentée.


# Critères d'acceptation

## Validations fonctionnelles spécifiques à la US

* Le trésorier à un onglet "En attente" sur son workboard

* Le trésorier à accès aux noms des enfants (dont l'inscription est en attente)

* Le trésorier peut cocher chaque "étiquette" (cfr image plus bas)

* Le trésorier peut valider à l'aide d'un bouton en bas de page pour retirer les noms de ceux qui sont en ordre

* Le trésorier verra continuellement les différents onglets de son workboard en en-tête et pourra donc accéder à tout moment à l'onglet "En Attente".

* Lorsque le trésorier aura cliqué sur le bouton de validation et que l'enregistrement en base de donnée s'est bien passé, un pop-up avec un fond vert apparaitra en bas de page pour lui dire que les enfants ont changé de statut en base de donnée (ex: Vos choix ont été enregistrés !).

## Validations génériques

Une série de validation génériques ont été choisies par notre groupe afin de valider nos US :

* Le taux de couverture de test de la US est supérieur à 80%
* Les autres membres du groupe ont validé l'US
* Le client a pris connaissance du résultat final et l'a validée
* Push de la US dans la branche production

# Apparence / Layout

## Emplacement + Maquettes

Cette page sera disponible sur le workboard du trésorier. En haut de celui-ci sera présent une suite d'onglet (Accueil, staff, En Attente, ...). Il n'aura qu'à cliquer sur l'onglet "En Attente" une fois sur son workboard (donc après connexion) pour accéder à cette page.

![mockup_us1](https://user-images.githubusercontent.com/64152057/160344340-e212b002-2bf3-4cf4-8ce3-cf5112a9b39c.png)

Une fois arrivé sur la page "En Attente", le trésorier pourra cocher les noms des enfants dont il a vérifié le virement (en faisant un clique gauche sur la checkbox présente sur la carte avec le nom et prénom de l'enfant). Il lui restera à appuyer sur le bouton "Valider" en bas à droite une fois qu'il est sûr d'avoir coché les bon noms pour qu'ils disparaissent de la liste.

![mockup_us2](https://user-images.githubusercontent.com/64152057/160344760-60c26530-5608-43dd-a32e-a782b8438ec8.png)

Un pop-up apparaitra en milieu de page lui indiquant qu'à sa demande, les enfants ont bien été définitivement enregistrés en base de donnée (ils sont donc officiellement membre du patro.

![mockup_us3](https://user-images.githubusercontent.com/64152057/160346754-aa1237ee-a913-4493-aa05-d820f7798b99.png)


# Dépendances techniques

## Prérequis


Cette US nécessite l'enregistrement des enfants en base de donnée afin de déterminer qui est en ordre et qui ne l'est pas. Elle nécessite donc un accès à la base de donnée.

Il faut également que le formulaire d'inscription soit complet et d'ores et déjà mis en place sur le site dans la page d'inscription (la page d'inscription doit donc aussi être réalisée afin de valider cette US).

## Utilisation de l'API

Cette liste n'est pas encore disponible. Nous savons d'ores et déjà qu'il nous faudra 2 endpoints : un pour aller chercher le nom des enfants dont le statut est "non validé", un autre pour changer le statut des enfants (cochés) après avoir cliqué sur le bouton de validation.

## Librairies

* fastapi : pour mettre en place l'api (et donc les endpoints nécessaires pour cette US)
* sqlalchemy : qui est notre ORM, nous l'utilisons pour travailler avec MySQL
* database : que nous utilisons pour créer le model que l'on va recevoir de la base de donnée avant de l'ajouter dans notre HTML

## Impact sur la DB

On devra lire et écrire sur la DB. Lire le statut des enfants dans la table "Enfants" et on devra le modifier sur cette même table pour le passer de "non-validé" à "validé".

# Découpage en tâches

- Mettre en place 2 endpoints dans l'api(décris plus haut)
- Réaliser une liste HTML
- Ajouter le bouton de validation
- Ajouter un onglet "En Attente" sur le workboard du Trésorier (y lier la page)


# Estimation du temps de réalisation

Je pense que 9h00 seront nécessaire pour quelqu'un qui découvre l'utilisation de react. Cette US est parmi les premières, je prend donc en compte le temps d'adaptation à l'outil React (+ les éventuelles erreurs pendant l'implémentation qui demanderont une recherche sur internet).