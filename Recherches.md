# PHP ( Hypertext Preprocessor)
Langage de programmation orienté objet utilisé pour la création de pages web dynamiques.
version actuelle : 8

## Trait ( apparus avec la version 5.4 )
Mécanisme permettant de réutiliser des méthodes dans des classes indépendantes

Images utilisation Trait:
> ![image](https://user-images.githubusercontent.com/75788595/204831748-f9a60472-e9a4-4084-9d3d-5c723f7e20cc.png)
> ![image](https://user-images.githubusercontent.com/75788595/204832124-8ef49d8b-5b81-4d6d-916e-92c5c46f836b.png)
> ![image](https://user-images.githubusercontent.com/75788595/204832244-03880122-88f0-4922-80d1-dd74946915c2.png)

Sources:
* https://grafikart.fr/tutoriels/traits-php-530
* https://www.pierre-giraud.com/php-mysql-apprendre-coder-cours/oriente-objet-trait/

## Interface 
Permet aux utilisateurs de créer des programmes en spécifiant des méthodes publiques qu'une classe doit implémenter 

> Exemple définition d'une interface:
> ![image](https://user-images.githubusercontent.com/75788595/204825249-c7d226f4-d0a1-4ae1-9bcf-afd473f35124.png)

> Exemple implémenter une interface:
> ![image](https://user-images.githubusercontent.com/75788595/204826849-3ded1c27-7e72-410e-8f29-65fb20a3b9c7.png)

Quelques points:
* Une interface est constituées de méthodes abstraites
* Toutes les méthodes dans les interfaces doivent avoir une portées public
* Interfaces différentes des classes, une classe peut hériter d'une classe alors que la classe peut implémenter plusieurs interfaces.

Sources: 
* https://waytolearnx.com/2020/01/les-interfaces-en-php.html
* https://www.php.net/manual/fr/language.oop5.interfaces.php

## Design Pattern
notes?
23 modèles de conception

## POO: 
objet -> un objet est un regroupement de valeurs et de fonctions.
classe -> Définition qui contient le nom des propriétés ainsi que les méthodes.
propriétés -> variables internes dans lesquelles on stocke des valeurs.
méthodes -> fonctions internes à la classe

## énumérations ( ENUM )
Ajouté à la version 8.1 de PHP. Cela permet aux développeurs de définir un type personnalisé, limité à un nombre discret de valeurs possible

Images:
> ![image](https://user-images.githubusercontent.com/75788595/204837287-79c5c4a9-69b2-46e7-9d04-b6bfd60d72df.png)
> ![image](https://user-images.githubusercontent.com/75788595/204837326-c483fc55-454c-4844-87e9-e0a1466ade42.png)

## Le modificateur de propriété readonly
Maintenant on empêche la modification de la propriété après l'initialisation ( si on ajoute readonly a notre variable ) 

Image exemple: 
> ![image](https://user-images.githubusercontent.com/75788595/204841549-b3e67335-64f3-4476-bc52-234f30c29f28.png)

## array_is_list
Permet de déterminer si un objet array est une liste. Retourne vrai ( true ) si l'objet est une liste sinon faux ( false ) 

Source:
* https://www.php.net/manual/en/function.array-is-list.php

De plus php 8 apporte aussi:

* First-class callable? syntaxe d'appel de première classe?
* Les fibres/ Fibers?
* Les types d'intersection?
* Améliorations des performances.
* Type de retour "never" pour les fonctions qui ne retournent rien mais qui doivent sortir quelque chose.
* Ajout du modificateur "final" pour les constantes de classe.
* Ajout des nouvelles fonctions fsync et fdatasync

Sources:
* https://www.lemondeinformatique.fr/actualites/lire-php-81-accueille-les-enumerations-et-des-capacites-de-lecture-seule-84981.html

# Git
Git Fetch -> Celle-ci va télécharger le contenu distant, mais non pas mettre à jour l'état courant de votre dépôt local

Git Pull -> Celle-ci va télécharger le contenu distant et mettre à jour l'état courant de votre dépôt local

Git merge & Git rebase 
Consiste à déplacer vers un nouveau commit de base ou à combiner une séquence de commits

# private / protected:

public :

- Est accessible dans la class
- Peut être accessible depuis une autre class du package ou elle se trouve.
- Peut être accessible depuis n'importe quelle class extérieur au package.

protected :

- Est accessible dans la class
- Peut-être accessible depuis une autre class du package ou elle se trouve.
- Accessible depuis les classes héritées de celle-ci.
- N'est pas accessible depuis n'importe quelle class extérieur au package.

private :

- est accessible dans la class
- Ne peut pas être accessible depuis une autre class du package ou elle se trouve.
- N'est pas accessible depuis n'importe quelle class extérieur au package.

# Informations :
> Abstract: extension / Surcharge.
> Une classe abstraite est une classe qui ne va pas pouvoir être instanciée directement, c’est-à-dire qu’on ne va pas pouvoir manipuler directement.

> ![image](https://user-images.githubusercontent.com/75788595/204813559-dfadcb02-98c0-49c9-bd42-f4675e5cc062.png)

## Modèle MVC : Modèle Vue Controller
https://rosedienglab.defarsci.org/a-quoi-sert-une-architecture-mvc-son-fonctionnement/

Modèle: un noyau de l’application qui gère les données, permet de récupérer les informations dans la base de données, de les organiser pour qu’elles puissent ensuite être traitées par le contrôleur.

Contrôleur: composant responsable des prises de décision, gère la logique du code qui prend des décisions, il est l’intermédiaire entre le modèle et la vue.

Vue: composant graphique de l’interface qui permet de présenter les données du modèle à l’utilisateur.

Composer json / composer.lock : https://www.nicolas-petitjean.com/composer-json-vs-composer-lock/

SPA: Simple Page Application ( Application web monopage )  https://fr.wikipedia.org/wiki/Application_web_monopage

CSS 
important! -> A ne pas utiliser pourquoi ? ordre de priorité ? https://www.emmanuelbeziat.com/blog/principes-du-css-poids-des-declarations/ ( poids ? ) 

Media Query -> Responsive ? 

Scrum 3 roles: 
* Product Owner 
* Scrum Master
* Développer

# Symfony

Doctrine Relation ( ORM ) 

ManyToOne / OneToMany

ManyToMany

> Source(s)
> https://symfony.com/doc/current/doctrine/associations.html

# Bonnes Practiques

SOLID ? -> acronyme de 5 principes de programmation

1. S : Single Responsibility Principle ( Une classe ne doit avoir qu'une seule et unique responsabilité ) 
2. O : Open/Closed Principle
3. L : Liskov’s Substitution Principle
4. I : Interface Segregation Principle
5. D : Dependency Inversion Principle


> 1-Image : ![image](https://user-images.githubusercontent.com/75788595/204820439-2b4a609a-860f-44fe-99be-c32f8661b82d.png)
1) pourquoi ?

* Le code est beaucoup plus clair (une classe de 1000 lignes, ce n’est pas clair).
* Chaque fichier a désormais un rôle qui lui est propre.
* Tout le monde peut comprendre à quoi servent les classes dans le dossier Services/User grâce à au nommage.
* Le projet sera beaucoup plus maintenable, plus facile et agréable à faire évoluer.

le but ? Rendre le code :
* Moins bogué
* Plus facile à lire
* Plus logique
* Maintenable
* Testable
* Extensible (tu changes une partie du programme et il continue de fonctionner)

> Sources:
> https://alexsoyes.com/solid/
> https://alexsoyes.com/code-de-qualite/

## CodeSniffer: 
> Outil pour valider et corriger son code 
> https://les-enovateurs.com/php-codesniffer-loutil-ultime-pour-valider-et-corriger-votre-code-php

## SQL

### Jointures

Inner Join -> jointure interne , retourne les enregistrements quand la condition est vrai dans les 2 tables. ( intersection de 2 ensembles ) 

Left Join -> jointure externe , retourne tous les enregistrements de la table de gauche ( A + intersection ) 

Right Join -> jointure externe, retourne tous les enregistrements de la table de droite ( B + intersection ) 

( petit + ) Si on ne veut pas l'intersection il suffit de faire un where table.secondaire is null 

Full Join -> Prend tous tant que la condition est correcte

(petit + ) On peut faire un full sans l'intersection, possibilité d'ajouter un where et un or  ( where sur A is null et Or sur B is null ) 

Natural Join -> permet de joindre deux tables à condition qu'il existe deux colonnes qui portent le même nom . Elle a la particularité de ne pas utiliser la clause ON

Cross Join

Union Join -> permet de créer une table unique qui réunit toutes les données des deux tables. A la différence d'un full , la table finale n'a pas de doublons.

Self

> Sources
> https://www.data-bird.co/sql/jointures-sql
