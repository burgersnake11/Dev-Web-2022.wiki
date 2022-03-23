US01 - En tant que parent, je souhaite remplir la fiche médicale de mon enfant afin de commencer l'inscription au patro

# Description, intérêt et objectif


La fiche médicale regroupe toutes les informations médicales de l'enfant, allant des simples allergies à son médecin traitant, avec évidement un moyen de contacter les parents en cas de problème (Information à propos de l'enfant (adresse, date de naissance ...), information par rapport aux parents (adresse, moyen de contact,...), santé de l'enfant (ensemble des données médicales du nouvel inscris), habitude de vie de l'enfant (heure de couché, peur,...), activitée sportive autorisé, accessoire que l'enfant doit porter (appareil dentaire, lunettes, ...)).


Cette fonctionnalité est importante afin d'inscrire son enfant au mouvement de jeunesse. Grâce à cette dernière, l'enfant sera protégé durant toute la durée de l'animation, rassurant ainsi les parents et les animateurs l'ayant à leur charge. En inscrivant son enfant au patro, un parent sera obliger de passer par cette fiche médicale ainsi que par l'affiliation afin de finaliser l'inscription de son enfant. Un parent ayant inscrit son enfant retrouvera la fiche médicale complétée dans son onglet de connexion. Si plusieurs sont dans le mouvement de jeunesse, on verra l'ensemble des fiches médicales lié à ses enfants.

Pour ce qui est des animateurs, une fois connecté à leur compte, ils pourront voir l'ensemble des fiches médicales des enfants du patro, afin de pouvoir en tous temps consulter les fiches médicales des enfants à charge.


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

* La US est couverte par plusieurs tests unitaires, et tous les tests passent
* Le taux de couverture de test de la US est de min 95 %
* Le client a pris connaissance du résultat final et l'a validée
* Au moins un autre développeur a fait une "review de code"
* Le code de la US est déployé sur la branche production
* La documentation de la US est réalisée

# Apparence / Layout

## Emplacement
Le fiche médicale sera un formulaire disponible par toutes personnes ayant créé un compte afin d'inscrire son enfant. Elle lui sera proposée dans sa partie gestion de compte où il aura le choix d'inscrire son enfant. Une fois l'enfant inscrit, il apparaîtra sur l'interface de gestion de compte et le parent pourra inscrire ses autres enfants s'il le souhaite. Le parent verra donc tous ses enfants inscrits au mouvement de jeunesse depuis son interface parent


Sur notre site, le formulaire se trouvera à l'adresse suivante : "https://nom de domaine/username/inscription"

## Maquettes

[Lien vers la code html du formulaire](https://github.com/burgersnake11/Dev-Web-2022/blob/MVP/formulaire.html)
![276052114_1661094807561554_7193234259254014367_n](https://user-images.githubusercontent.com/64102236/159737203-55457e2a-8e7d-4531-bbec-1670177e018c.png)
![276118031_4828765147176562_3707679569131355819_n](https://user-images.githubusercontent.com/64102236/159737208-816da67c-4a0c-4874-a29a-a3dbfac15128.png)
![276293281_495683818898008_961662756609738229_n](https://user-images.githubusercontent.com/64102236/159737212-e289c85a-6f73-47d0-b9c8-a6291ee8ddb3.png)
![276325770_957942298419722_2903191294765245856_n](https://user-images.githubusercontent.com/64102236/159737216-cf0e0d81-f9ad-4433-8ab1-55f08f50a271.png)

# Dépendances techniques

## Prérequis

* Création du formulaire en html
* Création de la base de données
* Liaison de la base de données avec le code FastAPI
* Envoi de la fiche médicale à la base de données

## Utilisation de l'API


* [starlette](https://www.starlette.io/requests/)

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

20h