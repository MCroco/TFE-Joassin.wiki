En utilisant le modèle architectural **MVC**, nous avons à chaque fois compartimenté les classes en fonction de leur utilité dans des **packages**.
Ceci a fait en sorte d'avoir une structure propre, facile à modifier et comprendre.

Le code a été vérifié intégralement avec **PMD** jusqu'à-ce que la plupart des erreurs 'fatales' soient éliminées.

**C'est quoi PMD ?**

PMD est un analyseur de code open source. Il trouve les soucis de programmation les plus fréquents, tels que : des variables inutilisées, des block catch vides, des création d'objets inutiles, et ainsi de suite.

**Pourquoi PMD ?**

Utiliser PMD était le choix qui me semblait être le plus adapté car suite à quelques recherches internet, il est apparu comme étant beaucoup plus précis dans le détail des erreurs. Il y donnait même des conseils quant à la correction de celles-ci.

Durant la totalité du projet, le combo **Ctrl+I** était utilisé une après la finalisation de chaque classe afin de remettre correctement en place tous les éléments. 