# Qualité du code

[Explication des conventions de codage, description des outils de "linting" et de tout ce qui a été mis en place pour s'assurer de la qualité du code produit.]

# Bilan global de la réalisation

## Historique des fonctionnalités

La première étape du projet était de réussir à se connecter à la base de données via notre Backend.
Une fois la connexion établie nous avons commencé à créer des tables, nous avons commencé par une table simple.
Une fois la table créée nous avons essayé de push des données dans la base de données.
Ensuite, on a essayé de récupérer les données stockées dans la base de données.
Une fois le backend réalisé, nous nous sommes attelé au frontend. Nous avons un créer un frontend nous permettant d'afficher et d'encoder des données dans la base de données.
Nous avons ensuite du relié le backend et le frontend via une api et à Axios.
Nous avons ensuite modifiés les tables dans la base de données pour qu'elles soient conformes à celles qu'on sera susceptible d'utiliser lors de notre projet final.
Nous avons adapter le backend et le frontend.
Nous avons ensuite commencé l'implémentation des User Stories. 

## Historique de conception

Nous avions une idée relativement claire du projet, étant donné l'existence d'un site déjà actif. 

Dans un premier temps, nous comptions utilisé FastApi, framework python pour le backend de ce projet. Malheureusement, de nombreux soucis se sont produit durant l'étape d'implémentation, rendant le projet trop peu avancé. Pour palié ce problème, et vu le peu de temps restant, nous avons opter pour changer de technologie : Notre backend sera en Nodejs et Express.



## Bugs résiduels / dette technique

[Description des éventuels "éléments défecteux" identifiés, à corriger dans des versions ultérieures. Pointez éventuellement vers les "issues" de votre repo si ces dernières sont claires et bien organisées.]

# Bilan des implémentations individuelles d'US

## Bilan [Leclercq Mathieu]

[US03](https://github.com/burgersnake11/Dev-Web-2022/wiki/US03---En-tant-qu'animateur-j'aimerais-pouvoir-trier-les-fiches-médicales--afin-de-trouver-plus-facilement-les-informations-dont-j'ai-besoin-sur-les-enfants(allergies,-problèmes-de-santé,-numéro-de-téléphone).)

### Qualité de la réalisation

Je trouve que l'US implémentée est de bonne qualité même si il peut encore être améliorer 

### Difficultés rencontrées

J'ai eu beaucoup de mal à comprendre comment fonctionnait Vue, le lien entre Vue -> NodeJs et comment sont gérer les données sur Vue. Pour ce qui est du backend, j'ai eu du mal à faire la différence entre un url (localhost:3000/api/staff/fiches/:allergie) et un url (localhost:3000/api/staff/fiches?allergie=true), ce qu'il y avait de plus dur c'est la récupération des données passée en URL. Sinon le reste était moins compliqué.

### Conclusion

J'ai vraiment bien aimé travailler sur cette US car j'ai pu apprendre exactement le lien e2e et comment fonctionne un backend et un frontend.

## Bilan [Logan Carlier]

[US01](https://github.com/burgersnake11/Dev-Web-2022/wiki/US01---En-tant-que-parent,-je-souhaite-remplir-la-fiche-médicale-de-mon-enfant-afin-de-commencer-l'inscription-au-patro-(20h))

### Qualité de la réalisation

La réalisation de cette User Story est de qualitée. Tous les champs du formulaire sont fonctionnels, le traitement de l'information est rapide. La récupération des données fonctionne très bien. Certaine chose peuvent être améliorer, comme les champs demandés. Nous n'utilisons pas de base de données relationnel, ce qui peut rendre redondant les informations nécessaires pour l'inscription d'un enfant (informations des responsables 1 et 2 par exemple).

### Difficultés rencontrées

Le début de réalisation de cette User Story était compliquée avec FastAPI. Par la suite, nous avons changé pour du NodeJS. Par la suite, avec nos notions accises avec FastAPI, l'implémentation de cette User Story est relativement facile. Nous utilisons Axios pour envoyer les informations.

### Conclusion

Cette User story est la base de notre projet. En travaillant dessus, j'ai pu me rendre compte de la complexité pour réaliser un site internet, et j'ai beaucoup appris en programmant.

## Bilan [Louis Guiot]

[US01](https://github.com/burgersnake11/Dev-Web-2022/wiki/US04-:-En-tant-que-trésorier,-j'aimerais-pouvoir-valider-le-compte-d'un-enfant-si-le-payement-a-été-effectué-afin-que-ce-dernier-soit-officiellement-membre-du-patro.)

### Qualité de la réalisation

L'implémentation de cette User story est complète et fonctionnelle. L'utilisation de la fonctionnalité permettant de changer le statut du champs payer est instinctive. Il suffit de cocher ou de décocher une case pour indiquer si l'enfant a payé l'affiliation ou non.

### Difficultés rencontrées

L'implémentation de cette User story n'a pas été très facile, j'ai eu des problèmes lors de l'envoie des données à changer sur la DB. Pour régler le problème, j'ai du inclure une colonne id dans mon tableau me permettant d'aller rechercher l'ID sur la DB de l'élément à changer. J'ai aussi eu du mal lors de l'actualisation de la page une fois le changement de statut effectué. Le problème a été résolu en appelant la fonction d'initialisation de la page à la fin de la manipulation.

### Conclusion

Cette User Story est importante pour les clients. Elle leur permettra de gérer facilement l'affiliation des enfants au patro. Malgré les quelques problèmes rencontrés, je suis satisfais du travail réalisé. 