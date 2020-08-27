Ce manuel d'installation est destiné à être utilisé sur Linux.

* Installation des softwares
0. S'assurer que le vps soit à jour
```
sudo apt-get update
sudo aptr-get upgrade
```
1.1 Installer nginx
```
sudo apt-get install nginx

```
1.2 Mettre les fichiers serveurs au bon endroit
```
sudo cp -r /dist/ /var/www/html/
```

2.1 Installer mysql
```
sudo apt-get install mysql
```
2.2 Pour remplir la base de données
```
Voir wiki R5 "Techniques de déploiement"
```

3.1 Installer l'API

