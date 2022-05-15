# Architecture 

![image](https://user-images.githubusercontent.com/75644069/165062015-7c9a1e32-5794-4821-9bb2-b4378e2d464f.png)

[Source](https://monday.com/blog/project-management/application-software/)

L'utilisateur va interargir avec le site via les technologies frontend suivantes : une page HTML gérées grâce à VueJS et dont le design est géré par CSS. Les Request faites par l'utilisateur sont gérées par les technologies backend suivantes : fastApi va faire le lien entre les requêtes, la DB et l'Api (Starlette). 

# Backend

## 1. Justification du choix 

NodeJs permet l’exécution de javascript coté serveur. C’est un environnement de bas niveau. C’est un langage relativement facile à apprendre et qui a l’avantage d’être en Javascript tout comme notre Frontend qui est du vueJs. On va donc travailler avec des technologies adaptées pour fonctionner ensemble, on travaillera avec MEVN (MongoDB, Express, VueJS et NodeJS).  NodeJs est un langage rapide adapté à toutes les bases de données. Nous avions d’abord essayé l’utilisation de fastapi pour notre framework backend, cependant l’utilisation de ce dernier s’est révélée trop compliquée. En effet, nous n’avons pas réussi à faire le lien entre le backend et le frontend malgré de nombreuses heures de travail. 

NodeJS | Django| Flask| FastAPI 
--- | --- | --- | --- 
Flexible et extrêmement modulable | idéal pour des gros sites | Permet de réaliser de petits sites sans trop de code | "évolution" de Flask
asynchrone | logiciels encombrant => Plus lent| Fonctionnement assez lent | Peu de dépendances externes 
Même langage que le frontend | Besoin de vérifier la compatibilité des versions des modules| Problème au niveau de la sécurité (utilisation de modules tiers) | Hyper facile de créer une API
Plutôt simple | ORM plus vieille que sqlalchemy => plus lent| Traite chaque demande à tour de rôle => plus lent | Construit en ASGI
/ | / | Aucune validation des données | Utilisation de l'API rapide grâce à pydantic
/ | / | / | Documentation autogénérée
/ | / | / | Utilise Uvicorn (implémentation ASGI)
/ | / | / | Possède un système de validation des données
Source [6](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-1--1), Source [7](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#artcile-2-), Source [8](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-3--1) | source [1](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-1-1), source [4](https://www.section.io/engineering-education/choosing-between-django-flask-and-fastapi/) | source [2](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-2-1), source [3](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-3), source [4](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-4) | source [2](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-2-1), source [3](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-3), source [4](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-4), source [5](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-5)


* ASGI = Asynchronous Server Gateway Interface : permet de travailler en asynchrone
* Vérification des données = Permet de s'assurer que les données sont bien dans le forma dans lequel elles doivent être, afin de ne pas poser de problèmes lors de l'exécution



## 2. Organisation du code

![backend](https://user-images.githubusercontent.com/64102236/165066759-6ee733f8-e14f-433d-a9be-769a4fed5192.PNG)


Explication d'organisation du code : 

Le fichier JS que nous lançons avec Nodemon est server.js, qui fait le lien avec le fichier app.js. Nous avons fait cela pour n'avoir qu'un seul fichier reprenant toute la configuration serveur dans un fichier, sans y écrire de code supplémentaire. Ceci est plus facile en cas de problèmes.

Dans le fichier app.js, nous retrouvons des "require", important les différents code du projet. 

Le fichiers routes.js possèdent toutes les routes de notre projet, avec différents fichiers pour chaque schémas nécessaires pour notre projet.

Par exemple, le fichiers 'fiches.js' contient toutes les routes relatives au fiches médicale de notre projet, que ce soit PUT, POST, DELETE...

Dans chaque fichiers présents dans routes, nous précisons la méthode à utiliser dans le dossier controllers. Comme pour le dossiers routes, chaque schéma de données possède un fichier qui lui est propre. Dans notre cas, il y a un fichier fiche.js qui permet de traiter les informations pour un push de données vers la DB, un Get,... Ce fichiers reprends tous le traitement des informations entre le backend et la base de données.

Pour finir, le fichier fiche.js dans le dossier controllers se base sur un fichiers fiches.js dans le dossier schémas. Ce dernier reprends la structure de l'information dans la base de données. Ainsi, notre code sait comment traiter chaque champs d'informations et ainsi réaliser les différentes qui lui sont demandées.

## 3. Schéma de la base de données

## 4. Fonctionnement

[Explication du fonctionnement du backend.  Par exemple : Explication du "voyage" d'une requête entre la réception de la requête sur une route donnée et l'envoi d'une réponse]

# API

Pour la communication entre le backend et le frontend, nous utilisons axios.
Axios est une bibliothèque JavaScript fonctionnant comme un client HTTP. Elle permet de communiquer avec des API en utilisant des requêtes. Comme avec les autres clients HTTP, il est possible de créer des requêtes avec la méthode POST.


La structure du code est le suivant :

`
axios({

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


# Frontend 

## 1. Justification du choix du framework JS


Nous cherchions un framework basé sur le langage Javascript, qui soit relativement simple à comprendre et qui nous permette de faire une single page application dans le cadre de notre projet.

Lorsque nous nous sommes penchés sur les technologies frontend, nous nous intéressions à : React, Vue et Angular.

_Angular_ est un framework très puissant. Il utilise plein de structures différentes comme les tuyaux, les injectables, une syntaxe complexe ce qui rend le framework plus compliqué à apprendre pour des développeurs junior. Il est également plus lourd et serait moins performant que les 2 autres.

_React_ est le plus populaire et le plus utilisé des trois. C'est un framework développé et entretenu par facebook qui est utilisé par plus de 2 millions de sites web. Il est très documenté, il est très demandé dans le monde du travail, il est réactif. Seulement react nous semblait plus compliqué à prendre en main et la structure d'un projet react nous paraissait moins 'visuelle'.


_Vue_ est le plus récent. Vue a connu un gain de popularité au cours des dernières années et ce notamment pour sa facilité d'apprentissage. Il est réactif et permet lui aussi de faire des single page application. L'utilisation de SFC (single file component) permet une intégration simple à imaginer et à mettre en place par un petit groupe.

Si nous avons choisi _Vue_ c'est parce qu’il nous semblait être un bon point de départ pour comprendre l'utilisation de framework frontend dans le monde du développement Web. Nous avons fais le choix d'utiliser Vue JS 2 et non Vue JS 3 pour Vuetify. 

_Vuetify_ est un outil basé sur Vue JS qui permet la création de "User Interfaces". Il est pour l'instant disponible que sur Vue JS 2 (il existe une version Alpha : "Vuetify Titan" pour la version 3 mais elle est encore aujourd'hui en cours de développement et donc instable). Nous avons choisi Vuetify (parmi les nombreuses autres alternatives qui existent comme : Wave UI, Bootstrap Vue, ...) car c'est la plus documentée, la plus fournie en terme de composants. Le site de Vuetify est également très claire et permet une compréhension aisée de l'utilisation et de la modification des composants d'une application Vue. 

Source [1](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#frontend--vuejs)
Source [2](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#frontend)

## 2. Justification du choix pour la mise en oeuvre du CSS

Le CSS sera écrit dans chaque composant Vue. Un composant vue comporte 3 parties : template, script, style. On parle de Single File Component (SFC). Les feuilles de style seront donc réparties dans chaque composant vue (les fichiers .vue).

## 3. Organisation du code

![structure_vue](https://user-images.githubusercontent.com/64152057/159202908-90efb219-9cf1-404d-9a88-67c2fdb0d5e0.PNG)

Le code est réparti en 3 répertoires attachés à la racine du projet : node_modules, public, src.

Le folder "node_modules" est le répertoire qui contient toutes les dépendances pour le projet.

Le folder "public" contient le fichier "index.html" qui sera notre seul et unique fichier HTML sur lequel on va venir 'monter' les balises des templates de caque composant vue.

Le folder src contient les assets (images, icones et autre), les composants, les plugins, le répertoire router avec le fichier index.js qui répertories les routes.

Nous avons aussi d'autres fichiers qui ont eux aussi une très grande importance.

* _App.vue_ permet réunir les composants avant de 'monter' le tout dans notre html.
* _main.js_ permet l'importation des librairies et va intégrer le fichier _App.vue_ à _index.html_
* _babel.config.js_ qui sert à l'installation de plugins via Vue/CLI
* _package.json_ qui répertorie toutes les dépendances et scripts utiles
* _yarn.lock_ un fichier autogénéré par notre "package installer"


## 4. Apparence

Ancienne Idée conceptuelle de l'UI 

![marbais](https://user-images.githubusercontent.com/64152057/159205189-ac542b69-948a-48ac-b491-018648a69e65.png)

Nouvelle Idée conceptuelle de l'UI (en cours de développpement)

![accueil](https://user-images.githubusercontent.com/64152057/159205310-7aeadc5a-c8cb-46ff-9da9-f607c30f43b6.PNG)


## 5.  Fonctionnement

Nous avons tout d'abord une page d'accueil qui sera remplie dans un futur proche, d'informations concernant le patro.

Cette page-ci sert à la gestion des fiches médicales. Le patro de Notre Dame de Marbais avait besoin d'une interface depuis laquelle ils seraient capable d'accéder aux fiches médicales des enfants inscrits. Cette interface présente chaque enfant sous forme de carte sur laquelle on trouve un bouton "Fiche" qui va ouvrir la fiche médicale de l'enfant sous forme de pop-up.

![Menu](https://user-images.githubusercontent.com/64152057/159204789-0e9bd341-d512-4a72-83f1-390a0814856f.PNG)

Elle est accessible après connexion depuis le menu type "drawer" présent sur la gauche du site.

![Fiche](https://user-images.githubusercontent.com/64152057/159204710-664dff1b-e3c1-4870-a4b5-242f6dfcc3db.PNG)

Les éléments qui composent la fiche seront chargés depuis la base de donnée.

(Cette partie compose une US inachevée. Cette page sera mise à jour une fois le tout fonctionnel)
