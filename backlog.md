# Sujet validé

## BackLog


### _1 US_ En tant qu'administrateur je veux avoir une application qui est capable de s'executer sous n'importe quelle plateforme, afin que je puisse l'utiliser sur toutes mes machines.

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

Infos à ajouter :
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