# Users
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

### PUT http://51.210.149.38:3000/api/users/:id
  * _Description_ : Permet de modifier les champs d'un utilisateur
  * _Valeurs d'entrées_ : 
    * **Un paramètre** : l'id de l'utilisateur 
    * **Un body** : contenant tous les champs à modifier avec leurs nouvelles valeurs
    * **Exemple** : http://51.210.149.38:3000/api/users/6 
  * _Valeurs de sortie_ : 
       * SOIT **{ "User was updated succesfully}** si l'utilisateur a pu être modifié correctement
       * SOIT **{ "Cannot update User with id=${6}. Maybe User was not found or req.body is empty!"}** Si il y a eu un problème dans la modification
# Panier
### GET http://51.210.149.38:3000/api/panier/:id
  * _Description_ : Permet de récupérer le panier d'un utilisateur sur base de son id de panier
  * _Valeurs d'entrées_ : 
    * **Un paramètre** : l'id du panier recherché
    * **Exemple** : http://51.210.149.38:3000/api/panier/1
  * _Valeurs de sortie_ : 
    * **Un objet Json** reprenant les données du panier dont l'id panier est passé en paramètre
    * **Exemple** : 
![Permet de récupérer le panier d'un utilisateur sur base de son id de panier](https://user-images.githubusercontent.com/43479118/91099421-8eca6100-e663-11ea-9129-04004f807209.png)

# Pani_Prod
### GET http://51.210.149.38:3000/api/pani_prod/:id
  * _Description_ : Permet de récupérer tous les produits liés au panier d'un utilisateur
  * _Valeurs d'entrées_ : 
    * **Un paramètre** : l'id du panier contenant les produits 
    * **Exemple** : http://51.210.149.38:3000/api/pani_prod/1
  * _Valeurs de sortie_ : 
    * **Un objet Json** reprenant les produits du panier dont l'id panier est passé en paramètre
    * **Exemple** : 
![Permet de récupérer tous les produits liés au panier d'un utilisateur](https://user-images.githubusercontent.com/43479118/91100328-457b1100-e665-11ea-9bb5-7210092f86a1.png)

### POST http://51.210.149.38:3000/api/pani_prod
  * _Description_ : Permet d'ajouter un nouvel enregistrement contenant l'id produit passé en paramètre et l'id panier passé dans le body et le panier 
                    est mis à jour. 
  * _Valeurs d'entrées_ : 
    * **Un body de 2 éléments** : l'id du panier et l'id du produit à ajouter dans le pani_prod
    * **Exemple** : http://51.210.149.38:3000/api/pani_prod/
  * _Valeurs de sortie_ : 
    * **Un objet Json** avec un message contenant : 
       * SOIT **"Pani_prod was updated successfully."** : l'enregistrement lié à la paire panierId/produitId a été mise à jour (la quantité a été incrémentée de 1 et le montant total a été augmentée de 1 fois sa valeur unitaire)  
       * SOIT **"Some error occurred while creating the pani_prod"** : l'enregistrement lié à la paire panierId/produitId n'a pas pu être créée.
    * **Exemple** : 
![crée pani_prod](https://i.imgur.com/lmS1Syh.png)

### DELETE http://51.210.149.38:3000/api/pani_prod
  * _Description_ : Permet de supprimer un produit du panier d'un utilisateur
  * _Valeurs d'entrées_ : 
    * **Une query de 2 éléments** : l'id du panier et l'id du produit à supprimer du panier
    * **Exemple** : http://51.210.149.38:3000/api/pani_prod?panierId=1&produitId=1
  * _Valeurs de sortie_ : 
    * **Un objet Json** avec un message contenant : 
       * SOIT **"Pani_prod was updated successfully."** : l'enregistrement lié à la paire panierId/produitId a été mise à jour (la quantité a été décrémentée de 1 et le montant total a été diminuée de 1 fois sa valeur unitaire)  
       * SOIT **"Produit was deleted successfully from Panier!"** : l'enregistrement lié à la paire panierId/produitId a été supprimé de la table pani_prod (car la quantité était à 1)
       * SOIT **"Cannot read property 'produitId' of null"** : il n'y a plus d'enregistrement lié à la paire panierId/produitId et aucune action n'est entreprise. 
    * **Exemple** : 
![Permet de supprimer un produit du panier d'un utilisateur](https://user-images.githubusercontent.com/43479118/91101345-22516100-e667-11ea-912c-042f5f7f9489.png)
# Produit
### GET http://51.210.149.38:3000/api/produit
 * _Description_ : Permet de récupérer tous les produits lier à un type
  * _Valeurs d'entrées_ : 
    * **Une query de 1 éléments** : l'id du type qui est passé dans la query
    * **Exemple** : http://51.210.149.38:3000/api/panier?typeId=3
  * _Valeurs de sortie_ : 
    * **Un objet Json** reprenant la liste de tous les produits dont le typeId vaut 3.
### GET http://51.210.149.38:3000/api/produit
 * _Description_ : Permet de récupérer TOUS les produits
  * _Valeurs d'entrées_ : 
    * aucune
    * **Exemple** : http://51.210.149.38:3000/api/panier/
  * _Valeurs de sortie_ : 
    * **Un objet Json** reprenant la liste de tous les produits.  
# Type
### GET http://51.210.149.38:3000/api/produit
 * _Description_ : Permet de récupérer tous les types d'une catégorie
  * _Valeurs d'entrées_ : 
    * **Une query de 1 éléments** : l'id de la catégorie qui est passé dans la query
    * **Exemple** : http://51.210.149.38:3000/api/type?categorieId=3
  * _Valeurs de sortie_ : 
    * **Un objet Json** reprenant la liste de tous les types dont la categorieId vaut 3.
# Categorie
### GET http://51.210.149.38:3000/api/categorie
 * _Description_ : Permet de récupérer toutes les categories
  * _Valeurs d'entrées_ : 
    * aucune
    * **Exemple** : http://51.210.149.38:3000/api/categorie/
  * _Valeurs de sortie_ : 
    * **Un objet Json** reprenant la liste de toutes les catégories existantes.
# Commande
### POST http://51.210.149.38:3000/api/commande
 * _Description_ : Permet de crée une commande 
  * _Valeurs d'entrées_ : 
    * **un body** contenant le mode de payement et l'id du panier correspondant
    * **Exemple** : http://51.210.149.38:3000/api/commande/
  * _Valeurs de sortie_ : 
    * Soit **Un objet Json** reprenant la commande qui vient d'être créée.
    * Soit ** {"Some error occurred while creating the commande"}** si la commande n'a pas pu être créée.