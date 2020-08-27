Nous avons mis en place une série de tests avec l'outil **Postman** permettant de vérifier que les fonctions appelées dans les RESTApis fonctionnent correctement. Ces fonctions sont essentielles au bon fonctionnement du site, en effet c'est grâce à elles que nous pouvons dynamiquement ajouter, récupérer, modifier ou supprimer des données dans la base de données. Les fonctions testées ci-dessous ont été implémentées pendant la réalisation de nos Technical Tasks (cfr Trello) et permettent de répondre au besoin d'une User Story pour effectuer une action sur la base de données.

Voici une liste exhaustive des tests réalisés : 

* Modèle **Users** :
  * Récupérer un utilisateur sur base de son id :
    * _Valeurs entrées_ : paramètre dans l'url : id = 1
    * _1er test_ : **TRUE** car le status code vaut 200
    * _2ème test_ : **TRUE** car l'utilisateur avec l'id 1 est renvoyé
![Récupérer un utilisateur sur base de son id](https://user-images.githubusercontent.com/43479118/91057801-ff538c80-e627-11ea-8450-b69e514eef9a.png)
  * Tester que les identifiants envoyés sont corrects :
    * _Valeurs entrées_ : query dans l'url : username=Mathias&password=Mathias123
    * _1er test_ : **TRUE** car le status code vaut 200
    * _2ème test_ : **TRUE** car les identifiants spécifiés en entrée sont présents dans la BDD
    * _3ème test_ : **FALSE** car le username existe dans la BDD (permet de savoir si le problème vient du username)
    * _4ème test_ : **FALSE** car le password correspondant au username existe dans la BDD (permet de savoir si le problème vient du password)
![Tester que les identifiants envoyés sont corrects](https://user-images.githubusercontent.com/43479118/91058016-417cce00-e628-11ea-8587-d62146851c83.png)
  * Créer un nouvel utilisateur :
    * _Valeurs entrées_ : données passées dans le body avec : "username": "Virginie", "password": "virgnie123", "email": "Virginie@hotmail.com", "full_name": "virginie lefebvre", "adresse": "Rue des coquelicots", "ville": "bruxelles", "code_postal": "1300"
    * _1er test_ : **TRUE** car le status code vaut 200
    * _2ème test_ : **FALSE** car l'utilisateur n'est pas créé et sauvegardé correctement (car le username ou l'email existe déjà)
    * _3ème test_ : **TRUE** car l'utilisateur n'est pas créé du fait que l'username existe déjà (permet de savoir que le problème vient du username)
    * _4ème test_ : **FALSE** car l'utilisateur n'est pas créé pour une autre raison que l'email (ici, le problème ne vient pas de l'email)
![Créer un nouvel utilisateur](https://user-images.githubusercontent.com/43479118/91058031-46da1880-e628-11ea-8282-ad3a47dbd0e1.png)
* Mettre à jour un utilisateur :
    * _Valeurs entrées_ : paramètre dans l'url id:3 et données passées dans le body avec : "email":"MonNouveauMail@gmail.com"
    * _1er test_ : **TRUE** car le status code vaut 200
    * _2ème test_ : **True** car l'email de l'utilisateur a bien été mis à jour
![Update utilisateur](https://i.imgur.com/DroMx6J.png)
* Modèle **Pani_Prod** (table intermédiaire entre Panier et Produit) :
  * Ajouter un produit au panier d'un utilisateur :
    * _Valeurs entrées_ : body : panierID et produitId
    * _1er test_ : **TRUE** car le status code vaut 200
    * _2ème test_ : **TRUE** car le produit a pas été mis à jour dans le panier de l'utilisateur
    * _3ème test_ : **FALSE** car le produit n'a pas pu être mis à jour dans le panier de l'utilisateur
![Ajouter un produit du panier d'un utilisateur](https://i.imgur.com/ypyFe2e.png)
  * Supprimer un produit du panier d'un utilisateur :
    * _Valeurs entrées_ : query dans l'url : panierId=1&produitId=1 (et il ne reste qu'une seule quantité de ce produit dans le panier de l'utilisateur)
    * _1er test_ : **TRUE** car le status code vaut 200
    * _2ème test_ : **FALSE** car le produit n'a pas été mis à jour dans le panier de l'utilisateur (donc soit erreur, soit supprimé)
    * _3ème test_ : **TRUE** car le produit a été supprimé du panier de l'utilisateur (=> il ne restait plus qu'une quantité de ce produit dans le panier)
![Supprimer un produit du panier d'un utilisateur](https://user-images.githubusercontent.com/43479118/91068872-2ebcc600-e635-11ea-9405-56f6ac25a09c.png)
  * Récupérer tous les produits lié au panier d'un utilisateur :
    * _Valeurs entrées_ : paramètre dans l'url : id = 1
    * _1er test_ : **TRUE** car le status code vaut 200
    * _2ème test_ : **TRUE** car tous les produits lié au panier d'id 1 sont bien récupérés
![Récupérer tous les produits lié au panier d'un utilisateur](https://user-images.githubusercontent.com/43479118/91068981-4dbb5800-e635-11ea-897a-a9d6e20dd5db.png)

* Modèle **Panier** :
  * Récupérer le panier d'un utilisateur sur base de son id :
    * _Valeurs entrées_ : paramètre dans l'url : id = 1
    * _1er test_ : **TRUE** car le status code vaut 200
    * _2ème test_ : **TRUE** car le panier avec l'id 1 est renvoyé
![Récupérer le panier d'un utilisateur sur base de son id](https://user-images.githubusercontent.com/43479118/91069810-23b66580-e636-11ea-89cd-d97a685f086e.png)
* Modèle **Produit** :
  * Renvoie tous les produits:
    * Aucune
    * _1er test_ : **TRUE** car le status code vaut 200
  * Renvoie tous les produits sur base d'un typeId:
    * _Valeurs entrées_ : une query dans l'url : ?typeId=2
    * _1er test_ : **TRUE** car le status code vaut 200
    * _2ème test_ : **FALSE** car il n'y a pas eu d'erreur dans la recherche des produits
![Récupérer tous les produits sur base d'un typeId](https://i.imgur.com/Nc5B1SW.png)
* Modèle **Categorie** :
  * Renvoie toutes les catégories :
    * Aucune
    * _1er test_ : **TRUE** car le status code vaut 200

* Modèle **Type** :
  * Renvoie tous les types selon un categorieId:
    * _Valeurs entrées_ : un body contenant: "categorieId":"3"
    * _1er test_ : **TRUE** car le status code vaut 200

* Modèle **Commande** :
  * Crée une commande sur base d'un panierId :
    * _Valeurs entrées_ : un body contenant: "mode_payement":"testpaypal","panierId":"10"
    * _1er test_ : **TRUE** car le status code vaut 200
    * _2ème test_ : **False** car la commande a bien été créée
![Crée une commande](https://i.imgur.com/5nNWs3C.png)
