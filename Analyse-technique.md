# Architecture 

![image](https://user-images.githubusercontent.com/75644069/158079850-ae12c7fb-4a6f-4260-bd22-ad083f691baa.png)

[Source](https://monday.com/blog/project-management/application-software/)

L'utilisateur va interargir avec le site via les technologies frontend suivantes : une page HTML gérées grâce à VueJS et dont le design est géré par CSS. Les Request faites par l'utilisateur sont gérées par les technologies backend suivantes : fastApi va faire le lien entre les requêtes, la DB et l'Api (Starlette). 

# Backend

**FastAPI**

1. Justification du choix 

Pourquoi Python?

- [Facile à lire](https://www.affdu.com/fr/python-for-web-development.html)
- [Puissant](https://www.affdu.com/fr/python-for-web-development.html)
- [hautement évolutif et polyvalant](https://www.affdu.com/fr/python-for-web-development.html)
- [langage interprété](https://www.affdu.com/fr/python-for-web-development.html)
- [orienté objet (code concis et logique)](https://www.affdu.com/fr/python-for-web-development.html)
- [beaucoup de bibliothèque](https://www.affdu.com/fr/python-for-web-development.html)
- [beaucoup de framework](https://www.affdu.com/fr/python-for-web-development.html)
- [facile à apprendre](https://www.affdu.com/fr/python-for-web-development.html)


[FastAPI est un framework web moderne et rapide (haute performance) pour la construction d'API avec Python 3.6+ basé sur les indices de type Python standard.](https://fastapi.tiangolo.com)

Avantage de FastAPI:
- [Single page application](https://www.pythoniste.fr/python/fastapi/les-differences-entre-les-frameworks-flask-et-fastapi/)
- [Documentation autogénérée](https://www.pythoniste.fr/python/fastapi/les-differences-entre-les-frameworks-flask-et-fastapi/)
- [validation automatique](https://www.pythoniste.fr/python/fastapi/les-differences-entre-les-frameworks-flask-et-fastapi/)
- [api ultra rapide](https://www.pythoniste.fr/python/fastapi/les-differences-entre-les-frameworks-flask-et-fastapi/)

texte explicatif de la techno


Source:

* https://www.affdu.com/fr/python-for-web-development.html

* https://www.pythoniste.fr/python/fastapi/les-differences-entre-les-frameworks-flask-et-fastapi/
2. Organisation du code

![image](https://user-images.githubusercontent.com/75644069/158078020-8330ea7d-ab3a-4545-9be8-3e9af1d4f510.png)

3. Diagramme de classes UML

[Diagramme de classes] 
[Explication textuelle du diagramme de classes]

4. Fonctionnement

[Explication du fonctionnement du backend.  Par exemple : Explication du "voyage" d'une requête entre la réception de la requête sur une route donnée et l'envoi d'une réponse]

# API

Starlette, on utilise cette API car c'est l'API de FastAPI.

[Explication des choix de conception de l'API : Principes de nommage, technologie utilisée, outils,...]

[Lien vers la liste des endpoints documentés](https://github.com/EphecLLN/Dev-Web-2022/wiki/Documentation-de-l'API)

# Base de données : MySQL

1. Justification du choix 

* [Grande évolutivité](http://www.databasequest.com/index.php/product-service/mysql-dbquest#:~:text=One%20of%20the%20reasons%20MySQL,%2Dstandard%20SQL%2C%20and%20more.)
* [Haute performance](http://www.databasequest.com/index.php/product-service/mysql-dbquest#:~:text=One%20of%20the%20reasons%20MySQL,%2Dstandard%20SQL%2C%20and%20more.)
* [Rapide](https://www.jobsity.com/blog/5-reasons-why-mysql-is-still-the-go-to-database-management-system)
* [Protection des données puissante](http://www.databasequest.com/index.php/product-service/mysql-dbquest#:~:text=One%20of%20the%20reasons%20MySQL,%2Dstandard%20SQL%2C%20and%20more.)

Source : 
* https://jaxenter.com/mysql-7-best-reasons-175591.html
* http://www.databasequest.com/index.php/product-service/mysql-dbquest#:~:text=One%20of%20the%20reasons%20MySQL,%2Dstandard%20SQL%2C%20and%20more.
* https://www.jobsity.com/blog/5-reasons-why-mysql-is-still-the-go-to-database-management-system
* https://dataconomy.com/2017/04/5-reasons-challenges-mysql/

2. Diagrammes

![image](https://user-images.githubusercontent.com/75644069/158077743-ffdc0555-0839-44e3-ba6a-41abd2d834c2.png)

Les enfants sont attribués à un groupe grâce à l'id des groupes, leur(s) maladie(s) et problème(s) de santé sont situés dans des tables à part et aussi reliés grâce à leur Id. Les responsables sont reliés à leur enfant grâce à l'Id de ce dernier. Les animateurs ont un groupe attribué grâce à l'Id du groupe. Ils sont eux-mêmes dans un groupe d'animateur.

# Frontend 

**[Technologie(s) choisie(s)]**

1. Justification du choix du framework JS


Nous cherchions un framework basé sur le langage Javascript, qui soit relativement simple à comprendre et qui nous permette de faire une single page application dans le cadre de notre projet.

Lorsque nous nous sommes penchés sur les technologies frontend, nous nous intéressions à : React, Vue et Angular.

Pourquoi Angular ?

* Beaucoup de documentation
Pourquoi React ?

* Réactif
* Le plus populaire/ Le plus utilisé
Pourquoi Vue ?

* Réactif
2. Justification du choix pour la mise en oeuvre du CSS (Framework?)

3. Organisation du code

[Présentation de la structure/hiérarchie des fichiers et dossiers du code source du frontend]

4. Apparence

[Quelques screenshots pour montrer le résultat + discussion sur l'évolution depuis les premières maquettes]

5.  Fonctionnement

[Explication du fonctionnement du frontend depuis une action utilisateur (clic sur un bouton, envoi de formulaire, ...) jusqu'à l'affichage du résultat. Prendre comme illustration une action qui nécessite un échange avec le backend]