# Analyse de la sécurité  

  

## Biens à protéger  

  

[Quels sont les éléments importants qu'il faut absolument sécuriser ? Pourquoi ? Réfléchissez chaque fois en termes de disponibilité/confidentialité/intégrité. Vous devriez au minimum aborder :  

  

  

  

* Le backend :  

  

Le backend est un élément important pour notre site. C'est lui qui fait le relais entre le frontend et la base de données. Dès lors, si ce dernier n’est pas sécurisé, beaucoup d’intrusions sont possibles. Cette partie du site est invisible par les utilisateurs mais ce sera cette partie qui aura le plus de vérification des entrées et des sorties. CORS est également une autre chose pour laquelle nous devons faire attention lors de la sécurisation de notre site web.  

  

* Le frontend :  

  

Le frontend s’occupe de la partie visuelle du site. Au niveau du frontend, nous devons protéger notre site des attaques XSS, des Broken authentification et des attaques CSRF.  

  

*  La DB :  

  

Elle contient toute nos informations importantes par rapport à notre site web. Elle est constituée des profils utilisateurs, mais également les fiches médicales des enfants qui est l’élément important de la base de données. Dans cette fiche, tous les détails des enfants y sont repris, ainsi que les informations des comptes parents. Il est donc important que cette base de données soit la plus sécurisée possible.  

  

* Le serveur :  

  

Notre frontend et notre backend sont déployé sur le serveur. Dès lors, nous devons nous assurer d’avoir un serveur sécurisé afin d’éviter toutes intrusions, et tous types de problèmes (vol de données, DDOS). Il s'agit d’un élément important dans notre sécurisation.  

  

# Menace de sécurité :  

  

## Risques  

  

[Pour chaque élément, indiquez :  

  

Quelles menaces risquent de l'impacter,  

  

Avec quelle probabilité  

  

Et quel impact de l'attaque qui résulterait de cette menace.  

  

  

  

### Au niveau du backend :  

  

* Les attaques DDOS :  

  

  

Consiste à envoyer tellement de requête que le service n’est pas capable d’y répondre, et provoque le crash du service.  

  

  

  

Probabilité : Cette attaque est très connue. Elle existe depuis très longtemps et est répandue chez beaucoup de pirates. Sa probabilité est donc très élevée :   

  

80%  

  

  

  

  

  

* Attaque par force brute :   

  

  

  

Cette attaque consiste à tester, une par une, toutes les combinaisons de mot de passe ou clés possibles pour un identifiant donné afin de se connecter aux services ciblés. Cette méthode est très ancienne et est répandue chez les pirates.  

  

  

  

  

  

Probabilité : Cette attaque est relativement facile d’exécution : un bête script permet de la mettre en place et de l’exécuter. La probabilité que cette attaque arrive est de 20% :  

  

  

  

En effet, grâce à notre demande de mot de passe robuste et à “fail2ban”. Les chances que l’attaquant trouvent le mot de place complexe avec le nombre de tentatives autorisées sont minime.  

  

  

  

* Détournement de session :  

  

Ça se produit lorsqu’un attaquant obtient l’accès à une session valide. L’utilisateur perd donc tout contrôle de sa session et l’attaquant à accès aux données de l’utilisateur.  

  

  

  

Probabilité : Les chances qu’une telle attaque réussissent seront drastiquement voire totalement impossible une fois le site passé en HTTPS. En effet, le fait d’avoir le site en HTTPS script la communication entre l’utilisateurs et le site internet. Dès lors, même si un pirate parvient à intercepter une communication, cette dernière sera cryptée et ne saura pas avoir accès à l’ID de connexion.  

  

  

  

* Attaque par fixation de session :  

  

La fixation de session est une attaque qui permet à un attaquant de détourner une session utilisateur valide. L’attaque explore une limitation dans la façon dont l’application Web gère l’ID de session, plus spécifiquement l’application web vulnérable.  

  

  

  

Probabilité : semblable au détournement de session, pour les mêmes raisons : 20%  

  

  

  

* Quelle est la différence entre le détournement de session et la fixation de session ?  

  

  

  

Dans une attaque de détournement de session, l’attaquant tente de voler l’ID de la session d’une victime après que l’utilisateur se soit connecté. Dans l’attaque de fixation de session, l’attaquant a déjà accès à une session valide et tente de forcer la victime à utiliser cette session particulière à ses propres fins.  

  

  

  

### Au niveau frontend :  

  

  

  

* Attaque XSS :   

  

Les attaques XSS consistent à insérer un code malveillant dans des sites Web par ailleurs fiables. Ces attaques consistent à injecter un script malveillant dans le contenu du site web modifiant ainsi le contenu dynamique reçu par le navigateur de la victime.   

  

  

  

Probabilité : La probabilité d’une attaque XSS est faible. Il existe de nombreux moyen de l’en empêcher : nous avons estimé sa probabilité à 25%  

  

  

  

* CSRF :   

  

Avant chaque transaction sensible en ligne (achat en ligne, connexion à sa session utilisateur), l’utilisateur va effectuer une requête HTTP/POST afin d’initier la connexion. Malheureusement, aucun moyen pour le serveur de savoir qu’il s’agit bien de l’utilisateur la responsable de la demande. L’attaquant se base sur ce principe pour réaliser cette attaque. Les attaquants identifient en amont de l’attaque les liens et requêtes à forger pour forcer les utilisateurs légitimes à réaliser des actions sensibles. Par la suite, ils envoient simplement aux utilisateurs de notre site ces liens particuliers afin que les utilisateurs les exécutent malgré eux et en toute discrétion.   

  

  

  

Probabilité : La probabilité qu’une telle attaque se produise sont faible. Les données demandées par le site ne sont pas nombreuses. Très peu de données sensibles sont disponible : nous avons évalué sa probabilité à 20%  

  

  

  

  

  

  

  

  

  

* Broken authentification :  

  

Ces attaques visent à prendre le contrôle d’un compte en donnant les mêmes privilèges à l’attaquant qu’au compte ciblé.   

  

Lorsque les attaquants peuvent compromettre les mots de passes ou 	les jetons de session, il mette fin à l’authentification   

  

  

  

Probabilité : La probabilité d’une telle attaque est de 30%. Si nous faisons attention à tous les points cités plus haut son bien sécurisées, la probabilité de telles attaques sont réellement très faibles.  

  

  

  

  

  

  

  

### Au niveau de la base de données :  

  

  

  

* Abus de privilège excessif :  

  

  

  

L’abus de privilège est, en cybersécurité, en tête des classements au niveau des dangers informatiques. Avoir trop de privilèges donne aux utilisateurs la capacité potentielle de compromettre le réseau, les systèmes et les données de notre site. Le danger derrière tout ça est la perte de données sensibles, ou la corruption des systèmes.  

  

  

  

Probabilité : Nous trouvons ce risque très élevé. Nous nous renseignons beaucoup sur internet afin d’éviter d’avoir trop de privilège, comme pour dans la base de données ou la gestion même du site par exemple. Nous évaluons ce risque à 80%   

  

  

  

  

  

  

  

* Déni de service :  

  

  

  

Cette attaque est une pratique très connue et de fait très répandue qui vise à connecter un grand nombre de machines (machines zombies par exemple). Ce grand nombre de connexion résulte à un crash du serveur, qui ne peut pas répondre à toute les demandes.  

  

Probabilité : Nous estimons sa probabilité comme étant haute : 80%. En effet, au vu de sa simplicité d’exécution, nous pensons qu’il serait très probable que nous soyons touchés à un moment ou un autre par une attaque de ce genre.   

  

  

  

* Limiter l’accès aux données :  

  

  

  

Semblable à l’abus de privilège excessif, cette dernière se base plus sur la possibilité d’avoir accès avec beaucoup d’aisance aux données. Des lors, nous devons faire en sorte que tout le monde ne puisse pas accéder aux données de la base de données par exemple, ou du site même par la réalisation de profil limitant l’accès aux données accessibles en fonction du profil.  

  

Probabilité : Nous avons estimé que ce genre de risques étaient faciles à contrer, mais tout de même présent et non négligeable. Nous l’avons estimé à 30%		  

  

  

  

  

  

  

  

## Contre-mesures  

 Si nous avions déployé notre site sur notre VPS, nous aurions fait la mise en place suivante :  

### Contre-mesures Backend :  

  

* Attaque force brute :  

  

Obliger une structure complexe pour les mots de passe rendant les possibilités de mots de passe différents très élevées   

  

Mise en place d’un système de fail to ban (fail2ban) :  

  

Fail2ban est un utilitaire qui permet de configurer l’accès à un serveur. Nous pouvons configurer combien d’authentification raté nous autorisons, et le temps de bannissement de l’IP une fois ce montant attend.  

  

* Détournement de session :  

  

Des tokens à durées limitées permettent de faire expirer la session.  

  

Lorsque la personne se déconnecte de sa session son Token est immédiatement invalide.  

  

Passer les tokens via une connexion HTTPS. Une connexion HTTPS crypte la communication entre le serveur web et le client à l’aide d’une clé SSL.  

  

Utiliser une clé de session avec un nom complexe/long.  

  

* Fixation de session :  

  

Des tokens à durées limitées permettent de faire expirer la session  

  

Lorsque la personne se déconnecte de sa session son Token est immédiatement invalide  

  

  

  

### Contre-mesures Frontend :  

  

* Attaque XSS :  

  

Veiller à ce que toutes les pages de leur site Web acceptant les entrées utilisateur filtrent les entrées de code, comme le HTML et le JavaScript.  

  

Mettre à jour le logiciel de leur site Web et de leur serveur, pour éviter toute exploitation future des vulnérabilités susceptibles d'être visées par une attaque XSS.  

  

* CSRF :  

  

    

  

Il est important que le serveur vérifie l’action. Celle-ci doit bien être réalisée par la personne souhaitant le faire. Lorsqu’un utilisateur doit réaliser une action sensible, il est d’usage de générer un jeton/token unique et périssable. Le jeton sera utile pour s’assurer que le responsable de la session soit le bon.     	  

  

* Broken authentification :  

  

Implémenter une authentification à plusieurs facteurs  

  

Obliger une structure de mot de passe complexe  

  

Implémenter un système de fail to ban  

  

  

  

### Contre-mesures Base de données :  

  

  

  

* Attaque DDOS :  

  

Avoir une architecture composée de plusieurs serveurs offrant le même service au client afin de répartir les points d’accès aux services et offres. En cas d’attaque, les clients subissent un ralentissement, plus acceptable qu’un arrêt de service.  

  

Mettre en place un serveur tampon, appelé « cleaning center » pour filtrer et nettoyer le trafic de manière que les menaces n’affectent pas le serveur.  

  

* Limiter la possibilité d’accès aux données :  

  

Port de la DB ne doit pas être accessible depuis internet (uniquement via l’api)  

  

Pas de mot de passe en clair sur le GitHub  

  

Changer les mots de passe par défaut  

  

Chiffrer les données  

*  restreindre les adresses IP qui peuvent accéder à la base de données : 

Nous avons déployé le backend via le service Heroku. Nous avons cherché à n’autoriser uniquement le serveur backend de (notre site) [https://dev3patro.firebaseapp.com/]. Après plusieurs recherches, nous nous sommes rendu compte que notre Backend possédait un pool de 4 adresses IP différentes : 

![ip heroku](https://user-images.githubusercontent.com/64102236/185786217-2cceba29-0bcf-4cd3-b247-20c68dd1bffa.png)


Nous avons essayé de configurer ce pool dans MongoDB, dans l’acces-list liée aux adresses IP. Malheureusement, malgré nos efforts, nous ne sommes pas parvenus à n’autoriser uniquement ces adresses IP la, pour des raisons qui nous sont inconnues. 


![ipmongo](https://user-images.githubusercontent.com/64102236/185786236-d816f16e-a02f-4cbe-af52-cbbc1e00b34c.png)

  

  

  

 #### Pour le déploiement de notre site, nous avons opter en frontend pour [FireBase](https://firebase.google.com/?gclid=Cj0KCQjwr4eYBhDrARIsANPywCiz4hXWWkswNbICcqtkUUmkupLMK0k7-TEHr1U6DEIpcWv1qYMFnY0aAg2EEALw_wcB&gclsrc=aw.ds) et [Heroku](https://www.heroku.com/free) pour la partie Backend. 

 

_**FireBase**_ est une plateforme de développement d’applications web de Google dotée de puissantes fonctionnalitées pour le développment, la manipulation et l’amélioration ce dernier. 

 

FireBase vise 2 problèmes fondamentaux : 

Créer une application web rapidement 

Publiez et supervisez une application web en toute confiance 

Un exemple d’application utilisant FIreBase : 

* Alibaba 

* The New York Times 

* Todoist 

* Le Figaro 

* Ebay Motors 

FireBase assure une sécurité est une disponibilité optimale des données grâce à des sauvegardes régulières. Les applications sont protégées contre toute possibilité de perte de données en s’appuyant sur la fonction de sauvegarde automatique de cette plateforme. 

 

 

_**Heroku**_ est un service fournit par Amazon. L'infrastructure physique d'Heroku est hébergée et gérée dans les centres de données sécurisés d'Amazon et utilise la technologie Amazon Web Service (AWS). 

Amazon gère en permanence les risques et se soumet à des évaluations récurrentes pour garantir la conformité aux normes de l'industrie.  

Pour en savoir plus la sécurité d’Heroku, voici le lien de leur documentation à propos de leur sécurité : [Lien](https://www.heroku.com/policy/security) 

  

  

### Suivi de la sécurisation  

  

[Au quotidien, comment s'assurer que l'application n'est pas compromise ? Où trouver des informations (logs, monitoring, ...) Qui s'occuperait potentiellement de la surveillance et de la maintenance ?]  

Pour assurer la sécurité de notre site internet et pour être sûr qu’il n’est pas compromis, nous pouvons aller regarder les logs de nos hébergeurs (heroku). Nous pouvons aussi fréquemment run des scans sur notre site grâce aux outils contrôlant la sécurité (immuniweb et hosted scan) afin d’être sûr que tout fonctionne comme il faut. 

 Pour la sécurisation, en cas de problème avec notre hébergeur, nous avons une option de backup, afin d’avoir la capacité de revenir à une version précédente, afin de ne pas perdre tout le travail effectué.   

  

# Validation de la sécurité  

  

[Avez-vous utilisé des outils de vérification de la sécurité de votre application ? Ou avez-vous demandé ou effectué un "pentest" de votre application, par ex. avec un autre groupe ? ]  

  

  

  

Nous avons également testé différents outils de sécurisation nous permettant de savoir si oui ou non notre site est sécurisé.   

  

  

  

* Immuniweb a été un outil très important afin d’en apprendre plus sur les problèmes liés à notre site web. Ce site analyse l’adresse que l’on lui donne et nous renvoie le nombre de vulnérabilités qu’il a détecté et comment les corriger. Nous avons observé les résultats du scan pour nous permettre d'améliorer la sécurité du site. En effet, nous avons remarqué que certain de nos modules n'étaient pas à jour, nous avons donc fais le nécessaire pour qu'il le soit.  

![louis1](https://user-images.githubusercontent.com/64102236/185786361-39cdadd1-e3a2-4ed4-8bf8-52a7b2cf3302.png)

 

* HostedScan Security est un outil en ligne qui scan les vulnérabilités d’un site internet. Il suffit d’entrer l’URL de notre site internet pur que HostedScan analyse les vulnérabilités du site. Un rapport détaillé nous est ensuite envoyé nous indiquant les éventuelles vulnérabilités détectées.  
   
![Louis2](https://user-images.githubusercontent.com/64102236/185786365-f4733ff1-75e6-47db-bdc2-9fce2ea5d50d.png)

  

# Cadre légal  

  

## Contraintes légales  

  

* RGPD :  

  

RGPD est l’une des contrainte les plus importante d’Europe.   

  

Cette contrainte contient des lois concernant l’utilisation des données privées des utilisateurs d’un site web. Elle est appliquée depuis 2018 partout en Europe.  

  

* Il y a trois principales règles :  

  

Les sites web ne peuvent collecter que les données personnelles utiles à leurs activités professionnelles.  

  

Le client doit être informer que ces dites données sont collectées et il doit être en accord avec ce fait.  

  

Il faut aussi mettre en place une reconnaissance d’un droit à l’oubli. Effectivement, l’utilisateur doit pouvoir retirer ses données personnelles des bases de données en cas d’atteinte à la vie privée.  

  

* Mentions légales :  

  

Les sites web d’entreprise doivent contenir certaines informations obligatoirement :  

  

* Le nom de l’entreprise  

  

* L’adresse du siège social de votre entreprise  

  

* Le numéro d’entreprise  

  

* Le numéro de TVA (si l’activité de l’entreprise est soumise à la TVA)  

  

* Des coordonnées (numéro de téléphone, adresse email)  

  

* Les cookies collectés doivent aussi être indiqués et pourquoi ils sont collectés.	  

  

## Mise en œuvre de ces contraintes  

  

Nous ne collectons pas de cookies pour faire fonctionner notre site du coup nous n’avons pas de problème de confidentialité à ce niveau-là.   

  

Les informations de l’utilisateur collectées ont été introduites dans le site par l’utilisateur lui-même, il est donc au courant des informations collectées.   

  

L’utilisateur à la possibilité de demander à un administrateur de supprimer ses données. Le site est un petit site : il n’est destiné qu’aux membres et parents du patro de Marbais. Si l’utilisateur souhaite supprimer ses données, il peut prendre contact avec l’un des nombreux moyens de communication du staff.  

  

Nous avons aussi la possibilité de faire un backup de la base de données (nous ne l’avons pas fait car le prix est trop élevé). En effet, MongoDB propose un backup payant des bases de données que nous possédons chez eux. Pour le projet, nous n’avons pas financé cette option, mais si le déploiement se fait dans le futur, nous saurons quoi mettre en place afin de protéger la base de données.  

  

[Explication de ce qui a été mis en place pour respecter le cadre légal dans le cadre de ce projet]  

  

# Bilan  

  

  

Nous pensons nous être bien renseigné quant aux potentielles menaces qui pourraient subvenir à notre site internet. Nous avons mis en place un certains nombres de contre-mesures nous permettant de sécuriser au mieux notre site. Nous obligeons un mot de passe complexe à tous les utilisateurs de notre site internet, nous avons un rôle admin sur notre base de données qui permet de limiter l'accès à cette dernière, nous avons mis en place une connexion HTTPS ce qui permet la confidentialité et l'intégrité des données envoyées par l'utilisateur et reçues par l'utilisateur. Nous avons prévues d'autres mesures de sécurités pour protéger encore plus notre site internet mais nous ne les avons pas mis en place car il fallait, soit payer, soit ce n'était pas possible de les implémenter sur le serveur hébergeant notre site. Ces autres mesures sécuritaires sont : faire une backup de la DB (10€ par mois) qui permet de garder une trace des données en cas d'attaques destructrices sur la DB réussies, une backup du serveur (option payante) est aussi possible, on peut aussi ajouter une liste d'adresses ip qui ont accès à la base de données (nous connaissons les IPs, mais ces dernières ne peuvent pas être restreindre pour des raisons inconnues), si on avait hébergé notre site autrement, on aurait voulu aussi installer Fail2Ban.