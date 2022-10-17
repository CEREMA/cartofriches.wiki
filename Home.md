# Wiki
Ce wiki vise à donner des clés de lecture et de compréhension à tout utilisateur, développeur désireux de comprendre le code et le fonctionnement de l'application Cartofriches.

## 👩‍🏫 Apprendre Shiny
Pour comprendre le code, un pré-requis est de connaître R :  
[Accéder à la mallette de formation R du MTE-MCT](https://mtes-mct.github.io/parcours-r/)  

Un autre est de connaître la technologie Shiny utilisée pour l'appli :  
[Accéder à la masterclass dataviz Shiny du Mois de l'Innovation Publique](https://datagistips.github.io/dataviz-masterclass/)

## 📂 Contenu du dossier, fichiers
[Contenu du dossier](Contenu-du-dossier)  
[Les fichiers de données](Fichiers-data)

## 🏭 Qu'est-ce que la donnée Friches de Cartofriches ?
[La donnée présente dans Cartofriches a été publiée sur data.gouv.fr](https://www.data.gouv.fr/fr/datasets/sites-references-dans-cartofriches/)  
Il s'agit d'un retraitement de bases de données [BASIAS](https://www.data.gouv.fr/fr/datasets/inventaire-des-sites-pollues/) et [BASOL](https://www.data.gouv.fr/fr/datasets/base-des-sols-pollues/) publiées par le "collectif Lou Dupont"     

[Un dictionnaire de variables permet de comprendre la donnée
](Dictionnaire-de-variables)

## 👓 Quelques clés de lecture du code
Comment naviguer dans le code, prendre connaissance des conventions de nommage :

[Naviguer dans le code](Naviguer-dans-le-code)  
[Conventions de nommage](Conventions-de-nommage)

## ⚙️ Comprendre l'interface au travers des données et du code
Comment relier le code, notamment les objets présents dans le code et les éléments présents dans l'interface :

[Où sont les champs de la base de données dans la fiche d'identité du site](Champs-dans-l'interface)  
[Composants de l'interface avec leurs noms tels qu'écrits dans le code](Composants-interface)

## 💡 Le code expliqué au travers de différents cas d'usages
Les pages suivantes expliquent comment le code fonctionnne au travers de différents cas d'usages.

Dans chaque page, la ligne de code associée est associée à chaque explication grâce à la mention (Voir).
 
### Généralités
[Les données ou la variable Data](data)  
Niveaux de zoom : à écrire  

### Interface
[Affichage des sites sur la carte](affichage)  
[Fiche d'identité d'un site](fiche)  
[Mise à jour de la légende](legende)  

### Navigation
[Recherche d'adresse](adresse)  
Récupération de la localisation depuis l'URL : à écrire  
Aller à la friche la plus proche : à écrire  

[Voici les librairies utilisées dans l'application](Librairies)