# Aspects de sécurité mis en place dans notre projet

## Sécurité mise en place niveau serveur
* Réflexion sur le hardening du serveur : 
  * Le vps est à jour
  * Désactivation de l'accès au serveur via l'utilisateur root
  * Installation et configuration de Fail2ban
  * Désactivation de l'authentification par mot de passe
  * Activation de l'authentification par pair de clés publique/privée
  * Mise en place d'un Firewall (UFW) sur le VPS hébergeant notre application web. Seul les ports liés aux services mises en place sur notre VPS sont ouverts : 
    * **22 :** Permet d'accéder au serveur via SSH
    * **3306 :** Permet d'accéder à notre base de données 
    * **3000 :** Permet d'accéder à notre serveur web API  
    * **80 :** Permet d'accéder à notre application web (**Logistick.be**)

* Utilisation https : 
  * Dans un premier temps, nous avions mis en place https sur notre site logistick.be mais nous n'arrivions malheureusement plus à faire de call à notre serveur web API car celui-ci est host en http. 
  * Dans un second temps, nous avons donc voulu mettre notre site web API en https pour pouvoir donc faire des requêtes dessus depuis notre site logistick.be mais l'abonnement OVH que nous possédons ne nous permet pas de créer 2 certificats ssl différents pour 2 sites différents. 
  * Enfin, pour les raisons citées ci-dessus, nous avons donc décidé de faire repasser notre site logistick.be en http afin de pouvoir faire des requêtes sur notre API. Nous avons préféré avoir un site fonctionnel mais non sécurisé du point de vue https plutôt qu'un site sécurisé du point de vue https mais non fonctionnel car impossibilité d'accéder au serveur web API étant en http. 

## Sécurité niveau base de données
* Sécurité des mots de passes. Il est important de ne jamais stocker les mots de passes en "clair" dans une base de données. C'est pourquoi nous utilisons "Bcrypt" pour "hasher" nos mots de passes. Bcrypt est un bon choix, car il rajoute au hashage un "salt", ce qui protège des "Rainbow Tables".

* Pour la protection de la base de données, nous avons créé des "users" spécifiques avec des droits adaptés. Celle-ci n'est pas accessible depuis l'extérieur.

## Sécurité niveau logiciel
* Les frameworks utilisés sont à jour. Les librairies tel que Axios sont elles aussi à jour.