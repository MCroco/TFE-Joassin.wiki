En utilisant le modèle architectural **MVC**, j'ai chaque fois compartimenté les classes en fonction de leur utilité, dans des **packages**.
Ceci a fait en sorte d'avoir une structure propre et facile à modifier et comprendre.

Le code a été vérifié intégralement avec **PMD **jusque quand la plupart des erreurs 'fatales' on été éliminées.

**C'est quoi PMD ?**

PMD est un analyseur de code open source. Il trouve les soucis de programmation les plus fréquents, tel que : des variables inutilisées, des block catch qui sont vides, des création d'objets inutiles et ainsi de suite.

**Pourquoi PMD ?**

Ceci était mon choix principal car suite à des recherches internet j'ai trouvé qu'il était beaucoup plus précis dans le détails des erreurs et qu'il y donnait même des conseil de comment les corriger.

Durant la totalité du projet, une fois une classe finalisée, le combo **Ctrl+I** était utilisé afin de remettre bien en place tous les éléments. 