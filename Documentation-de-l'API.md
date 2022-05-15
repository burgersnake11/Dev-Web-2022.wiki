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


* /user/signup
 > * post : enregistre sur la DB un nouveau compte
 > * get : 
* /user/login
 > * post : compare les informations rentrées avec celles présentes sur la DB pour permettre la connexion
* /staff/fiches
 > * post : permet l'affichage et le filtrage des informations des enfants présents sur la DB
 > * get : enregistre les informations du formulaire rempli sur la DB
* /staff/paiement
 > * post : change la valeur de "Payer" dans la DB
* /gestion/user
 > * get : permet l'affichage des comptes ainsi que la recherche d'un compte précis
* /gestion/update
 > * post : permet le changement de la valeur de "status" sur la DB



différents endpoint:

* / 

Page d'accueil du site

* /api/blog

Page de blog du site, permet d'afficher tout les blogs disponibles

* /api/blog/creer

Page de blog du site, permet de créer des blogs 


* /api/blog/staff

page sur laquelle on retrouve toute les informations concernant le staff du mouvement de jeunesse

* /uniforme

page sur laquelle on retrouve toute les informations concernant l'uniforme du mouvement de jeunesse


* /informations

page sur laquelle on retrouve toute les informations concernant le mouvement de jeunesse (adresse, horaire, prix, contact)

* /api/compte

page sur laquelle on se crée un compte parent ou animateur (en fonction des emails autorisé par les admins du site) et ou l'on peut se connecter à son compte

* /api/compte/:id

page sur laquelle on arrive une fois connecté

* /api/compte/:id/formulaire

page sur laquelle on arrive une fois connecté et que l'on souhaite inscrire son enfant 

* /api/staff/fiches

page sur laquelle on arrive et que l'on voit les enfants que l'on a inscrit en tant que parent ou tous les enfants pour les comptes animateurs

* /api/staff/fiches/:filter

page sur laquelle on arrive en tant qu'animateur et que l'on a les fiches filtrées en fonction de ce que l'on souhaitait


