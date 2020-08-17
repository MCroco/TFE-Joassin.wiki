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

Dans le cadre du cours de Développement informatique avancé orienté application, j'ai été amené à développer une application ayant une certaine utilité et répondant aux critères vus en cours. Suite à plusieurs idées jugées trop simples, ou bien déjà disponibles sur internet, j'ai pensé au concept de l'application FermeLand.

En tenant compte le cadre spécial du projet(examen de seconde session) et du temps limité, le seul client sera mon voisin, éleveur de 10 poules, un mouton, un chat et un chien.

Le but de ce projet en JAVA est de créer une solution aussi efficace que possible, afin de simplifier la vie des fermiers et des personnes possédant des petits élevages.


### b. Objectifs


FermeLand est un outil, une aide et un appui pour les fermiers ainsi que pour les personnes ayant pour projet d'avoir leur petit élevage 
à la maison. Nous savons tous que le travail de fermier est particulièrement compliqué et épuisant, c'est 
pour cela que notre application a pour but de leur faciliter la vie lors des visites vétérinaires
périodiques.

Notre objectif est également de soutenir toute personne qui veut s'investir dans le milieu de l'élevage amateur. 
Notre solution restera donc gratuite.


### c. Description de l’existant

En ce moment, il existe déjà des solutions qui permettent la gestion de toute une ferme. 
Malheureusement, celles-ci proposent beaucoup de fonctionnalités pouvant s'avérer non pertinentes et par extension, représentant une difficulté en plus pour les personnes moins aptes à utiliser un PC. 
Outre cela, elles excluent aussi les plus petits fermiers et les éleveurs amateurs de par leur 
coût d'au moins 180€.

Exemple d'entreprise qui offrent des solutions de gestion : 
* [iFarma](https://ifarma.agrostis.gr/index_fr.php)
* [Piloter sa ferme](https://www.pilotersaferme.com/agriculteurs/)


### d. Critères d’acceptabilité du produit

La première condition pour que le projet soit validé et puisse voir le jour est
que la solution fonctionne et qu'elle soit gratuite.

La deuxième condition : Le client présente une volonté de s'impliquer dans le processus de création visuelle afin d'apprendre, élément clé 
qui va nous permettre de travailler automatiquement de manière 'Agile'. Une fois par semaine,
nous prévoirons un entretien afin de discuter de l'avancée du projet et de choisir ensemble les différentes 
fenêtres.


## 2. Expression des besoins

### a. Besoins fonctionnels

La liste complète des US peut être trouvée à la fin de ce document, ainsi que sur [Trello](https://trello.com/b/GVPvaXqx/scrum-alone-fermeland): 


Les fonctions primaires / obligatoires sont :

* Encoder les données de chaque animal
* Ajouter des progénitures à chaque animal
* Voir les informations de chaque animal et de ses éventuelles progénitures
* L’application sera facilement modifiable car elle sera fournie avec une documentation qui expliquerait l’utilité et l’utilisation de chaque module
* Avoir des interfaces graphiques que l'utilisateur peut facilement utiliser

### b. Besoins non fonctionnels

- Les données seront stockées dans un fichier sur la machine du client
- L’application utilisera le build "1.8.0_261" de JAVA
- L’application prendra toujours en compte les nouvelles données
- Chaque module sera testé avant d’être implémenté dans l’ensemble du programme

## 3. Contraintes

### a. Coûts

En tenant compte que ceci est un projet scolaire qui a pour objectif d'aider une partie de la communauté des éleveurs, 
la solution restera gratuite.

### b. Délais

Le délai final pour la réalisation de l’application sera le 20 Aout 2020., lors de la fin du
projet.

## 4. Déroulement du projet

### a. Planification

Toutes communications avec le client seront effectuées via la plateforme **Facebook**
qui centralisera toutes nos idées.

**Trello** sera utilisé afin d’avoir une meilleure vision de l'avancement de notre travail.
Chaque tâche sera conçue afin qu'elle puisse être traitée pendant une session de travail
de 3-4h.

Afin de partager le code et d’avoir un versionnage du travail, nous utiliserons **GitHub**.

### b. Plan d’assurance qualité

Pour assurer la qualité du travail ainsi que son bon fonctionnement, chaque fonctionnalité sera vérifiée par des
tests unitaires.

Le client aura l'occasion de tester l'application après chaque nouveauté. Cela démontrera par la pratique la facilité d'utilisation de 
FermeLand en prenant en compte les éventuelles lacunes en informatique de celui-ci.


## 5. BackLog


# _1 US_ En tant qu'administrateur je veux avoir une application qui est capable de s'executer sous n'importe quelle plateforme, afin que je puisse l'utiliser sur toutes mes machines.

L'application doit être faite en Java afin d'avoir le cross-platforme. 



### _2. US_ En tant qu'utilisateur je veux avoir dés que l'application s'ouvre, écrit "Bienvenue M. Dessy!"

L'écriture se fera avec une police de 14, en haut d'une fenêtre de 500x300px, sur un fonds gris claire, A gauche de cette inscription il y aura l'image d'un petit fermier avec une fourche à la main. L'image aura 125x125px.



### _3 US_ En tant qu'utilisateur je veux avoir sur le dachboard 2 bouton, un pour ajouter un animal et l'autre pour voir mes animaux.

Les deux boutons seront l'un audessus de l'autre, à une distance de 50px et ils auront chaqu'un une image representative de ce qu'ils font.

Sur le bouton d'ajout : 
IMG : un plus
Texte : Ajouter animal

Sur le bouton de visionnage : 
IMG : un oeil
Texte : Voir animaux



### _4 US_ En tant qu'utilisateur je veux pouvoir ajouter un animal à ma liste d'animaux afin d'avoir un listing de tous les animaux que je possède.

Il faut créer un formulaire où  il y aura:


ComboBox : 

mammalSpecies = {"Cheval", "Vache", "Cochon", "Mouton", "Chevre", "Chien", "Chat", "Lapin"};
reptileSpecies = {"Serpent", "Lezard", "Igouane", "Chamaleons"}; 

avianSpecies = {"Poule", "Canard", "Oies", "Signe", "Dinde"}; 

mammalAquaticSpecies = {"Castor", "Capibara"}; 

reptileAquatic = {"Tortue", "Salamandre"}; 

medication = {"Advantix", "Covarmed", "ABCEDYL ", "BRONCHORYL", "CERVICYL ", "DRAINOSYL ", "HEMOSTATYL ", "Veratasol"};

vaccine = {"Tenivac", "MMRV", "Typhoid-Oral", "Flulaval", "MenACWY", "MenB", "Fluzone", "Zostavax"};

animalTypes = {"Mamifere", "Reptile", "Aviaire", "Aquatique", "Insecte"};


Calendrier :

dates = {};

Input

names = {};


### _5 US_ En tant qu'utilisateur je veux pouvoir resseter le formulaire d'ajout d'animaux afin de ne pas devoir tout changer manuellement.

Installer un bouton Reset en bas à gauche qui va changer la valeur des champs à -1.


### _6 US_ En tant qu'utilisateur je veux pouvoir enregistrer le formulaire d'ajout d'animaux afin de les voir après dans une liste.

L'enregistrement se ferra avec un bouton 'Ajouter' qui va prendre toutes les valeurs des champs et qui grâce au contrôleur va les envoyer au modèle.


### _7 US_ En tant qu'utilisateur je veux pouvoir visualiser tous les animaux ajoutés via le formulaire afin d'avoir une vision globale.

Une fois que le bouton 'Voir animaux' sera appuyé, une table avec les caractéristiques des animaux va apparaitre et dedans il y aura tous les animaux.

Les caractéristiques à afficher : 
* id
* Espèce
* Nom
* Date de naissance
* Date arrivage
* Genre


### _8 US_ En tant qu'utilisateur je veux pouvoir clicker sur un animal et avoir des informations supplémentaires afin de pouvoir voir s'il a un enfant et c'est spécificités.

En tenant compte que la table fera la moitié de la frame, dans l'autre moitié on peut encore 2 quarts : 
1. Le premier quart pour afficher l'intégralité des caractéristiques de l'animal. En plus de celles décrites, on aura : 
* Médicaments
* Vaccins
* Enfant
* Spécificité de l’espèce

2. L'autre quart pour afficher les informations de l'enfant, sous la même forme que la table des parents.


### _9 US_ En tant qu'utilisateur je veux pouvoir ajouter un enfant à un certain animal afin de suivre sa descendance.

Une fois que nous sommes dans la liste des animaux, nous devons en choisir un et clicker sur le bouton 'Mise a jour animal'. Le bouton sera situé dans le coin droit de dessous de la table des enfants de l'animal. Le bouton va effacer le contenu du frame et il va le remplacer par celui de frame qui UpdateAnimal.


### _10 US_ En tant qu'utilisateur je veux pouvoir ajouter un enfant en lui ajoutant certaines caractéristiques afin qu'il puisse être associé à ses parents.

Dans la moitié haute de la fenêtre il y aura les informations du parent et dans la moitié basses les informations que nous allons ajouter à l'enfant. En tenant compte que certaines informations sont héritées du parent, nous ne devons pas les ajouter à l'enfant.

Infos à ne pas ajouter dans le formulaire :
* espèce
* sous-espèce

Infos à ajouter
* nom
* jour de naissance
* vaccin
* médicament
* genre


### _11 US_ En tant qu'utilisateur je veux pouvoir enregistrer le formulaire d'ajout d'enfant afin de le voir après dans une liste.

L'enregistrement se ferra avec un bouton 'Ajouter enfant' qui va prendre toutes les valeurs des champs et qui grâce au contrôleur va les envoyer au modèle.


### _12 US_ En tant qu'utilisateur je veux que chaque fois que je clicke sur le bouton retour, il me demande si je suis certain de vouloir y retourner, afin de ne pas faire des fausses manœuvres.

Le bouton "retour" sera en haut à droite, dans le header et il va toujours demander une confirmation avec "oui" et "non" l'utilisateur veut vraiment quitter la fenêtre en question.


### _13 US_ En tant qu'utilisateur je veux que chaque fois que je complète un formulaire qu'il y ait une versification des données, afin de voir si tous les champs sont remplis.

Mettre par défaut les champs à -1 et changer leur valeur par après si une option a été choisie. Lorsque le contrôleur prends les informations il va vérifier si les champs sont tous différents de -1 et si ce n'est pas le cas il va lancer un message d'erreur là où c'est le cas.