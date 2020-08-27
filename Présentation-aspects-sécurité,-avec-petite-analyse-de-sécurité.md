Aspects de sécurité mis en place dans notre projet : 

* Sécurité mise en place sur notre VPS : 
  * Désactivation de l'accès au serveur via l'utilisateur root
  * Installation et configuration de Fail2ban
  * Désactivation de l'authentification par mot de passe
  * Activation de l'authentification par clé publique
  * Mise en place d'un Firewall (UFW) sur le VPS hébergeant notre application web. Seul les ports liés aux services mises en place sur notre VPS sont ouverts : 
    * **22 :** Permet d'accéder au serveur via SSH
    * **3306 :** Permet d'accéder à notre base de données 
    * **3000 :** Permet d'accéder à notre serveur web API  
    * **80 :** Permet d'accéder à notre application web (**Logistick.be**)

* Nous ne gardons pas les mots de passes des utilisateurs en clair. Lorsqu'un nouveau mot de passe est enregistré dans la base de données, il passe d'abord par une fonction de hashage, via Bcrypt.

