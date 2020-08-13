## ArrayList
Pour le choix d'une collection nous avons choisi de manipuler les données avec des ArrayList.


**Pourquoi une liste et pas un set ou une queue ?**

Une liste est une séquence ordonnée d'objets, où le même obj peut apparaître plusieurs fois.
Elle permet d'ajouter, supprimer, ou modifier un élément et ce peut importe la place qu'il occupe dans ladite liste.

Une queue est certes tout aussi ordonnée, mais on ne peut altérer et voir que le dernier élément. 
Un set est une séquence désordonnée.

C'est pour ces raisons que nous avons choisi d'utiliser une liste.


***

**Pourquoi ArrayList et pas une autre liste ?**

ArrayList est meilleure pour stocker et accéder aux données, alors que List Linked 
est, elle, meilleure pour manipuler ces dernières.

Malgré son manque de vitesse, le fait qu'ArrayList utilise intérieurement le concept d'array nous a convaincu d'utiliser cette solution.