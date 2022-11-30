# PHP ( Hypertext Preprocessor)
Langage de programmation orienté objet utilisé pour la création de pages web dynamiques.
version actuelle : 8

Trait ->

Interface ->

Design Pattern ->

POO : 
objet -> un objet est un regroupement de valeurs et de fonctions.

classe -> Définition qui contient le nom des propriétés ainsi que les méthodes.

propriétés -> variables internes dans lesquelles on stocke des valeurs.

méthodes -> fonctions internes à la classe

énumérations -> 

les propriétés readonly -> 

first-class callable? ->

les fibres -> 

les types d'intersection -> 

Améliorations des performances.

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

Modèle : un noyau de l’application qui gère les données, permet de récupérer les informations dans la base de données, de les organiser pour qu’elles puissent ensuite être traitées par le contrôleur.

Contrôleur : composant responsable des prises de décision, gère la logique du code qui prend des décisions, il est l’intermédiaire entre le modèle et la vue.

Vue : composant graphique de l’interface qui permet de présenter les données du modèle à l’utilisateur.


Composer json / composer.lock : https://www.nicolas-petitjean.com/composer-json-vs-composer-lock/

SPA: Simple Page Application ( Application web monopage )  https://fr.wikipedia.org/wiki/Application_web_monopage

CSS 

important! -> A ne pas utiliser pourquoi ? ordre de priorité ? https://www.emmanuelbeziat.com/blog/principes-du-css-poids-des-declarations/ ( poids ? ) 

Media Query -> Responsive ? 

Scrum 

3 roles : Product Owner / Scrum Master / Développer

# Symfony

ManyToOne
OneToMany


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

