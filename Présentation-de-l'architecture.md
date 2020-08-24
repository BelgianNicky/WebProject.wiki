Voici un schéma représentant l'architecture de notre application Web : 

![architecture](https://user-images.githubusercontent.com/43479118/91049526-99620780-e61d-11ea-9a1b-016038202e91.png)

Nous voyons dans ce schéma que nous utilisons : 
   * **Vue.js** comme langage front-end
   * **Vue Router** pour naviguer entre les pages du site
   * **Axios** comme client HTTP pour communiquer avec nos RESTful APIs
   * **Node.js** comme langage back-end avec **Express** comme infrastructure web middleware et de routage pour exporter les RESTful APIs. **Node.js Express** permet également d'interagir avec la base de donnée **MySQL** en utilisant comme ORM **Sequelize**
