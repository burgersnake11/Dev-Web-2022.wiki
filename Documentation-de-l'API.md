Cette page reprendra l'ensemble des endpoints publiés par votre API.  Par souci de clarté, organisez cette page : 
- En commençant par un résumé des ressources, avec un lien vers la section correspondante
- Ensuite, pour chaque ressource de votre API, 5 éléments doivent être fournis : 
  - Une description de la ressource (ex : la ressource est un produit proposé par le commerce en ligne)
  - Les endpoints liés à cette ressource et les méthodes accessibles 
      Ex : GET /products/<id> => Fournit les informations spécifiques au produit avec l'ID indiqué
  - Pour chaque endpoint, les paramètres éventuellement disponibles pour préciser la requête
  - Un exemple de requête (Méthode + URL, ou encore, la ligne de commande Curl qui permet de tester le endpoint)
  - Un exemple de réponse (Par ex. l'objet JSON renvoyé par le serveur)

Voir par exemple l'[API Github (ici, la partie concernant les issues)](https://docs.github.com/en/rest/reference/issues#create-an-issue) 

N'hésitez pas à faire le lien entre votre documentation et vos tests sur Postman.  

## Permet l'inscription et la connexion des utilisateurs
* /user/signup
 > * post : enregistre sur la DB un nouveau compte

Requète : POST

Url : http://127.0.0.1:3000/api/user/signup

* /user/login

Requète : POST 

Url : http://127.0.0.1:3000/api/user/signup

 > * post : compare les informations rentrées avec celles présentes sur la DB pour permettre la connexion

## Permet la gestion des fiches médicales ( enregistrement sur la DB et affichage)

* /staff/fiches

Requète : POST

URL : http://127.0.0.1:3000/api/user/login


 > * post : enregistre les informations du formulaire rempli sur la DB

Requète : POST

Url : http://127.0.0.1:3000/api/staff/fiches

 > * get : permet l'affichage et le filtrage des informations des enfants présents sur la DB

Requète : 

Get URL : http://127.0.0.1:3000/api/staff/fiches

Réponse :
```
{
"_id": "626143f5c0944734414e2ffa",
"nom_enfant": "Carlier",
"prenom_enfant": "Logan",
"adresse_enfant": "Ici",
"ddn_enfant": "1999-09-06T00:00:00.000Z",
"numero_registre_enfant": "1234",
"facebook_autorisation": true,"nom_resp_1": "T",
"adresse_resp_1": "T",
"tel_resp_1": 1234,
"email_resp_1": "T",
"nom_resp_2": "T",
"adresse_resp_2": "T",
"tel_resp_2": 1234,
"email_resp_2": "T",
"tel_urgence": 1234,
"tetanos": "2022-04-21T00:00:00.000Z",
"groupe_sanguin": "T",
"protection_nuit": false,
"peur_nuit": true,
"appareil_dentaire": false,
"appareil_auditif": false,
"diabete": false,
"maladie_cardiaque": false,
"affection_peau": true,
"somnambulisme": false,
"insomnie": false,
"incontinence": false,
"eczema": false,
"asthme": true,
"sinusite": false,
"bronchite": false,
"saignement_nez": false,
"maux_tete": false,
"maux_ventre": false,
"constipation": false,
"diarrhee": false,
"vomissements": false,
"mal_route": false,
"acariens": true,
"pollen": false,
"soleil": false,
"maquillage": true,
"savon": false,
"poils_animaux": false,
"allergie_supplementaire": "T",
"sais_nager": "Pas du tout",
"sport_difficile": "T",
"remarque_supplementaire": "T",
"__v": 0,
"id_groupe": 1,
"payer": true
}
```
* /staff/paiement
 > * post : change la valeur de "Payer" dans la DB

Requète : POST

URL : http://127.0.0.1:3000/api/staff/paiement

## Permet la gestion des comptes (changement de status et affichage)

* /gestion/user
 > * get : permet l'affichage des comptes ainsi que la recherche d'un compte précis

Requète : GET 

Url : http://127.0.0.1:3000/api/gestion/users

Réponse : 

```
{
"_id": "627fa825e1d44d6d81b92299",
"nom": "Carlier",
"prenom": "Logan",
"email": "lgc.carlier@gmail.com",
"password": "$2b$10$9sEyLwmwOJLKIBWDxq1Fi.KSl74ZE67S2EjZexLNSirfsrXK/3BKK",
"status": "Trésorier",
"__v": 0
}
```
* /gestion/update
 > * post : permet le changement de la valeur de "status" sur la DB

Requète : POST 

URL : http://127.0.0.1:3000/api/gestion/update



