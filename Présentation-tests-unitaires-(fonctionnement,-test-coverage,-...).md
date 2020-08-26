Pour effectuer nos tests unitaires en vue.js, nous utilisons le "Unit Testing Vue Components" intégré à vue.js.

Celui ci permet d'importer n'importe quel "vue" ou "component" et de voir comment il réagit face à certains inputs ou action.

Nous effectuons une batterie de tests sur la page d'inscription. En effet, beaucoup d'éléments peuvent potentiellement être inapte à être envoyé à la base de données, il faut donc s'assurer que les données soient correctes.

La page d'inscription demande ces éléments : 1)Nom d'utilisateur 2)Nom et prénom 3)Adresse de livraison 4)Ville 5)Code postal 6)email 7)Mot de passe 8) Confirmation du mot de passe

Les tests effectués sont : 
0) Si l'ensemble des "fields" sont vides, une erreur apparait
1) Si seul le "nom d'utilisateur" est manquant, une erreur apparait
2) Si seul le "nom et prénom" est manquant, une erreur apparait
3) Si seul l' "Adresse de livraison" est manquante, une erreur apparait
4) Si seul la "Ville" est manquante, une erreur apparait
5) Si seul le "Code postal" est manquant, une erreur apparait
6) Si seul l'adresse "email" est manquant, une erreur apparait
7) Si le "Mot de passe" et "Confirmation Mot de passe" ne coïncident pas, une erreur apparait
8) Si une adresse "email" non valide est entrée, un erreur apparait