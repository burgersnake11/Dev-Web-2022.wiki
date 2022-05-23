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

## Permet l'inscription  des utilisateurs
#### 1) post : enregistre sur la DB un nouveau compte (inscription) 
 > * /user/signup

Requête : POST /user/signup

Url : http://127.0.0.1:3000/api/user/signup
##### Frontend : 
``` js               
axios
     .post("http://localhost:3000/api/auth/signup", user)
     .then((response) => {
     let id_parent = response.data.userId
     if (response.status == 201) {
     this.$router.push('/formulaire'); 
     }
})
```
``` js
curl --location --request POST 'http://127.0.0.1:3000/api/auth/signup' \
--header 'Content-Type: application/json' \
--data-raw '{
    "nom": "test",
    "prenom" : "test",
    "email": "test@test.com",
    "password": "test",
    "status": "Utilisateur"
}'
```
Réponse :  
* "Utilisateur créé"
* Status: 200 OK

#### 2) post : compare les informations rentrées avec celles de la DB pour permettre la connexion
> * /user/login

Requête : POST /user/login

URL : http://127.0.0.1:3000/api/user/login
##### Frontend : 
``` js
axios
     .post("http://127.0.0.1:3000/api/auth/login", user)
     .then((response) => {
          let id_parent = response.data.userId;
          let status = response.data.status;
          if (response.status == 200) {
             this.$router.push({
                  name: 'compte',
         })
    }
})
```
``` js
curl --location --request POST 'http://127.0.0.1:3000/api/auth/login' \
--header 'Content-Type: application/json' \
--data-raw '{
    "nom": "test",
    "prenom" : "test",
    "email": "test",
    "password": "test",
    "status": "Utilisateur"
}'
```

Réponse : 
* En cas de bon fonctionnement : "Connexion réussie"
* Dans le cas d'un mauvais email rentré : "Utilisateur non trouvé"
* Dans le cas d'un mauvais mot de passe rentré : "Mot de passe incorrect" 
* Status: 200 OK
* Status: 404 Not Found
## Permet la gestion des fiches médicales ( enregistrement sur la DB et affichage)

#### 3) post : enregistre les informations du formulaire rempli sur la DB
> * /staff/fiches

Requète : POST /staff/fiches

Paramètres : 
Name | Type| Se trouve dans| Obligatoire ou pas | Description|
---|---|---|---|---|
"nom_enfant" | string | body | obligatoire| Contient le nom de l'enfant
"prenom_enfant" | string | body | obligatoire| Contient le prénom de l'enfant
"adresse_enfant" | string | body | obligatoire| Contient l'adresse de l'enfant
"ddn_enfant" | date  | body | obligatoire| Contient la date de naissance de l'enfant
"numero_registre_enfant" | number | body | obligatoire| Contient le numéro de registre de l'enfant
"facebook_autorisation" | boolean | body | obligatoire| Contient un booléen indiquant l'approbation concernant la publication de photo sur facebook
"nom_resp_1" | string | body | Obligatoire| Contient le nom du premier responsable
"adresse_resp_1" | string | body | Obligatoire| Contient l'adresse du premier responsable 
"tel_resp_1" | number | body | obligatoire |Contient le numéro de téléphone du premier responsable
"email_resp_1" | string | body | obligatoire |Contient l'email du premier responsable
"nom_resp_2" | string | body | pas obligatoire |Contient le nom du deuxième responsable
"adresse_resp_2" | string | body| pas obligatoire |Contient l'adresse du deuxième responsable
"tel_resp_2" | number | body | pas  obligatoire | Contient le numéro de téléphone du deuxième responsable
"email_resp_2" | string | body | pas  obligatoire |Contient l'émail du du deuxième responsable
"tel_urgence" | number | body | obligatoire | Contient le numéro de téléphone d'urgence
"tetanos" | boolean | body |  obligatoire | Contient un booléen indiquant si l'enfant s le tétanos ou non
"groupe_sanguin" | boolean | body | obligatoire | Contient un string indiquant le groupe sanguin de l'enfant
"protection_nuit" | boolean | body | obligatoire | Contient un booléen indiquant si l'enfant porte des protections de nuit ou non
"peur_nuit" | boolean | body | obligatoire | Contient un booléen indiquant si l'enfant a peur la nuit ou non
"appareil_dentaire" | boolean | body | obligatoire | Contient un booléen indiquant si l'enfant porte un appareil dentaire ou non
"appareil_auditif" | boolean | body | obligatoire | Contient un booléen indiquant si l'enfant porte un appareil auditif ou non
"diabete" | boolean | body | obligatoire | Contient un booléen indiquant si l'enfant s le diabète ou non
"maladie_cardiaque" | boolean | body | obligatoire | Contient un booléen indiquant si l'enfant a une maladie cardiaque ou non
"affection_peau" | boolean | body | obligatoire | Contient un booléen indiquant si l'enfant a une affection de la peau ou non
"somnambulisme" | boolean | body | obligatoire | Contient un booléen indiquant si l'enfant est atteint de somnambulisme ou non
"insomnie" | boolean | body | obligatoire | Contient un booléen indiquant si l'enfant a de l'insomnie ou non
"incontinence" | boolean | body | obligatoire | Contient un booléen indiquant si l'enfant a des incontinence ou non
"eczema" | boolean | body | obligatoire | Contient un booléen indiquant si l'enfant a de l'eczema ou non
"asthme" | boolean | body | obligatoire | Contient un booléen indiquant si l'enfant a de l'asthme ou non
"sinusite" | boolean | body | obligatoire | Contient un booléen indiquant si l'enfant a des sinusites ou non
"bronchite" | boolean | body | obligatoire | Contient un booléen indiquant si l'enfant a des bronchites ou non
"saignement_nez" | boolean | body | obligatoire | Contient un booléen indiquant si l'enfant a des saignements de nez ou non
"maux_tete" | boolean | body | obligatoire | Contient un booléen indiquant si l'enfant à des maux de tête ou non
"maux_ventre" | boolean | body | obligatoire | Contient un booléen indiquant si l'enfant à des maux de ventre ou non
"constipation" | boolean | body | obligatoire | Contient un booléen indiquant si l'enfant a des constipation ou non
"diarrhee" | boolean | body | obligatoire | Contient un booléen indiquant si l'enfant a des diarrhée ou non
"vomissements" | boolean  | body | obligatoire | Contient un booléen indiquant si l'enfant a des vomissements ou non
"mal_route" | boolean | body | obligatoire | Contient un booléen indiquant si l'enfant a la mal de route ou non
"acariens" | boolean | body | obligatoire | Contient un booléen indiquant si l'enfant a des acariens ou non
"pollen" | boolean | body |  obligatoire | Contient un booléen indiquant si l'enfant est allergique au pollen ou non
"soleil" | boolean | body  | obligatoire | Contient un booléen indiquant si l'enfant est allergique au soleil ou non
"maquillage" | boolean | body | obligatoire | Contient un booléen indiquant si l'enfant est allergique au maquillage ou non
"savon" | boolean | body | obligatoire | Contient un booléen indiquant si l'enfant est allergique au savon ou non
"poils_animaux" | boolean | body | obligatoire | Contient un booléen indiquant si l'enfant est allergique au poils d'animaux non
"allergie_supplementaire" | boolean  | body | obligatoire | Contient un booléen indiquant si l'enfant a des allergies supplémentaires ou non
"sais_nager" | string | body | obligatoire | Contient un string indiquant si le niveau de nage de l'enfant
"sport_difficile" | boolean | body | obligatoire | Contient un booléen indiquant si l'enfant à le tétanos ou non
"remarque_supplementaire" | string | body | obligatoire | Contient un string indiquant s'il y a des remarques supplémentaires
"id_groupe" | number | body | obligatoire | Contient l'id du groupe de l'enfant
"payer" | boolean | body | obligatoire | Contient un booléen indiquant si l'enfant a payé l'affiliation au patro ou non
"id_parent" | string | body | obligatoire | Contient l'id du compte parent auquel il est relié

Url : http://127.0.0.1:3000/api/staff/fiches

##### Frontend : 
``` js  
axios
     .post("http://localhost:3000/api/staff/fiches", item)
     .then((res) => {
     if(res.status == 201){
          this.$router.push({
              name :'compte',
              params : {'id_parent' : id_parent, 'status' : status}
            })
     }
})
```
``` js 
curl --location --request POST 'http://localhost:3000/api/staff/fiches' \
--header 'Content-Type: application/json' \
--data-raw '{
    "_id": "4",
    "nom_enfant": "test_créer_fiches",
    "prenom_enfant": "test",
    "adresse_enfant": "test",
    "ddn_enfant": "1999-09-06T00:00:00.000Z",
    "numero_registre_enfant": "1234",
    "facebook_autorisation": true,
    "nom_resp_1": "T",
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
    "payer": true,
    "id_parent" : 121346
  }'
```
Réponse : 
* "Enfant créé"
* Status: 200 OK

#### 4) get : permet l'affichage et le filtrage des informations des enfants présents sur la DB

> * /staff/fiches

Requète : get /staff/fiches

Paramètres :
 Name | Type| Se trouve dans| Description|
---|---|---|---|
"nom_de_la_maladie_choisie" | booléan | query| le paramètre prend le nom de la maladie sur laquelle filtrer la db
"nom_de_l'allergie_choisie" | booléan | query| le paramètre prend le nom de l'allergie sur laquelle filtrer la db
"recherche" | string | query | le paramètre est un string correspondant à la valeur rentrée dans la barre de recherche

Url : http://127.0.0.1:3000/api/staff/fiches

##### Frontend : 

``` js 
axios
        .get('http://localhost:3000/api/staff/fiches')
        .then((response) => {
            this.content = response.data;
```
``` js 
curl --location --request GET 'http://127.0.0.1:3000/api/staff/fiches'
```
Réponse :
``` json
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
* Status: 200 OK
#### 5) post : change la valeur de "Payer" dans la DB

> * /staff/paiement

Requète : POST /staff/paiement

URL : http://127.0.0.1:3000/api/staff/paiement

##### Frontend : 

``` js
axios
     .post("http://localhost:3000/api/staff/paiement", editedItem);
},
``` 
``` js
curl --location --request POST 'http://localhost:3000/api/staff/paiement' \
--header 'Content-Type: application/json' \
--data-raw '{
    "id": "628b5fe075fc0c96123d7976",
    "payer" : true
}
```

Réponse : 
* "Statut du paiment changé"
* Status: 200 OK
* Status: 404 Not Found
## Permet la gestion des comptes (changement de status et affichage)

 #### 6) get : permet l'affichage des comptes ainsi que la recherche d'un compte précis

> * /gestion/user

Requète : GET /gestion/user

Url : http://127.0.0.1:3000/api/gestion/users
Paramètre : 
Name | Type| Se trouve dans| Description|
---|---|---|---|
"recherche" | string | query | le paramètre est un string correspondant à la valeur rentrée dans la barre de recherche

##### Frontend : 
```` js
        axios
        .get('http://localhost:3000/api/gestion/users')
        .then((response) => {
            this.content = response.data;
            for (let i in this.content){
                let j={
                    nom : this.content[i].nom,
                    prenom : this.content[i].prenom,
                    email: this.content[i].email,
                    status: this.content[i].status,
                }
                this.comptes.push(j)
            }
        });
````
```` js
curl --location --request GET 'http://localhost:3000/api/gestion/users?Recherche=string&Filtre=string' \
````
Réponse : 

``` json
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
* Status: 200 OK
 #### 7) post : permet le changement de la valeur de "status" sur la DB

> * /gestion/update

Requète : POST /gestion/update

URL : http://127.0.0.1:3000/api/gestion/update

##### Frontend : 
```` js
axios
     .post("http://localhost:3000/api/gestion/update", compte_json);
````
```` js
curl --location --request POST 'http://localhost:3000/api/gestion/update' \
--header 'Content-Type: application/json' \
--data-raw '{
    "email":"lgc.carlier@gmail.com",
    "status":"Admin"
}'
````
Réponse : 
* "Utilisateur modifié !"
* Status: 200 OK
* Status: 404 Not Found

