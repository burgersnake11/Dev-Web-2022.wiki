US01 - En tant que parent, je souhaite remplir la fiche médicale de mon enfant afin de commencer l'inscription au patro

# Description, intérêt et objectif


La fiche médicale regroupe toutes les informations médicales de l'enfant, allant des simples allergies aux peurs nocturnes, avec évidement un moyen de contacter les parents en cas de problème (Information à propos de l'enfant (adresse, date de naissance ...), information par rapport aux parents (adresse, moyen de contact,...), santé de l'enfant (ensemble des données médicales du nouvel inscris), habitude de vie de l'enfant (heure de couché, peur,...), activitée sportive autorisé, accessoire que l'enfant doit porter (appareil dentaire, auditif, ...)).


Cette fonctionnalité est essentiel afin d'inscrire son enfant au mouvement de jeunesse. Grâce à cette dernière, l'enfant sera protégé durant toute la durée de l'animation, rassurant ainsi les parents et les animateurs l'ayant à leurs charges. En inscrivant son enfant au patro, un parent sera obliger de passer par cette fiche médicale ainsi que par l'affiliation afin de finaliser l'inscription de son enfant. Un parent ayant inscrit son enfant retrouvera la fiche médicale complétée dans son onglet de connexion. Si plusieurs sont dans le mouvement de jeunesse, on verra l'ensemble des fiches médicales lié à ses enfants.

Pour ce qui est des animateurs, une fois connecté à leur compte, ils pourront voir l'ensemble des fiches médicales des enfants du patro, afin de pouvoir en tous temps consulter les fiches médicales des enfants à charge.

# Valeur pour le client

Cette US est relativement importante pour notre client. Ce projet est avant tout un outil pour gérer l'inscription et les fiches médicales. Sur notre échelle de 1 - 4 (présentée en page d'accueil du wiki : [ici](https://github.com/burgersnake11/Dev-Web-2022/wiki#gestionnaire-de-t%C3%A2ches)), on considère cette US comme "essentiel" (la valeur 1 lui est attribuée). 

# Critères d'acceptation

- La fiche médicale est disponible sur le site, une fois un compte "parent" créé.
- La fiche médicale est envoyée sur la base de données et chaque champ est bien enregistré dedans.
- La fiche médicale complétée est bien accessible par les animateurs


## Validations fonctionnelles spécifiques à la US

* Lorsque le parent clique sur le bouton "inscrire mon enfant", la fiche médicale est proposée au parent afin d'initialiser l'inscription
* Lorsque le parent encode les informations concernant son enfant, il est informé des champs obligatoires à compléter pour finaliser l'inscription de son enfant
* Lorsque le parent appuie sur "confirmer l'inscription de mon enfant", on vérifie que tous les champs obligatoires soient bien complétés avant d'envoyer la fiche médicale à la base de données
* Lorsque des informations ne sont pas valides (adresse email impossible,...), le parent reçoit un pop up d'erreur l'informant du soucis rencontré
* Lorsque le parent valide l'inscription de son enfant, il est renvoyé sur sa page de compte où il peut gérer ses enfants inscrits au mouvement de jeunesse.


## Validations génériques

* Le taux de couverture de test de la US est supérieur à 80%
* Les autres membres du groupe ont validé l'US
* Le client a pris connaissance du résultat final et l'a validée
* Push de la US dans la branche production

# Apparence / Layout

## Emplacement
Le fiche médicale sera un formulaire disponible par toutes personnes ayant créé un compte afin d'inscrire son enfant. Elle lui sera proposée dans sa partie gestion de compte où il aura le choix d'inscrire son enfant. Une fois l'enfant inscrit, il apparaîtra sur l'interface de gestion de compte et le parent pourra inscrire ses autres enfants s'il le souhaite. Le parent verra donc tous ses enfants inscrits au mouvement de jeunesse depuis son interface parent
![277314273_965246731049330_1686749597400654947_n](https://user-images.githubusercontent.com/64102236/160368060-b45b2459-e043-420c-8613-bc29c905d5ab.png)


![277405882_368092281861458_8322676162950164291_n](https://user-images.githubusercontent.com/64102236/160355504-cd2619d7-9299-4658-9187-3f62510f22b8.png)

Sur notre site, le formulaire se trouvera à l'adresse suivante : "https://nom de domaine/compte/{id}/formulaire"

## Maquettes


![form1](https://user-images.githubusercontent.com/64102236/160296909-f8e124a6-44a3-4cb1-bb63-3548f33a32c6.png)
![form2](https://user-images.githubusercontent.com/64102236/160296911-1d499467-e24d-4fe3-8a84-0efa65638b94.png)

# Dépendances techniques

## Prérequis

* Création du formulaire en html
* Création de la base de données
* Création des tables dans la base de données
* Liaison de la base de données avec le code FastAPI
* Envoi de la fiche médicale à la base de données

## Utilisation de l'API


L'API utilisée sera l'API fournit directement avec FastAPI (OpenAPI)

Le endpoint concerné de l'API sera le suivant : 


/compte/{id}/formulaire : 

/compte pour se trouver dans la fenêtre des comptes, /{id} pour avoir la fiche propre au compte connecté et /formulaire afin d'avoir le formulaire vierge à complété.



## Librairies

* nodejs :  
- mongoose : nécessaire pour la connection à MongoDB.
- express :  nécessaire pour le routing de notre backend.
- nodemon : relance le code à chaque nouvelle sauvegarde dans les fichiers.
- jwt : permet de créer des tokens webs afin de garantir l'authentification de l'utilisateur
- bcrypt : permet de hasher les mots de passes sur la DB

* vue : 

- vuetify : librairie qui permet de simplifier la création de page html
- axios : librairie qui permet de faire communiquer le backend avec le frontend et inversément  

## Impact sur la DB

Les tables affectées de la DB sont les suivantes : 

Toute celle en lien avec la table enfant : 

- responsable 
- infos 
- santé
- maladie
- allergie
- physique
- enfant elle même

Dans ces dernières, nous allons ajouter toute les informations nécessaires du nouvel inscris.



# Découpage en tâches

- Tâche 1 : réalisation du formulaire
- Tâche 2 : réalisation de la base de données
- Tâche 3 : réalisation des tables de données
- Tâche 4 : liaison du backend vers la base de données
- Tâche 5 : liaison du frontend avec le backend, pour l'envoi des données vers la DB
- Tâche 6 : lors de l'envoi des informations, inscription de ces dernières dans les bonnes tables de la base de données

+ Estimation du temps de réalisation

20h