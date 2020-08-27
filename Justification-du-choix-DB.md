Concernant notre choix de SGBD, nous avons décidé de nous tourner vers **MySQL** pour les raisons suivantes :

1. C'est la base de données open source la plus populaire au monde

2. Sa facilité de déploiement et de prise en main

3. Sa facilité d'administration (via MySQL Workbench, que nous utilisons dans notre projet)

Nous avons hésité avec mongoDB (noSQL) mais nous nous sommes vite rendu compte que pour notre projet était parfaitement adapté pour une base de donnée SQL. Notre schéma était prédéfini et bien structuré, il n'allait pas devoir être modifié au cours du temps. Aucune table ou lien n'allait devoir être rajouté au cours du projet, uniquement de nouvelles entrées dans nos tables prédéfinies, ce qui correspond à MySQL.Notre base de données allait donc évoluer verticalement et non horizontalement.