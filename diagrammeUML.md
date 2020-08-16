## UML

En tenant compte que le projet a été réfléchi en MVC, nous voyons parfaitement cette structure dans le diagramme UML.

Nous avons au centre en haut la classe Farm qui contient le main et qui est reliée au Modèle(à gacuhe), à la Vue(à droite) et au Contrôleur(au centre).


### A gauche - The Modéle

Le modèle est relié au SetupData, la classe qui s'occupe de la création et la lecture du fichier data.ser, et il est aussi relié à la classe Animal,
la classe mère qui contient toutes les informations générale d'un animal.

Pour montrer l'héritage, j'ai fait des classes avec des espèces :  mammifère, aviaire, reptile,etc... 

Plus bas, nous avons les interfaces - des classe "vides" qui doivent encore être instanciées et qui contiennent les spécificités d'une espèce(ex : si un mammifère a de la fourrure).

A côtés de ces classes et interfaces, un peu à droite, nous avons deux classes qui s'occupent des médicaments et des vaccins que nous pouvons administrer aux animaux.


### Centre - The Contrôleur 

Le contrôleur s'occupe de tout transfert de données et d'actions entre la vue et le modèle.

Il a 4 sous-classe et chacune d'elles s'occupent d'une partie de l'interface graphique, afin de la vérifier et de lui passer les données dont elle à besoin.

Dashboard - s'occupe de la fenêtre principale; et elle vérifie si un des deux boutons ont été appuyés
AddAdnimalController - il gère le formulaire d'ajout de l'animal et il envoie les données enregistrées vers le TheController, qui l'envoie au Modéle
Pareil pour les 2 autres.


### A droite - La View

Comme nous pouvons remarquer, toutes les classes de l'interfaces sont reliées directement ou à travers un intermédiaire, au contrôleur. Le but est, que le contrôleur remplisse les informations respectives, grâce aux informations du modèle.

En ce qu'il concerne le ViewAnimalsFrame, elle travaille avec d'autres classes afin de mettre ensemble l'affichage de notre du Frame Animals. - ça travaille comme un Lego... 




![](https://github.com/MCroco/Bibli/blob/master/preuves/UML.jpg)
