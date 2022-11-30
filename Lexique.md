# PHP ( Hypertext Preprocessor)
Langage de programmation orienté objet utilisé pour la création de pages web dynamiques.
version actuelle : 8

POO : 
objet -> un objet est un regroupement de valeurs et de fonctions.

classe -> Définition qui contient le nom des propriétés ainsi que les méthodes.

propriétés -> variables internes dans lesquelles on stocke des valeurs.

méthodes -> fonctions internes à la classe

"Cette nouvelle édition contient de nombreuses nouvelles fonctionnalités, notamment les enums (énumerations), les propriétés readonly (en lecture seule), la syntaxe first-class callable, les fibres (fibers), les types d’intersection ou encore l’amélioration des performances."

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
Abstract: extension / Surcharge
Une classe abstraite est une classe qui ne va pas pouvoir être instanciée directement, c’est-à-dire qu’on ne va pas pouvoir manipuler directement.

![image](https://user-images.githubusercontent.com/75788595/204813559-dfadcb02-98c0-49c9-bd42-f4675e5cc062.png)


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
