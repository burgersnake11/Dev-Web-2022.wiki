# Choix du serveur d'hébergement 

 

## Partie Frontend : 

 

*  Présentation du serveur d’hébergement :

Nous avions d’abord choisis de déployer notre site sur un vps. Nous en avons donc pris un chez OVH, mais nous avons eu des soucis au niveau de l’HTTPS, pour sécuriser les communications.  

Après plusieurs recherches, nous sommes tombés sur [FireBase](https://firebase.google.com/?gclid=Cj0KCQjwr4eYBhDrARIsANPywCiz4hXWWkswNbICcqtkUUmkupLMK0k7-TEHr1U6DEIpcWv1qYMFnY0aAg2EEALw_wcB&gclsrc=aw.ds), qui un service fournit par google. 

 

Grâce à ce dernier, nous avons su déployer notre frontend en ligne et en HTTPS (FireBase implémente l’HTTPS au niveau du site). 

Ce dernier est gratuit sous certaines conditions, conditions que nous respectons toute. Nous avons donc un serveur de déploiement frontend sécurisé (HTTPS), viable (fournis par Google) et gratuit. 

Voici le lien de notre site internet : https://dev3patro.firebaseapp.com/ 

 

*  Justification du serveur choisi :  

Nous avons opté pour FIrebase grâce aux services et à la sécurité que ce dernier proposait. En effet, le service est fourni par Google et il fournissait de plus le protocole HTTPS afin de sécuriser la communication. Le service est gratuit, simple d’utilisation. Il existe des librairies afin de directement pouvoir déployer le code depuis un github par exemple. 

 

*  Technique de déploiement du fronted : 

 

Dans le but de déployer le frontend, il était indispensable de télécharger l'utilitaire d’interface de commande Firebase. Ensuite, il fallait se connecter à son compte google car ce dernier est un outil de google. De plus, nous avons dû créer un projet Firebase et compiler tous nos fichiers sous forme de CSS, JS et HTML grâce à npm pour que Firebase puisse les comprendre et les mettre en ligne. Nous avons ensuite indiqué le chemin de la page index.html pour que Firebase puisse se baser sur celle-ci pour héberger tout notre site. Finalement, Firebase a mis en ligne notre projet gratuitement et de manière sécurisée. 

 

Pour mettre à jour le frontend, nous devons refaire un build des fichiers de notre site, puis réinitialiser le projet Firebase pour finalement pouvoir le redéployer. 

 

## Backend 

Pour déployer le backend, nous avons commandé un VPS chez OVH cependant nous nous sommes heurtés à des problèmes aux niveaux des contrats SSL payants (en moyenne 10€ pour 1 contrat). Nous avons donc continué nos recherches et sommes tombés sur Heroku, un moyen d’hébergement d’application en ligne. Ce dernier nous a tout de suite plus car il est relativement intuitif et la documentation est très claire. En outre, il est très sécurisé car il utilise les systèmes de sécurité d’Amazon et nous permettait aussi d’avoir un contrat SSL gratuitement donc le protocole HTTPS. Heroku est lié avec git ce qui fait qu’il est assez simple de mettre à jour nos fichiers comme bon nous semble. 

Il nous fallait au préalable installer Heroku CLI pour le bon fonctionnement de la procédure. 

Pour déployer le site, il était nécessaire d’avoir un repository git vide qu’on devait cloner pour pouvoir avoir un lien vers le git repository. Ensuite il nous fallait créer un projet sur heroku et mettre tous les fichiers de notre backend dans le repository git. Pour finir, il fallait push tout le code du backend sur le projet heroku et ce dernier met en ligne notre site automatiquement. 

Pour mettre à jour le code du backend il faut uniquement add, commit et push les fichiers et heroku fait toutes les modifications sur le site automatiquement.