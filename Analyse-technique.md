# Architecture 

![image](https://user-images.githubusercontent.com/75644069/165062015-7c9a1e32-5794-4821-9bb2-b4378e2d464f.png)

[Source](https://monday.com/blog/project-management/application-software/)

L'utilisateur va interargir avec le site via les technologies frontend suivantes : une page HTML gérées grâce à VueJS et dont le design est géré par CSS. Les Request faites par l'utilisateur sont gérées par les technologies backend suivantes : fastApi va faire le lien entre les requêtes, la DB et l'Api (Starlette). 

# Backend

## 1. Justification du choix 

Lors de l'annonce des projets, ainsi que les différents framework disponible, nous avons cherché une technologie qui nous tenterait bien. 

Ayant eu un cours de Python lors du premier quadrimestre de notre bac2, nous avons vraiment bien apprécié ce langage et nous sommes renseigné sur les frameworks webs disponibles basé sur Python. 

Après pas mal de recherches et de workshop, **nous avons choisis FastAPI comme technologie Backend**

*Qu'est ce que FastAPI?*

[FastAPI est un framework web moderne et rapide (haute performance) pour la construction d'API avec Python 3.6+ basé sur les indices de type Python standard.](https://fastapi.tiangolo.com)


Pourquoi Python?

- Facile à lire
- Puissant
- hautement évolutif et polyvalant
- langage interprété
- orienté objet (code concis et logique)
- beaucoup de bibliothèque
- beaucoup de framework
- facile à apprendre

Source [justification de python](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-1)

Comparaison des différents frameworks Web Python :

Django| Flask| FastAPI 
--- | --- | --- 
idéal pour des gros sites | Permet de réaliser de petits sites sans trop de code | "évolution" de Flask
logiciels encombrant => Plus lent| Fonctionnement assez lent | Peu de dépendances externes 
Besoin de vérifier la compatibilité des versions des modules| Problème au niveau de la sécurité (utilisation de modules tiers) | Hyper facile de créer une API
ORM plus vieille que sqlalchemy => plus lent| Traite chaque demande à tour de rôle => plus lent | Construit en ASGI
 / | Aucune validation des données | Utilisation de l'API rapide grâce à pydantic
 / | / | Documentation autogénérée
 / | / | Utilise Uvicorn (implémentation ASGI)
 / | / | Possède un système de validation des données
 source [1](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-1-1), source [4](https://www.section.io/engineering-education/choosing-between-django-flask-and-fastapi/) | source [2](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-2-1), source [3](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-3), source [4](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-4) | source [2](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-2-1), source [3](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-3), source [4](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-4), source [5](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-5)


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
Source [1](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-1--1), Source [2](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#artcile-2-), Source [3](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-3--1) | source [1](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-1-1), source [4](https://www.section.io/engineering-education/choosing-between-django-flask-and-fastapi/) | source [2](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-2-1), source [3](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-3), source [4](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-4) | source [2](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-2-1), source [3](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-3), source [4](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-4), source [5](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-5)


* ASGI = Asynchronous Server Gateway Interface : permet de travailler en asynchrone
* Vérification des données = Permet de s'assurer que les données sont bien dans le forma dans lequel elles doivent être, afin de ne pas poser de problèmes lors de l'exécution







source django
source flask
source fastapi

[Source](https://github.com/burgersnake11/Dev-Web-2022/wiki/Source-FastAPI) backend


## 2. Organisation du code

![image](https://user-images.githubusercontent.com/75644069/158078020-8330ea7d-ab3a-4545-9be8-3e9af1d4f510.png)

Explication d'organisation du code : 

Nous retrouvons 2 dossiers et pas mal de fichiers .py:  

- le dossier static:

Contient les fichiers finaux qui sont prêts à être envoyés au navigateur sans modification (image, css, ...)

- le dossier template:

Contient les pages html nécessaires pour la redirection vers les pages html. Plus nécessaire pour la suite du développement. FastAPI renverra du JSON que VueJS interprètera ==> était utile pour tester et comprendre FastAPI

- le fichier main.py :  

Contient le code principale du code FastAPI, ainsi que le code nécessaire au fonctionnement du site.

- le fichier database.py :  

Contient la liaison avec la base de données, ainsi que les permissions sur cette dernière.

- le fichier model.py :  

Précise la structure interne des tables dans la base de données.

- le fichier schema.py :  

Précise le variable ainsi que le type de retour des informations de la db. (Ce fichier avait été créer lors de la phase de compréhension du backend, il n'est plus utilisé dorénavant).

## 3. Diagramme de classes UML

[Diagramme de classes] 
[Explication textuelle du diagramme de classes]

## 4. Fonctionnement

[Explication du fonctionnement du backend.  Par exemple : Explication du "voyage" d'une requête entre la réception de la requête sur une route donnée et l'envoi d'une réponse]

# API

Pour l'API, nous utilisons l'API fournie par FastAPI, OpenAPI (précédement connue sous le nom de Swagger) et de JSON Schema. 

FastAPI renverra les données de la db sous format JSON afin que l'on puisse les traitées dans la page HTML.

Pour l'envoie des données, FastAPI possède un système de validation des données, qui permet de s'assurer que la réponse renvoyé correspond bien au format demandé.

Pour envoyer les données vers la DB, nous utiliserons un ORM (Object relationnal mapping) qui transformera notre objet python contenant les données devant être envoyées à la base de données en ligne de code compréhensible par la base de données. Ainsi, nous pouvons injecter des données en créant juste un nouvel objet et notre ORM se charge du reste

[Lien vers la liste des endpoints documentés](https://github.com/burgersnake11/Dev-Web-2022/wiki/Documentation-de-l'API)

# Base de données : MongoDB

MySQL est un système de gestion de base de données relationnelles SQL open source. Il est développé et supporté par Oracle depuis 2009. 

source [0](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-0-)

## 1. Justification du choix 

Il existe plusieurs types de base de données (relationnelles, orientées objet, distribuées, ...), chacune ayant ses avantages comme ses inconvénients.
Nous avons opté pour MongoDB étant donné qu'on va travailler pour ce projet avec le MEVN (MongoDb, Express, VueJS et NodeJS). L'utilisation du MEVN est pratique car il regroupe des technologies créées pour fonctionner entre elle ce qui facilite leur utilisation.

Dans les bases de données relationnelles, les plus connues sont  MySQL, PostgreSQL et SQLite

MySQL | PostgreSQL | SQLite
--- | --- | ---
Gratuit | Gratuit | Gratuit
Plus développé | Plus développé | Très compacte
Sécurisé | Sécurisé | Moins sécurisé
Très évolutif | Très évolutif | Moins évolutif
Multi-User | Multi-User | /
Réplication | Réplication | /
Convient pour beaucoup de lectures | Convient pour beaucoup de lectures et d'écritures | /
Source [1](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-1-), Source [2](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-2-), Source [3](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-3-), Source [4](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-4-), Source [5](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-5-), Source [6](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-6-) | Source [1](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-1-), Source [6](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-6-) | Source [1](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-1-)

Nous avons donc choisi MySQL car très performant tout comme PostgreSQL mais ce dernier est beaucoup trop complet et a été fait pour des projets d'une plus grand envergure tandis que MySQL convient tout à fait en terme de performances pour ce que nous voulons entreprendre

* Multi-User : Plusieurs utilisateurs peuvent mettre à jour les données tout en travaillant ensemble simultanément.

## 2. Diagrammes

![db](https://user-images.githubusercontent.com/64102236/160295356-7ec5869b-74b5-4a66-bd18-90d6dd2b8454.png)

Explication de la base de données : 

La table principale est la table "enfant". Cette dernière est lié aux autres tables (responsable, physique, infos et santé). 

Toutes ces tables contiennent des informations relatives à l'enfant:

* La table responsable contient des informations sur les responsables de l'enfant (parents biologique ou tuteur)

* La table physique contient des informations sur l'aptitude physique de l'enfant (sait il nager?, ...)

* La table santé contient des informations par rapport au mode de vie et à la santé de l'enfant, et dépend elle aussi de deux autres tables : 

Maladie et Allergie : 

* la table maladie contient toute les maladies dont l'enfant pourrait être attend

* la table allergie contient toute les maladies dont l'enfant pourrait être attend

La table santé reprend tout des détails sur la vie de l'enfant (porte des couches la nuit? Porte un appareil dentaire?)

Une dernière table est disponible : la table Info.

Dans cette table, nous retrouvons toutes les informations que les parents n'auraient pas su nous faire entendre : maladie/allergie peut répandue, accident, peurs éventuelles...





# Frontend 

## 1. Justification du choix du framework JS


Nous cherchions un framework basé sur le langage Javascript, qui soit relativement simple à comprendre et qui nous permette de faire une single page application dans le cadre de notre projet.

Lorsque nous nous sommes penchés sur les technologies frontend, nous nous intéressions à : React, Vue et Angular.

_Angular_ est un framework très puissant. Il utilise plein de structures différentes comme les tuyaux, les injectables, une syntaxe complexe ce qui rend le framework plus compliqué à apprendre pour des développeurs junior. Il est également plus lourd et serait moins performant que les 2 autres.

_React_ est le plus populaire et le plus utilisé des trois. C'est un framework développé et entretenu par facebook qui est utilisé par plus de 2 millions de sites web. Il est très documenté, il est très demandé dans le monde du travail, il est réactif. Seulement react nous semblait plus compliqué à prendre en main et la structure d'un projet react nous paraissait moins 'visuelle'.


_Vue_ est le plus récent. Vue a connu un gain de popularité au cours des dernières années et ce notamment pour sa facilité d'apprentissage. Il est réactif et permet lui aussi de faire des single page application. L'utilisation de SFC (single file component) permet une intégration simple à imaginer et à mettre en place par un petit groupe.

Si nous avons choisi _Vue_ c'est parce qu’il nous semblait être un bon point de départ pour comprendre l'utilisation de framework frontend dans le monde du développement Web. Nous avons fais le choix d'utiliser Vue JS 2 et non Vue JS 3 pour Vuetify. 

_Vuetify_ est un outil basé sur Vue JS qui permet la création de "User Interfaces". Il est pour l'instant disponible que sur Vue JS 2 (il existe une version Alpha : "Vuetify Titan" pour la version 3 mais elle est encore aujourd'hui en cours de développement et donc instable). Nous avons choisi Vuetify (parmi les nombreuses autres alternatives qui existent comme : Wave UI, Bootstrap Vue, ...) car c'est la plus documentée, la plus fournie en terme de composants. Le site de Vuetify est également très claire et permet une compréhension aisée de l'utilisation et de la modification des composants d'une application Vue. 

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
