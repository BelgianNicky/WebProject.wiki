## Users
* GET http://localhost:8080/api/users/:id
  * _Description_ : Permet de récupérer les données d'un utilisateur sur base de son id
  * _Valeurs d'entrées_ : 
    * **Un paramètre** : l'id de l'utilisateur recherché 
    * **Exemple** : http://localhost:8080/api/users/6
  * _Valeurs de sortie_ : 
    * **Un objet Json** reprenant les données de l'utilisateur dont l'id est passé en paramètre
    * **Exemple** : 
![Permet de récupérer les données d'un utilisateur sur base de son id](https://user-images.githubusercontent.com/43479118/91096114-c0402e00-e65d-11ea-844d-3d862272286f.png)

* GET http://localhost:8080/api/users
  * _Description_ : Permet de tester que les identifiants envoyés sont corrects (username et password existant dans la DB)
  * _Valeurs d'entrées_ : 
    * **Une query de 2 éléments** : le username et le password à tester
    * **Exemple** : http://localhost:8080/api/users?username=Mathias&password=Mathias123
  * _Valeurs de sortie_ : 
    * **Un objet Json** reprenant le résultat du test :
       * **"boolean": true** si la paire username/password renseigné existe dans la DB
       * **"boolean": false** si la paire username/password renseigné n'existe pas dans la DB
    * **Exemple** : 
![Permet de tester que les identifiants envoyés sont corrects](https://user-images.githubusercontent.com/43479118/91097068-59bc0f80-e65f-11ea-8fa8-4428d66480be.png)

* POST http://localhost:8080/api/users
  * _Description_ : Permet de créer un nouvel utilisateur en vérifiant que le username et l'email n'existe pas déjà dans la DB
  * _Valeurs d'entrées_ : 
    * **un body** contenant tous les attributs qu'un utilisateur rempli à l'inscription
    * **Exemple** : ![Permet de créer un nouvel utilisateur (ENTREE)](https://user-images.githubusercontent.com/43479118/91097628-5e34f800-e660-11ea-8b8e-d0534b5cd7ec.png)

  * _Valeurs de sortie_ : 
    * **Un objet Json** reprenant le résultat du test :
       * **"boolean": true** si la paire username/password renseigné existe dans la DB
       * **"boolean": false** si la paire username/password renseigné n'existe pas dans la DB
    * **Exemple** : 
![Permet de tester que les identifiants envoyés sont corrects](https://user-images.githubusercontent.com/43479118/91097068-59bc0f80-e65f-11ea-8fa8-4428d66480be.png)
## Panier


## Pani_Prod


!! A COMPLETER (Maximilien) !! 