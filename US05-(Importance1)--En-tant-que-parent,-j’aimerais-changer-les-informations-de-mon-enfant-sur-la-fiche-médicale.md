# Description, intérêt et objectif
Cette fonctionnalité permet aux parents, une fois une fiche médicale d'un enfant remplie, de la modifier si une information concernant l'enfant a changé. Une fois connecté, le parent aura accès au fiches médicales de ses enfants avec un bouton permettant d'accéder à une nouvelle page avec les champs préremplis qu'il peut changer. Une fois satisfait le parent appuie sur un bouton validant la fiche médicale.   
# Critères d'acceptation
* Le parent a accès à la page
* Le parent voit la fiches médicales de son enfant préremplies
* Le parent peut modifier les champs de la fiches médicales
* Le parent peut valider les modification à l'aide d'un bouton
 
## Validations fonctionnelles spécifiques à la US
* Lorsque le parent clique sur la fiche médicale, une nouvelle page se charge avec la fiche médicale de l'enfant
* Lorsque le parent est sur la page, il peut modifier les valeurs de la fiches médicale
* Lorsque le parent clique sur le bouton de validation, la nouvelle fiche médicale est envoyée et sauvegardée sur la base de données
## Validations génériques



* Le taux de couverture de test de la US est supérieur à 80%
* Les autres membres du groupe ont validé l'US
* Le client a pris connaissance du résultat final et l'a validée
* Push de la US dans la branche production


# Dépendances techniques

## Prérequis
La User Stories 1 doit être réalisée. Une connexion à la base de données doit être opérationnel.

## Utilisation de l'API
/api/staff/fiches : post : modifier une fiche médicale
## Librairies
Il n'y a pas de librairie requise en plus de celles déjà installées auparavant.

## Impact sur la DB
La DB est utilisée en écriture pour modifier une fiche présente sur la db.
# Découpage en tâches

* Afficher la fiche médicale sur une nouvelle page
* Préremplir les champs avec les données de la fiche médicale
* Envoyer la fiche modifiée à la DB lorsqu'on appuie sur le bouton de validation
