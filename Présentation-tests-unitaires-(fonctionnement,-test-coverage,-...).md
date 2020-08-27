Pour effectuer nos tests unitaires en vue.js, nous utilisons le "Unit Testing Vue Components" intégré à vue.js.

Celui ci permet d'importer n'importe quel "vue" ou "component" et de voir comment il réagit face à certains inputs/actions.

Nous effectuons une batterie de tests sur la page d'inscription. En effet, beaucoup d'éléments peuvent potentiellement être inaptes à être envoyé à la base de données, il faut donc s'assurer que les données soient correctes.

La page d'inscription demande ces éléments : 1) Nom d'utilisateur 2) Nom et prénom 3) Adresse de livraison 4) Ville 5) Code postal 6) email 7) Mot de passe 8) Confirmation du mot de passe

Les tests effectués sont : 

0) Si l'ensemble des "fields" sont vides, une erreur apparaît
1) Si seul le "nom d'utilisateur" est manquant, une erreur apparaît
2) Si seul le "nom et prénom" est manquant, une erreur apparaît
3) Si seul l' "adresse de livraison" est manquante, une erreur apparaît
4) Si seul la "ville" est manquante, une erreur apparaît
5) Si seul le "Code postal" est manquant, une erreur apparaît
6) Si seul l'adresse "email" est manquante, une erreur apparaît
7) Si le "Mot de passe" et le "Confirmation du Mot de passe" ne coïncident pas, une erreur apparaît
8) Si une adresse "email" non valide est entrée, un erreur apparaît

Pour chacun de ces tests, on remplit les éléments nous intéressant, on "submit" le "form" et on vérifie les événements qui suivent le "submit", à savoir qu'une erreur apparaît sur l'écran afin d'expliquer l'erreur qui est survenue.


![Tests](https://i.imgur.com/r3mQ591.jpg)