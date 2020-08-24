## Users
### GET http://51.210.149.38:3000/api/users/:id
  * _Description_ : Permet de récupérer les données d'un utilisateur sur base de son id
  * _Valeurs d'entrées_ : 
    * **Un paramètre** : l'id de l'utilisateur recherché 
    * **Exemple** : http://51.210.149.38:3000/api/users/6
  * _Valeurs de sortie_ : 
    * **Un objet Json** reprenant les données de l'utilisateur dont l'id est passé en paramètre
    * **Exemple** : 
![Permet de récupérer les données d'un utilisateur sur base de son id](https://user-images.githubusercontent.com/43479118/91096114-c0402e00-e65d-11ea-844d-3d862272286f.png)

### GET http://51.210.149.38:3000/api/users
  * _Description_ : Permet de tester que les identifiants envoyés sont corrects (username et password existant dans la DB)
  * _Valeurs d'entrées_ : 
    * **Une query de 2 éléments** : le username et le password à tester
    * **Exemple** : http://51.210.149.38:3000/api/users?username=Mathias&password=Mathias123
  * _Valeurs de sortie_ : 
    * **Un objet Json** reprenant le résultat du test :
       * **{ "data": { _user_ }, "boolean": true }** si la paire username/password renseigné existe dans la DB. L'utilisateur est renvoyé pour pouvoir utiliser ses informations dans la session
       * **{ "boolean": false }** si la paire username/password renseigné n'existe pas dans la DB
    * **Exemple** : 
![Permet de tester que les identifiants envoyés sont corrects](https://user-images.githubusercontent.com/43479118/91098797-6a21b980-e662-11ea-92f6-e05b5d875b94.png)

### POST http://51.210.149.38:3000/api/users
  * _Description_ : Permet de créer un nouvel utilisateur en vérifiant que le username et l'email n'existe pas déjà dans la DB
  * _Valeurs d'entrées_ : 
    * **un body (objet Json)** contenant tous les attributs qu'un utilisateur rempli à l'inscription
    * **Exemple** : ![Permet de créer un nouvel utilisateur (ENTREE)](https://user-images.githubusercontent.com/43479118/91097628-5e34f800-e660-11ea-8b8e-d0534b5cd7ec.png)
  * _Valeurs de sortie_ : 
    * **Un objet Json** contenant :
       * SOIT **{ "boolean": true }** si l'utilisateur a pu être créé et sauvegardé correctement
       * SOIT **{ "error": "username already exists", "boolean": false }** si l'utilisateur n'a pas pu être créé car le username existe déjà dans la DB
       * SOIT **{ "error": "email already exists", "boolean": false }** si l'utilisateur n'a pas pu être créé car l'email existe déjà dans la DB
    * **Exemple** : 
![Permet de créer un nouvel utilisateur (SORTIE)](https://user-images.githubusercontent.com/43479118/91098381-a7397c00-e661-11ea-9d87-de098222fa59.png)

## Panier
### GET http://51.210.149.38:3000/api/panier/:id
  * _Description_ : Permet de récupérer le panier d'un utilisateur sur base de son id de panier
  * _Valeurs d'entrées_ : 
    * **Un paramètre** : l'id du panier recherché
    * **Exemple** : http://51.210.149.38:3000/api/panier/1
  * _Valeurs de sortie_ : 
    * **Un objet Json** reprenant les données du panier dont l'id panier est passé en paramètre
    * **Exemple** : 
![Permet de récupérer le panier d'un utilisateur sur base de son id de panier](https://user-images.githubusercontent.com/43479118/91099421-8eca6100-e663-11ea-9129-04004f807209.png)

## Pani_Prod


!! A COMPLETER (Maximilien) !! 