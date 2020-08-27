Ce manuel d'installation est destiné à une installation sur linux.


# VPS
```
sudo apt-get update
sudo apt-get upgrade
```
# NGINX

* 1.1 Installer nginx
```
sudo apt-get install nginx

```
* 1.2 Mettre les fichiers serveurs au bon endroit
```
sudo cp -r /dist/ /var/www/html/
```
# MYSQL

* 2.1 Installer mysql
```
sudo apt-get install mysql
```
* 2.2 Remplir la base de données
```
Voir wiki R5 "Techniques de déploiement"
```
# API
* 3.1 Installer Express et Cors

```
npm install express cors --save
```

* 3.2 Créer un fichier 'server.js' avec le contenu suivant : [server.js](https://github.com/BelgianNicky/WebProject/blob/master/BDD/nodejs-express-sequelize-mysql/server.js) (cliquez sur 'server.js' pour voir le contenu)

* 3.3 Lancer le serveur web api 
```
node server.js
```
