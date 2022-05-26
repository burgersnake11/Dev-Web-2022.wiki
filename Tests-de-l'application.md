# Présentation globale des tests

Pour la réalisation des tests, nous utilisons la librairie [Jest](https://jestjs.io/fr/). Nous utilisons aussi Postman pour faire des test d'intégrations sur la DB.

## Qu'est ce que Jest?

Jest a été créé en 2014 par Facebook et a été rendu open source. Ce dernier est un librairie de test javascript dont la popularité ne fait que s'accroitre.

Il fonctionne aussi bien pour des tests backends que pour des test frontend. 

Il s'installe très rapidement grâce à la commande `npm install --save-dev jest`.

Cette libraire possède une vitesse d'exécution ultra rapide et est super facile d'utilisation.

la structure du fichier de test est la suivante : 

![structure test](https://user-images.githubusercontent.com/64102236/169795533-0636749e-b2d5-445a-bb30-14098e53e39d.png)


Pour lancer nos tests, nous tapons simplement la commande : `npm test` 

Avec cette dernière, tous les tests dans ce dossier seront lancé, et les résultat affichés en console (photo dans la partie `api/staff/fiches`)

La structure d'un test avec Jest est la suivante:

    describe('Nom du Test', () => {

        it('Description du Test',  () => {

            'Code du test

            expect('Résultat attendu du Test');

        });

    });

_[source](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-1--4)_

Cette librairie est relativement simple pour l'implémentation des tests. De plus, de nombreux autres modules sont ajoutable, afin de compléter ces derniers (exemple : [supertest](https://www.npmjs.com/package/supertest) qui permet de faire des tests sur l'url)
[Méthodologie globale, liste des types de test (unitaire, intégration, ...), et pour chacun, quelle technologie de test a été utilisée + justification]

Pour nos tests, nous avons également utilisé ThunderClient, qui fonctionne comme Postman, mais qui est intégrer à Visual Studio Code.

![thunderclient](https://user-images.githubusercontent.com/64102236/169792564-881c7ef2-4c41-4c02-b0d9-941a067947e3.png)

## L'utilisation de Postman.

Postman est une plateforme permettant de tester les api. Pour tester l'api, il nous suffit de cliquer sur l'onglet test. Une fois sur l'onglet test, on sait faire des requêtes sur l'api et ainsi tester les réponses de celle-ci. On a la possibilité de vérifier les valeurs des éléments composant la réponse, le statuts de la réponse. 

Lors de l'implémentation du testing, nous avons établis un ordre de codage: Tester les fonctionnalités les plus importantes se rapportant aux Users Story principales.

Nous avons donc commencé par le User Story 1, étant la plus importante (Envoi de la fiche médicale à la base de données).

Pour ce test d'intégration 


# Tests unitaires : Bilan

## Calculer l'âge

Calculer l'âge que l'enfant avait en début d'année patro : 

![image](https://user-images.githubusercontent.com/71380249/170506004-a64238bc-49b4-49ff-8e64-f9b962af00fc.png)

Pour ce test, nous effectuons un calcul de l'âge qu'avait l'enfant en début d'année patro sur base de ce que rentre l'utilisateur sur le formulaire.

Input | Output
--- | ---
2005-08-09 | 16
2015-01-11 | 6

![image](https://user-images.githubusercontent.com/71380249/170505653-2a8aa4ba-36ff-462b-b6cb-8436b594569e.png)

## Assigner un groupe

Assigner un id de groupe à l'enfant sur base de son âge en début d'année patro : 

![image](https://user-images.githubusercontent.com/71380249/170506059-a25d0802-29fa-42c7-ad3c-690eb23af948.png)

Pour ce test, nous créons un id_groupe sur base de l'âge que nous a renvoyé la fonction CalculerAge()

Input | Output
--- | ---
16 | id_groupe = 4
6 | id_groupe = 0

![image](https://user-images.githubusercontent.com/71380249/170506614-4527984f-10cb-4bc6-85d7-33797d72d3fc.png)

![image](https://user-images.githubusercontent.com/71380249/170506764-8eb6f5d3-05f7-42e3-b9cb-6895d9f6f7ff.png)

[A indiquer : 
- le nombre de test, 
- la méthodologie pour le choix des valeurs d'input, 
- les tableaux input/output utilisés pour construire les tests 
- si possible la couverture des tests concernés.  
- Le lien vers le code des tests en question
]

# Tests d'intégration : Bilan 

### Intégration : backend et database avec jest

## Le test "staff.test.js" : 
- Ce fichier de test teste :

1) que l'adresse email soit bien une adresse email valide, avec un @ et un nom de domaine après le '.'

![test email](https://user-images.githubusercontent.com/64102236/169709854-c84454e7-b7e7-49e1-9fc7-b5fe8fa5ad9e.png)

Pour se faire, nous avons utilisé la librairie rejexEmail qui analyse la string placée en paramètre et nous informe si la string est un email ou non (avec les conditions sitées plus haut.)


2) que nous parvenons bien à nous connecter à la base de données sur base d'une adresse email possédant un compte et avec son mot de passe s'y rapportant. 

Requête pour la route `POST api/staff/fiches` : 

On désire ajouter une fiche médicale complétée sur la base de données : 

![test account](https://user-images.githubusercontent.com/64102236/169794580-0cc12cd1-6346-4881-8d2f-a921c9787ff2.png)


Paramètres envoyés : 

![fiches médicales](https://user-images.githubusercontent.com/64102236/169794818-d56e6559-be76-4cfb-8c8d-785a479102f1.png)

Si le test passe : Ceci est affiché en console : 

![test account res](https://user-images.githubusercontent.com/64102236/169795334-8242c404-b822-4220-910c-35ca870a6cc5.png)

3) Test de connection à un compte (email et password dans la base de données)

![test de connection](https://user-images.githubusercontent.com/64102236/169797284-8366b075-64ef-4d75-8b02-cd048d6075ea.png)

Dans le premier test, nous envoyer l'adresse email avec le mot de passe correspondant : on s'attend donc a recevoir un status 200 (Requête réussie)

Dans le second cas, nous utilisons une adresse email qui n'est pas enregistrée dans la base de données, on s'attend donc a recevoir un status 401 (Unauthorized)

![resp auth](https://user-images.githubusercontent.com/64102236/169797872-05e22391-f5b0-4da7-a46d-e1413c619a7d.png)

4) Connection réussi à la base de données : 

![connection a la db test](https://user-images.githubusercontent.com/64102236/169798333-dfc9898f-e60d-4f44-b639-daca6c2d183f.png)

Dans ce test ci, nous essayons de voir si avec les identifiants placer dans l'url menant à la base de données, nous avons un accès autorisé à cette dernière.

![test result db connection](https://user-images.githubusercontent.com/64102236/169798583-9f4943d7-938b-4822-8056-57af6da9f599.png)

### Intégration : backend et database avec Postman

1) Récupérer les informations de toutes les fiches médicales présentes sur la DB :  

Pour ce test, nous effectuons une requête GET à l'URL backend suivant : http://127.0.0.1:3000/api/staff/fiches et nous vérifions le statut et le contenu de la réponse. 

![image](https://user-images.githubusercontent.com/75644069/170494692-850c0645-ca6a-417d-b93f-7af4dec34bcf.png)

![image](https://user-images.githubusercontent.com/75644069/170494775-4c653a76-aa40-4c15-9e17-d39fca321a1a.png)

![image](https://user-images.githubusercontent.com/75644069/170494669-343e7f73-d88a-4701-9495-f80e63fd9613.png)

2) Récupérer les informations de tous les user présents sur la DB :

Pour ce test, nous effectuons une requête GET à l'URL backend suivant : http://127.0.0.1:3000/api/staff/fiches et nous vérifions le statut et le contenu de la réponse. 

![image](https://user-images.githubusercontent.com/75644069/170495182-8f342cbd-3143-4086-b471-fe8318429c59.png)

![image](https://user-images.githubusercontent.com/75644069/170495210-c04c7721-a4bf-44aa-ae6f-24238362dbc0.png)

3) Changer le statuts du champs payer dans la DB : 

Pour ce test, nous effectuons une requête GET à l'URL backend suivant : http://localhost:3000/api/gestion/users afin de récupérer les informations sur les User stockées sur la DB. Ensuite, nous vérifions la valeur du champs payer et le statut de la réponse.

![image](https://user-images.githubusercontent.com/75644069/170495600-1648a8d3-1e0a-4828-859b-e6a313ab765f.png)

4) Inscrire un user sur la DB : 

Pour ce test, nous effectuons une requête GET à l'URL backend suivant : http://localhost:3000/api/gestion/users afin de récupérer les informations sur les User stockées sur la DB. Ensuite, nous vérifions la valeur du champs email du dernier user rentré sur la DB et le statut de la réponse.

![image](https://user-images.githubusercontent.com/75644069/170496597-76baaa7b-cfca-4513-b86f-d861d10695e3.png)

5) Se connecter en tant que user : 

Pour ce test, nous effectuons une requête GET à l'URL backend suivant : http://localhost:3000/api/gestion/users afin de récupérer les informations sur les User stockées sur la DB. Ensuite, nous vérifions la valeur du champs email sur la DB et le statut de la réponse.

![image](https://user-images.githubusercontent.com/75644069/170497207-4c1e2a59-e1a2-4865-a89b-55f5e1f750e1.png)

6) Récupérer les fiches médicales sur base d'une maladie/allergie : 

Pour ce test, nous effectuons un requête GET à l'URL suivante : http://localhost:3000/api/staff/fiches?(param)=true afin de récupérer les informations sur les fiches ayant une maladie/allergie(param) donnée. Ensuite, nous vérifions si les fiches récupérées présentent bien le paramètre donné.

![image](https://user-images.githubusercontent.com/71380249/170501967-6c1163d3-5034-4330-bd7f-9f2c4f43893b.png)

7) Récupérer les fiches médicales sur base d'une recherche : 

Pour ce test, nous effectuons un requête GET à l'URL suivante : http://localhost:3000/api/staff/fiches?recherche=(param) afin de récupérer les informations sur les fiches ayant le nom ou le prénom contenant la recherche. Ensuite, nous vérifions si les fiches récupérées présentent bien la recherche donnée.

![image](https://user-images.githubusercontent.com/71380249/170503034-4855cdef-a2d3-4cfc-a16f-d6cf7c5197e4.png)

8) Récupérer les fiches médicales sur base d'une recherche et d'une maladie/allergie : 

Pour ce test, nous effectuons un requête GET à l'URL suivante : http://localhost:3000/api/staff/fiches?recherche=(param1)&(param2)=true afin de récupérer les informations sur les fiches ayant le nom ou le prénom contenant la recherche et une maladie/allergie(param2) donnée. Ensuite, nous vérifions si les fiches récupérées présentent bien la recherche et la maladie/allergie donnée.

![image](https://user-images.githubusercontent.com/71380249/170503123-038fb1eb-50f1-4faf-bb3e-afe10b265683.png)

## Tests end-to-end : Bilan 

End to end : frontend backend

## Bilan général des tests

[Analyse de la qualité de la validation du projet]

# Tests individuels

## Logan Carlier

Afin de réaliser mes tests, je les ai découper en étape : 

Le premier test consiste en la vérification de l'adresse email. 

Ce test est relativement basique. Je l'ai implémenté afin de tester Jest, comprendre l'outil afin de trouver comment l'utiliser. Une fois ce dernier fait, je me suis lancé dans celui de la connexion à la base de données, étant la base du projet (Tout découle de cette connexion)

Grâce à l'outil `mongoose`, cette implémentation fut très facile à réalisée. Le code produit est la même que celui fournit pour l'implémentation de cette dernière.

Le troisième test que j'ai implémenté est celui de l'authentification d'un utilisateur sur la base de données. En effet, pour ce test ci, on s'attends à avoir un statu de réponse http, et c'est dans ce cadre la qu'intervient la librairie `supertest`

La rédaction d'un teste ne divers pas, juste le code à exécuter n'est pas le même : nous utilisons les outils proposés pas supertest afin de pouvoir faire des requêtes de test.

Le test concernant la User Story 1 me semblait important, c'est la base du projet et est élémentaire d'être testée. Pour ce faire, il suffit de créer une fiche médicale d'un enfant, et de constater si le valeur de retour http est bien 201 (contenu crée) comme on s'attend a recevoir lors de la création d'un élément.

## Louis

Je me suis occupé à tester de nombreuses routes backend de l'api. J'ai testé les routes suivantes : 

* Get /api/staff/fiches
* Get /api/gestion/users
* Post /api/gestion/update
* Post /api/auth/signup
* Post /api/auth/login

### Get /api/staff/fiches : 
| input | output |
| --- | --- |
| none | ![image](https://user-images.githubusercontent.com/75644069/170499261-d1851c2c-b9a7-4526-8a39-818eda6531a7.png) |

### Get /api/gestion/users : 

| input | output |
| --- | --- |
| none | ![image](https://user-images.githubusercontent.com/75644069/170499466-1f9d1c48-b031-4b1e-bb08-f0dbffbeac4b.png)|

### Post /api/gestion/update : 

| input | output |
| --- | --- |
| ![image](https://user-images.githubusercontent.com/75644069/170499796-c68ab1cb-6b47-4728-9977-880511910792.png) | ![image](https://user-images.githubusercontent.com/75644069/170499857-f19cd6f8-db16-4f0b-bd3b-8ae992fe5047.png)|

### Post /api/auth/signup : 

| input | output |
| --- | --- |
| ![image](https://user-images.githubusercontent.com/75644069/170500036-0ecbeeb3-d39b-41c8-8722-6946dbc45b4b.png)| ![image](https://user-images.githubusercontent.com/75644069/170500083-0c9ebcf6-0808-48dd-9dfe-2692cf1d8b1c.png)|

### Post /api/auth/login : 

| input | output |
| --- | --- |
| ![image](https://user-images.githubusercontent.com/75644069/170500242-f5d10aad-42c0-4849-a644-2dee7254a67a.png)| ![image](https://user-images.githubusercontent.com/75644069/170500286-74761e72-69e3-4034-8e42-4fda473f557b.png)|

[Lien vers le code de test produit par l'étudiant]
[Tableau de valeurs input/output utilisés pour chaque test]

## Mathieu

Je me suis occupé de tester des routes backend et des fonctions importantes : 

* Get /api/staff/fiches?(maladie/allergie)=true
* Get /api/staff/fiches?recherche=(param)
* Get /api/staff/fiches?recherche=(param)&(maladie/allergie)=true
* Fonction calculerAge()
* Fonction creerId()

Pour les tests des routes, je me suis servi de Postman qui me permet de faire des requêtes sur l'API + DB et permet aussi de faire des tests sur base de la réponse : 

### Get /api/staff/fiches?(maladie/allergie)=true

Input | Output
--- | ---
somnambulisme=true | ![image](https://user-images.githubusercontent.com/71380249/170508228-15dcea9e-6513-4314-91d2-b5f27da3860f.png)

### Get /api/staff/fiches?recherche=(param)

Input | Output
--- | ---
recherche=test | ![image](https://user-images.githubusercontent.com/71380249/170508510-f79a60b3-44fc-49f5-a2f5-dbe3e833fae4.png)

### Get /api/staff/fiches?recherche=(param)&(maladie/allergie)=true

Input | Output
--- | ---
recherche=test&insomnie=true | ![image](https://user-images.githubusercontent.com/71380249/170508819-2b03d696-2b1c-448f-9a53-2136ea5cfd80.png)

Pour les tests des fonctions je me suis servi de la librairie `supertest` qui offre des fonctionnalités de test

* Fonction [calculerAge()](https://github.com/burgersnake11/Dev-Web-2022/wiki/Tests-de-l'application#calculer-l%C3%A2ge) 
* Fonction [creerId()](https://github.com/burgersnake11/Dev-Web-2022/wiki/Tests-de-l'application#calculer-l%C3%A2ge)