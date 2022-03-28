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

Choix de la technologie : 

Nous utilisons l'API fournit par FastAPI : OpenAPI. Cette dernière est par défaut avec FastAPI.

Elle possède de nombreux avantages, mais le plus grand de tous est sa documentation. Elle assure également une meilleure coordination de développement entre le backend et le frontend

différents endpoint:

* / 

Page d'accueil du site

* /inscriptions 

Page sur laquelle on arrive afin de se créer un compte parent

* /connexion 

Page sur laquelle un utilisateur arrive pour se connecter à sa session

* /compte/{id}

Page sur laquelle arrive l'utilisateur une fois sa session ouverte

* /compte/{id}/formulaire

Page sur laquelle l'utilisateur peut inscrire un nouvel enfant

* /compte/{id}/fiche_médicale

Page uniquement autorisée aux animateurs (sur base de leur adresse email). Sur cette dernière, ils peuvent consulter les fiches médicales des enfants inscris

* /compte/{id}/fiche_médicale/filter=param1&filter=param2

Page uniquement autorisée aux animateurs (sur base de leur adresse email). Sur cette dernière, ils peuvent consulter les fiches médicales des enfants inscris, ainsi que filtrés les résultats par rapport à des critères.

* /blog

Page permettant l'accès à un blog 