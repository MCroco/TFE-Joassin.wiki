## Table des matières du PROJET

- A. Analyse et conception
   - [A.0 Backlog](https://github.com/MCroco/Bibli/wiki/backlog)
   - [A.1 Description du sujet](https://github.com/MCroco/Bibli/wiki/descriptif)
   - [A.2 Cahier des charges](https://github.com/MCroco/Bibli/wiki/cahier-de-charges)
   - [A.3 Diagramme de classe UML](https://github.com/MCroco/Bibli/wiki/diagrammeUML)
   - [A.4 présentation et justification des concepts O-O](https://github.com/MCroco/Bibli/wiki/conceptsOO)
   - [A.5 Architecture MVC](https://github.com/MCroco/Bibli/wiki/MVC)
   - [A.6 Collection](https://github.com/MCroco/Bibli/wiki/collection)
   - [A.7 Interface graphique](https://github.com/MCroco/Bibli/wiki/int-graphique)
- B. Implémentation et robustesse
   - [B.1 Gestion des erreurs](https://github.com/MCroco/Bibli/wiki/gestion-error)
   - [B.2 Tests unitaires](https://github.com/MCroco/Bibli/wiki/tests)
   - [B.3 Git](https://github.com/MCroco/Bibli/wiki/git)
   - [B.4 Propreté du code](https://github.com/MCroco/Bibli/wiki/code-clean)
- C. Documentation
   - [C.1 Javadoc](https://github.com/MCroco/Bibli/wiki/javadoc)
   - [C.2 Manuel d’installation](https://github.com/MCroco/Bibli/wiki/manuel)
- D. Bilan
   - [D.1 Conclusion sur le résultat obtenu](https://github.com/MCroco/Bibli/wiki/conclusion-resultats)
   - [D.2 Conclusion sur vos apprentissage](https://github.com/MCroco/Bibli/wiki/conclusion-apprentissage)
   - [D.3 Points forts et pistes d’amélioration](https://github.com/MCroco/Bibli/wiki/ameliorations)
   - [D.4 Bonus](https://github.com/MCroco/Bibli/wiki/bonus)


## 1. Présentation du projet

### a. Contexte

Dans le cadre de mon cours, Développement informatique avancé orienté application, j'ai dû développer une application qui a une certaine utilité et qui réponds aux critères vus en cours. Suite à plusieurs idées trop simples, ou bien déjà utilisée sur internet, j'ai pense à faire l'application FermeLand.

En tenant compte le cadre spécial du projet(examen de seconde session) et du temps limité, le seul client sera mon voisin, éleveur de 10 poules, un mouton, un chat et un chien.

Le but de ce projet en JAVA est de créer une solution aussi efficace que possible, afin de simplifier la vie des fermiers et des personnes qui pourront avoir des petits élevages.


### b. Objectifs


FermeLand est une aide pour les fermiers et pour les personnes qui veulent avoir leur petit élevage 
à la maison. Nous savons tous que le travail de fermier est très compliqué et bien épuisant, c'est 
pour cela que cette application à comme but de leur faciliter la vie lors des inspections vétérinaires
periodiques.

Nous voulons aussi soutenir toute personne qui veut s'investir dans le milieu de l'élevage amateur 
c'est pour cela que nous notre solution restera gratuite.


### c. Description de l’existant

En ce moment il existe des solutions qui permettent la gestion de toute une ferme. 
Malheureusement ces options impliquent beaucoup d'options qui peuvent s'avérer 
inutiles, une difficulté en plus pour les personnes moins aptes à utiliser un PC, 
mais aussi elles excluent les petits fermiers et les éleveurs amateurs, par leur 
prix d'au moins 180€.

Exemple d'entreprise qui offrent des solutions de gestion : 
* [iFarma](https://ifarma.agrostis.gr/index_fr.php)
* [Piloter sa ferme](https://www.pilotersaferme.com/agriculteurs/)


### d. Critères d’acceptabilité du produit

La première condition pour que le projet soit accepté pour la mise en production est
que la solution fonctionne et qu'elle soit gratuite.

La deuxième condition : client veut s'impliquer dans le processus de création visuel afin d'apprendre, chose 
qui va me permettre de travailler automatiquement d'une manière 'Agile'. Une fois par semaine
nous allons nous voir afin de discuter de l'avancée et de choisir ensemble les différentes 
fenêtres.


## 2. Expression des besoins

### a. Besoins fonctionnels

La liste complète des US peut-être trouvée à la fin de ce document, ainsi que sur [Trello](https://trello.com/b/GVPvaXqx/scrum-alone-fermeland): 


Les fonctions primaires / obligatoires sont :

- Encoder les données de chaque animal
- Gérer les données de chaque animal
- L’application sera facilement modifiable car elle sera fournie avec une documentation
    qui expliquerait l’utilité et l’utilisation de chaque module
- Possibilité d’ajouter et d’effacer des animaux
- Pouvoir générer un fichier csv avec tous les animaux ou bien avec une catégorie en particulier.

### b. Besoins non fonctionnels

- Les données vont être stockées dans un fichier sur la machine du client
- L’application utilisera le build "1.8.0_261" de JAVA
- L’application va toujours prendre en compte les nouvelles données
- Chaque module sera testé avant d’être mis dans l’ensemble du programme

## 3. Contraintes

### a. Couts

En tenant compte que ceci est un projet scolaire qui a comme but d'aider une partie de la communauté 
la solution restera gratuite.

### b. Délais

Le délai final pour la réalisation de l’application sera le 20 Aout 2020., lors de la fin du
projet.

## 4. Déroulement du projet

### a. Planification

Toutes les communications avec le client seront faites via la plateforme **Facebook**
qui centralisera toutes nos idées.

**Trello** sera utilisé afin d’avoir une meilleure vision de mon avancement du travail.
Chaque tache sera conçue afin qu'elle puisse être traitée pendant une session de travail
de 3-4h.

Mon rendement sera aussi calculé en fonction de notre nombre d’heures travaillées et du
résultat obtenu. Pour comptabiliser mes heures j'utilise **Clockify**.

Afin de partager mon code et d’avoir un versioning de mon travail, j'utilise **GitHub**.

### b. Plan d’assurance qualité

Pour assurer la qualité et le bon fonctionnement, chaque fonctionnalité sera vérifiée par des
tests unitaires.

Le client va tester l'application après chaque nouveauté. En tenant compte de son manque de 
connaissances informatique, cela va donner une bonne idée sur la faciliter d'utilisation de 
FermeLand.


## 5. BackLog

_1 US_ En tant qu'administrateur je veux avoir une application qui est capable d'être diminuée et augmentée, en fonction de la taille de l'écran afin qu'elle puisse être utilisée sur plusieurs machines, neuves ou plus anciennes.


_2. US_ En tant qu'administrateur je veux avoir un fond vert, avec une image de petite ferme afin d'avoir un rendu joli pour mon application.

L'image en question se trouve dans le dossier 'imgs' sous le nom de 'fond-ferme'.


_3 US_ En tant qu'administrateur je veux avoir une application qui est capable d'afficher les icônes des animaux afin de choisir l’espèce à gérer.

Les icônes seront afficher 4 par ligne, à une distance de 50px l'une de l'autre. Les images à utiliser se retrouvent dans le dossier 'imgs'.
 