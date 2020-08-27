#Aspects de sécurité mis en place dans notre projet

## Sécurité mise en place niveau serveur (VPS)
  * Le vps est à jour
  * Désactivation de l'accès au serveur via l'utilisateur root
  * Installation et configuration de Fail2ban
  * Désactivation de l'authentification par mot de passe
  * Activation de l'authentification par clé publique
  * Mise en place d'un Firewall (UFW) sur le VPS hébergeant notre application web. Seul les ports liés aux services mises en place sur notre VPS sont ouverts : 
    * **22 :** Permet d'accéder au serveur via SSH
    * **3306 :** Permet d'accéder à notre base de données 
    * **3000 :** Permet d'accéder à notre serveur web API  
    * **80 :** Permet d'accéder à notre application web (**Logistick.be**)

## Sécurité niveau base de données
* Sécurité des mots de passes. Il est important de ne jamais stocker les mots de passes en clairs sur une base de données. C'est pourquoi nous utilisons "Bcrypt" pour hasher nos mots de passes. Bcrypt est un bon choix, car il rajoute au hashage un "salt", ce qui protège des "Rainbow Tables".

* Pour la protection de la base de données, nous avons créé des users spéficiques avec des droits adaptés. Celle-ci n'est pas accessible depuis l'extérieur.

## Sécurité niveau logiciel
* Les frameworks utilisés sont à jour. Les librairies tel que Axios sont elles aussi à jour.