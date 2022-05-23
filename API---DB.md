# API

Pour la communication entre le backend et le frontend, nous utilisons axios.
Axios est une bibliothèque JavaScript fonctionnant comme un client HTTP. Elle permet de communiquer avec des API en utilisant des requêtes. Comme avec les autres clients HTTP, il est possible de créer des requêtes avec la méthode POST.


La structure du code est le suivant :

`test

hg

gnng

gng
`

`axios({

    method: 'post',

    url: 'url',

    data: mesDonnees

})

.then(function (reponse) {

    //On traite la suite une fois la réponse obtenue 

    console.log(reponse);

})

.catch(function (erreur) {

    //On traite ici les erreurs éventuellement survenues
    console.log(erreur);

});
`


[source](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#api)

[Lien vers la liste des endpoints documentés](https://github.com/burgersnake11/Dev-Web-2022/wiki/Documentation-de-l'API)

# Base de données : MongoDB

## 1. Justification du choix 

Il existe plusieurs types de base de données (relationnelles, orientées objet, distribuées, ...), chacune ayant ses avantages comme ses inconvénients.
Nous avons opté pour MongoDB étant donné qu'on va travailler pour ce projet avec le MEVN (MongoDb, Express, VueJS et NodeJS). L'utilisation du MEVN est pratique car il regroupe des technologies créées pour fonctionner entre elle ce qui facilite leur utilisation.

Le petit texte suivant regroupe les avantages d'une base de données SQL (MySQL) et d'une base de données noSQL (MongoDB)
SQL signifie "Structured Query Langage", ce qui signifie que des liens sont présent au sein de la base de données. [2](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-2-)

MongoDB est une base de données NoSQL, dans laquelle les données sont stockées sous un format JSON-like, contrairement à MySQL pour lequel les données sont des tables avec colonnes, pour mieux structurer les informations. [4](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-4-)


![280375412_1677223499315544_338974770451795935_n](https://user-images.githubusercontent.com/64102236/168484295-6b6f1363-fb14-4eb8-a824-b13aeca3bfbd.png)
[Source de l'image](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-4-)

MongoDB possède une bonne communauté, ce qui permet de le rendre super facile à utiliser grâce aux nombreux forums et à la grande documentation disponible. (Comme pour MySQL). [5](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-5-)

Ce graphe représente l'évolution de la popularité de MySQL et MongoDB au court du temps :

![280476057_513087003930591_381139629848818019_n](https://user-images.githubusercontent.com/64102236/168482428-6559d3a9-64b9-4a91-a8e2-5b2294c4950a.png)
[Source de l'image](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-5-)

Le support MongoDB est efficace. La base de données évolue super rapidement. [1](https://analyticsinsights.io/mongodb-avantages-inconvenients/)

Comme pour MySQL, MongoDB est gratuit ainsi que Multiplateforme. L'un de ses avantages et la réplication facile des documents, ainsi que du sharding (partionnement de la base de données). Le déploiement de la base de données est également fournit par MongoDB, contrairement à MySQL où le déploiement se fait manuellement 

![280375412_1677223499315544_338974770451795935_n](https://user-images.githubusercontent.com/64102236/168483106-b139857b-26ea-4298-b34c-9017882bd9b8.png)
[Source de l'image](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-4-)


Vu le petit projet qu'il nous est demander, nous avons opté pour MongoDB. N'ayant pas beaucoup de relation à faire, MongoDB est plus simple d'implémentation et plus facile à apprendre, la ou MySQL avec tout son système de clé est fort complexe pour le petit travail qu'il nous est demandé.


Explication de la base de données :

Dans MongoDB, nous avons créé 2 collections : une 'user' et une 'fiche'.

![dbmongocollectionb](https://user-images.githubusercontent.com/64102236/168497260-78224577-1955-47dc-a697-d61d6308c53c.png)


La collection 'user' regroupe toute les informations des comptes parents, tel que : nom, prénom, email, mot de passe, status et leur idparent propre à leur compte. Ce sont les uniques champs requis pour cette collection.

![280451366_786949035604599_9080783345763406362_n](https://user-images.githubusercontent.com/64102236/168497284-be38dd82-8fa1-42d3-a49e-ee5b2f2fa3d0.png)


La collection 'fiche' regroupe toute les fiches médicales des enfants. Cette dernière est le coeur du projet. Sur cette fiche, nous retrouvons toutes les informations du formulaire ainsi que des infos bonus, tel que l'idparents afin de pouvoir faire le lien entre les fiches médicales et les comptes parent les ayant inscris. Nous retrouvons également un booléan indiquant si l'affiliation de l'enfant a été payée ou non, ainsi que son idgroupe, qui représente ton équipe au sein du mouvement de jeunesse

![280954204_976029736232204_5527013044849546002_n](https://user-images.githubusercontent.com/64102236/168497273-b503300d-9cf6-49ba-9c5a-3603377c7445.png)

![280481701_370684751754209_8462580639380161888_n](https://user-images.githubusercontent.com/64102236/168497277-65637b22-0187-49d5-bf4d-7320b6243790.png)