# Analyse de la sécurité

## Biens à protéger

[Quels sont les éléments importants qu'il faut absolument sécuriser? Pourquoi? Réfléchissez chaque fois en termes de disponibilité/confidentialité/intégrité.  Vous devriez au minimum aborder : 
- Le code 
- la DB
- et le serveur. 

# Menace de sécurité :

## Au niveau de la base de données :

* limite l'accès à cette dernière : 

Notre base de données est MongoDB. Elle est sécurisé par MongoDB lui même. Ce que nous devons mettre en place est la limitation des accès pour les utilisateurs.
De plus, les données doivent être crypté afin d'éviter qu'elles soient en brute sur la base de données, ce qui est une très mauvais chose pour le site internet.

## Au niveau du backend :

Les mots de passe que l'on autorise doivent contenir :

_[8 caractères minimums pour le mot de passe](https://www.auditboard.com/blog/nist-password-guidelines/#:~:text=Complex%20passwords%20are%20harder%20to,8-character%20minimum%20for%20passwords.)_

Cette norme a été déterminée par NIST (Nationnal Institute of Standart and Technology). Nous prendrons ça comme mesure minimum pour la réalisation de notre projet.

En continuant nos recherches, nous nous sommes rendu compte qu'en fonction de notre application web, les normes n'étaient pas les mêmes ([source](https://github.com/burgersnake11/Dev-Web-2022/wiki/Bibliographie#article-3--2)).

Dans notre cas, ce dernier doit contenir une majuscule minimum, 12 caractères minimum, min une minuscule, et min un caractère spécial

Ce critère va nous permettre de limiter les attaques *force brute* contre notre site.

Une autre attaque à laquelle il faut faire attention est une attaque de [détournement de session](https://www.globalsign.com/fr/blog/session-detournement-comment-l-eviter)

Cette attaque vise à, comme son nom l'indique, détourné la session d'un utilisateur pour qu'un attaquant ait la session de l'utilisateur sous son contrôle. Ainsi, le pirate peut dérober un tas d'informations sur la victime.

* Il existe différente façon de réaliser des attaque de détournement de session : 

1) Injection de code (frontend) 

2) Session side jacking 

3) Attaque par fixation de session 

Nous avons également configurer le CORS (Cross Origin Resource Sharing) pour ne répondre qu'aux requêtes spécifique du frontend, limitant ainsi la possibilité de requêtes sur des ports non voulus.

## Au niveau du frontend :

* Comme cité plus haut, une attaque XSS (Cross-site scripting)


## Risques

[Pour chaque élément, indiquez : 
  - quelles menaces risquent de l'impacter, 
  - avec quelle probabilité 
  - et quel impact de l'attaque qui résulterait de cette menace.  

### Attaque Backend : 

* Attaque par force brute: 

Pour une attaque par force brute, le risque est que l'attaquant trouve le mot de passe de la victime à l'aide d'un script. C'est pourquoi il faut imposer un nombre minimum de caractères, ainsi que des caractères spéciaux afin de faire en sorte que le script ne trouve pas/plus difficilement le mot de passe de l'utilisateur.

* Session side jacking : 

Cette attaque consiste à l'inspection des paquets utilisateurs afin d'intercepter les cookies de session d'un utilisateur. Une fois ces derniers interceptés, le pirate peut se faire passer pour la victime et effectuer des actions dans les applications web. Elle est relativement facile arrivée. Cette dernière arrive quand le site ne communique pas en ssl (site non en https)

* Attaque par fixation de session : 

les attaquants fournissent une clé de session au client, et ce dernier l'utilise le rendant invulnérable aux attaques des attaquants.


### Attaque Frontend : 

* Attaque XSS : 

Cette attaque repose dans le fait d'injecter du code coté client afin de récupérer la clé de session de l'utilisateur. Les victimes exécutent le code sans s'en rendre compte et les pirates contournent les contrôles d'accès et usurpent l'identité des utilisateurs.


## Contre-mesures

### Contre-mesures Backend : 

* Attaques par force brutes : 

L'une des contre-mesures que nous pouvons mettre en place est un outil similaire à `FailToBan`. En se renseignant un petit peu, nous nous sommes rendu comptes que du [code](https://medium.com/@animirr/brute-force-protection-node-js-examples-cd58e8bd9b8d) existait afin de se protéger de ce genre d'attaques désagréables.


* Attaque Session side jacking : 

Le but de ces attaques consistent à intercepter les cookies utilisateurs dans l'échange de paquet lors de l'authentification. Le moyen de contourner cette attaque réside dans l'utilisation de connexion SSL (secure sockets layer) ou TLS (Transport Layer Security). Il faut donc mettre le site en https afin de sécuriser les communications.

* Attaque par Fixation de session : 

Pour contrer cette attaque, nous pouvons intégrer des [frameworks](https://fr.acervolima.com/gestion-de-session-a-l-aide-du-module-de-session-express-dans-node-js/), au lieu d'inventer notre propre système de gestion.

### Contre-mesures Frontend : 

* Attaques XSS : 

Pour se protéger des attaques XSS, nous pouvons restreindre la communication du serveur en HttpOnly, afin d'empêcher de pouvoir avoir accès aux cookies par des scripts côté client. Empêche l'injection de scripts Java dans le navigateur.


[Pour chaque menace identifiée plus haut, quelle(s) contre-mesure(s) pourrait-on mettre en place?  Indiquez si vous l'avez implémentée ou non, et si oui : comment?  Décrivez brièvement les configurations mises en place.]

## Suivi de la sécurisation

[Au quotidien, comment s'assurer que l'application n'est pas compromise?  Où trouver des informations (logs, monitoring, ...) Qui s'occuperait potentiellement de la surveillance et de la maintenance? ]

# Validation de la sécurité

[Avez-vous utilisé des outils de vérification de la sécurité de votre application?  Ou avez-vous demandé ou effectué un "pentest" de votre application, par ex. avec un autre groupe? ] 

# Cadre légal

## Contraintes légales

[Présentation des contraintes légales s'appliquant à votre application]

## Mise en oeuvre de ces contraintes

[Explication de ce qui a été mis en place pour respecter le cadre légal dans le cadre de ce projet]

# Bilan

[D'après vous, est-ce que la sécurisation mise en place est suffisante? Pourquoi?]
