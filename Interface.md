Cette page affiche les noms des composants.

Il s'agit d'une sorte de sommaire qui vous permettra de savoir le nom des boutons et des inputs utilisés. 

Vous pourrez ainsi plus facilement les localiser dans le code, notamment dans [`server.R`](https://github.com/CEREMA/cartofriches/blob/v1/shinyapp/server.R), afin de savoir quelles actions leur sont associées.

# Accueil
![](images/interface/accueil1.jpg)

La page principale contient un champ de recherche d'adresse, de commune et de référence cadastrale (`search1`) :

![](images/interface/accueil2.jpg)

Par la suite, on retrouve des boutons d'accès à certaines pages associées au projet.

Le bouton `btn_chercher` bascule sur la carte ou page principale

# Carte
![](images/interface/principal1.jpg)

`search2` a un comportement similaire à `search1`. Il permet de se localiser à l'adresse, à la commune et à la référence cadastrale.

![](images/interface/principal2.jpg)

`slc_observatoires` contient la liste des observatoires locaux desquels le Cerema a bénéficié de sites identifiés comme friches.

`ui_legende` contient la légende mise à jour selon le nombre de sites présents dans la fenêtre

`ui_zoom` affiche le nombre de niveaux de zoom restants avant l'affichage des sites et des unités foncières (surfaces)

![](images/interface/principal3.jpg)

A un certain niveau de zoom, il est possible de filtrer les sites pour n'afficher que les retours utilisateurs ou les données d'observatoires locaux grâce à `ui_filtres`

# Adresse
![](images/interface/adresse.jpg)

La recherche d'adresse se fait par module. 

`adresses` liste les adresses correspondant à ce qui a été saisi.

`btn_gototheadresse` permet d'aller vers l'adresse sélectionnée.

# Formulaire associé aux sites
[La page suivante affiche la correspondance entre les champs de la base de données Cartofriches et leur localisation dans la fiche d'identité des sites](Champs-dans-l'interface)